**TextBox, TextArea, DateTimePicker:**
```
var value = await BizuitForm.controls['nombreControl'].value;
```

**ComboBox:**
```
var selectedItem = await BizuitForm.controls['NombreDelComboBox'].selected;

var key = selectedItem.key;
var value = selectedItem.value;

//Si el combo acepta selección múltiple, el valor de selectedItem será un array
//por lo cual las lineas anteriores deben ser modificadas de la siguiente manera:
//
//var key = selectedItem[0].key; 
//var value = selectedItem[0].value;
```

**Checkbox:**
```
var checked = await BizuitForm.controls['NombreDelCheckbox'].checked;
```

**Grid:**
```
var allRows = await BizuitForm.controls['GridName'].value;
var selectedRows = await BizuitForm.controls['GridName'].selected;
var quantityOfRows = allRows.length;
```

**Tabs:**
`var selected = await BizuitForm.controls['NombreDelControlTab'].selected;`
El valor 'selected' es un json con la siguiente estructura:
```
{
    "name": "Nombre del Tab",
    "index": 0,
    "visible": true,
    "icon": "thumb_up"
}
```
