# Setup
C# | HTML
--- | --- 
[`Phone`](https://msdn.microsoft.com/en-us/library/system.componentmodel.dataannotations.phoneattribute(v=vs.110).aspx)| `data-val-phone`

## Parameters
Type | C# | HTML | Remarks
--- | --- | --- | ---
String | `ErrorMessage=` | `data-val-phone` | The message to be displayed if the field is invalid

#Resulting Configuration
```javascript
phone: {
  message: <data-val-phone>,
  parameters: undefined
}
```