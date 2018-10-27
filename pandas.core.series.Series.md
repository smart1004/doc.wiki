pandas.core.series.Series

Series.tolist() 

list = [df.columns[:,].values.astype(str).tolist()] + [[index] + vals for index,value in zip(df.index.tolist(),df.values.tolist())]


https://stackoverflow.com/questions/33679729/convert-pandas-dataframe-to-list-of-list-with-index-data-and-columns
