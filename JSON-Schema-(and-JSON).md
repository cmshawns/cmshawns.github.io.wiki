* http://json-schema.org/ is the official home of JSON Schema.
* _[Understanding JSON Schema](https://spacetelescope.github.io/understanding-json-schema/index.html)_ is a very useful online book for getting started.
* The Jasonary project also has some [useful documentation](http://jsonary.com/documentation/json-schema/).

## Tips

### `Datetime` values

JSON Schema does not support a `Datetime` type directly. Instead, specify a `string` type with the `format` attribute:

```json
{
    "type": "object",
    "properties": {
        "StartDate": {
            "type": "string",
            "format": "date-time"
        }
    }
}
```

## Tools

### Online

* [JsLint](http://jslint.com/) - a well known/used _code quality tool_ for validating JSON.
* [JsonSchema validation](http://json-schema-validator.herokuapp.com/) - Draft 4 is assumed. Provides:
    * Validation of data against your own schema
    * Schema syntax validation
    * Java <=> Json Schema
    * etc.
* [JSON Validate](http://jsonvalidate.com/) - can provide schema, content and/or references for input.
* [JSON Schema.net](http://jsonschema.net/) - validates JSON or JSON Schema, with form-based editing for blocks of JSON. Will also generate a Schema from JSON data.
* [JSON Editor](http://braincast.nl/samples/jsoneditor/) - (I haven't used this one yet, but it purports to provide a GUI-ish interface for editing JSON.)

### Visual Studio

Visual Studio 2013 includes support for JSON editing, including JSON Schema, as described in _[Intellisense for JSON Schema in the JSON Editor](http://blogs.msdn.com/b/webdev/archive/2014/04/11/intellisense-for-json-schema-in-the-json-editor.aspx)_.

> **TIP:** Disabling _Show errors as warnings_ (Options -> Text Editor -> JSON -> Advanced) will give you better visibility of syntax errors.

#### Extensions

* [JSLint.NET for Visual Studio](https://visualstudiogallery.msdn.microsoft.com/ede12aa8-0f80-4e6f-b15c-7a8b3499370e) - extension for VS 2012/13.
* [TextHighlighterExtension2013](http://visualstudiogallery.msdn.microsoft.com/a6932e93-c163-45d6-9992-2fca1b1fe4fd) provides additional syntax highlighting and the following additional JSON features:
    * _Relax Mode_ - less strict errors/warnings
    * _Insert Closing Char_ (e.g. braces)

### Other

* [JSLint plugin for Notepad++](http://sourceforge.net/projects/jslintnpp/) - should also be available via the [Plugin Manager](http://npppluginmgr.sourceforge.net/), which is typically installed by default.
* [jq](https://stedolan.github.io/jq/) _is a lightweight and flexible command-line JSON processor._ It can be used to query and transform JSON.
* [JSON Web Token (JWT)](http://jwt.io/) - _a compact URL-safe means of representing claims to be transferred between two parties_.