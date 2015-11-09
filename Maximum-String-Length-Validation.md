#Setup
C# | HTML
--- | --- 
[`MaxLength`](https://msdn.microsoft.com/en-us/library/system.componentmodel.dataannotations.maxlengthattribute(v=vs.110).aspx) | `data-val-maxlength`

##Parameters
Type | C# | HTML | Remarks
--- | --- | --- | ---
String | `ErrorMessage=` | `data-val-maxlength` | The message to be displayed if the field is invalid
Number | `length` | `data-val-maxlength-max` | The maximum length of the field being tested

#Resulting Configuration
```javascript
maxlength :{
  message: <data-val-maxlength>,
  parameters: {
    max: <data-val-maxlength-max>
  }
}
```