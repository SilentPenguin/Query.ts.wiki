```typescript
IPairing<T, TWith>
IZipping<T, TWith>
```

```IPairing<T, TWith>``` and ```IZipping<T, TWith> are interfaces returned by ```pair.with``` and ```zip.with``` that allow the items of two arrays to be combined together into one array.

### Properties
| Property           | Description                                         |
|--------------------|-----------------------------------------------------|
|```source: T```     | An item from the base array for this pairing.       |
|```target: TWith``` | An item from the corresponding array for this pair. |

### Example

```typescript
var items: number[] = [2, 1];
var others: numbers[] = [1, 3];
Query.from(items).pair.with(others).if(pair => pair.source != pair.target)
                 .as(pair => pair.target); //[1, 3, 3]
```
