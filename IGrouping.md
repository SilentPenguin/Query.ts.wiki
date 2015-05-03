```IGrouping<TKey, TValue>``` is an interface returned by ```group.by``` that allows sets of results to be associated with selected keys.

### Properties

| Property                      | Description                                                 |
|-------------------------------|-------------------------------------------------------------|
|```key: TKey```                | A unique key from the selector ```group.by``` was given.    |
|```values: IIterable<TValue>```| A query containing all the values that match the given key. |

### Example

```typescript
var items: number[] = [
    {foo: 1, bar: 2},
    {foo: 1, bar: 6},
    {foo: 2, bar: 5}
];
Query.from(items).group.by(item => item.foo)
                 .take.if(group.key == 1)
                 .as(group => group.values)
                 .as.array(); //[2, 6]
```