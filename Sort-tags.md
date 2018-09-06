# Description
Handles "natural" field sorting": Numbered fields come first in numeric order, then alphabetical fields in alphabetic order. Tags can be excluded from the basic ordering by using patterns.
# Configuration
- **excludePatterns** *(Array\<RegExp\>)*: An array of tag patterns. Fields matching these patterns are not ordered **internally**, e.g. Pattern **/^5..$/** places all fields with tags beginning with *5* between *4XX* and *6XX* fields but doesn't order them internally: The field *520* would still be ordered before 500: **100,245,520,500,650,700**
# Examples
## Default sorting
### Valid record
```js
{
  "leader": "foo",
  "fields": [
    {
      "tag": "001",
      "value": "100"
    },
    {
      "tag": "008",
      "value": "bar"
    },
    {
      "tag": "100",
      "ind1": " ",
      "ind2": " ",
      "subfields": [
        {
          "code": "a",
          "value": "Foo Bar"
        }
      ]
    },
    {
      "tag": "245",
      "ind1": " ",
      "ind2": " ",
      "subfields": [
        {
          "code": "a",
          "value": "Fubar"
        }
      ]
    }
  ]
}
```
### Invalid record
```js
{
  "leader": "foo",
  "fields": [
    {
      "tag": "008",
      "value": "bar"
    },
    {
      "tag": "001",
      "value": "100"
    },
    {
      "tag": "245",
      "ind1": " ",
      "ind2": " ",
      "subfields": [
        {
          "code": "a",
          "value": "Fubar"
        }
      ]
    },
    {
      "tag": "100",
      "ind1": " ",
      "ind2": " ",
      "subfields": [
        {
          "code": "a",
          "value": "Foo Bar"
        }
      ]
    }
  ]
}
```
## Sorting with exclusion
### Config
```
[/^5..$/, /^7..$/]
```
### Valid record
```js
{
  "leader": "foo",
  "fields": [
    {
      "tag": "001",
      "value": "100"
    },
    {
      "tag": "008",
      "value": "bar"
    },
    {
      "tag": "245",
      "ind1": " ",
      "ind2": " ",
      "subfields": [
        {
          "code": "a",
          "value": "Fubar"
        }
      ]
    },
    {
      "tag": "520",
      "ind1": " ",
      "ind2": " ",
      "subfields": [
        {
          "code": "a",
          "value": "asdassdaasdsadsasad"
        }
      ]
    },
    {
      "tag": "500",
      "ind1": " ",
      "ind2": " ",
      "subfields": [
        {
          "code": "a",
          "value": "qweweqewqqweweqwq"
        }
      ]
    },
    {
      "tag": "700",
      "ind1": " ",
      "ind2": " ",
      "subfields": [
        {
          "code": "a",
          "value": "Bar Foo"
        }
      ]
    },
    {
      "tag": "710",
      "ind1": " ",
      "ind2": " ",
      "subfields": [
        {
          "code": "a",
          "value": "Foo"
        }
      ]
    },
    {
      "tag": "711",
      "ind1": " ",
      "ind2": " ",
      "subfields": [
        {
          "code": "w",
          "value": "Bar"
        }
      ]
    }
  ]
}
```
### Invalid record
```js
{
  "leader": "foo",
  "fields": [
    {
      "tag": "008",
      "value": "bar"
    },
    {
      "tag": "001",
      "value": "100"
    },
    {
      "tag": "520",
      "ind1": " ",
      "ind2": " ",
      "subfields": [
        {
          "code": "a",
          "value": "asdassdaasdsadsasad"
        }
      ]
    },
    {
      "tag": "500",
      "ind1": " ",
      "ind2": " ",
      "subfields": [
        {
          "code": "a",
          "value": "qweweqewqqweweqwq"
        }
      ]
    },
    {
      "tag": "711",
      "ind1": " ",
      "ind2": " ",
      "subfields": [
        {
          "code": "w",
          "value": "Bar"
        }
      ]
    },
    {
      "tag": "700",
      "ind1": " ",
      "ind2": " ",
      "subfields": [
        {
          "code": "a",
          "value": "Bar Foo"
        }
      ]
    },
    {
      "tag": "245",
      "ind1": " ",
      "ind2": " ",
      "subfields": [
        {
          "code": "a",
          "value": "Fubar"
        }
      ]
    },
    {
      "tag": "710",
      "ind1": " ",
      "ind2": " ",
      "subfields": [
        {
          "code": "a",
          "value": "Foo"
        }
      ]
    }
  ]
}
```