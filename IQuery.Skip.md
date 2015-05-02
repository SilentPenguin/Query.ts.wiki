The ```skip``` subset includes several methods for ignoring items in a set.

### Skip

```
skip(count: number): IQuery<T>
```

skips over a given number of items, returning a query set that excludes those items.

### Skip If

```
skip.if(func: IFilter<T>): IQuery<T>
take.if.not(func: IFilter<T>): IQuery<T>
```

Excludes items that match the given filter.

### Skip If Not

```
skip.if.not(func: IFilter<T>): IQuery<T>
take.if(func: IFilter<T>): IQuery<T>
```

Excludes items that do not match the given filter.

### Skip While

```
skip.while(func: IFilter<T>): IQuery<T>
skip.until.not(func: IFilter<T>): IQuery<T>
```

Excludes items from the given query set while the given filter is met.

### Skip Until

```
skip.until(func: IFilter<T>): IQuery<T>
skip.while.not(func: IFilter<T>): IQuery<T>
```

Excludes items from the given query set until the given filter is met.