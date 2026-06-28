<script lang="ts">
	import {
		ConnectionMode,
		ConnectionLineType,
		Controls,
		MiniMap,
		Position,
		SvelteFlow,
		addEdge,
		type Connection,
		type Edge as FlowEdge,
		type Node as FlowNode,
		type XYPosition
	} from '@xyflow/svelte';
	import '@xyflow/svelte/dist/style.css';
	import Dexie, { type EntityTable } from 'dexie';
	import { onMount } from 'svelte';
	import FloatingMindEdge from '$lib/FloatingMindEdge.svelte';
	import MindMapNode from '$lib/MindMapNode.svelte';

	type NodeKind = 'category' | 'task';
	type Priority = 1 | 2 | 3 | 4;
	type LayoutMode = 'radial' | 'expanded';
	type Theme = 'light' | 'dark';

	type MindNode = {
		id: string;
		parentId: string | null;
		title: string;
		kind: NodeKind;
		type?: NodeKind;
		icon: string;
		priority: Priority;
		notes: string;
		position: XYPosition;
		branchBend?: number;
		branchCurveOffset?: XYPosition;
		createdAt: number;
	};

	type SavedMindMap = {
		id: string;
		title: string;
		nodes: MindNode[];
		layoutMode?: LayoutMode;
		createdAt: number;
		updatedAt: number;
	};

	type FlowNodeData = {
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

	type PriorityGroup = {
		priority: Priority;
		title: string;
		description: string;
		tone: string;
		tasks: Array<MindNode & { path: string }>;
	};

	type AntiCrisisDatabase = Dexie & {
		maps: EntityTable<SavedMindMap, 'id'>;
	};

	const saveDelay = 420;
	const nodeWidth = 126;
	const nodeHeight = 126;
	const nodeTypes = { mind: MindMapNode };
	const edgeTypes = { floating: FloatingMindEdge };
	const defaultEdgeOptions = {
		type: 'floating',
		style: 'stroke: var(--edge-category); stroke-width: 2.4;'
	};

	const iconCatalog = [
		'crisis_alert',
		'sos',
		'emergency',
		'emergency_home',
		'warning',
		'priority_high',
		'notification_important',
		'local_fire_department',
		'health_and_safety',
		'medical_services',
		'vaccines',
		'medication',
		'stethoscope',
		'ecg_heart',
		'heart_check',
		'favorite',
		'self_improvement',
		'psychiatry',
		'psychology',
		'neurology',
		'fitness_center',
		'nutrition',
		'restaurant',
		'local_grocery_store',
		'spa',
		'bedtime',
		'water_drop',
		'air',
		'clean_hands',
		'task_alt',
		'check_circle',
		'done_all',
		'event_available',
		'calendar_month',
		'event_note',
		'schedule',
		'alarm',
		'timer',
		'hourglass_top',
		'rocket_launch',
		'bolt',
		'flag',
		'assistant_direction',
		'lightbulb',
		'insights',
		'strategy',
		'hub',
		'account_tree',
		'lan',
		'device_hub',
		'category',
		'folder',
		'folder_special',
		'inventory_2',
		'archive',
		'bookmark',
		'label',
		'topic',
		'home',
		'cottage',
		'apartment',
		'garage_home',
		'kitchen',
		'local_laundry_service',
		'cleaning_services',
		'yard',
		'work',
		'business_center',
		'storefront',
		'factory',
		'corporate_fare',
		'badge',
		'payments',
		'savings',
		'account_balance',
		'credit_card',
		'wallet',
		'receipt_long',
		'request_quote',
		'attach_money',
		'price_check',
		'monitoring',
		'query_stats',
		'analytics',
		'bar_chart',
		'stacked_line_chart',
		'data_thresholding',
		'groups',
		'group',
		'person',
		'contacts',
		'support_agent',
		'volunteer_activism',
		'handshake',
		'forum',
		'mail',
		'alternate_email',
		'call',
		'contact_phone',
		'family_restroom',
		'child_care',
		'elderly',
		'accessible',
		'pets',
		'school',
		'menu_book',
		'edit_note',
		'stylus_note',
		'draw',
		'design_services',
		'construction',
		'build',
		'handyman',
		'plumbing',
		'electrical_services',
		'carpenter',
		'architecture',
		'commute',
		'directions_car',
		'local_taxi',
		'flight',
		'train',
		'directions_bus',
		'bike_scooter',
		'map',
		'explore',
		'public',
		'language',
		'travel_explore',
		'lock',
		'vpn_key',
		'password',
		'key',
		'cloud',
		'cloud_sync',
		'computer',
		'laptop_mac',
		'smartphone',
		'tablet_mac',
		'wifi',
		'router',
		'database',
		'storage',
		'terminal',
		'code',
		'bug_report',
		'deployed_code',
		'extension',
		'security',
		'shield',
		'policy',
		'verified_user',
		'gavel',
		'balance',
		'contract',
		'description',
		'fact_check',
		'assignment',
		'assignment_turned_in',
		'list_alt',
		'checklist',
		'playlist_add_check',
		'tune',
		'settings',
		'manufacturing',
		'palette',
		'brush',
		'photo_camera',
		'image',
		'collections',
		'movie',
		'music_note',
		'mic',
		'campaign',
		'thumb_up',
		'star',
		'workspace_premium',
		'trophy',
		'celebration',
		'diamond',
		'eco',
		'recycling',
		'forest',
		'agriculture',
		'local_florist',
		'emoji_objects',
		'toys',
		'casino',
		'sports_esports',
		'sports_soccer',
		'news',
		'newspaper',
		'web',
		'dashboard',
		'view_timeline',
		'view_kanban',
		'route',
		'conversion_path',
		'move_up',
		'swap_horiz',
		'download',
		'upload',
		'print',
		'ios_share',
		'file_save',
		'delete',
		'add_circle',
		'remove_circle',
		'link',
		'link_off',
		'zoom_in',
		'zoom_out',
		'center_focus_strong',
		'open_with'
	];

	const priorityMeta: Record<
		Priority,
		{ title: string; description: string; tone: string; short: string }
	> = {
		1: {
			title: 'Immediate action',
			description: 'Do this first.',
			tone: 'urgent',
			short: 'P1'
		},
		2: {
			title: 'Have to do',
			description: 'Important before it becomes a crisis.',
			tone: 'important',
			short: 'P2'
		},
		3: {
			title: 'Nice to have',
			description: 'Worthwhile after the pressure points.',
			tone: 'calm',
			short: 'P3'
		},
		4: {
			title: 'Others',
			description: 'Optional, arbitrary, or future-facing.',
			tone: 'muted',
			short: 'P4'
		}
	};

	let db: AntiCrisisDatabase | undefined;
	let hydrated = $state(false);
	let maps = $state<SavedMindMap[]>([]);
	let currentMapId = $state('');
	let currentMapCreatedAt = $state(Date.now());
	let nodes = $state<MindNode[]>([]);
	let flowNodes = $state.raw<FlowNode<FlowNodeData, 'mind'>[]>([]);
	let flowEdges = $state.raw<FlowEdge[]>([]);
	let selectedNodeId = $state('');
	let iconQuery = $state('');
	let layoutMode = $state<LayoutMode>('radial');
	let theme = $state<Theme>('light');
	let themeReady = $state(false);
	let saveState = $state<'idle' | 'saving' | 'saved'>('idle');
	let leftPanelCollapsed = $state(false);
	let rightPanelCollapsed = $state(false);
	let saveTimer: number | undefined;

	let selectedNode = $derived(nodes.find((node) => node.id === selectedNodeId) ?? nodes[0]);
	let childCount = $derived(selectedNode ? getChildren(selectedNode.id).length : 0);
	let currentTitle = $derived(nodes[0]?.title ?? 'Untitled map');
	let taskGroups = $derived.by(() => buildPriorityGroups(nodes));
	let iconResults = $derived.by(() => {
		const query = iconQuery.trim().toLowerCase().replaceAll(' ', '_');
		const matches = iconCatalog.filter((icon) => !query || icon.includes(query));

		if (query && !matches.includes(query)) {
			return [query, ...matches].slice(0, 96);
		}

		return matches.slice(0, 180);
	});
	let themePalette = $derived(getThemePalette(theme));

	onMount(async () => {
		const storedTheme = localStorage.getItem('anti-crisis-theme');
		if (storedTheme === 'light' || storedTheme === 'dark') {
			theme = storedTheme;
		} else if (window.matchMedia('(prefers-color-scheme: dark)').matches) {
			theme = 'dark';
		}
		themeReady = true;

		db = new Dexie('anti-crisis-mindmaps') as AntiCrisisDatabase;
		db.version(1).stores({
			maps: '&id, updatedAt, createdAt'
		});

		const storedMaps = await db.maps.orderBy('updatedAt').reverse().toArray();

		if (storedMaps.length) {
			maps = storedMaps.map(normalizeMap);
			loadMap(maps[0]);
		} else {
			const starter = createBlankMap('New mind map');
			await db.maps.put(starter);
			maps = [starter];
			loadMap(starter);
		}

		hydrated = true;
	});

	$effect(() => {
		if (!themeReady || typeof document === 'undefined') return;
		document.documentElement.dataset.theme = theme;
		document.documentElement.style.colorScheme = theme;
		localStorage.setItem('anti-crisis-theme', theme);
	});

	$effect(() => {
		if (!hydrated || !db || !currentMapId || !nodes.length) return;

		const snapshot: SavedMindMap = {
			id: currentMapId,
			title: currentTitle,
			nodes: cloneNodes(nodes),
			layoutMode,
			createdAt: currentMapCreatedAt,
			updatedAt: Date.now()
		};

		saveState = 'saving';
		window.clearTimeout(saveTimer);
		saveTimer = window.setTimeout(() => {
			void saveMap(snapshot);
		}, saveDelay);
	});

	function createId(prefix: string) {
		return `${prefix}-${crypto.randomUUID()}`;
	}

	function getThemePalette(currentTheme: Theme) {
		return currentTheme === 'dark'
			? {
					canvas: '#151914',
					root: '#f0c66f',
					category: '#7fc5b6',
					task: '#f09a71',
					selected: '#f6d47c',
					exportBackground: '#151914',
					exportText: '#f5ead8',
					exportNode: '#20271f',
					exportTaskNode: '#34241f',
					exportRoot: '#223026',
					exportNodeStroke: '#526153',
					exportTaskStroke: '#a95f47'
				}
			: {
					canvas: '#fdfbf6',
					root: '#17362f',
					category: '#55726a',
					task: '#bd6b46',
					selected: '#17362f',
					exportBackground: '#fdfbf6',
					exportText: '#172026',
					exportNode: '#fffdf7',
					exportTaskNode: '#fff4ed',
					exportRoot: '#17362f',
					exportNodeStroke: '#b9c8bd',
					exportTaskStroke: '#d49a70'
				};
	}

	function toggleTheme() {
		theme = theme === 'dark' ? 'light' : 'dark';
	}

	function createNode(
		title: string,
		icon: string,
		kind: NodeKind,
		parentId: string | null,
		priority: Priority = 2,
		position: XYPosition = { x: 0, y: 0 }
	): MindNode {
		return {
			id: createId('node'),
			parentId,
			title,
			kind,
			icon,
			priority,
			notes: '',
			position,
			createdAt: Date.now()
		};
	}

	function createBlankMap(title = 'New mind map'): SavedMindMap {
		const now = Date.now();
		const root = createNode(title, 'crisis_alert', 'category', null, 1);

		return {
			id: createId('map'),
			title: root.title,
			nodes: [root],
			layoutMode: 'radial',
			createdAt: now,
			updatedAt: now
		};
	}

	function normalizeMap(map: SavedMindMap): SavedMindMap {
		const normalizedNodes = map.nodes.map((node) => ({
			...node,
			kind: node.kind ?? node.type ?? 'category',
			position: node.position ?? { x: 0, y: 0 }
		}));
		const hasPositions = normalizedNodes.some((node) => node.position.x || node.position.y);

		return {
			...map,
			layoutMode: map.layoutMode ?? 'radial',
			nodes: hasPositions ? normalizedNodes : applyRadialPositions(normalizedNodes)
		};
	}

	function cloneNodes(source: MindNode[]) {
		return source.map((node) => ({ ...node, position: { ...node.position } }));
	}

	function loadMap(map: SavedMindMap) {
		const normalized = normalizeMap(map);
		currentMapId = normalized.id;
		currentMapCreatedAt = normalized.createdAt;
		layoutMode = normalized.layoutMode ?? 'radial';
		nodes = cloneNodes(normalized.nodes);
		selectedNodeId = normalized.nodes[0]?.id ?? '';
		iconQuery = '';
		syncFlow(nodes);
	}

	async function saveMap(map: SavedMindMap) {
		if (!db) return;

		await db.maps.put(map);
		maps = [map, ...maps.filter((item) => item.id !== map.id)].sort(
			(left, right) => right.updatedAt - left.updatedAt
		);
		saveState = 'saved';
	}

	async function createNewMap() {
		if (!db) return;

		const map = createBlankMap();
		await db.maps.put(map);
		maps = [map, ...maps];
		loadMap(map);
	}

	async function duplicateCurrentMap() {
		if (!db || !nodes.length) return;

		const now = Date.now();
		const idMap = new Map<string, string>();
		const duplicatedNodes = nodes.map((node) => {
			const id = createId('node');
			idMap.set(node.id, id);

			return { ...node, id, createdAt: now, position: { x: node.position.x + 48, y: node.position.y + 48 } };
		});

		for (const node of duplicatedNodes) {
			node.parentId = node.parentId ? (idMap.get(node.parentId) ?? null) : null;
		}

		duplicatedNodes[0].title = `${currentTitle} copy`;

		const map: SavedMindMap = {
			id: createId('map'),
			title: duplicatedNodes[0].title,
			nodes: duplicatedNodes,
			layoutMode,
			createdAt: now,
			updatedAt: now
		};

		await db.maps.put(map);
		maps = [map, ...maps];
		loadMap(map);
	}

	async function deleteMap(id: string) {
		if (!db) return;

		await db.maps.delete(id);
		const remaining = maps.filter((map) => map.id !== id);

		if (id === currentMapId) {
			if (remaining.length) {
				maps = remaining;
				loadMap(remaining[0]);
			} else {
				const starter = createBlankMap('New mind map');
				await db.maps.put(starter);
				maps = [starter];
				loadMap(starter);
			}
		} else {
			maps = remaining;
		}
	}

	function selectNode(id: string) {
		selectedNodeId = id;
		syncFlow(nodes);
	}

	function setNodes(next: MindNode[]) {
		nodes = cloneNodes(next);
		syncFlow(nodes);
	}

	function updateNode(id: string, patch: Partial<MindNode>) {
		setNodes(nodes.map((node) => (node.id === id ? { ...node, ...patch } : node)));
	}

	function getChildren(parentId: string) {
		return nodes.filter((node) => node.parentId === parentId);
	}

	function addChild(parentId: string) {
		const parent = nodes.find((node) => node.id === parentId);
		if (!parent) return;

		const count = getChildren(parentId).length;
		const angle = (-70 + count * 36) * (Math.PI / 180);
		const childKind: NodeKind = count % 3 === 0 ? 'task' : 'category';
		const child = createNode(
			childKind === 'task' ? 'New task' : 'New branch',
			childKind === 'task' ? 'task_alt' : 'category',
			childKind,
			parentId,
			childKind === 'task' ? 2 : 3,
			{
				x: parent.position.x + 260 + Math.cos(angle) * 76,
				y: parent.position.y + Math.sin(angle) * 170
			}
		);

		const next = nodes.map((node) => (node.id === parentId ? { ...node, kind: 'category' as const } : node));
		setNodes([...next, child]);
		selectedNodeId = child.id;
		syncFlow([...next, child]);
	}

	function deleteNode(id: string) {
		const node = nodes.find((item) => item.id === id);
		if (!node?.parentId) return;

		const deletedIds = collectDescendantIds(id);
		setNodes(nodes.filter((item) => !deletedIds.has(item.id)));
		selectedNodeId = node.parentId;
	}

	function collectDescendantIds(id: string, source = nodes) {
		const deletedIds = new Set([id]);
		let changed = true;

		while (changed) {
			changed = false;

			for (const node of source) {
				if (node.parentId && deletedIds.has(node.parentId) && !deletedIds.has(node.id)) {
					deletedIds.add(node.id);
					changed = true;
				}
			}
		}

		return deletedIds;
	}

	function changeNodeKind(id: string, kind: NodeKind) {
		const node = nodes.find((item) => item.id === id);
		if (!node?.parentId) return;
		if (kind === 'task' && getChildren(id).length > 0) return;
		updateNode(id, { kind });
	}

	function updateBranchCurveOffset(edgeId: string, offset: XYPosition) {
		const targetId = edgeId.split('__').at(-1);
		if (!targetId) return;
		updateNode(targetId, { branchCurveOffset: offset, branchBend: undefined });
	}

	function selectIcon(icon: string) {
		if (!selectedNode) return;
		updateNode(selectedNode.id, { icon });
	}

	function syncPositionsFromFlow() {
		const positions = new Map(flowNodes.map((node) => [node.id, node.position]));

		nodes = nodes.map((node) => ({
			...node,
			position: { ...(positions.get(node.id) ?? node.position) }
		}));
	}

	function syncFlow(source: MindNode[]) {
		flowNodes = source.map((node) => {
			const children = source.filter((candidate) => candidate.parentId === node.id);

			return {
				id: node.id,
				type: 'mind',
				position: { ...node.position },
				sourcePosition: Position.Right,
				targetPosition: Position.Left,
				selected: node.id === selectedNodeId,
				draggable: true,
				data: {
					title: node.title,
					icon: node.icon,
				kind: node.kind,
				priorityLabel: priorityMeta[node.priority].short,
					childCount: children.length,
					isRoot: !node.parentId,
					canBecomeTask: Boolean(node.parentId) && children.length === 0,
					onAdd: addChild,
					onDelete: deleteNode,
					onKind: changeNodeKind
				}
			};
		});
		flowEdges = buildFlowEdges(source);
	}

	function buildFlowEdges(source: MindNode[]) {
		return source
			.filter((node) => node.parentId)
			.map((node) => ({
				id: `${node.parentId}__${node.id}`,
				source: node.parentId as string,
				target: node.id,
				type: 'floating',
				class: node.kind === 'task' ? 'task-edge' : 'category-edge',
				style:
					node.kind === 'task'
						? 'stroke: var(--edge-task); stroke-width: 2.4;'
						: 'stroke: var(--edge-category); stroke-width: 2.4;',
				data: {
					bend: node.branchBend,
					curveOffset: node.branchCurveOffset,
					onCurveOffset: updateBranchCurveOffset
				}
			}));
	}

	function handleConnect(connection: Connection) {
		if (!connection.source || !connection.target) return;
		if (connection.source === connection.target) return;

		const source = nodes.find((node) => node.id === connection.source);
		const target = nodes.find((node) => node.id === connection.target);
		if (!source || !target || !target.parentId) return;

		if (collectDescendantIds(target.id).has(source.id)) return;

		const next = nodes.map((node) => {
			if (node.id === source.id) return { ...node, kind: 'category' as const };
			if (node.id === target.id) return { ...node, parentId: source.id };
			return node;
		});

		setNodes(next);
		flowEdges = addEdge(connection, buildFlowEdges(next));
	}

	function isLeaf(node: MindNode) {
		return !nodes.some((candidate) => candidate.parentId === node.id);
	}

	function pathForNode(node: MindNode) {
		const titles = [node.title];
		let cursor = node.parentId ? nodes.find((item) => item.id === node.parentId) : undefined;

		while (cursor) {
			titles.unshift(cursor.title);
			cursor = cursor.parentId ? nodes.find((item) => item.id === cursor?.parentId) : undefined;
		}

		return titles.join(' / ');
	}

	function buildPriorityGroups(source: MindNode[]): PriorityGroup[] {
		const taskNodes = source
			.filter((node) => node.kind === 'task' && !source.some((item) => item.parentId === node.id))
			.map((node) => ({ ...node, path: pathForNode(node) }));

		return ([1, 2, 3, 4] as Priority[]).map((priority) => ({
			priority,
			title: priorityMeta[priority].title,
			description: priorityMeta[priority].description,
			tone: priorityMeta[priority].tone,
			tasks: taskNodes.filter((node) => node.priority === priority)
		}));
	}

	function applyAutoLayout(mode: LayoutMode) {
		layoutMode = mode;
		setNodes(mode === 'radial' ? applyRadialPositions(nodes) : applyExpandedPositions(nodes));
	}

	function applyRadialPositions(source: MindNode[]) {
		const root = source.find((node) => !node.parentId);
		if (!root) return source;

		const positioned = new Map<string, XYPosition>([[root.id, { x: 0, y: 0 }]]);
		const leafCount = (node: MindNode): number => {
			const children = source.filter((candidate) => candidate.parentId === node.id);
			return children.length ? children.reduce((total, child) => total + leafCount(child), 0) : 1;
		};
		const placeChildren = (node: MindNode, start: number, end: number, depth: number) => {
			const children = source.filter((candidate) => candidate.parentId === node.id);
			if (!children.length) return;

			const totalLeaves = children.reduce((total, child) => total + leafCount(child), 0);
			let cursor = start;

			for (const child of children) {
				const portion = ((end - start) * leafCount(child)) / totalLeaves;
				const angle = cursor + portion / 2;
				const radians = (angle * Math.PI) / 180;
				const radius = 260 + depth * 215;
				positioned.set(child.id, {
					x: Math.cos(radians) * radius,
					y: Math.sin(radians) * radius * 0.74
				});
				placeChildren(child, cursor, cursor + portion, depth + 1);
				cursor += portion;
			}
		};

		placeChildren(root, -90, 270, 1);

		return source.map((node) => ({
			...node,
			position: positioned.get(node.id) ?? node.position
		}));
	}

	function applyExpandedPositions(source: MindNode[]) {
		const root = source.find((node) => !node.parentId);
		if (!root) return source;

		const levels: MindNode[][] = [];
		const walk = (node: MindNode, depth: number) => {
			levels[depth] ??= [];
			levels[depth].push(node);

			for (const child of source.filter((candidate) => candidate.parentId === node.id)) {
				walk(child, depth + 1);
			}
		};
		walk(root, 0);

		const positions = new Map<string, XYPosition>();
		for (const [depth, level] of levels.entries()) {
			const totalHeight = (level.length - 1) * 150;

			for (const [index, node] of level.entries()) {
				positions.set(node.id, {
					x: depth * 330,
					y: index * 150 - totalHeight / 2
				});
			}
		}

		return source.map((node) => ({ ...node, position: positions.get(node.id) ?? node.position }));
	}

	function exportSvg() {
		if (!nodes.length) return;

		const padding = 120;
		const minX = Math.min(...nodes.map((node) => node.position.x)) - padding;
		const minY = Math.min(...nodes.map((node) => node.position.y)) - padding;
		const maxX = Math.max(...nodes.map((node) => node.position.x + nodeWidth)) + padding;
		const maxY = Math.max(...nodes.map((node) => node.position.y + nodeHeight)) + padding;
		const width = maxX - minX;
		const height = maxY - minY;
		const byId = new Map(nodes.map((node) => [node.id, node]));
		const edgeMarkup = nodes
			.filter((node) => node.parentId)
			.map((node) => {
				const parent = node.parentId ? byId.get(node.parentId) : undefined;
				if (!parent) return '';

				const color = node.kind === 'task' ? themePalette.task : themePalette.category;
				const path = getExportBranchPath(parent, node, minX, minY);

				return `<path d="${path}" fill="none" stroke="${color}" stroke-width="3" stroke-linecap="round" />`;
			})
			.join('');
		const nodeMarkup = nodes
			.map((node) => {
				const x = node.position.x - minX;
				const y = node.position.y - minY;
				const fill = node.parentId
					? node.kind === 'task'
						? themePalette.exportTaskNode
						: themePalette.exportNode
					: themePalette.exportRoot;
				const stroke = node.parentId
					? node.kind === 'task'
						? themePalette.exportTaskStroke
						: themePalette.exportNodeStroke
					: themePalette.exportRoot;
				const text = node.parentId ? themePalette.exportText : theme === 'dark' ? '#151914' : '#fffaf1';
				const iconColor = node.parentId ? (node.kind === 'task' ? themePalette.task : themePalette.category) : theme === 'dark' ? '#151914' : '#f7d68a';

				return `<g transform="translate(${x}, ${y})"><rect width="${nodeWidth}" height="${nodeHeight}" rx="10" fill="${fill}" stroke="${stroke}" stroke-width="2"/><text x="22" y="50" font-family="Material Symbols Rounded" font-size="30" fill="${iconColor}">${escapeXml(node.icon)}</text><text x="66" y="36" font-family="Outfit, Arial" font-size="16" font-weight="700" fill="${text}">${escapeXml(node.title)}</text><text x="66" y="59" font-family="Outfit, Arial" font-size="12" font-weight="700" fill="${text}" opacity="0.68">${node.kind === 'task' ? priorityMeta[node.priority].short : `${getChildren(node.id).length} branches`}</text></g>`;
			})
			.join('');
		const svg = `<svg xmlns="http://www.w3.org/2000/svg" width="${width}" height="${height}" viewBox="0 0 ${width} ${height}"><rect width="100%" height="100%" fill="${themePalette.exportBackground}"/>${edgeMarkup}${nodeMarkup}</svg>`;
		const blob = new Blob([svg], { type: 'image/svg+xml' });
		const link = document.createElement('a');
		link.href = URL.createObjectURL(blob);
		link.download = `${slugify(currentTitle)}.svg`;
		link.click();
		URL.revokeObjectURL(link.href);
	}

	function printMap() {
		window.print();
	}

	function getExportBranchPath(parent: MindNode, child: MindNode, minX: number, minY: number) {
		const parentRect = {
			x: parent.position.x - minX,
			y: parent.position.y - minY,
			width: nodeWidth,
			height: nodeHeight
		};
		const childRect = {
			x: child.position.x - minX,
			y: child.position.y - minY,
			width: nodeWidth,
			height: nodeHeight
		};
		const parentCenter = {
			x: parentRect.x + parentRect.width / 2,
			y: parentRect.y + parentRect.height / 2
		};
		const childCenter = {
			x: childRect.x + childRect.width / 2,
			y: childRect.y + childRect.height / 2
		};
		const start = getRectIntersection(parentRect, childCenter);
		const end = getRectIntersection(childRect, parentCenter);
		const dx = end.x - start.x;
		const dy = end.y - start.y;
		const distance = Math.max(Math.hypot(dx, dy), 1);
		const unitX = dx / distance;
		const unitY = dy / distance;
		const normalX = -unitY;
		const normalY = unitX;
		const arc =
			child.branchBend ?? Math.min(Math.max(distance * 0.16, 34), 110) * curveDirection(parent.id, child.id);
		const midpoint = { x: (start.x + end.x) / 2, y: (start.y + end.y) / 2 };
		const curveOffset = child.branchCurveOffset ?? { x: normalX * arc, y: normalY * arc };
		const curvePoint = { x: midpoint.x + curveOffset.x, y: midpoint.y + curveOffset.y };
		const controlPoint = {
			x: 2 * curvePoint.x - (start.x + end.x) / 2,
			y: 2 * curvePoint.y - (start.y + end.y) / 2
		};

		return [
			`M ${start.x} ${start.y}`,
			`Q ${controlPoint.x} ${controlPoint.y}`,
			`${end.x} ${end.y}`
		].join(' ');
	}

	function getRectIntersection(
		rect: { x: number; y: number; width: number; height: number },
		target: XYPosition
	): XYPosition {
		const center = { x: rect.x + rect.width / 2, y: rect.y + rect.height / 2 };
		const dx = target.x - center.x;
		const dy = target.y - center.y;
		const scale = 1 / Math.max(Math.abs(dx) / (rect.width / 2) || 0, Math.abs(dy) / (rect.height / 2) || 0, 1);

		return { x: center.x + dx * scale, y: center.y + dy * scale };
	}

	function curveDirection(sourceId: string, targetId: string) {
		const hash = `${sourceId}:${targetId}`.split('').reduce((total, char) => total + char.charCodeAt(0), 0);
		return hash % 2 === 0 ? 1 : -1;
	}

	function escapeXml(value: string) {
		return value
			.replaceAll('&', '&amp;')
			.replaceAll('<', '&lt;')
			.replaceAll('>', '&gt;')
			.replaceAll('"', '&quot;');
	}

	function slugify(value: string) {
		return value.toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/(^-|-$)/g, '') || 'mind-map';
	}

	function formatUpdated(time: number) {
		return new Intl.DateTimeFormat('en', {
			month: 'short',
			day: 'numeric',
			hour: 'numeric',
			minute: '2-digit'
		}).format(time);
	}
</script>

<svelte:head>
	<title>Anti-Crisis Mind Map</title>
	<script>
		(() => {
			try {
				const storedTheme = localStorage.getItem('anti-crisis-theme');
				const theme =
					storedTheme === 'light' || storedTheme === 'dark'
						? storedTheme
						: window.matchMedia('(prefers-color-scheme: dark)').matches
							? 'dark'
							: 'light';
				document.documentElement.dataset.theme = theme;
				document.documentElement.style.colorScheme = theme;
			} catch {
				document.documentElement.dataset.theme = 'light';
			}
		})();
	</script>
	<meta
		name="description"
		content="A browser-persisted mind mapping tool for organizing anti-crisis priorities."
	/>
	<link rel="preconnect" href="https://fonts.googleapis.com" />
	<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="anonymous" />
	<link
		href="https://fonts.googleapis.com/css2?family=Material+Symbols+Rounded:opsz,wght,FILL,GRAD@24,400..700,0..1,0&family=Outfit:wght@400;500;600;700;800&display=swap"
		rel="stylesheet"
	/>
</svelte:head>

<main
	class:left-collapsed={leftPanelCollapsed}
	class:right-collapsed={rightPanelCollapsed}
	class="app-shell"
>
	<aside class="map-sidebar">
		<div class="sidebar-head">
			<div>
				<p>Anti-Crisis</p>
				<h1>Mind maps</h1>
			</div>
			<button type="button" aria-label="Collapse maps" onclick={() => (leftPanelCollapsed = !leftPanelCollapsed)}>
				<span class="material-symbols-rounded">{leftPanelCollapsed ? 'menu_open' : 'left_panel_close'}</span>
			</button>
		</div>

		<div class="sidebar-actions">
			<button class="command-button primary" type="button" onclick={createNewMap}>
				<span class="material-symbols-rounded">add</span>
				New
			</button>
			<button class="command-button" type="button" onclick={duplicateCurrentMap}>
				<span class="material-symbols-rounded">content_copy</span>
				Copy
			</button>
		</div>

		<div class="map-list">
			{#each maps as map (map.id)}
				<div class:active-map={map.id === currentMapId} class="map-item">
					<button type="button" onclick={() => loadMap(map)}>
						<span class="material-symbols-rounded">account_tree</span>
						<span>
							<strong>{map.title}</strong>
							<small>{formatUpdated(map.updatedAt)}</small>
						</span>
					</button>
					<button type="button" aria-label="Delete map" onclick={() => deleteMap(map.id)}>
						<span class="material-symbols-rounded">delete</span>
					</button>
				</div>
			{/each}
		</div>
	</aside>

	<section class="workspace">
		<header class="topbar">
			<div class="title-block">
				<p>
					<span class="material-symbols-rounded">cloud_done</span>
					{saveState === 'saving' ? 'Saving' : saveState === 'saved' ? 'Saved' : 'Ready'}
				</p>
				<h2>{currentTitle}</h2>
			</div>

			<div class="topbar-actions">
				<div class="segmented">
					<button
						type="button"
						class:active={layoutMode === 'radial'}
						aria-label="Apply radial layout"
						onclick={() => applyAutoLayout('radial')}
					>
						<span class="material-symbols-rounded">trip_origin</span>
						Radial
					</button>
					<button
						type="button"
						class:active={layoutMode === 'expanded'}
						aria-label="Apply expanded layout"
						onclick={() => applyAutoLayout('expanded')}
					>
						<span class="material-symbols-rounded">account_tree</span>
						Expanded
					</button>
				</div>
				<button class="icon-command" type="button" aria-label="Export SVG" onclick={exportSvg}>
					<span class="material-symbols-rounded">download</span>
				</button>
				<button class="icon-command" type="button" aria-label="Print" onclick={printMap}>
					<span class="material-symbols-rounded">print</span>
				</button>
				<button
					class="icon-command"
					type="button"
					aria-label={theme === 'dark' ? 'Switch to light theme' : 'Switch to dark theme'}
					title={theme === 'dark' ? 'Switch to light theme' : 'Switch to dark theme'}
					onclick={toggleTheme}
				>
					<span class="material-symbols-rounded">{theme === 'dark' ? 'light_mode' : 'dark_mode'}</span>
				</button>
				<button
					class="icon-command"
					type="button"
					aria-label="Toggle inspector"
					onclick={() => (rightPanelCollapsed = !rightPanelCollapsed)}
				>
					<span class="material-symbols-rounded">{rightPanelCollapsed ? 'right_panel_open' : 'right_panel_close'}</span>
				</button>
			</div>
		</header>

		<div class="canvas-panel">
			<SvelteFlow
				bind:nodes={flowNodes}
				bind:edges={flowEdges}
				{nodeTypes}
				{edgeTypes}
				{defaultEdgeOptions}
				fitView
				fitViewOptions={{ padding: 0.24, duration: 280 }}
				minZoom={0.18}
				maxZoom={2.1}
				nodeOrigin={[0, 0.5]}
				connectionMode={ConnectionMode.Loose}
				connectionLineType={ConnectionLineType.Bezier}
				autoPanOnNodeDrag
				autoPanOnConnect
				proOptions={{ hideAttribution: true }}
				panOnDrag
				zoomOnScroll
				selectionOnDrag
				onnodeclick={({ node }) => selectNode(node.id)}
				onnodedragstop={syncPositionsFromFlow}
				onconnect={handleConnect}
				onpaneclick={() => syncFlow(nodes)}
			>
				<Controls position="bottom-left" showLock={false} />
				<MiniMap
					position="bottom-right"
					pannable
					zoomable
					nodeColor={(node) =>
						node.id === selectedNodeId
							? themePalette.selected
							: nodes.find((item) => item.id === node.id)?.kind === 'task'
								? themePalette.task
								: themePalette.category}
				/>
			</SvelteFlow>
		</div>

		<section class="priority-strip">
			{#each taskGroups as group (group.priority)}
				<article class={`priority-card ${group.tone}`}>
					<div>
						<span>{group.tasks.length}</span>
						<h3>{group.title}</h3>
					</div>
					<p>{group.description}</p>
					<div class="priority-tasks">
						{#if group.tasks.length}
							{#each group.tasks as task (task.id)}
								<button type="button" onclick={() => selectNode(task.id)}>
									<span class="material-symbols-rounded">{task.icon}</span>
									<strong>{task.title}</strong>
								</button>
							{/each}
						{:else}
							<small>No tasks</small>
						{/if}
					</div>
				</article>
			{/each}
		</section>
	</section>

	<aside class="inspector-panel">
		<div class="inspector-head">
			<div>
				<p>{selectedNode?.parentId ? 'Selected node' : 'Central node'}</p>
				<h2>{selectedNode?.title ?? 'No node selected'}</h2>
			</div>
			<button type="button" aria-label="Collapse inspector" onclick={() => (rightPanelCollapsed = true)}>
				<span class="material-symbols-rounded">right_panel_close</span>
			</button>
		</div>

		{#if selectedNode}
			<label class="field-label" for="node-title">Name</label>
			<input
				id="node-title"
				class="text-field"
				value={selectedNode.title}
				oninput={(event) =>
					updateNode(selectedNode.id, { title: event.currentTarget.value || 'Untitled node' })}
			/>

			<div class="field-grid">
				<label>
					<span class="field-label">Type</span>
					<select
						class="text-field"
						value={selectedNode.kind}
						disabled={!selectedNode.parentId}
						onchange={(event) => changeNodeKind(selectedNode.id, event.currentTarget.value as NodeKind)}
					>
						<option value="category">Category</option>
						<option value="task" disabled={childCount > 0}>Task</option>
					</select>
				</label>

				<label>
					<span class="field-label">Priority</span>
					<select
						class="text-field"
						value={selectedNode.priority}
						disabled={selectedNode.kind !== 'task' || !isLeaf(selectedNode)}
						onchange={(event) =>
							updateNode(selectedNode.id, { priority: Number(event.currentTarget.value) as Priority })}
					>
						<option value={1}>1 Immediate</option>
						<option value={2}>2 Have to do</option>
						<option value={3}>3 Nice</option>
						<option value={4}>4 Other</option>
					</select>
				</label>
			</div>

			<label class="field-label" for="node-notes">Notes</label>
			<textarea
				id="node-notes"
				class="text-field notes-field"
				value={selectedNode.notes}
				placeholder="Optional context"
				oninput={(event) => updateNode(selectedNode.id, { notes: event.currentTarget.value })}
			></textarea>

			<div class="inspector-actions">
				<button class="command-button primary" type="button" onclick={() => addChild(selectedNode.id)}>
					<span class="material-symbols-rounded">add_circle</span>
					Branch
				</button>
				<button
					class="command-button danger"
					type="button"
					disabled={!selectedNode.parentId}
					onclick={() => deleteNode(selectedNode.id)}
				>
					<span class="material-symbols-rounded">delete</span>
					Delete
				</button>
			</div>

			<div class="icon-picker">
				<div class="icon-picker-head">
					<label class="field-label" for="icon-search">Icon</label>
					<span>{iconResults.length} options</span>
				</div>
				<input
					id="icon-search"
					class="text-field"
					placeholder="Search or type a Material Symbols name"
					bind:value={iconQuery}
				/>
				<div class="icon-grid">
					{#each iconResults as icon (icon)}
						<button
							type="button"
							class:selected-icon={selectedNode.icon === icon}
							aria-label={`Use ${icon} icon`}
							title={icon.replaceAll('_', ' ')}
							onclick={() => selectIcon(icon)}
						>
							<span class="material-symbols-rounded">{icon}</span>
						</button>
					{/each}
				</div>
			</div>
		{/if}
	</aside>
</main>
