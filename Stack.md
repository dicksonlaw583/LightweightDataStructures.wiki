## Classes

### `Stack(...)`

A standard last-in-first-out data structure. See [DS Stacks](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20stacks/index.html).

## Ported Methods

- `clear()`: See [`ds_stack_clear(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20stacks/ds_stack_clear.html).
- `copy(source)`: See [`ds_stack_copy(id, source)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20stacks/ds_stack_copy.html).
- `empty()`: See [`ds_stack_empty(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20stacks/ds_stack_empty.html).
- `pop()`: See [`ds_stack_pop(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20stacks/ds_stack_top.html).
- `push(val, ...)`: See [`ds_stack_push(id, val, ...)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20stacks/ds_stack_push.html).
- `read(datastr)`: See [`ds_stack_read(id, str)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20stacks/ds_stack_read.html).
- `size()`: See [`ds_stack_size(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20stacks/ds_stack_size.html).
- `top()`: See [`ds_stack_top(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20stacks/ds_stack_top.html).
- `write()`: SEe [`ds_stack_write(id)`](http://docs2.yoyogames.com/source/_build/3_scripting/4_gml_reference/data_structures/ds%20stacks/ds_stack_write.html).

## Aliases

- `get()`: Same as `top()`.
- `peek()`: Same as `top()`.

## New Methods

- `clone()`: Return a shallow clone of the stack.
- `cloneDeep()`: Same as `clone()`, but also making deep copies of everything in the stack.
- `copyDeep(sourceStack)`: Same as `copy(sourceStack)`, but with deep copies of everything in the source.
