# Description
Checks whether the configured fields have resolvable references to external entities.

This validator supports Melinda's internal record references. The resolution is done by querying Melinda's SRU-service with record ids (CQL-query: `rec.id=<id>`)
# Configuration
- **endpoint**: URL pointing to the [SRU](https://www.loc.gov/standards/sru/) endpoint **(Mandatory)**
- **prefixPattern**: Pattern which must match to the subfield value and is also removed from the value to get the actual record id
- **fields**: List of subfields from where the references are selected. An object with field tag patterns as keys and subfields codes as values (Represented as an array) **(Mandatory)**
# Examples
## Configuration
```js
"endpoint": "https://foo.bar",
"prefixPattern": /\(FOOBAR\)/,
"fields": {
  "773": ["w"]
}
```
## Record with references according to config
```js
{
  "fields": [
    {
      "tag": "001",
      "value": "123456"
    },
    {
      "tag": "035",
      "subfields": [
        {
          "code": "a",
          "value": "(FI-MELINDA)123456"
        }
      ]
    },
    {
      "tag": "773",
      "subfields": [
        {
          "code": "w",
          "value": "(FOOBAR)4567"
        }
      ]
    }
  ]
}
```
## Record without references according to config
```js
{
  "fields": [
    {
      "tag": "001",
      "value": "123456"
    },
    {
      "tag": "035",
      "subfields": [
        {
          "code": "a",
          "value": "(FI-MELINDA)123456"
        }
      ]
    },
    {
      "tag": "773",
      "subfields": [
        {
          "code": "w",
          "value": "(FI-MELINDA)4567"
        }
      ]
    }
  ]
}
```