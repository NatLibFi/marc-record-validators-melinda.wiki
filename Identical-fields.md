# Description
Handles identical fields
# Examples
## Valid record
```js
{
  leader: 'foo',
  fields: [
    {
      tag: '700',
      subfields: [
        {
          code: 'e',
          value: 'foo'
        }
      ]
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
			tag: '700',
			subfields: [
				{
					code: 'e',
					value: 'foo'
				}
			]
		},
		{
			tag: '800',
			subfields: [
				{
					code: 'e',
					value: 'foo'
				}
			]
		},
		{
			tag: '800',
			subfields: [
				{
					code: 'e',
					value: 'foo'
				}
			]
		},
		{
			tag: '700',
			subfields: [
				{
					code: 'e',
					value: 'foo'
				}
			]
		}
	]
}
```