
##  Synchronous calls

A synchronous call can be made using the method:

```java
JIPQuery JIPEngine.openSynchronousQuery(JIPTerm query)
```

It returns a JIPQuery object that gives the methods to invoke the interpreter synchronously: 

```java
JIPTerm JIPQuery.nextSolution()
```

waits for the interpreter and returns the next solution or null if the goal fails;

```java
boolean JIPQuery.hasMoreChoicePoints()
```

checks if the goal has another choice-point i.e. there are is another solution on backtracking.

See also the section [How to call the interpreter synchronously](How-to-call-the-interpreter-synchronously).


##  Asynchronous calls

An asynchronous call can be made using the method:


```java
void JIPEngine.openQuery(JIPTerm query)
```

It starts the interpreter in a separate thread passing it the query and returns immediately. The results of the query are notified to the registered `JIPEventListener` in the methods:

```java
void JIPEventListener.solutionNotified(JIPEvent e)

void JIPEventListener.failNotified(JIPEvent e)

void JIPEventListener.endNotified(JIPEvent e)

void JIPEventListener.openNotified(JIPEvent e)

void JIPEventListener.closeNotified(JIPEvent e)

void JIPEventListener.moreNotified(JIPEvent e)

void JIPEventListener.termNotified(JIPEvent e)
```

If the query raises an error it is notified in the method:

```java
void JIPEventListener.errorNotified(JIPEvent e)
```

Note that listeners should be registered before hand by the methods:

```java
void JIPEngine.addEventListener(JIPEventListener el)
```

See also the section [How to call the interpreter asynchronously](How-to-call-the-interpreter-asynchronously).
