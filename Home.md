Welcome to the embers wiki!

Embers aims to be a small embeddable servlet that runs configurable sql queries against a jdbc datasource.
It will require some persistent storage of its own: database tables, logging files.

Why? 
Reporting on sql databases with minimal code required.
Audited, performance monitored.

**Phase: Design**

# TODO
Setting up queries
* Where to store them

Configuring database access
* Datasource
* or url, username, password

Accessing the api
* Show all queries
* Allow Input Parameters for filtering

Displaying the results
* CSV
* HTML
* JSON
* XML

Auditing
* track usage
* track performance of queries

Error Logging
* Slf4j

Caching
* duration of cache
