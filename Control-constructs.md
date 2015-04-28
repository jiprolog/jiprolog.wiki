
`true/0`

`true` is true.

`fail/0`

`fail` is false.

`call/1`

`call(G)` is true if and only if `G` represents a goal which is true.

Template `call(+callable_term)`

Cuts in the argument `G` of call are local to `G`.

`call/1` may raise an instantiation_error, or a type_error when its argument cannot be converted to a goal.

`!/0, cut`

`!` is true. All choice points between the cut and the parent goal are removed. The effect is commit to use of both the current clause and the substitutions found at the point of the cut.

Ironically, and perhaps somewhat counter intuitively cut can (in the presence of `(\+)/1` increase the number of solutions. As the following example (from the book of Deransart, Ed-Dbali and Cervoni) shows:

```logtalk
p1 :- \+ q1.
q1 :- fail.
q1 :- true.

p2:- \+ q2.
q2 :- !, fail.
q2 :- true.

p1.   Fails
p2.   Succeeds.
```

`Conjunction (',')/2`

`','(First, Second)` is true if and only if `First` is true and `Second` is true.

`Disjunction (;)/2`

`';'(Either, Or)` is true iff and either `Either` or `Or` is true.

`if-then (->)/2`

`'->'(If, Then)` is true if and only if `If` is true and `Then` is true for the first solution of If
The semantics is the same as `If,!, Then`.

`if-then else`

`';'('->'(If, Then), Else)` is true iff and only if (1) `If` is true and `Then` is true for the first solution of `If` or (2) `If` is false and `Else` is true.

`catch/3 and throw/1`

The control constructs `catch/3` and `throw/1` enable recovery from exceptions.
A goal `catch(Goal, Catcher, Handler)` is true if `call(Goal)` is true, or
An exception is raised which throws an error that unifies with `Catcher` and `Handler` then succeeds.
The following examples illustrate the use of catch and throw. See also further examples of exception handling.

```logtalk
p :- true.
p :- throw(b).

q :- catch(p, B, write('hellop')), r(c).

r(X) :- throw(X).
```

Then the goal:

`catch(p, X, (write('error from p'), nl)).`

Succeeds twice,

With the empty substitution,
With X <- b after writing
error from p.

The goal: 

`catch(q, C, write(helloq)).`
succeeds after writing helloq.
