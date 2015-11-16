# Setup
C# | HTML
--- | --- 
[`FileExtensions`](https://msdn.microsoft.com/en-us/library/system.componentmodel.dataannotations.fileextensionsattribute(v=vs.110).aspx)| `data-val-extension`

## Parameters
Type | C# | HTML | Remarks
--- | --- | --- | ---
String | `ErrorMessage=` | `data-val-extension` | The message to be displayed if the field is invalid
String | `otherProperty` | `data-val-extension-extension` | A comma seperated list of extensions the filed accepts. Eg. `foo,bar,baz`

#Resulting Configuration
```javascript
extension: {
  message: <data-val-extension>,
  parameters: {
	extension: <data-val-extension-extension>
  }
}
```