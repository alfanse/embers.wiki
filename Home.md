Welcome to the embers wiki!

Embers aims to be a small embeddable java.ws.rs servlet that runs pre-configured sql queries against a jdbc datasource.
It requires some persistent storage of its own: 2 database tables - 
1 to store the queries
1 to record performance.

Why? 
Ability to dynamically add/update reports on an sql database
Audited, performance monitored, cached queries.

** Developed **
* Add queries (POST)
* Update queries (POST)
* Run queries (GET)
** Record performance of run queries.
** Display the results as CSV

Configuring database access
* Datasource

Default queries
* Show all queries

Auditing
* track performance of queries

** TODO **
Accessing the api
* Allow Input Parameters for filtering

Displaying the results
* HTML
* JSON
* XML

Auditing
* track user

Error Logging
* Slf4j

Caching
* cache a query result
* re-use the cached query result
* replace the cached query result