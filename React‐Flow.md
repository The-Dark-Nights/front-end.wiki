


# 소개
 React Flow는 노드 기반 애플리케이션을 구축하기 위한 라이브러리입니다. 이는 단순한 정적 다이어그램부터 데이터 시각화, 복잡한 시각적 편집기에 이르기까지 무엇이든 될 수 있습니다. 사용자 정의 노드 유형과 가장자리를 구현할 수 있으며 미니맵 및 뷰포트 컨트롤과 같은 구성 요소가 즉시 제공됩니다.

빠르게 시작하고 싶다면 [빠른 시작 가이드를](https://reactflow.dev/docs/quickstart/) 확인하고 , 그렇지 않으면 React Flow의 주요 기능을 살펴보겠습니다.
# 시연화면
 
<img width="956" alt="image" src="https://github.com/The-Dark-Nights/front-end/assets/96166174/a005e1fd-4b5c-418a-8a19-603a1bc237f2">

# React Flow 안에서 활용한 ReactFlow API
 - Controls
	 - https://reactflow.dev/docs/api/plugin-components/controls/
 - MiniMap
	 - https://reactflow.dev/docs/api/plugin-components/minimap/
 - Drag and Drop
	 - https://reactflow.dev/docs/examples/interaction/drag-and-drop/
 - Save and Restore
	 - https://reactflow.dev/docs/examples/interaction/save-and-restore/
 - Delete Edge on Drop
	 - https://reactflow.dev/docs/examples/edges/delete-edge-on-drop/
 - Download Image
	 - https://reactflow.dev/docs/examples/misc/download-image/
# 설치
 - npm i react-flow

# 기본 노드 
	Node example:
	
	const node =  {  
	id:  '1',  
	type:  'input',  
	data:  { label:  'Node 1'  },  
	position:  { x:  250, y:  5  },  
	};
	
optios
#### `id`[​](https://reactflow.dev/docs/api/nodes/node-options/#id-1 "Direct link to id-1")

Description:   Unique identifier

Type: `string`

#### `position`[​](https://reactflow.dev/docs/api/nodes/node-options/#position-2 "Direct link to position-2")

Description:  For child nodes this position is relative to their parent

Type: `[XYPosition](https://reactflow.dev/docs/api/types/#xyposition)  ({ x: number, y: number })`

#### `data`[​](https://reactflow.dev/docs/api/nodes/node-options/#data "Direct link to data")

Type: `object`

#### `type?`[​](https://reactflow.dev/docs/api/nodes/node-options/#type "Direct link to type")

Description: Defines the node type

Type:
`('input' | 'output' | 'default') &  [CustomNodeypes](https://reactflow.dev/docs/api/react-flow-props/#nodetypes)`

Default: `'default'`

#### `targetPosition?`[​](https://reactflow.dev/docs/api/nodes/node-options/#targetposition "Direct link to targetposition")

Description: Target position is 'top' by default

Type:

`'left' | 'right' | 'top' | 'bottom'`

Default:

`'top'`

#### `sourcePosition?`[​](https://reactflow.dev/docs/api/nodes/node-options/#sourceposition "Direct link to sourceposition")

Description:   Source position is 'bottom' by default

Type:
`'left' | 'right' | 'top' | 'bottom'`

Default:
`'bottom'`

#### `parentNode?`[​](https://reactflow.dev/docs/api/nodes/node-options/#parentnode "Direct link to parentnode")

Description:  Node id of the parent node

Type: `string`

#### `expandParent?`[​](https://reactflow.dev/docs/api/nodes/node-options/#expandparent "Direct link to expandparent")

Description:  If this is true the parent node gets expanded when you drag the child to the outer bounds

Type: `boolean`

#### `extent?`[​](https://reactflow.dev/docs/api/nodes/node-options/#extent "Direct link to extent")

Description:
The moving range for a node. If it's a child that shouln't leave the parent node, set it to 'parent'

Type:
`[CoordinateExtent](https://reactflow.dev/docs/api/types/#coordinateextent)  | 'parent'`

#### `selected?`[​](https://reactflow.dev/docs/api/nodes/node-options/#selected "Direct link to selected")

Description:
If true, the node is selected

Type:
`boolean`

#### `hidden?`[​](https://reactflow.dev/docs/api/nodes/node-options/#hidden "Direct link to hidden")

Description:
If true, the node will not be rendered

Type: `boolean`

#### `draggable?`[​](https://reactflow.dev/docs/api/nodes/node-options/#draggable "Direct link to draggable")

Description:
If option is not set, the node is draggable (overwrites general nodesDraggable option)

Type: `boolean`

#### `connectable?`[​](https://reactflow.dev/docs/api/nodes/node-options/#connectable "Direct link to connectable")

Description:
If option is not set, the node is connectable (overwrites general nodesConnectable option)

Type: `boolean`

#### `selectable?`[​](https://reactflow.dev/docs/api/nodes/node-options/#selectable "Direct link to selectable")

Description:
If option is not set, the node is selectable (overwrites general elementsSelectable option)

Type: `boolean`

#### `deletable?`[​](https://reactflow.dev/docs/api/nodes/node-options/#deletable "Direct link to deletable")

Description:
If option is not set, the node is deletable

Type: `boolean`

#### `dragHandle?`[​](https://reactflow.dev/docs/api/nodes/node-options/#draghandle "Direct link to draghandle")

Description: Selector for specifying an element as a drag handle

Type: `string`

#### `style?`[​](https://reactflow.dev/docs/api/nodes/node-options/#style-4 "Direct link to style-4")

Type: `CSSProperties`

#### `className?`[​](https://reactflow.dev/docs/api/nodes/node-options/#classname-4 "Direct link to classname-4")

Type: `string`

#### `zIndex?`[​](https://reactflow.dev/docs/api/nodes/node-options/#zindex "Direct link to zindex")

Description:  The zIndex property controls the stacking order of the nodes

Type: `number`

Default: `0`

#### `ariaLabel?`[​](https://reactflow.dev/docs/api/nodes/node-options/#arialabel-1 "Direct link to arialabel-1")

Description:
[aria-label](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-label)  for the node. This has no default, because we assume that there is some text content in your node. If not, you could use this prop to make your nodes better accessible

Type:`string`

***
# 적용한 코드 보기

 - ### 기본 노드 설정 하기 
 ```
 const  initialNodes  = [

{

	id:  "1",

	data: { label:  "Node 1" },

	position: { x:  100, y:  100 },

	draggable:  "false",

},

	{ id:  "2", data: { label:  "Node 2" }, position: { x:  100, y:  200 } },

];

	const  initialEdges  = [{ id:  "e1-2", source:  "1", target:  "2" }];
 ```
 
 initialNodes에서 아무것도 배치하지않아도 시작하자 마자 나오는 노드 설정을 한다
 initiaEdges에서는 노드끼리 연결하는 선을 커스텀한다
 ***
- ### Drag and Drop 
   - onDragOver
	    ```
	   const  onDragOver  =  useCallback((event) => {

				event.preventDefault();

				event.dataTransfer.dropEffect  =  "move";

			}, []);
		```
		사이드 메뉴에있는 노드를 roadmap으로 이동할 때 클릭시 실행되는 함수
		
   - onDrop
		   사이드 메뉴에서 drag로 옮긴 노드를 놓으면 생기는 노드를 설정하는 함수
		   
		   밑에 코드는 내려놓으면서 새로 생성되는 노드를 설정하는 부분의 코드이다
	```
    `const  newNode  = {    
			id:  getId(),			
				type,
				name,
				url,
				position,
	data: { label: (<div>{name}<img  src={url}  /></div>) },
	};
	```


	
			


	   



	  