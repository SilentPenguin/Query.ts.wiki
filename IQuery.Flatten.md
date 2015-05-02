### Flatten

```typescript
flatten<TOut>(func?: IConverter<T, TOut[]>): IQuery<TOut>
flatten<TOut>(func?: IConverter<T, IQuery<TOut>): IQuery<TOut>
```

For each item in the result returned by the converter, the result is flattened into the new result set, if a result is empty, a result is not included.

```typescript
var arrays: any[] = [{items: [2, 1]}, {items: [4, 3]}, {items: [6, 5]}];
Query.from(arrays).flatten(array => array.items); //[2, 1, 4, 3, 6, 5]
```

If a converter is not provided, each item is used instead.

```typescript
var arrays: any[] = [[2, 1], [4, 3], [], [6, 5]];
Query.from(arrays).flatten(); //[2, 1, 4, 3, 6, 5]
```