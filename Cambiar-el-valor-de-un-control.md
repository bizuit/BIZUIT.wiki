**TextBox,TextArea:**

`BizuitForm.controls['nombreControl'].value = 'Nuevo Valor';`

**DateTimePicker:**

`BizuitForm.controls['NombreDelControlTab'].value="Nuevo Valor"

Se debe tener en cuenta que el nuevo valor debe estar en formato `yyyy-MM-DDT00:00:00` por ejemplo:

`BizuitForm.controls['DatePicker1'].value='2022-12-18T00:00:00';`

Ya que si escribimos con formato yyyy-MM-DD solamente, se mostrará la fecha con un día menos, en nuestro caso 17 de Diciembre de 2022.

**ComboBox:**

Para setear en un combo el valor del id enlazado (key):

`BizuitForm.controls['NombreDelComboBox'].selected = {value: null, key: idASetear}`

Para setear en un combo el valor del texto que muestra (value):

`BizuitForm.controls['NombreDelComboBox'].selected = {value:'ValorASeleccionar', key: null}`

**Checkbox:**

`BizuitForm.controls['NombreDelCheckbox'].checked = true`

**Tabs:**

`BizuitForm.controls['NombreDelControlTab'].selected = 1`
Se setea el índice del tab que se quiere seleccionar (comenzando en 0)

