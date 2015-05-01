The ```order``` subset provides several base methods for ordering the items in a set. For this operation, the entire set **must** be iterated before a result can be returned.

### Order

```typescript
order(): IQuery<T>
```

Orders the query set using the value of the items. This is like calling ```order.by(item => item)```.

```typescript
var items: number[] = [2, 1, 4, 3, 6, 5];
Query.from(items).order();
//[1, 2, 3, 4, 5, 6]
```

### Order By

```typescript
order.by(func: IConverter<T, TKey>): IQuery<T>
```

Orders a query set based on the key provided.

```typescript
var items: number[] = [2, 1, 4, 3, 6, 5];
Query.from(items).order.by(item => item * -1);
//[6, 5, 4, 3, 2, 1]
```

### Then By

```typescript
order.by(func: IConverter<T, TKey>)then.by(func: IConverter<T, TKey>): IQuery<T>
```

Further orders an ordered set based on an additional key if the previous keys are equal. Then.by can be linked as many times as you wish.

```typescript
var items: number[] = [2, 1, 4, 3, 6, 5];
Query.from(items).order.by(item => item % 2)
                 .then.by(item => item);
//[2, 4, 6, 1, 3, 5]
```