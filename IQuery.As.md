The ```as``` subset converts from one type of object to another.

### As

```as<TOut>(func: IConverter<T, TOut>) : IQuery<TOut>```

Converts a single iteration object from one type to another. This can involve either selection of a property on the item or construction of a new item. Whatever the converter returns will be used as the new IQuery.

```typescript
var items: number[] = [2, 1, 4, 3, 6, 5];
Query.from(items).as(item => String(item));
//['2', '1', '4', '3', '6', '5']
```

### As Array

```as.array() : T[]```

Converts the results of a query set into an array.

```typescript
var items: number[] = [2, 1, 4, 3, 6, 5];
var items = Query.from(items).as.array();
//[2, 1, 4, 3, 6, 5]
```