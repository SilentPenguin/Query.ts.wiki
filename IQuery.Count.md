###Count

```count(): number```

Returns the number of items matched in the query set.

```typescript
var items: number[] = [2, 1, 4, 3, 6, 5];
Query.from(items).count(); //6
```