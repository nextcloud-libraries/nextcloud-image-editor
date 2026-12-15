<!--
  - SPDX-FileCopyrightText: 2026 Nextcloud GmbH and Nextcloud contributors
  - SPDX-License-Identifier: AGPL-3.0-or-later
-->
<script setup lang="ts">
import type { TransitionContext, TransitionKind, TransitionTarget } from '../editor/animate.ts'
import type { Tool } from '../editor/context.ts'
import type { CropOverlay } from '../editor/cropOverlay.ts'
import type { Scene, SceneOptions } from '../editor/render.ts'
import type { Selection } from '../editor/selection.ts'
import type { EditorState, Rect, Size } from '../editor/state.ts'
import type { ViewFit } from '../editor/view.ts'
import type { ExportOptions, ExportResult } from '../types/export.ts'
import type { SourceImage } from '../utils/image.ts'

import { showConfirmation } from '@nextcloud/dialogs'
import Konva from 'konva'
import { computed, onBeforeUnmount, onMounted, ref, shallowRef, useTemplateRef, watch } from 'vue'
import NcButton from '@nextcloud/vue/components/NcButton'
import NcLoadingIcon from '@nextcloud/vue/components/NcLoadingIcon'
import EditorPanel from './EditorPanel.vue'
import EditorSidebar from './EditorSidebar.vue'
import EditorTopBar from './EditorTopBar.vue'
import FloatingToolbar from './FloatingToolbar.vue'
import TextOverlay from './TextOverlay.vue'
import { useAmbient } from '../composables/useAmbient.ts'
import { useAnnouncements } from '../composables/useAnnouncements.ts'
import { useEditorShortcuts } from '../composables/useEditorShortcuts.ts'
import { useExportImage } from '../composables/useExportImage.ts'
import { useTextEditing } from '../composables/useTextEditing.ts'
import { useTextStyle } from '../composables/useTextStyle.ts'
import { useWheelControls } from '../composables/useWheelControls.ts'
import { playTransition } from '../editor/animate.ts'
import { canvasScaleFor } from '../editor/canvas-limits.ts'
import { provideEditorCommands } from '../editor/commands.ts'
import { createEditorContext } from '../editor/context.ts'
import { attachCropOverlay } from '../editor/cropOverlay.ts'
import { prepareLevels } from '../editor/mipmap.ts'
import { orientImage } from '../editor/orient.ts'
import { createScene, toImageCoords, visibleRect } from '../editor/render.ts'
import { attachSelection } from '../editor/selection.ts'
import { clampRect, createInitialState, duplicateAnnotation, flipHorizontal, flipVertical, orientedSize, rotateCW, sameRect } from '../editor/state.ts'
import { attachPointerTools } from '../editor/tools.ts'
import { clampPan, panBounds, VIEW_MARGIN } from '../editor/view.ts'
import { fitContain } from '../utils/geometry.ts'
import { decodeImage, imageSize, localSource, sourceName } from '../utils/image.ts'
import { t } from '../utils/l10n.ts'

const props = defineProps<{
	/** Image to edit: Blob, File or URL */
	src: Blob | string
	/** Accessible label of the canvas area */
	label?: string
	/**
	 * Format, quality and size bound for the save button. Defaults to
	 * PNG at natural resolution, which is lossless but large: a host
	 * saving over a photo will want its source format instead.
	 */
	exportOptions?: ExportOptions
	/**
	 * State to open with, as emitted by the change event, for resuming
	 * an edit that was not finished. Read when the source loads, so
	 * changing it later has no effect until the source changes too.
	 */
	initialState?: EditorState
	/**
	 * Raise while the host is storing a saved image. The editor shows
	 * the same progress it shows for its own export, so one indicator
	 * covers the whole wait: the editor only knows when it handed the
	 * blob over, not when the upload finished.
	 */
	saving?: boolean
	/**
	 * Offer saving a copy next to saving over the original, from a menu on
	 * the save button. The host says where the copy goes, on `saveAs`.
	 */
	canSaveAs?: boolean
}>()

const emit = defineEmits<{
	save: [result: ExportResult]
	saveAs: [result: ExportResult]
	cancel: []
	error: [error: Error]
	change: [state: EditorState]
}>()

const labels = {
	canvas: t('Image editor'),
	failed: t('The image could not be loaded'),
	retry: t('Try again'),
	tooLarge: t('This image is larger than this browser can edit'),
	tooLargeConfirm: t('Continue with a smaller copy'),
	tooLargeReject: t('Close the editor'),
	unnamed: t('This image'),
}

/**
 * Ask before editing an image this browser cannot hold at its own size.
 * Saving would replace the original with the smaller copy, so the choice
 * belongs to whoever opened it rather than to us.
 *
 * @param full the size the image wants
 * @param fit the factor it has to be scaled by to fit
 */
function confirmDownscale(full: Size, fit: number): Promise<boolean> {
	const megapixels = (size: Size) => Math.round(size.width * size.height / 100_000) / 10
	return showConfirmation({
		name: labels.tooLarge,
		text: t(
			'{name} is {source} megapixels and this browser can only edit {limit}. Continuing means the saved image is {width} by {height} pixels instead, and the detail beyond that is lost.',
			{
				name: props.label ?? sourceName(props.src) ?? labels.unnamed,
				source: String(megapixels(full)),
				limit: String(megapixels({ width: full.width * fit, height: full.height * fit })),
				width: String(Math.floor(full.width * fit)),
				height: String(Math.floor(full.height * fit)),
			},
		),
		labelConfirm: labels.tooLargeConfirm,
		labelReject: labels.tooLargeReject,
		severity: 'warning',
	})
}

/** Guards against an older load publishing over a newer one */
let loadAttempt = 0

const context = createEditorContext()
const root = useTemplateRef<HTMLDivElement>('root')
const container = useTemplateRef<HTMLDivElement>('container')
const loaded = ref(false)
const errored = ref(false)
const containerSize = shallowRef<Size>({ width: 0, height: 0 })
const orientedCanvas = shallowRef<HTMLCanvasElement | null>(null)
const sourceImage = shallowRef<SourceImage | null>(null)
// The bytes the image was loaded from, where the page holds them: the Blob
// given, or the one behind an object URL. Null for a server URL
const sourceBlob = shallowRef<Blob | null>(null)
const { backdrop } = useAmbient(sourceImage)
const { panArmed } = useWheelControls(container, context)
const announcement = useAnnouncements(context)

/** Stage-space bounds of the selected annotation, for the floating toolbar */
const selectionBox = shallowRef<{ x: number, y: number, width: number, height: number } | null>(null)

// Konva objects are deliberately non-reactive: proxying them breaks
// their internal caching and costs performance for no benefit.
let stage: Konva.Stage | null = null
let scene: Scene | null = null
let cropOverlay: CropOverlay | null = null
let selection: Selection | null = null
let detachTool: (() => void) | null = null
// What the attached tool was built for. A view change is no reason to
// rebuild it: tearing the crop overlay down on every render cost the
// user the rectangle they were drawing as soon as they zoomed or the
// container resized.
let attached: { tool: Tool, oriented: HTMLCanvasElement, crop: Rect | null } | null = null
let resizeObserver: ResizeObserver | null = null
let pendingTransition: { kind: TransitionKind, context: TransitionContext } | null = null
// The view metrics of the last completed render: transition capture
// must not read the lazy computed, it already reflects the new mode
let lastView: TransitionContext | null = null

const canvasCursor = computed(() => {
	if (context.panning.value) {
		return 'grabbing'
	}
	if (panArmed.value) {
		return 'grab'
	}
	const tool = context.activeTool.value
	if (['draw', 'rectangle', 'ellipse', 'arrow', 'line', 'text', 'sticker', 'redact'].includes(tool)) {
		return 'crosshair'
	}
	return 'default'
})

/**
 * The fitted view, before the view zoom and pan apply. Published to the
 * context so the view setters clamp panning against the same metrics.
 */
const viewFit = computed<ViewFit | null>(() => {
	const oriented = orientedCanvas.value
	if (oriented === null || containerSize.value.width === 0 || containerSize.value.height === 0) {
		return null
	}
	const showCropped = context.activeTool.value !== 'crop'
	const visible = showCropped
		? visibleRect(context.state.value, { width: oriented.width, height: oriented.height })
		: { x: 0, y: 0, width: oriented.width, height: oriented.height }
	const container = containerSize.value
	// Small stage margin so crop handles at the image edge stay visible
	const fit = fitContain(
		{ width: visible.width, height: visible.height },
		{
			width: Math.max(1, container.width - VIEW_MARGIN * 2),
			height: Math.max(1, container.height - VIEW_MARGIN * 2),
		},
	)
	return { scale: fit.scale, visible, container, showCropped }
})

const viewOptions = computed<SceneOptions | null>(() => {
	const fit = viewFit.value
	if (fit === null) {
		return null
	}
	// View zoom magnifies around the center; panning shifts the view but
	// content edges never pass the container edges
	const scale = fit.scale * context.viewZoom.value
	const pan = clampPan(context.viewPan.value, panBounds(fit.visible, scale, fit.container))
	return {
		scale,
		offset: {
			x: (fit.container.width - fit.visible.width * scale) / 2 + pan.x,
			y: (fit.container.height - fit.visible.height * scale) / 2 + pan.y,
		},
		showCropped: fit.showCropped,
		fastFilters: context.interacting.value,
	}
})

const { textEdit, startTextEdit, confirmTextEdit } = useTextEditing({
	context,
	viewOptions: () => viewOptions.value,
	oriented: () => orientedCanvas.value,
})

/** On-screen size of the text overlay, which the toolbar hangs off while typing */
const overlaySize = shallowRef<Size>({ width: 0, height: 0 })
const overlay = useTemplateRef<InstanceType<typeof TextOverlay>>('overlay')

// The text being typed wins over a selection: editing a caption keeps
// it selected, and the bar belongs with the field the keystrokes go to
const toolbarBox = computed(() => {
	const edit = textEdit.value
	if (edit !== null) {
		return { x: edit.screenX, y: edit.screenY, ...overlaySize.value }
	}
	return selectionBox.value
})

// The overlay is drawn the way the toolbar says: the caption's own
// styling when one is being edited, the tool defaults for a new one
const textStyle = useTextStyle(context)

const { exporting, exportImage, save: onSave } = useExportImage({
	oriented: () => orientedCanvas.value,
	getState: () => context.state.value,
	source: () => sourceBlob.value,
	saveOptions: () => props.exportOptions ?? {},
	onSaved: (result) => emit('save', result),
	onError: (error) => emit('error', error),
})

/**
 * Snapshot the current view metrics, taken right before an animated
 * edit so the transition can start from the old view.
 */
function captureView(): TransitionContext {
	return lastView ?? { previousScale: 1, previousOffset: { x: 0, y: 0 }, previousOrigin: { x: 0, y: 0 } }
}

/**
 * Commit a state change and play a view transition on the rebuilt scene.
 *
 * @param kind which transition to play
 * @param next the state to commit
 * @param label what the user did, for the history list
 */
function commitWithTransition(kind: TransitionKind, next: EditorState, label: string): void {
	pendingTransition = { kind, context: captureView() }
	context.commit(next, label)
}

/**
 * Rebuild the stage from the current state and reattach the active tool.
 */
function renderView(): void {
	const oriented = orientedCanvas.value
	const options = viewOptions.value
	if (stage === null || oriented === null || options === null) {
		return
	}

	stage.size(containerSize.value)
	scene ??= createScene(stage)
	scene.update(oriented, context.state.value, options)

	const renderedOrigin = options.showCropped
		? visibleRect(context.state.value, { width: oriented.width, height: oriented.height })
		: { x: 0, y: 0 }

	// Before the transition: the overlays it carries have to exist, and
	// already sit where the new state puts them
	syncTools(oriented, options)

	if (pendingTransition !== null) {
		const visible = options.showCropped
			? visibleRect(context.state.value, { width: oriented.width, height: oriented.height })
			: { x: 0, y: 0, width: oriented.width, height: oriented.height }
		const center = {
			x: visible.x + visible.width / 2,
			y: visible.y + visible.height / 2,
		}
		const targets: TransitionTarget[] = [{
			node: scene.contentGroup,
			pivot: center,
			unit: 1 / options.scale,
		}]
		if (cropOverlay !== null) {
			// The same point, in the stage space the overlay draws in
			targets.push({
				node: cropOverlay.layer,
				pivot: {
					x: options.offset.x + (center.x - renderedOrigin.x) * options.scale,
					y: options.offset.y + (center.y - renderedOrigin.y) * options.scale,
				},
				unit: 1,
			})
		}
		playTransition(pendingTransition.kind, {
			targets,
			scale: options.scale,
			offset: options.offset,
			origin: renderedOrigin,
		}, pendingTransition.context)
		pendingTransition = null
	}

	lastView = {
		previousScale: options.scale,
		previousOffset: options.offset,
		previousOrigin: { x: renderedOrigin.x, y: renderedOrigin.y },
	}
}

/**
 * Bring the attached tool in line with the rendered scene. Only a
 * different tool, a re-baked source canvas or a committed crop is a
 * reason to rebuild it; a pan, a zoom or a resize is not, and neither
 * is a commit that merely changed the annotations.
 *
 * @param oriented the orientation-baked source canvas
 * @param options the view transform just rendered
 */
function syncTools(oriented: HTMLCanvasElement, options: SceneOptions): void {
	if (stage === null) {
		return
	}
	const tool = context.activeTool.value
	const crop = context.state.value.crop
	const fresh = attached !== null
		&& attached.tool === tool
		&& attached.oriented === oriented
		&& attached.crop === crop

	if (fresh) {
		// The scene reconciled, so the selection has to re-find its node
		selection?.sync()
		cropOverlay?.update({
			oriented: { width: oriented.width, height: oriented.height },
			scale: options.scale,
			offset: options.offset,
		})
		return
	}

	detachTool?.()
	detachTool = null
	selection?.detach()
	selection = null
	cropOverlay?.destroy()
	cropOverlay = null
	attached = { tool, oriented, crop }

	// Every tool that draws on the picture selects on it too: a click
	// picks up what is already there, and only a drag draws over it
	if (tool !== 'crop' && tool !== 'adjust') {
		selection = attachSelection({
			stage,
			getState: () => context.state.value,
			commit: context.commit,
			select: (id) => {
				context.selectedId.value = id
			},
			getSelectedId: () => context.selectedId.value,
			editText: (annotation) => startTextEdit({ x: annotation.x, y: annotation.y }, annotation),
			onSelectionRect: (rect) => {
				selectionBox.value = rect
			},
			dragMode: tool === 'select' ? 'any' : 'selected',
		})
	}

	if (tool === 'crop') {
		cropOverlay = attachCropOverlay({
			stage,
			oriented: { width: oriented.width, height: oriented.height },
			scale: options.scale,
			offset: options.offset,
			initial: crop,
			onChange: (rect) => {
				context.cropChanged.value = !sameRect(rect, visibleRect(context.state.value, currentOriented()))
			},
		})
		applyCropAspect()
	} else if (tool !== 'adjust' && tool !== 'select') {
		detachTool = attachPointerTools(tool, {
			stage,
			contentGroup: () => scene?.contentGroup ?? null,
			oriented: () => orientedCanvas.value,
			getState: () => context.state.value,
			commit: context.commit,
			selectedId: () => context.selectedId.value,
			// Read the live view: the tool outlives the transform it was
			// attached under
			toScene: (pointer) => toImageCoords(
				pointer,
				context.state.value,
				{ width: oriented.width, height: oriented.height },
				viewOptions.value ?? options,
			),
			panning: () => context.panning.value,
			options: () => ({
				color: context.drawColor.value,
				strokeWidth: context.strokeWidth.value,
				fontSize: context.fontSize.value,
				sticker: context.sticker.value,
				redactStyle: context.redactStyle.value,
				redactShape: context.redactShape.value,
			}),
			startTextEdit: (position) => startTextEdit(position),
		})
	}
}

/**
 * Push the chosen aspect lock into the live crop overlay.
 */
function applyCropAspect(): void {
	if (cropOverlay === null) {
		return
	}
	const aspect = context.cropAspect.value
	const oriented = orientedCanvas.value
	if (aspect === 'original' && oriented !== null) {
		cropOverlay.setAspect(oriented.width / oriented.height)
	} else {
		cropOverlay.setAspect(typeof aspect === 'number' ? aspect : null)
	}
}

/**
 * Regenerate the orientation-baked canvas after rotation/flip changes.
 */
function refreshOrientedCanvas(): void {
	if (sourceImage.value === null) {
		return
	}
	const oriented = orientImage(sourceImage.value, context.state.value)
	orientedCanvas.value = oriented
	// The scene draws from a half-size copy whenever the picture is shown
	// smaller than it is, and building those blocks the thread for about
	// as long as the decode did. Nothing waits for it: until the worker
	// answers, the scene halves what it needs the way it always has.
	prepareLevels(oriented)
}

/**
 * A seeded state made safe for this image: a crop recorded against a
 * different one would otherwise leave the view outside the picture.
 *
 * @param seed the state the host handed over
 * @param image the decoded source
 */
function seedState(seed: EditorState, image: SourceImage): EditorState {
	if (seed.crop === null) {
		return seed
	}
	const oriented = orientedSize(imageSize(image), seed.rotation)
	return { ...seed, crop: clampRect(seed.crop, oriented) }
}

/**
 * Load the source image and reset the editing session.
 */
async function load(): Promise<void> {
	// Decoding is asynchronous, so a source switched twice in quick
	// succession can finish out of order. Only the newest attempt is
	// allowed to publish anything.
	const attempt = ++loadAttempt
	loaded.value = false
	errored.value = false
	try {
		const source = await localSource(props.src)
		const image = await decodeImage(source)
		if (attempt !== loadAttempt) {
			return
		}
		const full = imageSize(image)
		const fit = canvasScaleFor(full)
		if (fit < 1 && !(await confirmDownscale(full, fit))) {
			emit('cancel')
			return
		}
		if (attempt !== loadAttempt) {
			return
		}

		sourceImage.value = image
		sourceBlob.value = source instanceof Blob ? source : null
		context.reset(props.initialState === undefined ? undefined : seedState(props.initialState, image))
		// Sensible text size relative to the image resolution
		const minDimension = Math.min(full.width, full.height)
		context.fontSize.value = Math.min(128, Math.max(12, Math.round(minDimension / 15)))
		pendingTransition = { kind: 'load', context: captureView() }
		refreshOrientedCanvas()
		loaded.value = true
	} catch (error) {
		if (attempt !== loadAttempt) {
			return
		}
		errored.value = true
		emit('error', error instanceof Error ? error : new Error(String(error)))
	}
}

/**
 *
 */
function currentOriented(): Size {
	const oriented = orientedCanvas.value!
	return { width: oriented.width, height: oriented.height }
}

/**
 * Rotate the image 90° clockwise.
 */
function onRotateCW(): void {
	commitWithTransition('rotate-cw', rotateCW(context.state.value, currentOriented()), t('Rotate right'))
}

/**
 * Rotate the image 90° counter-clockwise (three clockwise turns).
 */
function onRotateCCW(): void {
	let state = context.state.value
	let oriented = currentOriented()
	for (let i = 0; i < 3; i++) {
		state = rotateCW(state, oriented)
		oriented = { width: oriented.height, height: oriented.width }
	}
	commitWithTransition('rotate-ccw', state, t('Rotate left'))
}

/**
 * Mirror the image horizontally.
 */
function onFlipHorizontal(): void {
	commitWithTransition('flip-h', flipHorizontal(context.state.value, currentOriented()), t('Flip horizontal'))
}

/**
 * Mirror the image vertically.
 */
function onFlipVertical(): void {
	commitWithTransition('flip-v', flipVertical(context.state.value, currentOriented()), t('Flip vertical'))
}

/**
 * Apply the crop overlay rect and zoom into the cropped view.
 */
function onApplyCrop(): void {
	if (cropOverlay === null) {
		return
	}
	const crop = cropOverlay.getRect()
	// An untouched selection is not an edit: it would record a step that
	// changes nothing and replay the zoom over the same view. The button
	// hides itself in that case, and a keyboard or a host can still ask.
	if (sameRect(crop, visibleRect(context.state.value, currentOriented()))) {
		return
	}
	// Capture before the view switches so the zoom starts from the
	// full-image crop view
	pendingTransition = { kind: 'crop', context: captureView() }
	context.commit({ ...context.state.value, crop }, t('Crop'))
}

/**
 * Duplicate the selected annotation and select the copy.
 */
function onDuplicateSelection(): void {
	const id = context.selectedId.value
	const state = context.state.value
	const annotation = state.annotations.find((entry) => entry.id === id)
	if (annotation === undefined) {
		return
	}
	const copy = duplicateAnnotation(annotation)
	context.commit({ ...state, annotations: [...state.annotations, copy] }, t('Duplicate'))
	context.selectedId.value = copy.id
	renderView()
}

/**
 * Revert every edit as one undoable step.
 */
function onRevert(): void {
	context.commit(createInitialState(), t('Revert all changes'))
}

/**
 * Drop the crop and return to the full image.
 */
function onResetCrop(): void {
	context.commit({ ...context.state.value, crop: null }, t('Reset crop'))
}

/**
 *
 */
function onDeleteSelection(): void {
	const id = context.selectedId.value
	if (id === null) {
		return
	}
	const state = context.state.value
	context.selectedId.value = null
	context.commit({
		...state,
		annotations: state.annotations.filter((annotation) => annotation.id !== id),
	}, t('Delete'))
}

useEditorShortcuts({
	context,
	isTextEditing: () => textEdit.value !== null,
	onDelete: onDeleteSelection,
	onEscape: () => {
		if (context.selectedId.value !== null) {
			context.selectedId.value = null
			renderView()
		} else if (context.activeMode.value === 'crop') {
			// Leave crop without applying the scratch selection
			context.setMode('select')
		} else if (context.activeMode.value === 'annotate' && context.activeTool.value !== 'select') {
			context.activeTool.value = 'select'
		}
	},
})
// Published for the view setters: they clamp panning against the fit
watch(viewFit, (fit) => {
	context.viewFit.value = fit
}, { immediate: true })

provideEditorCommands({
	rotateCW: onRotateCW,
	rotateCCW: onRotateCCW,
	flipHorizontal: onFlipHorizontal,
	flipVertical: onFlipVertical,
	applyCrop: onApplyCrop,
	resetCrop: onResetCrop,
	revert: onRevert,
})

watch(() => props.src, load)
// Separate sources so the compare is per value: a getter returning a
// fresh array would fire on every commit and re-bake the source canvas
watch(
	[
		() => context.state.value.rotation,
		() => context.state.value.flipX,
		() => context.state.value.flipY,
		() => context.state.value.fineRotation,
		() => context.state.value.zoom,
	],
	refreshOrientedCanvas,
)
// context.interacting belongs here: a slider commits the state object
// it previewed, which a shallow ref treats as no change, so nothing
// else would re-render the scene at full filter quality afterwards
watch(
	[context.state, context.activeTool, context.activeMode, context.viewZoom, context.viewPan, context.interacting, orientedCanvas, containerSize],
	renderView,
)
watch(context.cropAspect, applyCropAspect)

// The color control follows the selection and edits it in place.
// Stickers keep their color field untouched: the emoji glyph never
// shows it, and a write would only pollute the undo history.
watch(context.selectedId, (id) => {
	const annotation = context.state.value.annotations.find((entry) => entry.id === id)
	if (annotation !== undefined && 'color' in annotation && annotation.type !== 'sticker') {
		context.drawColor.value = annotation.color
	}
})
// Only committed states are reported: a slider preview fires on every
// pixel of the drag, and a consumer tracking changes wants the step
// the user settled on, not the sixty on the way there. The payload is
// a copy so a consumer cannot reach into the editor's own state.
watch([context.state, context.interacting], () => {
	if (!context.interacting.value) {
		emit('change', structuredClone(context.state.value))
	}
})

onMounted(() => {
	stage = new Konva.Stage({ container: container.value!, width: 1, height: 1 })
	resizeObserver = new ResizeObserver(() => {
		const { clientWidth, clientHeight } = container.value!
		containerSize.value = { width: clientWidth, height: clientHeight }
	})
	resizeObserver.observe(container.value!)
	load()
})

onBeforeUnmount(() => {
	resizeObserver?.disconnect()
	detachTool?.()
	selection?.detach()
	cropOverlay?.destroy()
	scene?.destroy()
	scene = null
	stage?.destroy()
	stage = null
})

defineExpose({
	exportImage,
	/**
	 * Start over, optionally from a given state.
	 *
	 * @param state state to reset to, defaulting to a pristine one
	 */
	reset: (state?: EditorState) => context.reset(state),
})
</script>

<template>
	<div
		ref="root"
		class="image-editor"
		:style="{
			'--editor-backdrop': backdrop ? `url(${backdrop})` : 'none',
		}">
		<div class="image-editor__shell">
			<div class="image-editor__frame">
				<div class="image-editor__viewport">
					<!-- The overlay and the toolbar are placed in stage
					     coordinates, so they share the stage's box -->
					<div class="image-editor__stage">
						<div
							ref="container"
							class="image-editor__canvas"
							:style="{ cursor: canvasCursor }"
							role="img"
							:aria-label="label ?? labels.canvas" />
						<TextOverlay
							v-if="textEdit !== null"
							ref="overlay"
							:x="textEdit.screenX"
							:y="textEdit.screenY"
							:font-size="textEdit.screenFontSize"
							:color="context.drawColor.value"
							:initial="textEdit.value"
							:outline="textStyle.outline.value"
							:background="textStyle.background.value"
							:font="textStyle.font.value"
							:align="textStyle.align.value"
							:bold="textStyle.bold.value"
							:italic="textStyle.italic.value"
							:underline="textStyle.underline.value"
							:strikethrough="textStyle.strikethrough.value"
							@resize="overlaySize = $event"
							@confirm="confirmTextEdit"
							@cancel="textEdit = null" />
						<FloatingToolbar
							v-if="toolbarBox !== null"
							:box="toolbarBox"
							:typing="textEdit !== null"
							@refocus="overlay?.focus()"
							@duplicate="onDuplicateSelection"
							@delete="onDeleteSelection" />
					</div>
					<NcLoadingIcon
						v-if="!loaded && !errored"
						class="image-editor__loading"
						:size="44" />
					<div v-if="errored" class="image-editor__error" data-test="load-error">
						<p>{{ labels.failed }}</p>
						<NcButton variant="secondary" data-test="retry" @click="load()">
							{{ labels.retry }}
						</NcButton>
					</div>
				</div>

				<EditorTopBar
					class="image-editor__topbar"
					:loaded="loaded"
					:popoverContainer="root"
					:saving="exporting || saving === true"
					:canSaveAs="canSaveAs === true"
					@save="onSave()"
					@saveAs="onSave((result) => emit('saveAs', result))"
					@cancel="emit('cancel')" />

				<EditorPanel
					:class="context.activeMode.value === 'filter'
						? 'image-editor__strip'
						: 'image-editor__controls'"
					:loaded="loaded"
					:oriented="orientedCanvas" />

				<EditorSidebar class="image-editor__rail" :loaded="loaded" />
				<span class="hidden-visually" role="status" aria-live="polite">{{ announcement }}</span>
			</div>
		</div>
	</div>
</template>

<style scoped lang="scss">
/**
 * Nextcloud's own values for these arrive from the server stylesheet,
 * and @nextcloud/vue reads them with no fallback of its own. Declaring
 * them on the editor root would override the host, which is exactly
 * what made every control here 10px larger than the surrounding
 * interface. Registering them instead supplies an initial value only
 * where nothing else defines one, and lets the host's declaration win
 * wherever there is one.
 */
@property --default-clickable-area {
	syntax: '<length>';
	inherits: true;
	initial-value: 34px;
}

@property --default-grid-baseline {
	syntax: '<length>';
	inherits: true;
	initial-value: 4px;
}

.image-editor {
	// Always-dark chrome floating over the image, with --editor-backdrop
	// carrying a tiny blurred copy of it as the wallpaper. The host's
	// palette is made for its page, not for glass over a photo, so the
	// chrome derives its own from two anchors: every translucent color
	// is a mix of the text color, the background color or the host's
	// primary color, and the components only ever use these tokens.
	--color-main-text: #f2f2f7;
	--color-main-background: #141416;
	--color-text-maxcontrast: color-mix(in srgb, var(--color-main-text) 75%, transparent);
	// Same tint NcButton uses on hover, so a tab and a button beside it
	// answer the pointer the same way
	--color-background-hover: color-mix(in srgb, var(--color-primary-element) 8%, transparent);
	--color-element-hover: var(--color-background-hover);
	--color-background-dark: color-mix(in srgb, var(--color-main-text) 14%, transparent);
	--color-border: color-mix(in srgb, var(--color-main-text) 10%, transparent);
	--color-border-dark: color-mix(in srgb, var(--color-main-text) 25%, transparent);
	--color-border-maxcontrast: color-mix(in srgb, var(--color-main-text) 50%, transparent);
	--editor-active: color-mix(in srgb, var(--color-primary-element) 25%, transparent);
	--editor-glass: color-mix(in srgb, var(--color-main-background) 60%, transparent);
	// The rail's labels are small text over whatever photo is behind
	// them. At the glass above, a white picture leaves them at 4.31:1,
	// under the 4.5:1 that normal text needs; at 85% the same picture
	// leaves them at 9.4:1, and a dark one changes nothing visible.
	--editor-glass-opaque: color-mix(in srgb, var(--color-main-background) 85%, transparent);
	// What the modal header keeps around its close button: half of what
	// is left beside it once the pointer target is taken out
	--editor-header-margin: calc((var(--header-height, 50px) - var(--default-clickable-area)) / 2);
	// The chrome is small text throughout. @nextcloud/vue components size
	// themselves from --default-font-size rather than inheriting, so the
	// buttons would sit two points above the tabs beside them without this.
	--default-font-size: var(--font-size-small, 13px);
	font-size: var(--default-font-size);

	position: relative;
	height: 100%;
	width: 100%;
	overflow: hidden;
	color: var(--color-main-text);
	background-color: var(--color-main-background);
	// Layout adapts to the editor's own size, not the viewport: the
	// component embeds in arbitrary app layouts. Note: rules for the
	// container itself cannot live in @container blocks, only
	// descendants can respond: hence the shell wrapper.
	container: editor / size;

	&,
	& :deep(*),
	& :deep(*)::before,
	& :deep(*)::after {
		box-sizing: border-box;
	}

	// Form controls take the browser's own font rather than the page's,
	// which leaves buttons in Arial wherever the host stylesheet does not
	// say otherwise
	& :deep(button),
	& :deep(input),
	& :deep(select),
	& :deep(textarea) {
		font-family: inherit;
	}

	// Full-window implementation, author decision: the editor fills its
	// host without a floating card frame
	&__shell {
		position: relative;
		height: 100%;
		width: 100%;
	}

	// Blurred image wallpaper bleeding around the editor card
	&::before {
		content: '';
		position: absolute;
		inset: -10%;
		background-image: var(--editor-backdrop);
		background-size: cover;
		background-position: center;
		filter: blur(64px) saturate(1.3) brightness(0.55);
		transform: scale(1.15);
	}

	// The action menus render in here rather than the body, so that the
	// editor stays self-contained. @nextcloud/vue leaves the menu list to
	// the host stylesheet, which is a bulleted list with a 40px indent
	// wherever a Nextcloud server is not the one serving the page.
	:deep(.action-item__popper) {
		// Sit against the control that opened it, the way a select does,
		// rather than floating a few pixels off it. The offset is applied by
		// the popper itself, so it is taken back on the side it opens from.
		--editor-popper-offset: 4px;

		&[data-popper-placement^='bottom'] .v-popper__wrapper {
			margin-block-start: calc(-1 * var(--editor-popper-offset));
		}

		&[data-popper-placement^='top'] .v-popper__wrapper {
			margin-block-end: calc(-1 * var(--editor-popper-offset));
		}

		ul[role='menu'] {
			list-style: none;
			margin: 0;
			padding: 0;
			// A long edit session should scroll rather than run off the editor
			max-height: min(600px, 80vh);
			overflow-y: auto;
		}
	}

	&__frame {
		position: relative;
		height: 100%;
		width: 100%;
		overflow: hidden;
		// Occlusion over the wallpaper, a shadow like the box-shadows rather
		// than a surface of the palette
		background: rgba(14, 14, 18, 0.55);
		backdrop-filter: blur(40px);
	}

	&__viewport {
		position: absolute;
		inset: 0;
		// The stage runs under the floating glass chrome; the fit margin
		// keeps interactive handles visible
		padding: calc(var(--header-height, 50px) + var(--default-grid-baseline)) 16px 16px;
	}

	@container editor (max-width: 600px) {

		&__viewport {
			padding: calc(var(--header-height, 50px) + var(--default-grid-baseline)) 8px 8px;
		}

		// Doubled class specificity so these beat the card's own sizing
		& .image-editor__controls {
			inset-inline: 8px;
			transform: none;
			min-width: 0;
			max-width: none;
			width: auto;
		}

		// The preset strip lies down above the bottom edge on phones
		& .image-editor__strip {
			flex-direction: row;
			inset-inline: 8px;
			inset-block-start: auto;
			inset-block-end: calc(var(--default-grid-baseline) * 4);
			transform: none;
			max-height: none;
			overflow-x: auto;
			overflow-y: hidden;
		}

		// Anchored under the top bar with its height capped so it can
		// never collide with the bottom control card. Doubled class
		// specificity so this beats the base rail rules further down the
		// sheet.
		& .image-editor__rail {
			inset-inline-start: var(--default-grid-baseline);
			inset-block-start: calc(var(--header-height, 50px) + var(--default-grid-baseline) * 3);
			transform: none;
			max-height: calc(100% - 240px);
			overflow-y: auto;
		}
	}

	&__stage {
		position: relative;
		height: 100%;
		width: 100%;
	}

	&__canvas {
		height: 100%;
		width: 100%;
		// Pinch and drag gestures belong to the editor, not the browser
		touch-action: none;
	}

	&__topbar {
		position: absolute;
		inset-block-start: 0;
		inset-inline: 0;
		// Legibility scrim over bright images
		background: linear-gradient(rgba(8, 8, 12, 0.5), transparent);
	}

	&__rail {
		position: absolute;
		inset-inline-start: calc(var(--default-grid-baseline) * 4);
		inset-block-start: 50%;
		transform: translateY(-50%);
	}

	&__controls {
		position: absolute;
		inset-block-end: calc(var(--default-grid-baseline) * 5);
		inset-inline-start: 50%;
		transform: translateX(-50%);
	}

	&__strip {
		position: absolute;
		inset-inline-end: calc(var(--default-grid-baseline) * 4);
		inset-block-start: 50%;
		transform: translateY(-50%);
		max-height: calc(100% - 160px);
	}

	.hidden-visually {
		position: absolute;
		width: 1px;
		height: 1px;
		overflow: hidden;
		clip-path: inset(50%);
	}

	&__loading {
		position: absolute;
		inset: 0;
		margin: auto;
	}

	// NcLoadingIcon spins on a `rotate` keyframe it does not ship: it
	// comes from the server stylesheet, so the icon stands still
	// wherever the editor is embedded without one. Scoped, so the name
	// is rewritten per component and no host keyframe is redefined.
	:deep(.loading-icon svg) {
		animation: editor-spin var(--animation-duration, 0.8s) linear infinite;
	}

	// Failing silently leaves an empty frame with no way forward
	&__error {
		position: absolute;
		inset: 0;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		gap: calc(var(--default-grid-baseline) * 3);
		text-align: center;
		padding: calc(var(--default-grid-baseline) * 4);

		p {
			margin: 0;
			opacity: 0.85;
		}
	}
}

@keyframes editor-spin {
	from {
		transform: rotate(0deg);
	}

	to {
		transform: rotate(360deg);
	}
}
</style>
