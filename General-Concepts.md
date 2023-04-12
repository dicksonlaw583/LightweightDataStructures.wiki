## General Concepts

This library provides struct-and-array-based "lightweight" implementations for these built-in data structures:

- `Grid()` (for [DS Grids](https://manual.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FData_Structures%2FDS_Grids%2FDS_Grids.htm))
- `Heap()` (for [DS Priority Queues](https://manual.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FData_Structures%2FDS_Priority_Queues%2FDS_Priority_Queues.htm))
- `List()` (for [DS Lists](https://manual.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FData_Structures%2FDS_Lists%2FDS_Lists.htm))
- `Map()` (for [DS Maps](https://manual.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FData_Structures%2FDS_Maps%2FDS_Maps.htm))
- `Queue()` (for [DS Queues](https://manual.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FData_Structures%2FDS_Queues%2FDS_Queues.htm))
- `Stack()` (for [DS Stacks](https://manual.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FData_Structures%2FDS_Stacks%2FDS_Stacks.htm))

### Creating Lightweight Data Structures

Data structures built into GameMaker Studio 2 are created using `ds_*_create()` functions and return numeric handles. In contrast, the lightweight replacements in this library are created using the `new` operator, and they return live structs representing your data.
```
theStack = new Stack();
```

You are also allowed to specify entries out of the box in the constructor, which can help save extra lines setting up the data structure.
```
theList = new List("hello", "world")
```

All lightweight data structures are implemented as typed `struct`s, and have true types detectable by `instanceof()`.
```
theList = new List("foo", "bar");
show_message(typeof(theList)); //struct
show_message(instanceof(theList)); //List
```

### Destroying Data Structures

Data structures built into GameMaker Studio 2 need to be manually destroyed with `ds_*_destroy(id)` functions. But the lightweight replacements in this library are based on structs and arrays, so the cleanup can be left to the garbage collector. You may use the `delete` operator to force a cleanup, but it is no longer mandatory.

```
theStack = new Stack("foo", "bar", "qux");

...

delete theStack; //optional
```

### Using Lightweight Data Structures

This library is designed so that the lightweight replacements can be used the same way the built-in `ds_*` equivalents are, just without the manual destroys. Unless otherwise specified, all data structure functions built into GameMaker Studio 2 have equivalent methods with the same arguments and return values in this library, under this scheme:

1. Remove the `ds_<type>_` prefix at the beginning of the function name
2. camelCase the rest of the function name, and replace `delete` with `remove`.
3. Remove the first `id` argument and replace with a method call

Here are some examples of analogous calls:

| `ds_*()` Data Structures | Lightweight Data Structures |
| :-- | :-- |
| `ds_list_clear(listId)` | `list.clear()` |
| `ds_stack_pop(stackId)` | `stack.pop()` |
| `ds_priority_find_value(pqId, "foo")` | `heap.findValue("foo")` |
| `ds_queue_enqueue(queueId, 1, 2, 3)` | `queue.enqueue(1, 2, 3)` |
| `ds_map_delete(mapId, "foo")` | `map.remove("foo")` |
