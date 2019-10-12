Reading: Class 39: Combined Reducers, Drag and Drop
#### HTML Drag and Drop API
* HTML Drag and Drop interfaces enable applications to use drag-and-drop features in browsers.
	* The user may select draggable elements with a mouse, drag those elements to a droppable element, and drop them by releasing the mouse button.
* For web sites, extensions, and XUL applications, you can customize which elements can become draggable, the type of feedback the draggable elements produce, and the droppable elements.

---

#### Drag Events
* HTML drag-and-drop uses the `DOM event model` and `drag events` inherited from `mouse events`.
* During drag operations, several event types are fired, and some events might fire many times, such as the `drag` and `dragover` events.

| Event  |  On Event Handler |   Fires when… |
|-------|--------------------|---------------|
|  `drag` | `ondrag` | …a dragged item (element or text selection) is dragged.  |
| `dragend`  | `ondragend`  |  …a drag operation ends (such as releasing a mouse button or hitting the Esc key) |
| `dragenter` | `ondragenter` | …a dragged item enters a valid drop target. |
| `dragexit` | `ondragexit`  |  …an element is no longer the drag operation's immediate selection target. |
|  `dragleave` | `ondragleave` | …a dragged item leaves a valid drop target.  |
|  `dragover` | `ondragover`	|	…a dragged item is being dragged over a valid drop target, every few hundred milliseconds.|
| `dragstart` | `ondragstart`  | …the user starts dragging an item.  |
| `drop` | `ondrop` | …an item is dropped on a valid drop target. |

---

#### Interfaces
* The HTML Drag and Drop interfaces are `DragEvent`, `DataTransfer`, `DataTransferItem` and `DataTransferItemList`.
* The `DragEvent` interface has a constructor and one `dataTransfer` property, which is a `DataTransfer` object.
* `DataTransfer` objects include the drag event's state, such as the type of drag being done (like `copy` or `move`), the drag's data (one or more items).
* The `DragEvent` and `DataTransfer` interfaces should be the only ones needed to add HTML Drag and Drop capabilities to an application.
* Each `DataTransfer` object contains an `items` property, which is a `list` of `DataTransferItem` objects. 
	* A `DataTransferItem` object represents a single drag item, each with a `kind` property (either `string` or `file`) and a `type` property for the data item's MIME type.
* The `DataTransferItemList` object is a list of `DataTransferItem` objects.
	* The list object has methods to add a drag item to the list, remove a drag item from the list, and clear the list of all drag items.
* A key difference between the `DataTransfer` and `DataTransferItem` interfaces is that the former uses the synchronous `getData()` method to access a drag item's data, but the latter instead uses the asynchronous `getAsString()` method.

---

#### The Basics
* 