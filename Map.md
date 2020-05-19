## Classes

### `Map(...)`

A data structure that stores string-value pairs. Equivalent to [DS Maps](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/index.html).

## Ported Methods

- `add(key, val)`: See [`ds_map_add(id, key, val)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/ds_map_add.html).
- `clear()`: See [`ds_map_clear(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/ds_map_clear.html).
- `copy(sourceMap)`: See [`ds_map_copy(id, source)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/ds_map_copy.html).
- `empty()`: See [`ds_map_empty(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/ds_map_empty.html).
- `exists(key)`: See [`ds_map_exists(id, key)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/ds_map_exists.html).
- `findFirst()`: See [`ds_map_find_first(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/ds_map_find_first.html).
- `findLast()`: See [`ds_map_find_last(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/ds_map_find_last.html).
- `findNext(key)`: See [`ds_map_find_next(id, key)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/ds_map_find_next.html).
- `findPrevious(key)`: See [`ds_map_find_previous(id, key)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/ds_map_find_previous.html).
- `findValue(key)`: See [`ds_map_find_value(id, key)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/ds_map_find_value.html).
- `read(datastr)`: See [`ds_map_read(id, str)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/ds_map_read.html).
- `remove(key)`: See [`ds_map_delete(id, key)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/ds_map_delete.html).
- `replace(key, val)`: See [`ds_map_replace(id, key, val)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/ds_map_replace.html).
- `set(key, val)`: See [`ds_map_set(id, key, val)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/ds_map_set.html).
- `size()`: See [`ds_map_size(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/ds_map_size.html).
- `write()`: See [`ds_map_write(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/ds_map_write.html).

## Aliases

- `get(key)`: Same as `findValue(key)`.

## New Methods

- `clone()`: Return a shallow clone of the map.
- `cloneDeep()`: Same as `clone()`, but also making deep copies of everything in the map.
- `copyDeep(sourceMap)`: Same as `copy(sourceMap)`, but with deep copies of everything in the source.
- `keys()`: Return an array of all key strings in the map.
