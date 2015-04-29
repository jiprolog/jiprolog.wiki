##=/2  [ISO]

Term1 = Term2

Succeeds if term1 and term2 unify.
The following example tests that two given lists can be unified, and binds the variables as required:

```logtalk
JIP:- [1,X,Y] = [Z,2,3].  

yes  

X = 2  
Y = 3  
Z = 1
```


##\\=/2  [ISO]

Term1 \\= Term2

Succeeds if term1 does not unify with term2, and never binds any variables.
The following call succeeds, because the two specified terms do not unify:

```logtalk
JIP:- foo(bar) \\= foo(sux).  
yes
```

The following call fails, because although the given terms are different, they can unify:

```logtalk
JIP:-  foo(bar) \\= foo(X).  
no
```

The \=/2 predicate is the exact opposite of =/2, and is effectively defined as:

X \= Y :-
   \+ X = Y.


##unify_with_occurs_check/2  [ISO]

unify_with_occurs_check(Term1, Term2)
