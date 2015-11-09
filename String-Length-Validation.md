#Setup
C# | HTML
--- | --- 
[`StringLength`](https://msdn.microsoft.com/en-us/library/system.componentmodel.dataannotations.stringlengthattribute%28v=vs.110%29.aspx?f=255&MSPPError=-2147217396) | `data-val-length`
##Parameters
Type | C# | HTML | Remarks
--- | --- | --- | ---
String | `ErrorMessage=` | `data-val-length` | The message to be displayed if the field is invalid
Number | `maximumLength` | `data-val-length-max` | The maximum length of the field being tested

#Resulting Configuration
```javascript
length: {
  message: <data-val-length>,
  parameters: {
    max: <data-val-length-max>
  }
}
```