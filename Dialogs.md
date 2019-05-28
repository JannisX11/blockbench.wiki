# The Dialog
Creates a custom dialog

## new Dialog( options )

### settings
Object for the settings and content of the dialog

## Dialog.title
Title of the dialog
## Dialog.id
ID of the dialog
## Dialog.lines
Array of HTML object strings for each line of content in the dialog.
## Dialog.form
Create a form dialog. This is an object of inputs and lines that the form consists of.
### form input
```
type: input/textarea/select/number/color/checkbox //Type of the input
label: //Label of the input
readonly: //When true, makes the input read-only
value: //Default value
placeholder: //Text to show when the input is empty
text: //Text when using the text type. Supports markdown-style links.
colorpicker: When using the type: color, the colorpicker action to use. (optional)
min/max/step: Mimimum, Maximum and Step attributes for the number input
nocolor: //Whether to skip the automatic colon added to the label
height: //Height for textarea inputs
```


## Dialog.fadeTime
The fade in and fade out time of the dialog in milliseconds

## Dialog.confirmEnabled
If false, the confirm button of the dialog is disabled
## Dialog.cancelEnabled
If false, the cancel button of the dialog is disabled
## Dialog.onConfirm
Function to execute when the user confirms the dialog
### formData
Result data of the dialog form
## Dialog.onCancel
Function to execute when the user cancels the dialog
## Dialog.object
HTML object of the dialog
## Dialog.confirm()
Triggers the confirm event of the dialog.
## Dialog.cancel()
Triggers the cancel event of the dialog.

# Example
```javascript
new Dialog({
    id: 'generate_tree',
    title: 'Tree Generator',
    form: {
        branches: {label: 'Branches', type: 'number', value: 10, step: 1, min: 1, max: 16},
        conifer: {label: 'Conifer', type: 'checkbox'},
    },
    onConfirm: function(formData) {
        TreeGenerator.generateTree(formData.branches, formData.conifer)
        this.hide()
    }
}).show()
```
