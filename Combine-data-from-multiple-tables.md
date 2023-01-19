### Combine the measurements of two tables with a similar structure in a single table
* `air_quality = pd.concat([air_quality_pm25, air_quality_no2], axis=0)`
  * The [concat()](https://pandas.pydata.org/docs/reference/api/pandas.concat.html#pandas.concat) function performs concatenation operations of multiple tables along one of the axes (row-wise or column-wise).
  * By default concatenation is along axis 0, so the resulting table combines the rows of the input tables.
### Join tables using a common identifier
* `air_quality = pd.merge(air_quality, stations_coord, how="left", on="location")`
  * Using the [merge()](https://pandas.pydata.org/docs/reference/api/pandas.merge.html#pandas.merge) function, for each of the rows in the air_quality table, the corresponding coordinates are added from the air_quality_stations_coord table. Both tables have the column location in common which is used as a key to combine the information. By choosing the `left join`, only the locations available in the air_quality (left) table, i.e. FR04014, BETR801 and London Westminster, end up in the resulting table. The merge function supports multiple join options similar to database-style operations.
* `air_quality = pd.merge(air_quality, air_quality_parameters, how='left', left_on='parameter', right_on='id')`
  * Compared to the previous example, there is no common column name. However, the parameter column in the air_quality table and the id column in the air_quality_parameters_name both provide the measured variable in a common format. The `left_on` and `right_on` arguments are used here (instead of just `on`) to make the link between the two tables.
  * pandas supports also `inner`, `outer`, and `right` joins. More information on join/merge of tables is provided in the user guide section on [database style merging of tables](https://pandas.pydata.org/docs/user_guide/merging.html#merging-join). Or have a look at the [comparison with SQL](https://pandas.pydata.org/docs/getting_started/comparison/comparison_with_sql.html#compare-with-sql-join) page.
### Join multiple tables - reduce
> `from functools import reduce`   
> `fd_dfs = [df0, df1,df2, df3, df4,df5]`   
> `fd_merge = reduce(lambda left, right: pd.merge(left, right, on = 'utlevel30', how = 'left'), fd_dfs)`   

### REMEMBER
* Multiple tables can be concatenated both column-wise and row-wise using the concat function.
* _For database-like merging/joining of tables, use the merge function_.

