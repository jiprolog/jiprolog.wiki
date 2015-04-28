##abolish/1

_abolish(Pred)._

Delete all occurrences of the predicate Pred. Pred must be in the format name/arity.

JIP:-abolish(foo/1)

##assert/1, assertz/1

_assert(clause)_

add clause to the database at the end of the sequence of clauses defining its predicate name.
clause maybe a fact:
  atom
  atom(arg1, arg2, ...)

or a rule (in that case it must be enclosed in parentheses):
   (atom:-term1,term2,...)
   (atom(arg1, arg2, ...):-term1, term2, ...)

Note: a clause defined as built-in predicate cannot be asserted

##asserta/1

_asserta(clause)_

add clause to the database at the beginning of the sequence of clauses defining its predicate name.
clause maybe a fact:
  atom
  atom(arg1, arg2, ...)
or a rule (in that case it must be enclosed in parentheses):
   (atom:-term1,term2, ...)
   (atom(arg1, arg2, ...):-term1, term2, ...)
Note: a clause defined as built-in predicate cannot be asserted

##clause/2  

clause(Head, Body)

Succeeds if there is a clause in the database whose head matches Head and whose body matches Body. 
It searches through the database until it finds the first clause whose head matches Head. The body of this clause will be unified with Body. If the matching clause is a fact, Body will be unified with the single goal true. 
The clause/2 predicate is non-deterministic. That is, it can be used to backtrack through all the clauses in the database that match a given Head and Body. It will fail when there are no (more) matching clauses. 

##retract/1  

retract(clause)

Searches for the first clause in the database that matches clause. If such a clause is found, it is deleted. Any variables in clause are bound as a result of the unification. This predicate is non-deterministic. On backtracking there is an attempt to find and delete another matching clause. This search always starts at the beginning of the list of clauses for the relation name of clause. So all clauses asserted between the retract and the redo of the call (even if added using asserta/1) are candidates for deletion on the redo. The call to retract/1 fails when there are no (more) clauses that match clause.
A clause defined as built-in predicate cannot be retracted.

##retractall/1  

 retractall(head)

Deletes every clause in the database whose head matches head. Variables in head are left uninstantiated by the call. On backtracking there is no attempt to redo the call, even though matching clauses may have been asserted. 
A clause defined as built-in predicate cannot be retracted.

##retractone/1  

retractone(clause)

Searches for the first clause in the database that matches clause. If such a clause is found, it is deleted. Any variables in clause are bound as a result of the unification. Differently from retract This predicate is deterministic. On backtracking there is no attempt to find another matching clause. 
