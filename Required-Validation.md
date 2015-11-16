# Setup
C# | HTML
--- | --- 
[`Required`](https://msdn.microsoft.com/en-us/library/system.componentmodel.dataannotations.requiredattribute(v=vs.110).aspx) | `data-val-required`

## Parameters
Type | C# | HTML | Remarks
--- | --- | --- | ---
String | `ErrorMessage=` | `data-val-required` | The message to be displayed if the field is invalid

#Resulting Configuration
```javascript
required: {
  message: <data-val-required>,
  parameters: undefined
}
```