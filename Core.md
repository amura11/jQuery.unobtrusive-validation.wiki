The core is the heart of the library. It is responsible for reading the `data-val-*` attributes from the inputs of a form into a standard configuration object which it then passes to the currently selected adaptor.

The core is contained in [juval.core.js](https://github.com/amura11/jQuery.unobtrusive-validation/blob/master/src/juval.core.js).

# Adaptors List
The core maintains a map of adaptors that have been added to the core. The map is an object where the key is the adaptor name and the value is the function that adapts the standard configuration to the plugin configuration. The core also stores a reference to the currently selected adaptor which is called when the parsing of a form is complete.

## Adding an Adaptor
Once an adaptor is created it needs to be added to the core. To add an adaptor to the core:
```javascript
UnobtrusiveValidation.addAdaptor(<name>, <adaptor-function>);
```

## Setting an Adaptor
Once an adaptor is added it needs to be set. To set the current adaptor:
```javascript
UnobtrusiveValidation.setAdaptor(<name>);
```
Setting an adaptor should be done before the document is ready. If it is done after the document is ready the document will need to be re-parsed. See [[re-parsing a dom element|Re-Parsing]].