# Setup
C# | HTML
--- | --- 
[`Compare`](https://msdn.microsoft.com/en-us/library/system.componentmodel.dataannotations.compareattribute(v=vs.110).aspx)| `data-val-equalto`

## Parameters
Type | C# | HTML | Remarks
--- | --- | --- | ---
String | `ErrorMessage=` | `data-val-equalto` | The message to be displayed if the field is invalid
String | `otherProperty` | `data-val-equalto-other` | The other field to be compared against

#Resulting Configuration
```javascript
equalto: {
  message: <data-equalto-email>,
  parameters: {
	other: <data-val-equalto-other>
  }
}