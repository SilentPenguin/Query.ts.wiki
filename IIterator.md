```IIterator<T>``` represents an iterable object. IQuerys are wrappers to IIterators, and the chainable api calls will return a new IQuery with a new IIterator inside it.

### Methods

| Method                   | Description                                                           |
|--------------------------|-----------------------------------------------------------------------|
|```all(): T[]```          | Returns all the items an iterator would normally return, as an array. |
|```reset(): void```       | Resets the iterator to its initial state prior to any iteration.      |
|```next(reset?: boolean): IIteratorResult<T>``` | Returns the next iteration. If reset is true, ```reset()``` will also be called prior to fetching the next item. |