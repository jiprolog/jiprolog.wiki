##=../2

Term =.. List

List is a list whose first element is the functor of the Term, and whose tail is the list of arguments of Term. 
If Term is an uninstantiated variable, then List must be instantiated to a list of determinate length. A compound term will be constructed from the list. The functor of the term will be the head of the list, while the arguments of the term will be the tail of the list. If Term is not a variable, then the corresponding list is constructed and unified with List.

The following call creates a compound term from the given list:

```logtalk
JIP:- X =.. [likes,brian,Prolog]. <enter>  

X = likes(brian, Prolog)
```

When a single-element list is provided, an atomic term is returned:

```logtalk
JIP:- X =.. [123]. <enter>  

X = 123
```

You can also convert a compound term into a list:

```logtalk
JIP:- foo(bar) =.. L. <enter>  

L = [foo, bar]
```

The conversion can work in both directions at once, filling in any variables automatically:

```logtalk
JIP:- foo(123, A, 789, bar) =.. [X, Y]. <enter>  

A = 456 ,  

X = foo ,  

Y = [789, bar]
```

The =../2 predicate is usually called "univ", and is often used in meta-programming, where terms representing calls are pulled apart, modified as lists, and rebuilt into terms which are then executed.


##arg/3

arg(N, Term, Arg)

Unifies `Arg` with the Nth argument of `Term`. `N` must be a positive integer, and `Term` must be bound. The arguments are numbered 1 upwards. 


##copy_term/2

copy_term(Term, Copy)


##functor/3  

functor(Term, Name, Arity)

Succeeds if `Term` is a term with the specified `Name` and `Arity`.
If `Term` is an uninstantiated variable, then `Name` must be an atom and `Arity` must be an integer greater than 0. If `Arity` is greater than 0, then `Term` will be bound to a compound term whose functor is the term `Name`, and with arity `Arity`. Each argument of this compound term will be a distinct unbounded variable.
