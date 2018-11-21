# BarItem
BarItem is the parent class of all things that can be in toolbars.
### BarItem.id
Unique ID of the item. You can access items via BarItems[string: item_id]
### BarItem.name
Name of the item. Can be a translation key.
### BarItem.description
Description of the item. Can be a translation key.
### BarItem.private
If true, the item will not be available in toolbars or keybinds
### BarItem.condition
Can be undefined, a boolean or a function. If it returns true, the item will not be visible in bars and context menues and will be disabled as a keybind.
## BarItem.getNode()
Returns a bar html node of the item.
## BarItem.toElement( selector )
Adds the item to the html node that the selector resolves to.

# Action
Actions are an instance of BarItem and can be used to execute code when triggered in a toolbar, context menu or with a keybind. Actions inherit all properties and methods of BarItem.
## new Action(data)
Constructor to create a new Action. Unless set to "private", actions will be saved with their ID in BarItems.
### data
Object of data for the action.
### Action.icon
Icon. Can be a html node, Material Icons string, FontAwesome string (prepend a "fa-") or custom Blockbench icon (prepend "icon-")
### Action.color
Color of the icon. Can be x/y/z for the axis colors or a hex string.
### Action.category
Keybind category. Can be navigate, tools, file, blockbench, edit, transform, filter, view, display, animation, textures, uv or misc.
### Action.keybind
Keybind that triggers the animation. On init it will look for user saved keybinds first.
### Action.work_in_dialog
If true, users will be able to use the keybind for this inside dialogs.
### Action.click
Function to execute when the action is triggered. First argument is the trigger event.
## Action.setIcon( icon )
Changes the icon of the action.

# Tool
Tools are an instance of Action. They can be selected and can have specific function, for example when left clicking on cubes. One tool can be selected at a time, saved as "Toolbox.selected". Tools inherit all properties and methods of Action.
## new Tool(data)
Constructor to create a tool.
### Tool.toolbar
Toolbar that will appear in the head bar when the tool is selected.
### Tool.selectFace
If true, the tool will be able to select faces
### Tool.selectCubes
If true, the tool will be able to select cubes
### Tool.transformerMode
Mode that the transformer gizmo will be set to when selected. Can be translate, scale or hidden.
### Tool.allowWireframe
If false, the tool will not be compatible with wireframe mode.
### Tool.onCanvasClick
Function. Gets executed when the user clicks on an element in any preview. The first argument is the opject returned by preview.raycast.
## Tool.select()
Selects the tool.


