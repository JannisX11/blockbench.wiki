	<h3 id="blockbench">The Blockbench Object</h3>
		<p>API object for most methods and variables.</p>

		<h5>Blockbench.registerEdit( name, icon, click )</h5>
		<p>Creates an undo point and displays the action in the status bar</p>
		<h6>name</h6>
		<p>Name / description of the edit.</p>

		<h5>Blockbench.addMenuEntry( name )</h5>
		<p>Adds a menu entry to the Edit > Plugins menu</p>
		<h6>name</h6>
		<p>Name off the menu entry</p>
		<h6>icon</h6>
		<p>Icon string for the menu entry. Use Material icons: <a href="http://material.io/icons">material.io/icons</a></p>
		<h6>click</h6>
		<p>The function to execute when the entry is clicked</p>

		<h5>Blockbench.showMessage( message, location )</h5>
		<p>Displays a custom message</p>
		<h6>message</h6>
		<p>String. The text to display.</p>
		<h6>location</h6>
		<p>Where to display the message. Can be 'center' or 'status_bar'</p>

		<h5>Blockbench.import( type, callback )</h5>
		<p>Opens a file dialog to open a specific file</p>
		<h6>type</h6>
		<p>File type / extension of the file</p>
		<h6>callback</h6>
		<p>Function that gets called when the file has been loaded. First argument is the file content. Second argument is the file path (not available in the web app)</p>

		<h5>Blockbench.export( content, name, type )</h5>
		<p>Opens a file save menu on the desktop app to save a file or downloads the file directly in the web app.</p>
		<h6>content</h6>
		<p>The content of the file</p>
		<h6>content</h6>
		<p>The name of the file</p>
		<h6>type</h6>
		<p>File type / extension of the file</p>

		<h5>Blockbench.elements</h5>
		<p>An array of all elements that are currently loaded</p>

		<h5>Blockbench.textures</h5>
		<p>An array of all currently loaded textures</p>

		<h5>Blockbench.display_settings</h5>
		<p>An object of all display settings that are currently loaded</p>

		<h5>Blockbench.isWeb</h5>
		<p>true if the app runs in a browser, false if the app runs in Electron</p>

		<h5>Blockbench.version</h5>
		<p>String of the current version of Blockbench. For example:</p>
		<p class="monospace">"1.5.0"</p>

		<h5>Blockbench.platform</h5>
		<p>Platform/Operating system that Blockbench is running on</p>


	<h3 id="canvas">The Canvas Object</h3>
		<p>API object for the canvas, mostly used to update elements and display them in the 3D preview</p>

		<h5>Canvas.clear()</h5>
		<p>Clears all cu</p>

		<h5>Canvas.updateAll()</h5>
		<p></p>

		<h5>Canvas.updateSelected()</h5>
		<p></p>

		<h5>Canvas.updateIndexes()</h5>
		<p></p>

		<h5>Canvas.updatePositions()</h5>
		<p></p>

		<h5>Canvas.updateVisibility()</h5>
		<p></p>

		<h5>Canvas.updateSelectedFaces()</h5>
		<p></p>

		<h5>Canvas.updateAllFaces()</h5>
		<p></p>

		<h5>Canvas.updateUVs()</h5>
		<p></p>

		<h5>Canvas.addCube( index )</h5>
		<p></p>

		<h5>Canvas.updateUV( index )</h5>
		<p></p>

		<h5>Canvas.adaptObjectFaces( mesh, obj )</h5>
		<p></p>

		<h5>Canvas.adaptObjectPosition( mesh, obj )</h5>
		<p></p>


	<h3 id="outliner">The OutlinerElement Object</h3>
		<p>Base object for each cube and group.</p>

		<h5>Object.addTo( group )</h5>
		<p>Moves the object to the specified group</p>
		<h6>group</h6>
		<p>The group to move the element to. Moves them to the root layer if "root" or undefined</p>

		<h5>Object.removeFromParent( group )</h5>
		<p>Removes the object from the parent group</p>

		<h5>Object.getParentArray()</h5>
		<p>Returns the children array of the parent that the object is in</p>

		<h5>Object.showInOutliner()</h5>
		<p>Unfolds all groups that the object is in to reveal it.</p>

		<h5>Object.updateElement()</h5>
		<p>Update the element in the outliner, if it does not happen automatically</p>

		<h5>Object.rename( event )</h5>
		<p>Selects the name of the object to rename it.</p>

		<h5>Object.setVisibility( value )</h5>
		<p>Sets the visibility property of the object to value</p>

		<h5>Object.setExport( value )</h5>
		<p>Sets the export property of the object to value</p>

		<h5>Object.setShading( value )</h5>
		<p>Sets the shade property of the object to value</p>

		<h5>Object.setAutoUV( value )</h5>
		<p>Sets the auto UV property of the object to value</p>


	<h3 id="cube">The Cube Object</h3>
		<p>Cube object. Extends the OutlinerElement object</p>

		<h5>Object.size( axis )</h5>
		<p>Returns the size of the object</p>
		<h6>axis</h6>
		<p>The axis. Can be 0, 1 or 2. If omitted, returns an array of all values</p>

		<h5>Object.select( event )</h5>
		<p>Used to select the element if the user clicks on it in the outliner</p>
		<h6>event</h6>
		<p>The event object</p>

		<h5>Object.remove( update )</h5>
		<p>Removes the object from the program</p>
		<h6>update</h6>
		<p>If true, updates the canvas automatically</p>

		<h5>Object.selectLow()</h5>
		<p>Adds the element to the selection</p>


	<h3 id="group">The Group Object</h3>
		<p>Group object. Extends the OutlinerElement object</p>

		<h5>Object.select( event )</h5>
		<p>Used to select the group if the user clicks on it in the outliner</p>
		<h6>event</h6>
		<p>The event object</p>

		<h5>Object.selectLow()</h5>
		<p>Adds the group to the selection</p>

		<h5>Object.unselect()</h5>
		<p>Unselects the group</p>

		<h5>Object.openUp()</h5>
		<p>Unfolds all groups that the group is in to reveal it.</p>

		<h5>Object.remove()</h5>
		<p>Removes the group</p>

		<h5>Object.resolve()</h5>
		<p>Resolves the group and puts all child elements into the root group</p>

		<h5>Object.forEachChild( function )</h5>
		<p>Executes a function for each group inside the group</p>
		<h6>function</h6>
		<p>The function to execute. First argument is the current object</p>


	<h3 id="dialog">The Dialog</h3>
		<p>Creates a custom dialog</p>

		<h5>new Dialog( options )</h5>

		<h6>settings</h6>
		<p>Object for the settings and content of the dialog</p>

		<h5>Dialog.title</h5>
		<p>Title of the dialog</p>
		<h5>Dialog.lines</h5>
		<p>Array of HTML object strings for each line of content in the dialog.</p>
		<h5>Dialog.id</h5>
		<p>ID of the dialog</p>
		<h5>Dialog.fadeTime</h5>
		<p>The fade in and fade out time of the dialog in milliseconds</p>

		<h5>Dialog.confirmEnabled</h5>
		<p>If true, the confirm button of the dialog is disabled</p>
		<h5>Dialog.cancelEnabled</h5>
		<p>If true, the cancel button of the dialog is disabled</p>
		<h5>Dialog.onConfirm</h5>
		<p>Function to execute when the user confirms the dialog</p>
		<h5>Dialog.onCancel</h5>
		<p>Function to execute when the user cancels the dialog</p>
		<h5>Dialog.object</h5>
		<p>HTML object of the dialog</p>
		<h5>Dialog.confirm()</h5>
		<p>Triggers the confirm event of the dialog.</p>
		<h5>Dialog.cancel()</h5>
		<p>Triggers the cancel event of the dialog.</p>