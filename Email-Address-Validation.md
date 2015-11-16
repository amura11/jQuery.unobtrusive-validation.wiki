# Setup
C# | HTML
--- | --- 
[`EmailAddress`](https://msdn.microsoft.com/en-us/library/system.componentmodel.dataannotations.emailaddressattribute(v=vs.110).aspx)| `data-val-email`

## Parameters
Type | C# | HTML | Remarks
--- | --- | --- | ---
String | `ErrorMessage=` | `data-val-email` | The message to be displayed if the field is invalid

#Resulting Configuration
```javascript
email: {
  message: <data-val-email>,
  parameters: undefined
}
```