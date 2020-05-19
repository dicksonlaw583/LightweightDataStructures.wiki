## Classes

### `Queue(...)`

A standard first-in-first-out data structure. See [DS Queues](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20queues/index.html).

## Ported Methods

- `clear()`: See [`ds_queue_clear(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20queues/ds_queue_clear.html).
- `copy(source)`: See [`ds_queue_copy(id, source)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20queues/ds_queue_copy.html).
- `dequeue()`: See [`ds_queue_dequeue(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20queues/ds_queue_dequeue.html).
- `enqueue(val, ...)`: See [`ds_queue_enqueue(id, val, ...)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20queues/ds_queue_enqueue.html).
- `empty()`: See [`ds_queue_empty(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20queues/ds_queue_empty.html).
- `head()`: See [`ds_queue_head(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20queues/ds_queue_head.html).
- `read(datastr)`: See [`ds_queue_read(id, str)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20queues/ds_queue_read.html).
- `size()`: See [`ds_queue_size(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20queues/ds_queue_size.html).
- `tail()`: See [`ds_queue_tail(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20queues/ds_queue_tail.html).
- `write()`: SEe [`ds_queue_write(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20queues/ds_queue_write.html).

## Aliases

- `get()`: Same as `head()`.

## New Methods

- `clone()`: Return a shallow clone of the queue.
- `cloneDeep()`: Same as `clone()`, but also making deep copies of everything in the queue.
- `copyDeep(sourceQueue)`: Same as `copy(sourceQueue)`, but with deep copies of everything in the source.
