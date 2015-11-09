#Setup
C# | HTML
--- | --- 
[`Range`](https://msdn.microsoft.com/en-us/library/system.componentmodel.dataannotations.rangeattribute(v=vs.110).aspx) | `data-val-range`

##Parameters
Type | C# | HTML | Remarks
--- | --- | --- | ---
String | `ErrorMessage=` | `data-val-range` | The message to be displayed if the field is invalid
Number | `minimum` | `data-val-range-min` | The minimum value of the field being tested
Number | `maximum` | `data-val-range-max` | The maximum value of the field being tested

#Resulting Configuration
```javascript
range: {
  message: <data-val-range>,
  parameters: {
    min: <data-val-range-min>,
    max: <data-val-range-max>
  }
}
```