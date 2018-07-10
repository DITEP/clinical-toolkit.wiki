This module contains scripts that are not directly related to a preprocessing step.

## Connection
`connection` is the script that is intended to facilitate the manipulation of data in a remote SQL database. The default is a MySQL connection with PyMySQL dialect. See the [SQLAlchemy documentation](http://docs.sqlalchemy.org/en/latest/dialects/mysql.html) for more details about connection engines. 
The most important function in the script is `get_engine` since `sql2df` is merely a re-wrotten version if `pandas.read_sql_table`. It is mostly made to help understand how the connection engine works.

Note that pandas API has various functions to read and write directly on a remote database if you give it the appopriate SQLAlchemy engine.

<i> See: </i> [pandas.DataFrame.to_sql](https://pandas.pydata.org/pandas-docs/stable/generated/pandas.DataFrame.to_sql.html) and [pandas.read_sql_query](https://pandas.pydata.org/pandas-docs/stable/generated/pandas.read_sql_query.html#pandas.read_sql_query) for instance.


## Outliers
In a clinical context, it is frequent that the registration of patient data is done in a hurry which results in mistyped values. As a consequence some measurements are far outside the clinically normal range (it is generally due to a misplaced floating decimal).
`outliers` is intended to find those values and replace them by normal ones. 

To do so, `impute_df` takes as parameters a pandas DataFrame and the path to a dictionnary (sample dictionnary available [here](https://github.com/DITEP/processing-toolbox/blob/master/preprocessing/utils/tests/bounds_test.txt)).
The imputing of missing values is done this way:
* we iterate over the columns of the dataframe, which are the keys of the dictionnary
* if a value in the column is not between the range defined by the first two values of the dictionnary key, it is declared as outlier
* the outlier value is either replaces by the mean of the column, or by the third value of the dictionary

A [sample](https://github.com/DITEP/processing-toolbox/blob/master/preprocessing/utils/tests/bounds_test.txt) dictionnary is available for unit testing and to help understand the functionning of the script.
The normal range of `col1` feature is [0, 1], and the outliers will be replaced by mean. 
Wheras `col3` range is [5, 10], and the outliers are replaced by 6.


Usually, imputing wrong entries by mean value is efficient, but if a column in your data contains a vast part of outliers, the mean value will be biased. In that case, it is better to impute a particular user-defined value.

in future versions, the best would be to impute values (in particular for vital signs) that are dependant of the age of the patient for more accurate imputing.


<br><br>
<b>
The following two scripts are intended to be used with each other. Their objective is to ease the manipulation of features that come from various sources. 
</b>

## Fold
The script is summed up into a single `Folder` object, it takes as parameters two identification keys, a list of feature columns and a date column. 

Let's say you have a dataframe with following columns
` id1 | id2 | parameter1 | ... | parameterp | date` where the last column indicates the date of the measurements of the parameters. 
Then for each row of this df, `Folder.transform` method creates `p` rows in a new df of schema ` id1 | id2 | feature_name | feature_value | date `.

This transformation is highly memory-consuming but it enables easy concatenation of dataframes that contains very various parameters (this way, you can mix text and numeric features for instance). Moreover, it enables having for each patient (of key (id1, id2)), his medical timeline available for further analysis.


## Unfold
One the dataset has been folded, as described in section above, the last part of preprocessing is the transformation of the timeline into a feature matrix. 
This step consists in:
* filtering the dataset using `date` column depending on your task
* vectorizing text and categorical features
* merging all into a feature matrix of shape `(n, p)` where `n` is the number of samples and `p` the features.

To proceed, the function `transform_and_label` performs an unsupervised transformation of a given feature (text vectorization for instance) and imputes each transformed vector to the dataframe.
After using it on all the non-numerical features, your dataset should only contain numeric values, now is the time to group them with `Unfolder` object.

`Unfolder.unfold` groups all the features by `(key1, key2, date)` so that you keep the temporal information if you intend to do predictions in a sequential way.



