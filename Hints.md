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

