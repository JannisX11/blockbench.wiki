# Plugins
Plugins are scripts that you can add to Blockbench for additional functions, written in Javascript. Plugins can be installed over the Plugin menu in Blockbench. You can make your own plugin and submit it here: [Plugin Submission Form](https://goo.gl/forms/DI5sKgFcY0Jyi4Ds2)

To develop a plugin, create a `.bbplugin`-text-file. Add the plugin metadata like you can see in the demo plugin in this repository.
Then write the actual plugin. You can make use of the Blockbench API. To test the plugin start Blockbench, open the Plugin menu and click on the folder button to load the file.

If you have any questions, feel free to ask me on the [Discord server](http://discord.gg/fZQbxbg).
#
# API

# The Blockbench Object
API object for most methods and variables.

## Blockbench.registerEdit( name )
Creates an undo point and displays the action in the status bar
### name
Name / description of the edit.

## Blockbench.addMenuEntry( name, icon, click )
Adds a menu entry to the Edit > Plugins menu
### name
Name of the menu entry
### icon
Icon string for the menu entry. Use Material icons: [material.io/icons](https://material.io/icons/)
### click
The function to execute when the entry is clicked

## Blockbench.removeMenuEntry( name )
Removes an entry from the Edit > Plugins menu
### name
Name of the menu entry

## Blockbench.showMessage( message, location )
Displays a custom message
### message
String. The text to display.
### location
Where to display the message. Can be 'center' or 'status_bar'

## Blockbench.showMessageBox( options, callback )
Shows a dialog with multiple buttons
### options
Object. The text to display.
#### title
Title of the dialog
#### icon
Icon of the dialog. Use Google Material icons.
#### message
Text in the dialog.
#### buttons
String-array. Contains the names of the buttons in the dialog
#### width
Number. Width of the dialog in pixels.
#### confirm
Number. ID that gets returned when the user presses the confirm key (Enter).
#### cancel
Number. ID that gets returned when the user presses the cancel key (Esc).
### callback
Function. Called when the user clicks a button in the dialog. First argument is the number of the clicked button.

## Blockbench.import( type, callback [, extensions] )
Opens a file dialog to open a specific file
### type
File type / extension of the file
### callback
Function that gets called when the file has been loaded. First argument is the file content. Second argument is the file path (not available in the web app)
### extensions
Desktop app only. An array of possible file extensions.

## Blockbench.export( content, name, type )
Opens a file save menu on the desktop app to save a file or downloads the file directly in the web app.
### content
The content of the file
### content
The name of the file
### type
File type / extension of the file

## Blockbench.addListener( event_name, function )
Adds a listener to a Blockbench event
### event_name
Name of the event. Can be
* update_settings
* change_texture_path
* add_texture
* add_cube
* add_group
or a custom event triggered with dispatchEvent
### function
Function that gets executed when the event fires

## Blockbench.dispatchEvent( event_name, event )
Triggers a Blockbench event
### event_name
Can be a custom event name of one of the events listed above
### event
Can be a Javascript event object or a custom object with information about the event. Gets send as an argument of the function added with Blockbench.addListener()

## Blockbench.removeListener( event_name, function )
Removes a listener from a Blockbench event
### event_name
Name of the event
### function
The function of the listener

## Blockbench.elements
An array of all elements that are currently loaded

## Blockbench.textures
An array of all currently loaded textures

## Blockbench.display_settings
An object of all display settings that are currently loaded

## Blockbench.isWeb
true if the app runs in a browser, false if the app runs in Electron

## Blockbench.version
String of the current version of Blockbench. For example:
`"1.5.0"`

## Blockbench.platform
Platform/Operating system that Blockbench is running on


# The Canvas Object
API object for the canvas, mostly used to update elements and display them in the 3D preview

## Canvas.clear()
Clears all elements from the canvas

## Canvas.updateAll()
Re-displays all cubes in the canvas

## Canvas.updateSelected()
Re-displays all selected cubes in the canvas

## Canvas.updateIndexes()
Updates the uuid of all cubes in the canvas and removes them if they are invalid

## Canvas.updatePositions()
Updates the position, size and rotation of all selected cubes

## Canvas.updateVisibility()
Updates the visibility of all cubes

## Canvas.updateSelectedFaces()
Updates the texture and uv of the faces of all selected cubes

## Canvas.updateAllFaces()
Updates the texture and uv of the faces of all cubes

## Canvas.updateUVs()
Updates the uv of the faces of all selected cubes

## Canvas.addCube( index )
Adds the 3D object of a cube to the canvas. Remove the old one before!
### index
The index of the cube in the Blockbench.elements array

## Canvas.updateUV( index )
Updates the uv of a cube
### index
The index of the cube in the Blockbench.elements array

## Canvas.adaptObjectFaces( mesh, obj )
Updates the faces of a cube
### mesh
Threejs element of the cube
### obj
Cube() object

## Canvas.adaptObjectPosition( mesh, obj )
Updates position, rotation and scale of a cube
### mesh
Threejs element of the cube
### obj
Cube() object


# The OutlinerElement Object
Base object for each cube and group.

## Object.addTo( group )
Moves the object to the specified group
### group
The group to move the element to. Moves them to the root layer if "root" or undefined

## Object.removeFromParent( group )
Removes the object from the parent group

## Object.getParentArray()
Returns the children array of the parent that the object is in

## Object.showInOutliner()
Unfolds all groups that the object is in to reveal it.

## Object.updateElement()
Update the element in the outliner, if it does not happen automatically

## Object.rename( event )
Selects the name of the object to rename it.

## Object.setVisibility( value )
Sets the visibility property of the object to value

## Object.setExport( value )
Sets the export property of the object to value

## Object.setShading( value )
Sets the shade property of the object to value

## Object.setAutoUV( value )
Sets the auto UV property of the object to value


# The Cube Object
Cube object. Extends the OutlinerElement object

## Object.size( axis )
Returns the size of the object
### axis
The axis. Can be 0, 1 or 2. If omitted, returns an array of all values

## Object.select( event )
Used to select the element if the user clicks on it in the outliner
### event
The event object

## Object.remove( update )
Removes the object from the program
### update
If true, updates the canvas automatically

## Object.selectLow()
Adds the element to the selection


# The Group Object
Group object. Extends the OutlinerElement object

## Object.select( event )
Used to select the group if the user clicks on it in the outliner
### event
The event object

## Object.selectLow()
Adds the group to the selection

## Object.unselect()
Unselects the group

## Object.openUp()
Unfolds all groups that the group is in to reveal it.

## Object.remove()
Removes the group

## Object.resolve()
Resolves the group and puts all child elements into the root group

## Object.forEachChild( function )
Executes a function for each group inside the group
### function
The function to execute. First argument is the current object


# The Dialog
Creates a custom dialog

## new Dialog( options )

### settings
Object for the settings and content of the dialog

## Dialog.title
Title of the dialog
## Dialog.lines
Array of HTML object strings for each line of content in the dialog.
## Dialog.id
ID of the dialog
## Dialog.fadeTime
The fade in and fade out time of the dialog in milliseconds

## Dialog.confirmEnabled
If false, the confirm button of the dialog is disabled
## Dialog.cancelEnabled
If false, the cancel button of the dialog is disabled
## Dialog.onConfirm
Function to execute when the user confirms the dialog
## Dialog.onCancel
Function to execute when the user cancels the dialog
## Dialog.object
HTML object of the dialog
## Dialog.confirm()
Triggers the confirm event of the dialog.
## Dialog.cancel()
Triggers the cancel event of the dialog.
