<script lang="ts">
	import { Handle, NodeToolbar, Position, type NodeProps } from '@xyflow/svelte';

	type NodeKind = 'category' | 'task';

	type MindNodeViewData = {
		title: string;
		icon: string;
		kind: NodeKind;
		priorityLabel: string;
		childCount: number;
		isRoot: boolean;
		canBecomeTask: boolean;
		onAdd: (id: string) => void;
		onDelete: (id: string) => void;
		onKind: (id: string, kind: NodeKind) => void;
	};

	let { id, data, selected }: NodeProps = $props();
	let node = $derived(data as MindNodeViewData);

	function addBranch(event: MouseEvent) {
		event.stopPropagation();
		node.onAdd(id);
	}

	function removeNode(event: MouseEvent) {
		event.stopPropagation();
		node.onDelete(id);
	}

	function setKind(event: MouseEvent, kind: NodeKind) {
		event.stopPropagation();
		node.onKind(id, kind);
	}
</script>

<NodeToolbar isVisible={selected} position={Position.Top} offset={10}>
	<div class="node-toolbar nodrag nopan">
		<button type="button" title="Add branch" aria-label="Add branch" onclick={addBranch}>
			<span class="material-symbols-rounded">add</span>
		</button>
		<button
			type="button"
			title="Mark as category"
			aria-label="Mark as category"
			class:active={node.kind === 'category'}
			onclick={(event) => setKind(event, 'category')}
		>
			<span class="material-symbols-rounded">category</span>
		</button>
		<button
			type="button"
			title="Mark as task"
			aria-label="Mark as task"
			class:active={node.kind === 'task'}
			disabled={!node.canBecomeTask}
			onclick={(event) => setKind(event, 'task')}
		>
			<span class="material-symbols-rounded">task_alt</span>
		</button>
		<button
			type="button"
			title="Delete node"
			aria-label="Delete node"
			disabled={node.isRoot}
			onclick={removeNode}
		>
			<span class="material-symbols-rounded">delete</span>
		</button>
	</div>
</NodeToolbar>

<Handle type="source" id="top" position={Position.Top} />
<Handle type="source" id="right" position={Position.Right} />
<Handle type="source" id="bottom" position={Position.Bottom} />
<Handle type="source" id="left" position={Position.Left} />
<Handle type="target" id="target-top" position={Position.Top} />
<Handle type="target" id="target-right" position={Position.Right} />
<Handle type="target" id="target-bottom" position={Position.Bottom} />
<Handle type="target" id="target-left" position={Position.Left} />

<div
	class:root-node={node.isRoot}
	class:selected-node={selected}
	class:task-node={node.kind === 'task'}
	class="flow-mind-node"
>
	<span class="node-icon material-symbols-rounded">{node.icon}</span>
	<span class="node-copy">
		<strong>{node.title}</strong>
		<small>{node.kind === 'task' ? node.priorityLabel : node.childCount ? `${node.childCount}` : ''}</small>
	</span>

	{#if selected}
		<button type="button" class="branch-nub nodrag nopan" aria-label="Add branch" onclick={addBranch}>
			<span class="material-symbols-rounded">add</span>
		</button>
	{/if}
</div>
