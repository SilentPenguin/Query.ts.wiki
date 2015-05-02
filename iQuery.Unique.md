the ```unique``` subset contains a couple of methods intended to filter out similar objects.

### Unique

```typescript
unique(): IQuery<T>
```

Ensures that every item in the array is unique. This effectively the same as calling .unique.by(item => item).

```typescript
var items: number[] = [2, 2, 4, 4, 6, 5];
Query.from(items).unique(); //[2, 4, 6, 5]
```

### Unique By

```typescript
unique.by<TKey>(func: IConverter<T, TKey>): IQuery<T>
```

Returns a query set, where only the first item to match the given key converter is included.

```typescript
var items: number[] = [2, 1, 4, 3, 6, 5];
Query.from(items).unique.by(item => item % 2); //[2, 1]
```