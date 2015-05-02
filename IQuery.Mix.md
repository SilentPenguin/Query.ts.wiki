### Mix

```typescript
mix.with(array: T[]): IQuery<T>
mix.with(array: IQuery<T>>): IQuery<T>
```

The results of the provided array will be returned appended to the source array.

```typescript
var array: any[] = [2, 1, 4, 3, 6, 5];
var other: any[] = [8, 7, 10, 9, 12, 11];
Query.from(array).mix.with(other);
//[2, 1, 4, 3, 6, 5, 8, 7, 10, 9, 12, 11]
```