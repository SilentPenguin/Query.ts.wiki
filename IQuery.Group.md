### Group By

```typescript
group.by<TKey>(func: IConverter<T, TKey>): IQuery<IGrouping<TKey, T>
```

Groups items of an IQuery into an [IGrouping](./IGrouping), where the key for that group is selected using the converter.

```typescript
var items: any[] = [2, 1, 4, 3, 6, 5];
Query.from(items).group.by(item => item % 2);
/*
 *    [
 *        {
 *            key: 0,
 *            values: [2, 4, 6]
 *        },
 *        {
 *            key: 1,
 *            values: [1, 3, 5]
 *        }
 *    ]
 */
```