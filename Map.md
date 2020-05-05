## Classes

### `Map(...)`

A data structure that stores string-value pairs. Equivalent to [DS Maps](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/index.html).

## Ported Methods

- `add(key, val)`: Same as [`ds_map_add(id, key, val)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/ds_map_add.html).
- `clear()`: Same as [`ds_map_clear(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/ds_map_clear.html).
- `empty()`: Same as [`ds_map_empty(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/ds_map_empty.html).
- `exists(key)`: Same as [`ds_map_exists(id, key)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/ds_map_exists.html).
- `findFirst()`: Same as [`ds_map_find_first(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/ds_map_find_first.html).
- `findLast()`: Same as [`ds_map_find_last(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/ds_map_find_last.html).
- `findNext(key)`: Same as [`ds_map_find_next(id, key)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/ds_map_find_next.html).
- `findPrevious(key)`: Same as [`ds_map_find_previous(id, key)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/ds_map_find_previous.html).
- `findValue(key)`: Same as [`ds_map_find_value(id, key)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/ds_map_find_value.html).
- `remove(key)`: Same as [`ds_map_delete(id, key)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/ds_map_delete.html).
- `replace(key, val)`: Same as [`ds_map_replace(id, key, val)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/ds_map_replace.html).
- `set(key, val)`: Same as [`ds_map_set(id, key, val)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/ds_map_set.html).
- `size()`: Same as [`ds_map_size(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20maps/ds_map_size.html).

## Aliases

- `get(key)`: Same as `findValue(key)`.

## New Methods

- `keys()`: Return an array of all key strings in the map.
