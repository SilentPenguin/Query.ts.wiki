```IQuery<T>``` is the lifeblood of the library, and is returned by most method chains, allowing you to query while you query. Each ```IQuery<T>``` hides behind it a chain of iterators, with the evaluation of each iterator is only resolved when necessary.

| Action  | Description |
|---------|-------------|
| all     | Tests if all the items in an array match a given conditional. |
| any     | Tests for any objects that meet a condition. |
| [as] (./IQuery.As) | Converts from one type to another. |
| [count] (./IQuery.Count) |Returns the number of items in the query set. |
| [first] (./IQuery.First)  |Returns the first element in the query set. |
| [flatten] (./IQuery.Flatten) | Flattens selected sets into a single set. |
| [group] (./IQuery.Group)   | Groups items of an IQuery into an IGrouping. |
| [last] (./IQuery.Last)    | Counterpart to first, returing the last item in a query set. |
| [maximum] (./IQuery.Maximum) | Returns the matching maximum. |
| [minimum] (./IQuery.Minimum) | Returns the matching minimum. |
| [mix] (./IQuery.Mix)     | combines two sets. |
| only    | checks that there is only one item in the set. |
| [order] (./IQuery.Order)   | Orders a query set. |
| [pair] (./IQuery.Pair)    | Pairs each items in one set with items in another other set. |
| [reverse] (./IQuery.Reverse) | Reverses the order of items in the set. |
| [single] (./IQuery.Single)  | Returns a single value if the set contains only one item. |
| [skip] (./IQuery.Skip)    | skips over items, returning a query set that excludes those items. |
| [take] (./IQuery.Take)    | Includes a given number of items, returning a query set that contains only those items. |
| [unique] (./IQuery.Unique)  | Ensures that every item in the array is unique. |
| [zip] (./IQuery.Zip) | returns a set where each item from the original set has been paired with a corresponding item in the provided set. |