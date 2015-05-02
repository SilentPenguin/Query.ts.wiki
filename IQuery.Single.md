### Single

```typescript
single(): T
```

Returns a single value if the set contains only one item, otherwise returns null.

```typescript
var items: number[] = [2, 1, 4, 3, 6, 5];
Query.from(items).take.if(item => item == 4).single(); //4
Query.from(items).single(); //null
```
