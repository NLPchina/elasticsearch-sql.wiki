##Script Field
Read about how to turn this option on and more about it [here](https://www.elastic.co/guide/en/elasticsearch/reference/current/search-request-script-fields.html)


Will be available on 1.4.5

###Syntax
1. `select script('fieldReturnName','yourGroovyScript') ,moreFields from indexName where ...`
2. `select script('fieldReturnName','language','yourLangScript') `

**To escape ' just use \'**

####Web UI support
![image](https://cloud.githubusercontent.com/assets/2933669/10680007/b6d7317a-7924-11e5-8046-c1df3e3b358a.png)