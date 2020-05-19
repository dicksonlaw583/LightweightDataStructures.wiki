## Classes

### `Heap(...)`

A data structure that stores value-priority pairs and is optimized to access entries at the minimum and maximum priorities. Comparable to [DS Priority Queues](docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20priority%20queues/index.html).

**Note**: This implementation does not place any guarantees on ordering for values of equal priority.

## Ported Methods

- `add(...)`: See [`ds_priority_add(id, val, priority)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20priority%20queues/ds_priority_add.html).
- `changePriority(...)`: See [`ds_priority_change_priority(id, val, priority)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20priority%20queues/ds_priority_change_priority.html).
- `clear()`: See [`ds_priority_clear(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20priority%20queues/ds_priority_clear.html).
- `copy(sourceHeap)`: See [`ds_priority_copy(id, source)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20priority%20queues/ds_priority_copy.html).
- `deleteMax()`: See [`ds_priority_delete_max(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20priority%20queues/ds_priority_delete_max.html).
- `deleteMin()`: See [`ds_priority_delete_min(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20priority%20queues/ds_priority_delete_min.html).
- `deleteValue()`: See [`ds_priority_delete_value(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20priority%20queues/ds_priority_delete_value.html).
- `empty()`: See [`ds_priority_empty(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20priority%20queues/ds_priority_empty.html).
- `findMax()`: See [`ds_priority_find_max(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20priority%20queues/ds_priority_find_max.html).
- `findMin()`: See [`ds_priority_find_min(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20priority%20queues/ds_priority_find_min.html).
- `findPriority(priority)`: See [`ds_priority_find_priority(id, priority)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20priority%20queues/ds_priority_find_priority.html).
- `read(datastr)`: See [`ds_priority_read(id, str)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20priority%20queues/ds_priority_read.html).
- `size()`: See [`ds_priority_size(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20priority%20queues/ds_priority_size.html).
- `write()`: See [`ds_priority_write(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20priority%20queues/ds_priority_write.html).

## Aliases

- `getMin()`: Same as `findMin()`.
- `getMax()`: Same as `findMax()`.

## New Methods

- `clone()`: Return a shallow clone of the heap.
- `cloneDeep()`: Same as `clone()`, but also making deep copies of everything in the heap.
- `copyDeep(sourceHeap)`: Same as `copy(sourceHeap)`, but with deep copies of everything in the source.
