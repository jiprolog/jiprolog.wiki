
## (#)/2

Term1 # Term2

Succeeds if term1 is identical to term2. No variables in term1 and term2 are bound as a result of the testing. The following call succeeds because both given terms are identical:

JIP:- foo(A,B) #  foo(A,B).  

A = _? ,  

B = _?  


The following call fails, because the terms are not identical:

JIP:- foo(A,a)  foo(A,B).  

no

## (\\#)/2

_term1 \\# term2_

Succeeds if term1 is not identical to term2 
The following call succeeds, because the two specified terms are different from each other:

JIP:- foo(bar) \\#  foo(sux).  

yes

The following call also succeeds, because even though the two terms could unify, nonetheless they are different:

JIP:- foo(bar) \\# foo(X).  

X = _?

The \\# /2 predicate is the exact opposite of /2, and is effectively defined as:

X \\#  Y :-
    \\+ X  Y.


##acyclic_term/1  [ISO]

acyclic_term(Term)

True if `Term` is an acyclic term.


##atom/1  [ISO]

atom(Atom)

Succeeds if `Atom` is an atom.

##atomic/1  [ISO]

atomic(Term)

Succeeds if `Term` is currently instantiated to an integer, float, atom, or string. It will fail if `Term` is an unbounded variable or a compound term.

##callable/1  [ISO]

_callable(Term)_

Succeeds if `Term` is an atom or a compound term.

##char/1

_char(Term)_

Succeeds if Term is a character i.e. is an integer in the range [0, 255]

##chars/1

char(Term)

Succeeds if Term is a list of character i.e. is a list composed by integers in the range [0, 255].
Ex. [65,66,67,68] that is equivalent to “ABCD”.

##compound/1  [ISO]

compound(Term)

Succeeds if Term is currently instantiated to a compound term. It will fail if Term is an atom, integer, float, string or an unbounded variable.

##float/1  [ISO]

float(Term)

Succeeds if `Term` is instantiated to a float number.

##functor/1

functor(Term)

Succeeds if `Term` is instantiated to a functor.

##ground/1  [ISO]

ground(Term)

Succeeds if `Term` has no uninstantiated variables. 

integer(Term) 


##integer(Term)  [ISO]

Succeeds if `Term` is an integer number.


##nil/1  

nil(Term)

Succeeds if `Term` is instantiated to [].

##nonvar/1  [ISO]
 
nonvar(Term)

Succeeds if `Term` is instantiated to a non variable term.


##number/1  [ISO]

number(Term)

Succeeds if `Term` is instantiated to a float or an integer number.


##simple/1  

simple(Term)

Succeeds if `Term` is an atom, a number or a variable.


##var/1  [ISO]

`var(Term)`

Succeeds if `Term` is instantiated to a variable.
