## Hint is a known SQL feature 
**the syntax for hints is adding it on comment before the fields after the select keyword.**
```sql
select /*! YOUR_HINT*/ yourField from yourIndex
```

### Some of the Available hints:
* IGNORE_UNAVAILABLE -  read about it [here](https://www.elastic.co/guide/en/elasticsearch/reference/current/multi-index.html)<br>
```sql
SELECT /*! IGNORE_UNAVAILABLE */ * FROM index1,index2 
```
* DOCS_WITH_AGGREGATION(number) 
Use it if you want docs to return on aggregation query<br>
It sets the size parameter on query to the number specified<br>
Otherwise size will be zero<br>
Example:
```sql
SELECT /*! DOCS_WITH_AGGREGATION(10) */ count(*) from account
```
