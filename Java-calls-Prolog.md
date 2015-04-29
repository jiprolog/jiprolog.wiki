
`JIPEngine` is the main class. It supplies the methods to initialize the Prolog interpreter, to submit and manage queries, to consult/unconsult files, and to set several interpreter properties. In addition there are several classes that wrap Prolog terms such as atoms, lists, clauses, etc. Some of them are: `JIPTerm`, `JIPAtom`, `JIPList`, etc. (all those classes are described in depth in the javadoc documentation in the JIProlog distribution)

Prolog queries can be submitted synchronously or asynchronously. 

In the former case, the method that submits the query exits when the goal is satisfied or when it fails. In other words, the method waits until the interpreter finishes its work. 

In the latter case, the method that submits the query exits immediately after submission and the result of the query is notified asynchronously to a listeners registered before hand. 

A synchronous call is simpler and fits the needs in most cases. An asynchronous call, even though it is more complex, allows a more powerful and accurate management of the interpreter. 

* [Parsing a Prolog term](Parsing a Prolog term)  

* [Parsing a Prolog Stream](Parsing a Prolog Stream)  

* [Call a predicate](Call a predicate)  

* [javadoc](http://www.jiprolog.com/Data/Sites/1/javadoc/)



