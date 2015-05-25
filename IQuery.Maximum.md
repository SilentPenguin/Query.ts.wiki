The ```maximum``` subset selects the lowest matching values.

Note that ```maximum``` returns an ```IQuery<T>```, not a ```T``` as some might expect. This allows you to continue querying about the maximum results, since there may be more than one.

### Maximum

```typescript
maximum(): IQuery<T>
```

Returns the matching maximum of Ts, using direct comparison. This is the same as calling ```maximum.by(item => item)```.

```typescript
var items: any[] = [2, 1, 4, 3, 4, 4];
Query.from(items).maximum(); //[4, 4, 4]
Query.from(items).maximum().count(); //3
```

### Maximum By

```typescript
maximum.by(func: IConverter<T, TKey>): IQuery<T>
```

Returns all ```T```s that have the maximum value based on the value provided by the converter.


```typescript
var items: any[] = [2, 1, 4, 3, 6, 5];
Query.from(items).maximum.by(item => item % 2); //[1, 3, 5]
```