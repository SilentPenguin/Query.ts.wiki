### Last

```typescript
last<TKey>(): T
```

Returns the last item in a query set.

```typescript
var items: any[] = [2, 1, 4, 3, 6, 5];
Query.from(items).last(); //5
```