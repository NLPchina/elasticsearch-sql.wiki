### Some more features using ElasticSearch capabilities
1. ES TopHits
2. ES MISSING
3. ES STATS

####examples
`SELECT STATS(age) FROM account`<br>
`SELECT * FROM account where nickname is not missing`<br>
`SELECT * FROM account where nickname is missing`