#Setup
C# | HTML
--- | --- 
[`MinLength`](https://msdn.microsoft.com/en-us/library/system.componentmodel.dataannotations.minlengthattribute(v=vs.110).aspx) | `data-val-minlength`

##Parameters
Type | C# | HTML | Remarks
--- | --- | --- | ---
String | `ErrorMessage=` | `data-val-minlength` | The message to be displayed if the field is invalid
Number | `length` | `data-val-minlength-min` | The minimum length of the field being tested

#Resulting Configuration
```javascript
minlength: {
  message: <data-val-minlength>,
  parameters: {
    max: <data-val-minlength-min>
  }
}
```