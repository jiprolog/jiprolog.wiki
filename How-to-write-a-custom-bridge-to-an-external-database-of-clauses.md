
To implement a custom bridge to an external database of clauses you must derive your class from the abstract class `JIPClausesDatabase` and implement a `JIPClausesEnumeration` to enumerate all facts in the table.

In the class derived from `JIPClausesDatabase` you must implement:

```java
/** Set attributes to pass to the database (i.e. login info, filename, etc.)
public abstract void setAttributes(String strAttribs);

/** Add a clause to the database at the position specified
public abstract boolean addClauseAt(int nPos, JIPClause clause);

/** Append a clause to the database
public abstract boolean addClause(JIPClause clause);

/** Remove a clause to the database
public abstract boolean removeClause(JIPClause clause);

/** Return an enumeration of clauses contained in the database
public abstract Enumeration clauses();
```

In the class derived from `JIPClausesEnumeration` must implement the method:

```java
/** Get next clause in the enumeration of clauses
public abstract JIPClause nextClause();
```

Refer to the sample  "jipxdb" in samples directory.

The files `TextClausesDatabase.java` and `TextClausesEnumeration.java` link a predicate to a table stored in a text file.

The files `JDBCClausesDatabase.java` and `JDBCClausesEnumeration.java` implement a database of clauses stored in JDBC connected database.

The files `PrologClausesDatabase.java` and `PrologClausesEnumeration.java` link a predicate to a table stored in stored in Prolog file.
