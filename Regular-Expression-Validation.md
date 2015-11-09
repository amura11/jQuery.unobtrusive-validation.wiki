#Setup
C# | HTML5 
--- | --- 
[`RegularExpression`](https://msdn.microsoft.com/en-us/library/system.componentmodel.dataannotations.regularexpressionattribute(v=vs.110).aspx) | `data-val-regex`

##Parameters
Type | C# | HTML5 | Remarks
--- | --- | --- | ---
String | `ErrorMessage=` | `data-val-regex` | The message to be displayed if the field is invalid
String | `pattern` | `data-val-regex-pattern` | The regex pattern to validate against for field being tested

#Resulting Configuration
```javascript
regex :{
  message: <data-val-regex>,
  parameters: {
    pattern: <data-val-regex-pattern>
  }
}
```