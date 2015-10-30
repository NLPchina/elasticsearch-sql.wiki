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
* scripted_metric
* extended_stats <br>
just use like this on numeric fields: `SELECT stats(age) FROM account`<br>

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
  