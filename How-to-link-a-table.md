To link such table to the predicate `myPred/3` type:

```logtalk
JIP:-load_library(‘jipxdb.jar'). % this is not needed with JIPrologIDE and JIPConsole
yes

JIP:-extern(myPred/3, "com.ugos.JIProlog.extensions.database.JDBCClausesDatabase", "sun.jdbc.odbc.JdbcOdbcDriver,jdbc:odbc:myDSN,table:myTable").
```
