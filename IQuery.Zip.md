### Zip With

```typescript
zip.with<TWith>(array: TWith[]): IQuery<IPairing<T, TWith>>
zip.with<TWith>(array: IQuery<TWith>): IQuery<IPairing<T, TWith>>
```

returns a set where each item from the original set has been included with the corresponding item in the provided set. This continues either set is empty, and then the remaining items on the counterpart set are discarded.

```typescript
var items: number[] = [2, 1];
var other: number[] = [4, 3];
Query.from(items).zip.with(other);

/*
 *    [
 *        { source: 2, target: 4 },
 *        { source: 1, target: 3 }
 *    ]
 */
```