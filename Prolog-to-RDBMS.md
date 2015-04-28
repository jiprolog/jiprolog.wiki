
The typical use is when you need to manage in Prolog a lot of facts that change dynamically and not deterministically. In this case it is preferable to have dynamic links to them. 

JIProlog provides a way to dynamically link a Prolog predicate to a table stored in an external database. After the link has been established the linked predicate can be called in Prolog as any other predicate and each change in the table is viewed immediately in Prolog.

Currently JIProlog provides the bridges to link:

* JDBC databases
* token separated text files 
* Prolog format files.
* Android sqlite database 

As an example, to link the predicate `employee/5` to the table `Employee` with five columns in `samples/ExternalDB` directory connected via `JIPTextClausesDatabase` type the following:

```logtalk
% this is not needed with JIPrologIDE and JIPConsole
JIP:-load_library('jipxdb.jar').
Yes

JIP:-extern(employee/5, 'com.ugos.JIProlog.extensions.database.TextClausesDatabase', 'c:\JIProlog\samples\ExternalDB\employee.txt').
Yes
```

Or, in a simpler way, using the helper supplied by the extension package:

```logtalk
JIP:-declare_extern(text, employee/5, 'com.ugos.JIProlog.extensions.database.TextClausesDatabase', 'c:\JIProlog\samples\ExternalDB\employee.txt').
Yes
```

From now on the predicate employee/5 is linked to the table Employee:

```logtalk
JIP:-employee(A,B,C,D,E).
Yes
A = Albert
B = Einstein
C = Physicist
D = 13579
E = 3000
```

JIProlog allows also to implement one's own custom bridge to an external database. It supplies two abstract classes by which to implement custom bridges. 

This section is discussed more in depth in the following sections:

* [How to link a JDBC external database of clauses](How to link a JDBC external database of clauses)
* [How to link a table](How to link a table)
* [How to link a view specified by an SQL SELECT query](How to link a view specified by an SQL SELECT query)
* [How to write a custom bridge to an external database of clauses](How to write a custom bridge to an external database of clauses)

