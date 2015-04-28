
- `JDBCClausesDatabase`
- `JDBCClausesEnumeration`

Such classes allow linking a predicate to a table or a view (SQL query) in a database by JDBC.
The syntax to link a predicate to a specific table or view in a database by JDBC is:

```logtalk
JIP:-extern(myPred/n, 'com.ugos.JIProlog.extensions.database.JDBCClausesDatabase', 'driverName,view').
```

where:

- `driverName` is the name used in JDBC to load the driver related to the RDBMS;
- `url` specifies the url used to open a connection to the database via the method `DriverManager.getConnection` (see the JDBC specification);
- `view` identifies a table or a valid SQL SELECT query as specified below that has n columns (where `n` is the arity of `myPred`).

If the access to the database requires username and password they can be added in the `url` field or also in the following way:

```logtalk
JIP:-extern(myPred/n, 'com.ugos.JIProlog.extensions.database.JDBCClausesDatabase', 'driverName,url,view@username,password').
```
