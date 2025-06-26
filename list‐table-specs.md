Original spec table supplied by: GiuseppeChillemi

| Feature        | Description    | Priority    | Status
|----------------|----------------|-------------|----------------|
| Cell editing   | | 1 | Complete
| Column headings | | 1 | Complete
| Columns hiding (show only selected Ones)
| Optional virtual row Numbers | Sometime you have IDX in the original table, sometime you have not. So you need to have an identifier. It could be a virtual one, an identifier added just for temporary identification purpose, so that when you filter it you can find the original row. I better explain. If you filter a query and have a view on the data and you must access the original element, you need an identifier. So a virtual identifier is a necessity | 
| Click and double click events, Right mouse and middle mouse support
| Clickable buttons on the side of cell | If button on the side of a cell Is too difficult, you can postpone It. We can use key combination or a submenu show by the actors code managing mouse events
| Position keeping when opening the grid (Important)
| Filtering 
| Insert/delete one or more rows or columns (rows are more important)
| Jump to edit a specific Cell
| Read only columns
| Cursor navigation | | 1 | Complete
| Keys combination support
| Index Preservation | when data is sorted or filtered, a link to the original data like an index should be kept, so you can delete/modify the root data via code
cell based actors
| Actors Support | Each actors should have access to x/y position of the Cell, x for the row, y for the column.
| Auto Cell Coloring | in LIST-VIEW of Vid Extention Kit you can render a cell or a row using a funtion. I mean: if a cell has i.e. a negative value, you can draw the cell with a red background, or you may change the style. This feature is really important as important content may be made evidend.
| Selection should allow one or more with progressive selection without SHIFT.
| Selection should be possibile via code.
| It would be nice if each cell could be either like an excel one or as other faces like FLAG, RADIO.
| Cell functions bridge to external data | I am working on a datatype system but it is actually more a group of table management functions in an object. Pick* data row column and poke* data row column :value will handle the reading and writing of cells. So you will have remove* insert* append* for rows and columns. If possible, It would be nice if your inner functions could bridge external data. I mean: if you expose a context like ctx-action with command: data: row: column: value: extra: result: and run a block of code bound to it, we can use any kind of data. Another solution would be to have specific actors for each action you perform on data, so you can use other code and return a result at the end of block
| Sub Face/Cell Drawing |A feature even Rebol2 had: sub face/cell drawing. I really don't need it ATM but it is worth including some foundation for it in the design.