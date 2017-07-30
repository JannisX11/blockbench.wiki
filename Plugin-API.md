# Blockbench API


# The Blockbench Object
API object for most methods and variables.

## Blockbench.registerEdit( name, icon, click )
Creates an undo point and displays the action in the status bar
### name
Name / description of the edit.

## Blockbench.addMenuEntry( name )
Adds a menu entry to the Edit > Plugins menu
### name
Name off the menu entry
### icon
Icon string for the menu entry. Use Material icons: [material.io/icons](https://material.io/icons/)
### click
The function to execute when the entry is clicked

## Blockbench.showMessage( message, location )
Displays a custom message
### message
String. The text to display.
### location
Where to display the message. Can be 'center' or 'status_bar'

## Blockbench.import( type, callback )
Opens a file dialog to open a specific file
### type
File type / extension of the file
### callback
Function that gets called when the file has been loaded. First argument is the file content. Second argument is the file path (not available in the web app)

## Blockbench.export( content, name, type )
Opens a file save menu on the desktop app to save a file or downloads the file directly in the web app.
### content
The content of the file
### content
The name of the file
### type
File type / extension of the file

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
Clears all cu

## Canvas.updateAll()


## Canvas.updateSelected()


## Canvas.updateIndexes()


## Canvas.updatePositions()


## Canvas.updateVisibility()


## Canvas.updateSelectedFaces()


## Canvas.updateAllFaces()


## Canvas.updateUVs()


## Canvas.addCube( index )


## Canvas.updateUV( index )


## Canvas.adaptObjectFaces( mesh, obj )


## Canvas.adaptObjectPosition( mesh, obj )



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
If true, the confirm button of the dialog is disabled
## Dialog.cancelEnabled
If true, the cancel button of the dialog is disabled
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
