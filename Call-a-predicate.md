
##  Synchronous calls

A synchronous call can be made by the method:

_JIPQuery JIPEngine.openSynchronousQuery(JIPTerm query)_

It returns a JIPQuery object that gives the methods to invoke the interpreter synchronously: 

_JIPTerm JIPQuery.nextSolution() _

waits for the interpreter and returns the next solution or null if the goal fails;

_boolean JIPQuery.hasMoreChoicePoints()_

checks if the goal has another choice-point i.e. there are is another solution on backtracking.

See also the section “How to call the interpreter synchronously” in the appendix A.


##  Asynchronous calls

An asynchronous call can be made by the method:


_void JIPEngine.openQuery(JIPTerm query)_


It starts the interpreter in a separate thread passing it the query and returns immediately. The results of the query are notified to the registered JIPEventListener in the methods:


_void JIPEventListener.solutionNotified(JIPEvent e)


void JIPEventListener.failNotified(JIPEvent e)


void JIPEventListener.endNotified(JIPEvent e)


void JIPEventListener.openNotified(JIPEvent e)


void JIPEventListener.closeNotified(JIPEvent e)


void JIPEventListener.moreNotified(JIPEvent e)


void JIPEventListener.termNotified(JIPEvent e)_


If the query raises an error it is notified in the method:


_void JIPEventListener.errorNotified(JIPEvent e)_


Note that listeners should be registered before hand by the methods:


_void JIPEngine.addEventListener(JIPEventListener el)_


See also the section “How to call the interpreter asynchronously” in the appendix A.
