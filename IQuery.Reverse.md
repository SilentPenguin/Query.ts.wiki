### Reverse

```typescript
reverse(): IQuery<T>
```

The items from the set are returned in reverse order.

```typescript
var items: number[] = [2, 1, 4, 3, 6, 5];
Query.from(items).reverse(); //[5, 6, 3, 4, 1, 2]
```