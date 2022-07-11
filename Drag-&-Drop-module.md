
**DragDrop** and **DragDropCommon** are two modules that make it possible to drag things around in AGS.
What is the difference between these two?

**DragDrop** module implements an *abstract* drag-and-drop functionality. This means that the module does not drag any actual game object on its own, but rather calculates the dragging and dropping action, and tells you *what and how happens*, so that *you* could script the actual object movement. You might say, this module provides *an idea* of dragging, rather than dragging itself :).
The upside of such approach is that you may script dragging of anything, both standard AGS objects and your own custom things, even non-ordinary pseudo-objects. For example, you may use this module to script dragging a line from point A to B, or draw a rectangle by dragging one of it's corners.
The downside is that you have to be ready to do some extra work, and understand scripting well.

When you need to just make normal ordinary game objects dragged around in your game, this is what **DragDropCommon** module is for. **DragDropCommon** supports drag-and-drop for Characters, Room Objects, GUIs and GUI controls, and inventory items, right out of the box, only with a minimal setup.

**NOTE:** DragDropCommon module actually depends on DragDrop module, so you will have to add both to your game if you want to use DragDropCommon.


## Quick example

Just to demonstrate the use of these modules, here's the quick example:

1. Add both DragDrop and DragDropCommon modules to your game. DragDrop should be higher in the module list, or your game won't compile.
2. Go to the room editor, and add "After Fade-in" event handler. In script put following code:
```
function room_AfterFadeIn() {
    DragDrop.Enabled = true;
    DragDropCommon.ModeEnabled[eDragDropCharacter] = true;
    DragDropCommon.ModeEnabled[eDragDropRoomObject] = true;
    DragDropCommon.DragMove = eDDCmnMoveSelf;
}
```
3. Just in case, add following code to the "Leaves room" event:
```
function room_Leave() {
    DragDropCommon.DisableAllModes();
    DragDrop.Enabled = false;
}
```
4. That's it! Now you can drag and drop characters and objects with your mouse in that room.


## Basic terms

Term | Meaning
--- | ---
Draggable object | This is something that can be dragged to another position.
Hooking | Is an event of "grappling up" the *draggable object* to move it somewhere.
Hook Key | Is the key or mouse button that should be pressed down to hook an object.
Cancel | The event of "unhooking" an object before the dragging even started.
Dragging | Is the process of moving hooked object around while the *hook key* is down; NOTE: it does not have to literally move an actual object on screen, it may be a graphical copy, or a "pseudo-object", and so on.
Drop | The event of putting an object onto new position; usually occurs when the *hook key* was released, but may also be triggered by script command.
Revert | The event of returning an object to the old position; for example may be scripted to happen if the drop position is invalid.

The drag-and-drop action consists of several steps or phases. In a nutshell it looks like this:

Step | Meaning
--- | ---
Idle | First, we wait for a player to press a Hook Key down.
Hooking object | As soon as the key is pressed, we look for a suitable object under the mouse cursor. If failed, we return to Idle.
Waiting for drag | After the object got "hooked", we're waiting for drag conditions to match, such as minimal mouse move distance or a time the hook key have been held down.
Cancel | If the hook key was released before the drag conditions are met, the drag is cancelled and the hooked object remains in place. Then we return to Idle.
Dragging | The object is being dragged around. It takes releasing hook key or explicit command for a dragging to stop.
Dropping | If the hook key was released while dragging the object, we're checking if the new position is suitable for placing the object or not. If not, then the object will be returned to the old position (reverted).
After dropped | This is one extra game tick before returning to Idle mode, at this point we know the result of the drop (drop or revert).


## Using DragDropCommon

**DragDropCommon** module is meant for dragging the built-in AGS object types, such as Characters, Room Objects, GUIs and GUI controls, and Inventory Items. It is pretty simple to setup and use. Internally this module uses DragDrop module, so you'll have to install one into your game as well. (Please, remember that DragDrop module has to be positioned above DragDropCommon in the list of scripts, otherwise your game won't compile properly.)

### Setting up

This is how you configure the module up.

`static bool DragDrop.Enabled`<br>
this attribute belongs to DragDrop module, but DragDropCommon won't work without it, so it has to be set too.
`DragDrop.Enabled = true;` turns everything on, and `DragDrop.Enabled = false;` disables everything. You may switch it anytime. Disabling this in the middle of the dragging action will reset everything at the following game update.

`static bool DragDropCommon.ModeEnabled[]`<br>
this indexed (array) attribute is used to get or set which types of game objects are enabled for auto-dragging. These modes are described by a `enum DragDropCommonMode`:

* eDragDropCharacter
* eDragDropGUI
* eDragDropGUIControl
* eDragDropRoomObject
* eDragDropInvItem

For example: `DragDropCommon.ModeEnabled[eDragDropCharacter] = true;` enables automatic hookup and dragging of Characters. You may enable multiple modes at once.
If you don't enable any, there's still a way to hook up an object manually using one of the "TryHook..." functions (see below).

`static void DragDropCommon.DisableAllModes()`<br>
disables everything at once. This is simply a convenience function.

`static bool DragDropCommon.PixelPerfect`<br>
gets/sets whether click on AGS object should be tested using pixel-perfect detection; otherwise uses a simple bounding rectangle test. **NOTE:** currently only works for Characters and Room Objects.

`static bool DragDropCommon.TestClickable`<br>
gets/sets whether only *clickable* objects should be dragged.

`static DragDropCommonMove DragDropCommon.DragMove`<br>
gets/sets the *dragging representation* mode. These modes are described by a `enum DragDropCommonMove`:

Mode | Description
--- | ---
eDDCmnMoveSelf | Drag actual object itself (position updates real-time); **NOTE:** cannot be used with inventory items.
eDDCmnMoveGhostOverlay | Create and drag overlay with object's image, while object stays in place until drag ends; **NOTE:** currently only works for Characters and Room Objects.
eDDCmnMoveGhostGUI | Drag GUI with object's image, you must provide the GUI yourself; **NOTE:** this is currently the only way to drag inventory items.

`static GUI* DragDropCommon.GhostGUI`<br>
gets/sets the GUI for eDDCmnMoveGhostGUI mode. You *must* set this if you're using eDDCmnMoveGhostGUI mode, otherwise the module will crash with "null pointer" error.

`static bool DragDropCommon.GhostAlpha`<br>
gets/sets whether the "ghost" representation should keep sprite's alpha channel (default = `true`).

`static int DragDropCommon.GhostTransparency`<br>
gets/sets the transparency of a "ghost overlay" or "ghost GUI" representation (default = 33).

### State control

Following attributes and functions tell and control the dragging state:

`static readonly Character* DragDropCommon._Character`<br>
returns the currently hooked Character, or null if none is hooked.

`static readonly GUI* DragDropCommon._GUI`<br>
returns the currently hooked GUI, or null if none is hooked.

`static readonly GUIControl* DragDropCommon._GUIControl`<br>
returns the currently hooked GUI control, or null if none is hooked.

`static readonly Object* DragDropCommon._RoomObject`<br>
returns the currently hooked Room Object, or null if none is hooked.

`static readonly InventoryItem* DragDropCommon._InvItem`<br>
returns the currently hooked Inventory Item, or null if none is hooked.

`static readonly int DragDropCommon.ObjectWidth`<br>
returns the hooked object's width, or the width of its representation.

`static readonly int DragDropCommon.ObjectHeight`<br>
returns the hooked object's height, or the width of its representation.

`static readonly int DragDropCommon.UsedGhostGraphic`<br>
returns the dragged object's representation graphic, if one of the "ghost" modes are used.

`static bool DragDropCommon.TryHookCharacter()`<br>
when DragDrop is in "Hooking object" state, this will try to hook up a Character under the mouse cursor.

`static bool DragDropCommon.TryHookGUI()`<br>
when DragDrop is in "Hooking object" state, this will try to hook up a GUI under the mouse cursor.

`static bool DragDropCommon.TryHookGUIControl()`<br>
when DragDrop is in "Hooking object" state, this will try to hook up a GUI control under the mouse cursor.

`static bool DragDropCommon.TryHookRoomObject()`<br>
when DragDrop is in "Hooking object" state, this will try to hook up a Room Object under the mouse cursor.

`static bool DragDropCommon.TryHookInventoryItem()`<br>
when DragDrop is in "Hooking object" state, this will try to hook up a Inventory Item under the mouse cursor.

`static bool DragDropCommon.TryHookDraggableObject()`<br>
when DragDrop is in "Hooking object" state, this will try to hook up any suitable object under the mouse cursor, depending on which types are enabled using `DragDropCommon.ModeEnabled[]`.


## Using DragDrop

[TBD]




