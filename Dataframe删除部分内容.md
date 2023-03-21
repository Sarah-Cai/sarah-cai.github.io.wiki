
## pandas.DataFrame.drop
### DataFrame.drop(labels=None, *, axis=0, index=None, columns=None, level=None, inplace=False, errors='raise')     
**Parameters:**   
1. **labels**: single label or list-like
1. **axis**: {0 or ‘index’, 1 or ‘columns’}, default 0  
1. **index**: single label or list-like
   * Alternative to specifying axis (`labels, axis=0` is equivalent to index=labels).
1. **columns**: single label or list-like
   * Alternative to specifying axis (`labels, axis=1` is equivalent to columns=labels).
1. **level**: int or level name, optional
   * For MultiIndex, level from which the labels will be removed.
1. **inplace**: bool, default False

**Sample**:
1. `df1.drop(['OCC Code','UTL 30: Offering Codes','OCC Code', 'Open/Closed OCC'], axis=1)`
1. df.drop(index=('falcon', 'weight')) -- Drop a specific index combination from the MultiIndex DataFrame, i.e., drop the combination 'falcon' and 'weight', which deletes only the corresponding row
1. df.drop(index='cow', columns='small')
1. df.drop(index='length', level=1)

## pandas.DataFrame.drop_duplicates
### DataFrame.drop_duplicates(subset=None, *, keep='first', inplace=False, ignore_index=False)
**Parameters:**   
1. **subset**: column label or sequence of labels, optional
   * Only consider certain columns for identifying duplicates, by default use all of the columns.
1. **keep**: {‘first’, ‘last’, False}, default ‘first’ 
   * Determines which duplicates (if any) to keep.  
      - first : Drop duplicates except for the first occurrence. 
      - last : Drop duplicates except for the last occurrence. 
      - False : Drop all duplicates
1. **inplace**: bool, default False

**Examples**:
1. `df.drop_duplicates()` -- By default, it removes duplicate rows based on all columns.
1. `df.drop_duplicates(subset=['brand'])` -- To remove duplicates on specific column(s), use `subset`.
1. `df.drop_duplicates(subset=['brand', 'style'], keep='last')` --  remove duplicates and keep last occurrences, use keep.

## pandas.DataFrame.droplevel
### DataFrame.droplevel(level, axis=0)
**Parameters:**   
1. **level**: int, str, or list-like
   * If a string is given, must be the name of a level If list-like, elements must be names or positional indexes of levels.
1. **axis**: {0 or ‘index’, 1 or ‘columns’}, default 0
   * Axis along which the level(s) is removed:
     * 0 or ‘index’: remove level(s) in column.
     * 1 or ‘columns’: remove level(s) in row.
   * For Series this parameter is unused and defaults to 0.

**Examples**
1. df = pd.DataFrame([   [1, 2, 3, 4],   
    [5, 6, 7, 8],   
    [9, 10, 11, 12]   
]).set_index([0, 1]).rename_axis(['a', 'b'])   

