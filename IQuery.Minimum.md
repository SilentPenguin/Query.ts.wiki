The ```minimum``` subset selects the lowest matching values.

### Minimum

```typescript
minimum(): T
```

Returns the matching minimum of Ts, using direct comparison. This is the same as calling ```minimum.by(item => item).first()```.

```typescript
var arrays: any[] = [2, 1, 4, 3, 6, 5];
Query.from(arrays).minimum(); //1
```

### Minimum By

```typescript
minimum.by(func: IConverter<T, Key>): IQuery<T>
```

Returns all ```T```s that have the minimum value based on the value provided by the converter.


```typescript
var arrays: any[] = [2, 1, 4, 3, 6, 5];
Query.from(arrays).minimum(item => item % 2); //[2, 4, 6]
```