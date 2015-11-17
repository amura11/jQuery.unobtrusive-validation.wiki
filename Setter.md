A setter is a file that contains a call to set the current [[Adaptor|Adaptor]] in the [[Core|Core]]. They are primarily included for use when building single plugin versions of the library (such as the jQuery Validation version). The setters are concatenated to the end of the core then the adaptor (for the specific plugin).

# Example
All setters follow the same format shown below.
```javascript
if(UnobtrusiveValidation){
    UnobtrusiveValidation.setAdaptor('<name>');
}
```