## Classes

### `Queue(...)`

A standard first-in-first-out data structure. See [DS Queues](https://manual.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FData_Structures%2FDS_Queues%2FDS_Queues.htm).

## Ported Methods

- `clear()`: See [`ds_queue_clear(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Queues%252Fds_queue_clear.htm).
- `copy(source)`: See [`ds_queue_copy(id, source)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Queues%252Fds_queue_copy.htm).
- `dequeue()`: See [`ds_queue_dequeue(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Queues%252Fds_queue_dequeue.htm).
- `enqueue(val, ...)`: See [`ds_queue_enqueue(id, val, ...)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Queues%252Fds_queue_enqueue.htm).
- `empty()`: See [`ds_queue_empty(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Queues%252Fds_queue_empty.htm).
- `head()`: See [`ds_queue_head(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Queues%252Fds_queue_head.htm).
- `read(datastr)`: See [`ds_queue_read(id, str)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Queues%252Fds_queue_read.htm).
- `size()`: See [`ds_queue_size(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Queues%252Fds_queue_size.htm).
- `tail()`: See [`ds_queue_tail(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Queues%252Fds_queue_tail.htm).
- `write()`: SEe [`ds_queue_write(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Queues%252Fds_queue_write.htm).

## Aliases

- `get()`: Same as `head()`.

## New Methods

- `clone()`: Return a shallow clone of the queue.
- `cloneDeep()`: Same as `clone()`, but also making deep copies of everything in the queue.
- `copyDeep(sourceQueue)`: Same as `copy(sourceQueue)`, but with deep copies of everything in the source.
