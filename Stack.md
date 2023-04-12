## Classes

### `Stack(...)`

A standard last-in-first-out data structure. See [DS Stacks](https://manual.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FData_Structures%2FDS_Stacks%2FDS_Stacks.htm).

## Ported Methods

- `clear()`: See [`ds_stack_clear(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Stacks%252Fds_stack_clear.htm).
- `copy(source)`: See [`ds_stack_copy(id, source)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Stacks%252Fds_stack_copy.htm).
- `empty()`: See [`ds_stack_empty(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Stacks%252Fds_stack_empty.htm).
- `pop()`: See [`ds_stack_pop(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Stacks%252Fds_stack_top.htm).
- `push(val, ...)`: See [`ds_stack_push(id, val, ...)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Stacks%252Fds_stack_push.htm).
- `read(datastr)`: See [`ds_stack_read(id, str)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Stacks%252Fds_stack_read.htm).
- `size()`: See [`ds_stack_size(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Stacks%252Fds_stack_size.htm).
- `top()`: See [`ds_stack_top(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Stacks%252Fds_stack_top.htm).
- `write()`: SEe [`ds_stack_write(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Stacks%252Fds_stack_write.htm).

## Aliases

- `get()`: Same as `top()`.
- `peek()`: Same as `top()`.

## New Methods

- `clone()`: Return a shallow clone of the stack.
- `cloneDeep()`: Same as `clone()`, but also making deep copies of everything in the stack.
- `copyDeep(sourceStack)`: Same as `copy(sourceStack)`, but with deep copies of everything in the source.
