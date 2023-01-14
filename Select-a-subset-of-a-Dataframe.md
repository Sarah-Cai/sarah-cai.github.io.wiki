### 选择dataframe的部分列
  `type(df['utlevel30']) `-- pandas.core.series.Series    Each column in a [DataFrame](https://pandas.pydata.org/docs/reference/api/pandas.DataFrame.html#pandas.DataFrame) is a [Series](https://pandas.pydata.org/docs/reference/api/pandas.Series.html#pandas.Series)    
  `type(df[['utlevel30']])` -- pandas.core.frame.DataFrame      
  `type(df[['utlevel30']`,['offeringtheme151']]) -- pandas.core.frame.DataFrame     
  
### 选择dataframe的部分行
* `above_35 = titanic[titanic["Age"] > 35]`  -- To select rows based on a conditional expression, use a condition inside the selection brackets [].    
  * The condition inside the selection brackets titanic["Age"] > 35 checks for which rows the Age column has a value larger than 35
  * The output of the conditional expression (>, but also ==, !=, <, <=,… would work) is actually a pandas Series of boolean values (either True or False) with the same number of rows as the original DataFrame. Such a Series of boolean values can be used to filter the DataFrame by putting it in between the selection brackets []. Only rows for which the value is True will be selected.    

* `class_23 = titanic[titanic["Pclass"].isin([2, 3])]`  -- I’m interested in the Titanic passengers from cabin class 2 and 3.  
  * See the dedicated section in the user guide about [boolean indexing](https://pandas.pydata.org/docs/user_guide/indexing.html#indexing-boolean) or about the [isin function](https://pandas.pydata.org/docs/user_guide/indexing.html#indexing-basics-indexing-isin).  
* `class_23 = titanic[(titanic["Pclass"] == 2) | (titanic["Pclass"] == 3)]` -- The above is equivalent to filtering by rows for which the class is either 2 or 3 and combining the two statements with an | (or) operator
  * When combining multiple conditional statements, each condition must be surrounded by parentheses (). Moreover, you can not use or/and but need to use the or operator | and the and operator &.
* `age_no_na = titanic[titanic["Age"].notna()]`  -- I want to work with passenger data for which the age is known.
  * For more dedicated functions on missing values, see the user guide section about [handling missing data](https://pandas.pydata.org/docs/user_guide/missing_data.html#missing-data).



  