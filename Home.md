## Using Query.ts

### Including

To access Query.ts, you just need to include [Query.ts](/SilentPenguin/Query.ts/blob/master/Query.ts/Query.ts) somewhere into your project.

Then you can easily import it into your typescript code as required, and reference it in your pages in the normal way.

### Getting Started

Query.ts is primarily accessed using the [```from```](./From) function, exported in the Query namespace. This function will accept an array, and then return an [```IQuery```](./IQuery) as a result.

```typescript
var items: number[] : [1, 2, 3, 4, 5, 6];
var query: IQuery<number> = Query.from(items);
```

The ```IQuery``` interface then reveals all the methods that can be called. Once you have that object, you can then begin querying.

```typescript
var items: number[] : [1, 2, 3, 4, 5, 6];
var result: number[] = Query.from(items)
                            .skip.if(item => item < 4)
                            .reverse()
                            .as.array();
```

To see a list of all the query methods, please refer to the sidebar or [```IQuery```](./IQuery). Not all methods return an ```IQuery<T>```, but instead evaluate the query for a single value.

Once you are happy with your query, you can call [```IQuery<T>.as.array(): T[]```](./IQuery.As) to convert your object back into an array.

Throughout the documentation, examples are given for functions, and the result of a query is shown as an array.

## How Query.ts Works

Query.ts uses several principles to achieve it's results. 

### IQuery

```IQuery<T>``` wraps an ```IIterator<T>```. This ```IIterator<T>``` represents the end of a chain of iterators, which begins with an iterator that contains your source array.

When a query call is made a new ```IIterator<T>``` is created with the chain iterator taken from the current ```IQuery<T>```. The new iterator is then wrapped up into a new ```IQuery<T>``` and returned.

### Iterators

Each iterator then returns its own result, and the final iterator then outputs the query result. This means that you could chain your iterators indefinitely, if you were insane. It also means that most iterators are lazy, only evaluating when a value is required. The exceptions to that rule are [```reverse```](./IQuery.Reverse) and [```order```](./IQuery.Order), which cannot be incrementally evaluated.

Query.ts iterators comply with the upcoming standard for iterators in ES6. Any runtime errors will be thrown at the location of iteration, rather than at query location. Calling ```IQuery<T>.as.array()``` will force the entire query to be iterated. As a result, you may wish to use ```IQuery<T>.as.array()``` rather than the iterator interface to ensure that edge cases do not creep into your code.