### to preface, this will be used in a data-engineering context


the difference between eager loading and lazy loading is that eager loading - as the name implies - the loading of data immediately on data in memory. 

lazy loading DELAYS and DEFERS the execution of it

for example, pandas is eagerly loading almost everything out of the box

```
# this is an example of eager loading, you load the entire CSV in memory to a dataframe 
df = pd.read_csv("test.csv")
```

this stores the variable `df` instantly in your RAM which can be beneficial for fast operations

i.e.

```
df = pd.read_csv("test.csv")
# instantly want to get the df where revenue is over 100
df = df[df["revenue"] > 100]
print(df)
```

thus, since it is expensive in memory when approaching a large dataset size, but requires less queries than a lazy load; you should probably be doing this with experimentation such as ipynb; however if you want to use an approach that requires a LARGE dataset and requires much more abstraction.. than lazy loading is the way to go!

## lazy loading

polars excels at this (which is the rust re-write of pandas basically) where it supports out-of-the-box lazy loading

what "lazy" means is that if it sees `pl.LazyFrame` it will not instantly load that dataset into memory, it will wait until the user executes a `.collect` which tells the compiler to finally execute the query that the user wrote


let's use the above example as the difference

```
query = (
	pl.scan("test.csv")
		.filter(pl.col("revenue") > 100)
)

df = query.collect()
```

# pros and cons of both

for lazy loading, the pros are that it allows for query optimization automatically..

what this can look like is that if you were to eagerly load an entire dataset and then do a bunch of sql queries such as `JOIN`, `ORDERBY`, `WHERE`, a bunch of these will perform operations on a dataset that will take large amounts of memory where as if you perform these queries using lazy-loading you'll only have the dataframe you want as the end-result without having to kind of chip away at the initial result


# N + 1 query problem
the problem with these queries is that lazy-loading optimizes the initial query, which is that you can probably get away with a couple of queries until you start doing stuff like this

```
ids = [2, 4, 6]
# maybe you only want to get the even amount of queries
query = (
	pl.scan("test.csv")
)

query_dfs = []
for id in ids
	query_df = query.filter(pl.col("id") == id).collect()
	query_dfs.append(query_df)
```

you are essentially do 3 queries instead of 1 everytime you call collect, which defeats the purpose of lazy loading in the first place which is **query optimization**
you want lazy-loading to take care of these issues for you.. so why not write..

```
ids = [2, 4, 6]
query = (
	pl.scan("test.csv")
		.filter(pl.col("id").is_in(ids))
)
df = query.collect
```

this is now 1 query, again which allows for query optimization!

# with great power comes great responsibility!