the ```unique``` subset contains a couple of methods intended to filter out similar objects.

### Unique

```typescript
unique(): IQuery<T>
```

Ensures that every item in the array is unique. This effectively the same as calling .unique.by(item => item).

### Unique By

```typescript
unique.by<TKey>(func: IConverter<T, TKey>): IQuery<T>
```

Returns a query set, where only the first item to match the given key converter is included.