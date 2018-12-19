# Description
Handles ISBN and ISSN values. Invalid values are fixed by moving them to z- and y-subfields (ISBN and ISSN respectively)
# Configuration
- **hyphenateISBN**: Add hyphens to ISBN. Defaults to *false*.
# Examples
## Valid record
```js
{
  leader: 'foo',
  fields: [
    {
      tag: '020',
      ind1: ' ',
      ind2: ' ',
      subfields: [{code: 'a', value: '978-951-9155-47-0'}]
    },
    {
      tag: '022',
      ind1: ' ',
      ind2: ' ',
      subfields: [{code: 'a', value: '0355-0893'}]
    }
  ]
}
```
## Invalid record
```js
{
  leader: 'foo',
  fields: [
    {
      tag: '020',
      ind1: ' ',
      ind2: ' ',
      subfields: [{code: 'a', value: 'foo'}]
    },
    {
      tag: '022',
      ind1: ' ',
      ind2: ' ',
      subfields: [{code: 'a', value: 'bar'}]
    }
  ]
}
```