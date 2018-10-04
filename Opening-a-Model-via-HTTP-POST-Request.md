Since the release of Blockbench 1.9 it is possible to load a model from another website into Blockbench via Post request variables. This can for example be used for online Blockmodel creators to send a generated model directly to Blockbench, where the user can continue to edit it.

## Variables
Blockbench accepts two post variables: `model` and `textures`.

### model
The variable `model` is required. It has to be a json string and uses the same format as normal json models.

### textures
The variable `textures` is optional and contains all the textures the model uses, encoded as base64 png data URL. The data URL header, so the "data:image/png;base64," part, needs to be omitted.

Example:
```json
{
    "0": "iVBORw0KGgoAAAANSUhEUgAAABAAAAAQCAYAAAAf8/9hAAAABmJLR0QA/wD/AP+gvaeTAAAACXBIWXMAAAsTAAALEwEAmpwYAAAAB3RJTUUH4QcKDTg2HKzkwgAAAFBJREFUOMtjvHDhwn8GCgALAwMDg4iICFma37x5w8DEQCEg2gBpaWkGaWlp8g2g2AVDyABcgTUwXiDGNQMfiCzoAk+fPiXIpr4L3rx5Q7YBAOhLE0zw8k9cAAAAAElFTkSuQmCC"
}
```

## Submitting Data
Data can be submitted with a hidden or visible html form. There should be two input tags with the the name attributes `model` and `textures`. The `action` attribute of the form should point to the Blockbench editor.
A button of the type `submit` will send the user to Blockbench, along with the value of both input fields.

Example:
```html
<form action="http://blockbench.net/web/index.php" method="POST">
	<input type="text" name="model" value="">
	<input type="text" name="textures" value="">
	<button type="submit">Submit</button>
</form>
```