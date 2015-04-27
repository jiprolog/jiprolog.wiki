To link such view to the predicate `myPred/2` type:

```logtalk
JIP:-load_library(‘jipxdb.jar'). % this is not needed with JIPrologIDE and JIPConsole
yes

JIP:-extern(myPred/2, " com.ugos.JIProlog.extensions.database.JDBCClausesDatabase", 
"sun.jdbc.odbc.JdbcOdbcDriver,jdbc:odbc:myDSN,sql:SELECT FIELD1, FIELD2 FROM myTable").
```

General notes:

1. `JDBCClausesDatabase` allows asserting and retracting clauses only if the predicate is linked 
to a table. It fails if the predicate is linked to a view.

2. To retract a clause, `JDBCClausesDatabase` uses the query `DELETE ONCE FROM ....`. 
Because not all JDBC drivers support the statement `ONCE` some drivers may have different behavior.
