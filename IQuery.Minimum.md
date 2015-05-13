The ```minimum``` subset selects the lowest matching values.

Note that ```minimum``` returns an ```IQuery<T>```, not a ```T``` as some might expect. This allows you to continue querying about the ```minimum``` results, since there may be more than one.

### Minimum

```typescript
minimum(): IQuery<T>
```

Returns the matching minimum of Ts, using direct comparison. This is the same as calling ```minimum.by(item => item).first()```.

```typescript
var items: any[] = [1, 1, 3, 5, 2, 4];
Query.from(items).minimum(); //[1, 1]
Query.from(items).minimum().count(); //2
```

### Minimum By

```typescript
minimum.by(func: IConverter<T, Key>): IQuery<T>
```

Returns all ```T```s that have the minimum value based on the value provided by the converter.


```typescript
var items: any[] = [2, 1, 4, 3, 6, 5];
Query.from(items).minimum.by(item => item % 2); //[2, 4, 6]
```