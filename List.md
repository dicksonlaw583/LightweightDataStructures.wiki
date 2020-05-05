## Classes

### `List(...)`

A data structure that stores entries sequentially and dynamically adjusts its size. Equivalent to [DS Lists](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20lists/index.html).

## Ported Methods

- `add(...)`: See [`ds_list_add(id, val, ...)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20lists/ds_list_add.html).
- `clear()`: See[`ds_list_clear(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20lists/ds_list_clear.html).
- `empty()`: See [`ds_list_empty(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20lists/ds_list_empty.html).
- `findIndex(val)`: See [`ds_list_find_index(id, val)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20lists/ds_list_find_index.html).
- `findValue(pos)`: See [`ds_list_find_value(id, pos)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20lists/ds_list_find_value.html).
- `insert(pos, val)`: See [`ds_list_insert(id, pos, val)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20lists/ds_list_insert.html).
- `remove(pos)`: See [`ds_list_delete(id, pos)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20lists/ds_list_delete.html).
- `replace(pos, val)`: See [`ds_list_replace(id, pos, val)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20lists/ds_list_replace.html).
- `set(pos, val)`: See [`ds_list_set(id, pos, val)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20lists/ds_list_set.html).
- `shuffle()`: See [`ds_list_shuffle(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20lists/ds_list_shuffle.html).
- `sort([ascend], [keyer], [comparer])`: See [`ds_list_sort(id, ascend)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20lists/ds_list_sort.html). *Special: You can optionally specify a `keyer` method taking a value and returning the value in it to compare, and a `comparer` method taking two values `a` and `b` and returning true if `a > b`.*
- `size()`: See [`ds_list_size(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20lists/ds_list_size.html).

## Aliases

- `get(pos)`: Same as `findValue(pos)`

## New Methods

- `toArray()`: Return the list's contents in array form. *Note that this is a shallow conversion --- other lists nested inside will remain as lists in the returned array.*
