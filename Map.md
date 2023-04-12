## Classes

### `Map(...)`

A data structure that stores string-value pairs. Equivalent to [DS Maps](https://manual.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FData_Structures%2FDS_Maps%2FDS_Maps.htm).

### `MapIterator(map)`

An iterator class designed to efficiently loop through the map in linear time. It stores its current key in `key` and current value in `value`.

- `hasNext()`: Return whether there are more values to iterate.
- `next()`: Iterate to the next value.
- `remove()`: Remove the current value from the map.
- `set(val)`: Set the current value in the map to the given value.

A `for` loop using `MapIterator` takes this form:
```
for (var i = map.iterator(); i.hasNext(); i.next()) {
	/* Use i.key and i.value here */
}
```

## Ported Methods

- `add(key, val)`: See [`ds_map_add(id, key, val)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Maps%252Fds_map_add.htm).
- `clear()`: See [`ds_map_clear(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Maps%252Fds_map_clear.htm).
- `copy(sourceMap)`: See [`ds_map_copy(id, source)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Maps%252Fds_map_copy.htm).
- `empty()`: See [`ds_map_empty(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Maps%252Fds_map_empty.htm).
- `exists(key)`: See [`ds_map_exists(id, key)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Maps%252Fds_map_exists.htm).
- `findFirst()`: See [`ds_map_find_first(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Maps%252Fds_map_find_first.htm).
- `findLast()`: See [`ds_map_find_last(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Maps%252Fds_map_find_last.htm).
- `findNext(key)`: See [`ds_map_find_next(id, key)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Maps%252Fds_map_find_next.htm).
- `findPrevious(key)`: See [`ds_map_find_previous(id, key)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Maps%252Fds_map_find_previous.htm).
- `findValue(key)`: See [`ds_map_find_value(id, key)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Maps%252Fds_map_find_value.htm).
- `read(datastr)`: See [`ds_map_read(id, str)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Maps%252Fds_map_read.htm).
- `remove(key)`: See [`ds_map_delete(id, key)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Maps%252Fds_map_delete.htm).
- `replace(key, val)`: See [`ds_map_replace(id, key, val)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Maps%252Fds_map_replace.htm).
- `set(key, val)`: See [`ds_map_set(id, key, val)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Maps%252Fds_map_set.htm).
- `size()`: See [`ds_map_size(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Maps%252Fds_map_size.htm).
- `write()`: See [`ds_map_write(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Maps%252Fds_map_write.htm).

## Aliases

- `get(key)`: Same as `findValue(key)`.

## New Methods

- `clone()`: Return a shallow clone of the map.
- `cloneDeep()`: Same as `clone()`, but also making deep copies of everything in the map.
- `copyDeep(sourceMap)`: Same as `copy(sourceMap)`, but with deep copies of everything in the source.
- `forEach(func)`: Call the method or script `func` for each value in the map. On each iteration, it will be passed the current value followed by the current key.
- `iterator()`: Return a new `MapIterator` set to track this map.
- `keys()`: Return an array of all key strings in the map.
- `mapEach(func)`: Set each value `v` in the map to `func(v)`. If `func` throws `undefined`, the value is removed from the map.
