The ```pair``` subset groups items together. Actions performed with ```pair``` are roughly equivilent to SQL's Join.

### Pair With

```typescript
pair.with<TWith>(array: TWith[]>): IQuery<IPairing<T, TWith>>
pair.with<TWith>(array: IQuery<TWith>>): IQuery<IPairing<T, TWith>>
```

Pairs each item with every other item in the set retaining the order of the source set, and the inner set for each item in the main source.

```typescript
var items: number[] = [2, 1];
var others: numbers[] = [1, 3];
Query.from(items).pair.with(others);

/*
 *    [
 *        { source: 2, target: 1 },
 *        { source: 2, target: 3 },
 *        { source: 1, target: 1 },
 *        { source: 1, target: 3 }
 *    ]
 */
```

### Pair With If

```typescript
pair.with<TWith>(array: TWith[]>).if(func: IFilter<IPairing<T, TWith>>): IQuery<IPairing<T, TWith>>
pair.with<TWith>(array: IQuery<TWith>>).if(func: IFilter<IPairing<T, TWith>>): IQuery<IPairing<T, TWith>>
```

Performs the same action as pairing, however the pair is tested using the filter before being included in the set.

```typescript
var items: number[] = [2, 1];
var others: numbers[] = [1, 3];
Query.from(items).pair.with(others).if(pair => pair.source != pair.target);

/*
 *    [
 *        { source: 2, target: 1 },
 *        { source: 2, target: 3 },
 *        { source: 1, target: 3 }
 *    ]
 */
```