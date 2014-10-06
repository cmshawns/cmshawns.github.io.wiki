## Response JSON

### Array of entities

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

```json
{
	"odata.metadata": "http://.../$metadata#Suppliers/@Element",
	"ID": 1,
	"Name": "Tokyo Traders",
	"Address": { ... },
}
```
