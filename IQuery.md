```IQuery<T>``` is the lifeblood of the library, and is returned by most method chains, allowing you to query while you query. Each ```IQuery<T>``` hides behind it a chain of iterators, with the evaluation of each iterator is only resolved when necessary.

| Action  | Description |
|---------|-------------|
| all     | Tests if all the items in an array match a given conditional. |
| any     | Tests for any objects that meet a condition. |
| as      | Converts from one type to another. |
| count   |Returns the number of items in the query set. |
| first   |Returns the first element in the query set. |
| flatten | Flattens selected sets into a single set. |
| group   | Groups items of an IQuery into an IGrouping. |
| last    | Counterpart to first, returing the last item in a query set. |
| maximum | Returns the matching maximum. |
| minimum | Returns the matching minimum. |
| mix     | combines two sets. |
| only    | checks that there is only one item in the set. |
| order   | Orders a query set. |
| pair    | Pairs each items in one set with items in another other set. |
| reverse | Reverses the order of items in the set. |
| single  | Returns a single value if the set contains only one item. |
| skip    | skips over items, returning a query set that excludes those items. |
| take    | Includes a given number of items, returning a query set that contains only those items. |
| unique  | Ensures that every item in the array is unique. |
| [zip] (./IQuery.Zip) | returns a set where each item from the original set has been paired with a corresponding item in the provided set. |