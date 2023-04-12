## Classes

### `Grid(width, height, ...)`

A data structure that stores entries in a compact unit of set width and height, and allows access by x-y coordinates. Equivalent to [DS Grids](https://manual.yoyogames.com/#t=GameMaker_Language%2FGML_Reference%2FData_Structures%2FDS_Grids%2FDS_Grids.htm).

### `GridDiskIterator(grid, xm, ym, r)`

An iterator class designed to efficiently loop through the given disk region of the grid in linear time, skippping any points past the boundaries of the grid. It stores its current grid position in `x` and `y`, and its current value in `value`.

- `hasNext()`: Return whether there are more values to iterate.
- `next()`: Iterate to the next value.
- `set(val)`: Set the current value in the grid to the given value.

### `GridRegionIterator(grid, x1, y1, x2, y2)`

An iterator class designed to efficiently loop through the given rectangular region of the grid in linear time, skipping any points past the boundaries of the grid. It stores its current grid position in `x` and `y`, and its current value in `value`.

- `hasNext()`: Return whether there are more values to iterate.
- `next()`: Iterate to the next value.
- `set(val)`: Set the current value in the grid to the given value.

## Ported Methods

- `add(x, y, val)`: See [`ds_grid_add(id, x, y, val)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_add.htm).
- `addDisk(xm, ym, r, val)`: See [`ds_grid_add_disk(id, xm, ym, r, val)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_add_disk.htm).
- `addGridRegion(sourceGrid, x1, y1, x2, y2, xpos, ypos)`: See [`ds_grid_add_grid_region(index, source, x1, y1, x2, y2, xpos, ypos);`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_add_grid_region.htm).
- `addRegion(x1, y1, x2, y2, val)`: See [`ds_grid_add_region(id, x1, y1, x2, y2, val)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_add_region.htm).
- `clear()`: See [`ds_grid_clear(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_clear.htm).
- `copy(sourceGrid)`: See [`ds_grid_copy(id, source)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_copy.htm).
- `get(x, y)`: See [`ds_grid_get(id, x, y)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_get.htm).
- `getDiskMax(xm, ym, r)`: See [`ds_grid_get_disk_max(id, xm, ym, r)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_get_disk_max.htm).
- `getDiskMean(xm, ym, r)`: See [`ds_grid_get_disk_mean(id, xm, ym, r)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_get_disk_mean.htm).
- `getDiskMin(xm, ym, r)`: See [`ds_grid_get_disk_min(id, xm, ym, r)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_get_disk_min.htm).
- `getDiskSum(xm, ym, r)`: See [`ds_grid_get_disk_sum(id, xm, ym, r)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_get_disk_sum.htm).
- `getMax(x1, y1, x2, y2)`: See [`ds_grid_get_max(id, x1, y1, x2, y2)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_get_max.htm).
- `getMean(x1, y1, x2, y2)`: See [`ds_grid_get_mean(id, x1, y1, x2, y2)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_get_mean.htm).
- `getMin(x1, y1, x2, y2)`: See [`ds_grid_get_min(id, x1, y1, x2, y2)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_get_min.htm).
- `getSum(x1, y1, x2, y2)`: See [`ds_grid_get_sum(id, x1, y1, x2, y2)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_get_sum.htm).
- `height()`: See [`ds_grid_height(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_height.htm).
- `multiply(x, y, val)`: See [`ds_grid_multiply(id, x, y, val)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_multiply.htm).
- `multiplyDisk(xm, ym, r, val)`: See [`ds_grid_multiply_disk(id, xm, ym, r, val)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_multiply_disk.htm).
- `multiplyGridRegion(sourceGrid, x1, y1, x2, y2)`: See [`ds_grid_multiply_grid_region(index, source, x1, y1, x2, y2, xpos, ypos);`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_multiply_grid_region.htm).
- `multiplyRegion(x1, y1, x2, y2, val)`: See [`ds_grid_multiply_region(id, x1, y1, x2, y2, val)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_multiply_region.htm).
- `read(datastr)`: See [`ds_grid_read(id, string)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_read.htm).
- `resize(w, h)`: See [`ds_grid_resize(id, w, h)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_resize.htm).
- `set(x, y, val)`: See [`ds_grid_set(id, x, y, val)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_set.htm).
- `setDisk(xm, ym, r, val)`: See [`ds_grid_set_disk(id, xm, ym, r, val)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_set_disk.htm).
- `setGridRegion(sourceGrid, x1, y1, x2, y2, xpos, ypos)`: See: [`ds_grid_set_grid_region(index, source, x1, y1, x2, y2, xpos, ypos)`](`https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_set_grid_region.htm`).
- `setRegion(x1, y1, x2, y2, val)`: See [`ds_grid_set_region(id, x1, y1, x2, y2, val)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_set_region.htm).
- `shuffle()`: See [`ds_grid_shuffle(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_shuffle.htm).
- `sort(column, [ascending], [keyer], [comparer])`: See [`ds_grid_sort(id, col, ascending)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_sort.htm). *Special: You can optionally specify a `keyer` method taking a value and returning the value in it to compare (e.g. `function(entry) { return entry.points; }` for sorting entries by points), and a `comparer` method taking two values `a` and `b` and returning true if `a > b` (e.g. `function(v1, v2) { return sqr(v1[0])+sqr(v1[1]) > sqr(v2[0])+sqr(v2[1]); }` for sorting 2D vectors by length).*
- `valueDiskExists(xm, ym, r, val)`: See [`ds_grid_value_disk_exists(id, xm, ym, r, val)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_value_disk_exists.htm).
- `valueDiskX(xm, ym, r, val)`: See [`ds_grid_value_disk_x(id, xm, ym, r, val)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_value_disk_x.htm).
- `valueDiskY(xm, ym, r, val)`: See [`ds_grid_value_disk_y(id, xm, ym, r, val)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_value_disk_y.htm).
- `valueExists(x1, y1, x2, y2, val)`: See [`ds_grid_value_exists(id, x1, y1, x2, y2, val)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_value_exists.htm).
- `valueX(x1, y1, x2, y2, val)`: See [`ds_grid_value_x(id, x1, y1, x2, y2, val)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_value_x.htm).
- `valueY(x1, y1, x2, y2, val)`: See [`ds_grid_value_y(id, x1, y1, x2, y2, val)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_value_y.htm).
- `width()`: See [`ds_grid_width(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_width.htm).
- `write()`: See [`ds_grid_write(id)`](https://manual.yoyogames.com/#t=GameMaker_Language%252FGML_Reference%252FData_Structures%252FDS_Grids%252Fds_grid_write.htm).

## New Methods

- `clone()`: Return a shallow clone of the grid.
- `cloneDeep()`: Same as `clone()`, but also making deep copies of everything in the grid.
- `copyDeep(sourceGrid)`: Same as `copy(sourceGrid)`, but with deep copies of everything in the source.
- `diskIterator(xm, ym, r)`: Return a new `GridDiskIterator` set to track a disk region in this grid.
- `forEach(func)`: Call the method or script `func` for each value in the grid. On each iteration, it will be passed the current value followed by the current X and Y positions.
- `forEachInDisk(func, xm, ym, r)`: Call the method or script `func` for each value in the disk on the grid. On each iteration, it will be passed the current value followed by the current X and Y positions.
- `forEachInRegion(func, x1, y1, x2, y2)`: Call the method or script `func` for each value in the region on the grid. On each iteration, it will be passed the current value followed by the current X and Y positions.
- `iterator()`: Return a new `GridRegionIterator` set to track the entire grid.
- `mapEach(func)`: Set each value `v` in the grid to `func(v)`.
- `mapEachInDisk(func, xm, ym, r)`: Set each value `v` in the disk on the grid to `func(v)`.
- `mapEachInRegion(func, x1, y1, x2, y2)`: Set each value `v` in the region on the grid to `func(v)`.
- `regionIterator(x1, y1, x2, y2)`: Return a new `GridRegionIterator` set to track a rectangular region in this grid.
- `shuffleRows()`: Shuffle the rows of the grid, keeping those on the same row together.
- `to2dArray()`: Return the grid's contents in 2D array form. *Note that this is a shallow conversion --- other grids nested inside will remain as grids in the returned array.*

