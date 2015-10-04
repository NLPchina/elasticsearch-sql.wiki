### Some more features using ElasticSearch capabilities
1. ES TopHits
2. ES MISSING
3. ES STATS
4. ES TERMS/TERM
5. ES IDS syntax: `IDS_QUERY(type, ids..)`

####examples
`SELECT STATS(age) FROM account`<br>
`SELECT * FROM account where nickname is not missing`<br>
`SELECT * FROM account where nickname is missing`<br>
`SELECT * FROM account where name = IN_TERMS(hattie,alis)` <br>
`SELECT * FROM account where age = TERM(4)` <br>
`SELECT * FROM account where _id = IDS_QUERY(account,1,2,5)`