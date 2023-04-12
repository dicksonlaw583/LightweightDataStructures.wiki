## Classes

### `Heap(...)`

A data structure that stores value-priority pairs and is optimized to access entries at the minimum and maximum priorities. Comparable to [DS Priority Queues](https://manual.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FData_Structures%2FDS_Priority_Queues%2FDS_Priority_Queues.htm).

**Note**: This implementation does not place any guarantees on ordering for values of equal priority.

## Ported Methods

- `add(...)`: See [`ds_priority_add(id, val, priority)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Priority_Queues%252Fds_priority_add.htm).
- `changePriority(...)`: See [`ds_priority_change_priority(id, val, priority)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Priority_Queues%252Fds_priority_change_priority.htm).
- `clear()`: See [`ds_priority_clear(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Priority_Queues%252Fds_priority_clear.htm).
- `copy(sourceHeap)`: See [`ds_priority_copy(id, source)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Priority_Queues%252Fds_priority_copy.htm).
- `deleteMax()`: See [`ds_priority_delete_max(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Priority_Queues%252Fds_priority_delete_max.htm).
- `deleteMin()`: See [`ds_priority_delete_min(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Priority_Queues%252Fds_priority_delete_min.htm).
- `deleteValue()`: See [`ds_priority_delete_value(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Priority_Queues%252Fds_priority_delete_value.htm).
- `empty()`: See [`ds_priority_empty(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Priority_Queues%252Fds_priority_empty.htm).
- `findMax()`: See [`ds_priority_find_max(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Priority_Queues%252Fds_priority_find_max.htm).
- `findMin()`: See [`ds_priority_find_min(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Priority_Queues%252Fds_priority_find_min.htm).
- `findPriority(priority)`: See [`ds_priority_find_priority(id, priority)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Priority_Queues%252Fds_priority_find_priority.htm).
- `read(datastr)`: See [`ds_priority_read(id, str)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Priority_Queues%252Fds_priority_read.htm).
- `size()`: See [`ds_priority_size(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Priority_Queues%252Fds_priority_size.htm).
- `write()`: See [`ds_priority_write(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Priority_Queues%252Fds_priority_write.htm).

## Aliases

- `getMin()`: Same as `findMin()`.
- `getMax()`: Same as `findMax()`.

## New Methods

- `clone()`: Return a shallow clone of the heap.
- `cloneDeep()`: Same as `clone()`, but also making deep copies of everything in the heap.
- `copyDeep(sourceHeap)`: Same as `copy(sourceHeap)`, but with deep copies of everything in the source.
