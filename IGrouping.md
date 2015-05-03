```IGrouping<TKey, TValue>```

IGrouping is an interface returned by ```group.by``` that allows sets of results to be associated with selected keys.

| Property                      | Description                                                 |
|-------------------------------|-------------------------------------------------------------|
|```key: TKey```                | A unique key from the selector ```group.by``` was given.    |
|```values: IIterable<TValue>```| A query containing all the values that match the given key. |

### Example

```typescript
var items: number[] = [
    {foo: 1, bar: 2},
    {foo: 1, bar: 6}
];
Query.from(items).group.by(item => item.foo).take.if(item.key == 1);
```
