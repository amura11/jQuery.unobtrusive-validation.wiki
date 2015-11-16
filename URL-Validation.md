# Setup
C# | HTML
--- | --- 
[`Url`](https://msdn.microsoft.com/en-us/library/system.componentmodel.dataannotations.urlattribute(v=vs.110).aspx)| `data-val-url`

## Parameters
Type | C# | HTML | Remarks
--- | --- | --- | ---
String | `ErrorMessage=` | `data-val-url` | The message to be displayed if the field is invalid

#Resulting Configuration
```javascript
url: {
  message: <data-val-url>,
  parameters: undefined
}
```