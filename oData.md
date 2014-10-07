## Response JSON

Arrays are returned differently than single entities. In both cases the `odata.metadata` property is added, which provides a link describing the entity type(s). Arrays of entities are then returned embedded in a `value` property, while single object properties are left as-is at the root of the schema.

The following examples were taken from the [demo oData V3 service](http://www.odata.org/odata-services/#v3):

### Array of entities

Requesting `.../OData.svc/Suppliers` returns JSON in the following format:

```json
{
	"odata.metadata": "http://.../$metadata#Suppliers",
	"value": [{
		"ID": 0,
		"Name": "Exotic Liquids",
		"Address": { ... },
	},
	{
		"ID": 1,
		"Name": "Tokyo Traders",
		"Address": { ... },
	}]
}
```

### Single entity

Requesting `.../OData.svc/Suppliers(1)` returns JSON in the following format:

```json
{
	"odata.metadata": "http://.../$metadata#Suppliers/@Element",
	"ID": 1,
	"Name": "Tokyo Traders",
	"Address": { ... },
}
```

### References

+ [Open Data Protocol by Example](http://msdn.microsoft.com/en-us/library/ff478141.aspx) (MSDN)