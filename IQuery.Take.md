The ```take``` subset includes several methods for including only specific items in a set. These methods acts as the counterpart of ```skip```.

### Take

```typescript
take(count: number): IQuery<T>
```

Includes a given number of items, returning a query set that contains only those items.

```typescript
var items: number[] = [2, 1, 4, 3, 6, 5];
Query.from(items).take(3); //[2, 1, 4]
```

### Take If

```typescript
take.if(func: IFilter<T>): IQuery<T>
```

Includes items that match the given filter, excluding any that do not.

```typescript
var items: number[] = [2, 1, 4, 3, 6, 5];
Query.from(items).take.if(item => item < 4); //[2, 1, 3]
```

### Take If Not

```typescript
take.if.not(func: IFilter<T>): IQuery<T>
skip.if(func: IFilter<T>): IQuery<T>
```

Includes items that do not match the given filter.

```typescript
var items: number[] = [2, 1, 4, 3, 6, 5];
Query.from(items).take.if.not(item => item < 4); //[4, 6, 5]
```

### Take While

```typescript
take.while(func: IFilter<T>): IQuery<T>
take.until.not(func: IFilter<T>): IQuery<T>
```

Includes items from the given query set while the given filter is met.

```typescript
var items: number[] = [2, 1, 4, 3, 6, 5];
Query.from(items).take.while(item => item < 4); //[2, 1]
```

### Take Until

```typescript
take.until(func: IFilter<T>): IQuery<T>
take.while.not(func: IFilter<T>): IQuery<T>
```

Includes items from the given query set until the given filter is met.

```typescript
var items: number[] = [2, 1, 4, 3, 6, 5];
Query.from(items).take.until(item => item > 5); //[2, 1, 4, 3]
```