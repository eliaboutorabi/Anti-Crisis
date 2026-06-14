<script lang="ts">
	import {
		BaseEdge,
		ViewportPortal,
		type EdgeProps,
		type InternalNode,
		type XYPosition
	} from '@xyflow/svelte';
	import { useInternalNode } from '@xyflow/svelte';

	let {
		id,
		source,
		target,
		markerEnd,
		style,
		class: edgeClass,
		data,
		selected
	}: EdgeProps = $props();

	type FloatingEdgeData = {
		bend?: number;
		curveOffset?: XYPosition;
		onCurveOffset?: (id: string, offset: XYPosition) => void;
	};

	let edgeData = $derived((data ?? {}) as FloatingEdgeData);
	let localCurveOffset = $state<XYPosition | undefined>(undefined);
	let isDragging = $state(false);
	let effectiveCurveOffset = $derived(localCurveOffset ?? edgeData.curveOffset);
	let curvePoint = $derived.by(() => {
		if (!sourceNode.current || !targetNode.current) return undefined;
		return getFloatingGeometry(sourceNode.current, targetNode.current).curvePoint;
	});

	// svelte-ignore state_referenced_locally
	const sourceNode = useInternalNode(source);
	// svelte-ignore state_referenced_locally
	const targetNode = useInternalNode(target);

	const path = $derived.by(() => {
		if (!sourceNode.current || !targetNode.current) return '';
		return getFloatingGeometry(sourceNode.current, targetNode.current).path;
	});

	function getRect(node: InternalNode) {
		const width = node.measured.width ?? node.width ?? 210;
		const height = node.measured.height ?? node.height ?? 86;

		return {
			x: node.internals.positionAbsolute.x,
			y: node.internals.positionAbsolute.y,
			width,
			height,
			center: {
				x: node.internals.positionAbsolute.x + width / 2,
				y: node.internals.positionAbsolute.y + height / 2
			}
		};
	}

	function getIntersection(from: ReturnType<typeof getRect>, to: ReturnType<typeof getRect>): XYPosition {
		const dx = to.center.x - from.center.x;
		const dy = to.center.y - from.center.y;
		const halfWidth = from.width / 2;
		const halfHeight = from.height / 2;
		const scale = 1 / Math.max(Math.abs(dx) / halfWidth || 0, Math.abs(dy) / halfHeight || 0, 1);

		return {
			x: from.center.x + dx * scale,
			y: from.center.y + dy * scale
		};
	}

	function getFloatingGeometry(sourceInternal: InternalNode, targetInternal: InternalNode) {
		const sourceRect = getRect(sourceInternal);
		const targetRect = getRect(targetInternal);
		const sourcePoint = getIntersection(sourceRect, targetRect);
		const targetPoint = getIntersection(targetRect, sourceRect);
		const dx = targetPoint.x - sourcePoint.x;
		const dy = targetPoint.y - sourcePoint.y;
		const distance = Math.max(Math.hypot(dx, dy), 1);
		const unitX = dx / distance;
		const unitY = dy / distance;
		const autoArc = Math.min(Math.max(distance * 0.16, 34), 110) * curveDirection(sourceInternal.id, targetInternal.id);
		const normalX = -unitY;
		const normalY = unitX;
		const midpoint = {
			x: (sourcePoint.x + targetPoint.x) / 2,
			y: (sourcePoint.y + targetPoint.y) / 2
		};
		const fallbackOffset =
			edgeData.bend !== undefined
				? { x: normalX * edgeData.bend, y: normalY * edgeData.bend }
				: { x: normalX * autoArc, y: normalY * autoArc };
		const curveOffset = effectiveCurveOffset ?? fallbackOffset;
		const curvePoint = {
			x: midpoint.x + curveOffset.x,
			y: midpoint.y + curveOffset.y
		};
		const controlPoint = {
			x: 2 * curvePoint.x - (sourcePoint.x + targetPoint.x) / 2,
			y: 2 * curvePoint.y - (sourcePoint.y + targetPoint.y) / 2
		};

		const path = [
			`M ${sourcePoint.x} ${sourcePoint.y}`,
			`Q ${controlPoint.x} ${controlPoint.y}`,
			`${targetPoint.x} ${targetPoint.y}`
		].join(' ');

		return { path, sourcePoint, targetPoint, curvePoint, curveOffset };
	}

	function curveDirection(sourceId: string, targetId: string) {
		const hash = `${sourceId}:${targetId}`.split('').reduce((total, char) => total + char.charCodeAt(0), 0);
		return hash % 2 === 0 ? 1 : -1;
	}

	function dragControl(event: PointerEvent) {
		const onCurveOffset = edgeData.onCurveOffset;
		if (!sourceNode.current || !targetNode.current || !onCurveOffset) return;

		event.preventDefault();
		event.stopPropagation();

		const targetElement = event.currentTarget as HTMLElement;
		targetElement.setPointerCapture(event.pointerId);

		isDragging = true;

		const startGeometry = getFloatingGeometry(sourceNode.current, targetNode.current);
		const viewport = targetElement.closest('.svelte-flow')?.querySelector('.svelte-flow__viewport');
		const matrix = viewport ? new DOMMatrix(getComputedStyle(viewport).transform) : new DOMMatrix();
		const zoom = Math.max(Math.hypot(matrix.a, matrix.b), 0.01);
		const startClient = { x: event.clientX, y: event.clientY };
		let pendingOffset = startGeometry.curveOffset;

		const offsetFromEvent = (moveEvent: PointerEvent) => {
			const deltaX = (moveEvent.clientX - startClient.x) / zoom;
			const deltaY = (moveEvent.clientY - startClient.y) / zoom;
			return {
				x: startGeometry.curveOffset.x + deltaX,
				y: startGeometry.curveOffset.y + deltaY
			};
		};

		const move = (moveEvent: PointerEvent) => {
			pendingOffset = offsetFromEvent(moveEvent);
			localCurveOffset = pendingOffset;
		};

		const stop = (upEvent: PointerEvent) => {
			window.removeEventListener('pointermove', move);
			window.removeEventListener('pointerup', stop);
			window.removeEventListener('pointercancel', stop);
			pendingOffset = offsetFromEvent(upEvent);
			if (pendingOffset) {
				onCurveOffset(id, pendingOffset);
				localCurveOffset = undefined;
			}
			if (targetElement.hasPointerCapture(upEvent.pointerId)) {
				targetElement.releasePointerCapture(upEvent.pointerId);
			}
			isDragging = false;
		};

		window.addEventListener('pointermove', move);
		window.addEventListener('pointerup', stop, { once: true });
		window.addEventListener('pointercancel', stop, { once: true });
	}
</script>

{#if path}
	<BaseEdge {id} {path} {markerEnd} {style} class={edgeClass} />
	{#if curvePoint}
		<ViewportPortal target="front">
			<button
				type="button"
				class:selected={selected}
				class:dragging={isDragging}
				class="edge-bend-button nodrag nopan"
				style={`left: ${curvePoint.x}px; top: ${curvePoint.y}px;`}
				aria-label="Adjust branch curve"
				onpointerdown={dragControl}
			></button>
		</ViewportPortal>
	{/if}
{/if}
