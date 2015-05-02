The ```has``` subset allows certain boolean tests to be performed on a query.

## Has All

```typescript
has.all(func: IFilter<T>): boolean
```

Checks that all items in the query set match a condition.

```typescript
var items: any[] = [2, 1, 4, 3, 6, 5];
Query.from(items).has.all(item => item > 0); //true
Query.from(items).has.all(item => item > 2); //false
```

## Has Any

```typescript
has.any(func?: IFilter<T>): boolean
```

Checks that any items in the query set match a condition. If no filter is provided, the query will be checked to see if it is not empty.

```typescript
var items: any[] = [2, 1, 4, 3, 6, 5];
Query.from(items).has.any(item => item == 3); //true
Query.from(items).has.any(item => item == 0); //false
```

## Has Only

```typescript
has.only(func?: IFilter<T>): boolean
```

Checks that the query set contains only one item that matches the condition. If no filter is given, the query must contain only one item.

```typescript
var items: any[] = [1, 1, 3, 2, 5, 4];
Query.from(items).has.only(item => item == 2); //true
Query.from(items).has.only(item => item == 1); //false
Query.from(items).has.only(item => item == 0); //false
```