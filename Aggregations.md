##Elasticsearch-sql Aggregations

We support several elasticsearch aggregations
####Metrics
* min
* max
* sum
* count
* avg
* stats
* percentiles
* extended_stats <br>
just use like this on numeric fields: `SELECT stats(age) FROM account`<br>
* scripted_metric (read below on how to use)



####buckets
1. terms aggregation 
 * Use group by fieldName , you can also put multiple fields
 * examples<br>
 `SELECT COUNT(*) FROM account GROUP BY gender  `<br>
 `SELECT COUNT(*) FROM account GROUP BY gender, age`
2. multiple aggregations
 * Use group by (fieldName),(fieldName, fieldName)
 * Each field in parenthesis is given its own aggregation
 * Each list of fields in parenthesis is its own aggregation with sub aggregations
 * examples<br>
 `SELECT * FROM account GROUP BY (gender),(age)`<br>
 `SELECT * FROM account GROUP BY (gender, state),(age)`<br>
 `SELECT * FROM account GROUP BY (gender, state, age),(state),(age)`
3. range aggregation
 * put fieldName followed by your ranges<br>
 * example , if you want to range: age with groups 20-25,25-30,30-35,35-40<br>
  `SELECT COUNT(age) FROM bank GROUP BY range(age, 20,25,30,35,40)`
4. date histogram aggregation
 * put fieldName and interval <br>
 * alias is optional
 * example<br>
  `SELECT online FROM online GROUP BY date_histogram(field='insert_time','interval'='1d','alias'='yourAlias')`
5. date range aggregation
 * put your fieldName and special intervals with format <br>
 * alias is optional
 * example<br>
  `SELECT online FROM online GROUP BY date_range('alias'='yourAlias',field='insert_time','format'='yyyy-MM-dd' ,'2014-08-18','2014-08-17','now-8d','now-7d','now-6d','now')`
  


#### Scripted metric example:
 You can write your own metric agg!<br>
 Works only when enabled on elastic configuration. read more about it  [here](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-aggregations-metrics-scripted-metric-aggregation.html)<br>
Syntax:<br>
`SELECT scripted_metric('map_script'='yourMapScript','init_script'='yourInitScript','combine_script'='yourCombineScript','reduce_script'='yourReduceScript',) FROM index` <br>
You can use x_script_file or x_script_id if you usually store them. <br>
You must provide map_script. <br>

**example: CONCAT string implementation**
![image](https://cloud.githubusercontent.com/assets/2933669/10862496/f84e1828-7fb2-11e5-882c-bf8affeb5026.png)
`select scripted_metric('init_script' = '_agg["concat"]="" ',`
  `'map_script'=' if(_agg.concat!=""){ _agg["concat"]+= ";" } ; _agg["concat"]+=doc["name.firstname"].value' ,`
  `'reduce_script'='concat = "";for (a in _aggs){ `
					   `if(a.concat!=""){`
					   		`if(concat!=""){concat+=";"};`
					   		`concat=concat+a.concat};`
					   	`};`
					   `return concat;') as all_characters `
`from got/chars`
