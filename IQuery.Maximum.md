The ```maximum``` subset selects the lowest matching values.

### Maximum

```typescript
maximum(): T
```

Returns the matching maximum of Ts, using direct comparison. This is the same as calling ```maximum.by(item => item).first()```.

```typescript
var arrays: any[] = [2, 1, 4, 3, 6, 5];
Query.from(arrays).maximum(); //6
```

### Maximum By

```typescript
maximum.by(func: IConverter<T, Key>): IQuery<T>
```

Returns all ```T```s that have the maximum value based on the value provided by the converter.


```typescript
var arrays: any[] = [2, 1, 4, 3, 6, 5];
Query.from(arrays).maximum(item => item % 2); //[1, 3, 5]
```