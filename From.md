# From

```Query.from<T>(array: T[]) : IQuery<T>```

From is the only function exposed in the Query module, this function is the hook in for the library, and it converts an array you provide it into a query, which then contains all the querying methods for you to access. Typically, it's usage would look like:
```typescript
var array: bool[] = [false, true, true, false];
Query.from(array);
```