The ```skip``` subset includes several methods for ignoring items in a set. These methods acts as the counterpart of ```take```.

### Skip

```typescript
skip(count: number): IQuery<T>
```

skips over a given number of items, returning a query set that excludes those items.

```typescript
var items: number[] = [2, 1, 4, 3, 6, 5];
Query.from(items).skip(3); //[3, 6, 5]
```

### Skip If

```typescript
skip.if(func: IFilter<T>): IQuery<T>
```

Excludes items that match the given filter.

```typescript
var items: number[] = [2, 1, 4, 3, 6, 5];
Query.from(items).skip.if(item => item < 4); //[4, 6, 5]
```

### Skip If Not

```typescript
skip.if.not(func: IFilter<T>): IQuery<T>
take.if(func: IFilter<T>): IQuery<T>
```

Excludes items that do not match the given filter.

```typescript
var items: number[] = [2, 1, 4, 3, 6, 5];
Query.from(items).skip.if.not(item => item < 4); //[2, 1, 3]
```

### Skip While

```typescript
skip.while(func: IFilter<T>): IQuery<T>
skip.until.not(func: IFilter<T>): IQuery<T>
```

Excludes items from the given query set while the given filter is met.

```typescript
var items: number[] = [2, 1, 4, 3, 6, 5];
Query.from(items).skip.while(item => item < 4); //[4, 3, 6, 5]
```

### Skip Until

```typescript
skip.until(func: IFilter<T>): IQuery<T>
skip.while.not(func: IFilter<T>): IQuery<T>
```

Excludes items from the given query set until the given filter is met.

```typescript
var items: number[] = [2, 1, 4, 3, 6, 5];
Query.from(items).skip.until(item => item >= 4); //[4, 3, 6, 5]
```