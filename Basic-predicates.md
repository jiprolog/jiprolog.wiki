_term1 = term2_

Succeeds if term1 and term2 unify.
The following example tests that two given lists can be unified, and binds the variables as required:

JIP:- &#0091;1,X,Y&#0093; = &#0091;Z,2,3&#0093;.  

yes  

X = 2  

Y = 3  

Z = 1

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**\=/2**  

_term1 \= term2_

Succeeds if term1 does not unify with term2, and never binds any variables.
The following call succeeds, because the two specified terms do not unify:

JIP:- foo(bar) \= foo(sux).  

yes

The following call fails, because although the given terms are different, they can unify:

JIP:-  foo(bar) \= foo(X).  

no

The \=/2 predicate is the exact opposite of =/2, and is effectively defined as:

X \= Y :-  

   \+ X = Y.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**# /2**  

_term1  term2_

Succeeds if term1 is identical to term2. No variables in term1 and term2 are bound as a result of the testing.
The following call succeeds because both given terms are identical:

JIP:- foo(A,B) #  foo(A,B).  

A = _? ,  

B = _?  


The following call fails, because the terms are not identical:

JIP:- foo(A,a)  foo(A,B).  

no

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**\# /2**  

_term1 \ term2_

Succeeds if term1 is not identical to term2 
The following call succeeds, because the two specified terms are different from each other:

JIP:- foo(bar) \#  foo(sux).  

yes

The following call also succeeds, because even though the two terms could unify, nonetheless they are different:

JIP:- foo(bar) \ foo(X).  

X = _?

The \# /2 predicate is the exact opposite of /2, and is effectively defined as:

X \#  Y :-
     \+ X  Y.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**>/2, </2, >=/2, <=/2, =:=/2, =\=/2**  

_exp1 > exp2_

Succeeds if the relation between arithmetic expression exp1 exp2 is the same as indicated by the operator.
An arithmetic expression can be a number or an arithmetic function.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**@&gt;/2, @&gt;=/2, @=&lt;/2, @&lt;/2**  

_term1 @&gt;= term2_

Succeeds if the relation between term1 and term2 is the same as indicated by the operator according to the standard ordering of terms (see appendix C) . 
The difference between the @-prefixed operators and  the others shown above is that the first refers to Prolog terms (atoms, lists, functors, etc.) while the second refers only to numbers. For example:

JIP:- 3 @&gt 2.  

Yes

JIP:- b @&gt a.  

Error 2…

JIP:- b @&gt a.  

Yes

JIP:- 3 @&gt 2.  

Yes

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**=../2**  

_Term =.. List_

List is a list whose first element is the functor of the Term, and whose tail is the list of arguments of Term. 
If Term is an uninstantiated variable, then List must be instantiated to a list of determinate length. A compound term will be constructed from the list. The functor of the term will be the head of the list, while the arguments of the term will be the tail of the list. If Term is not a variable, then the corresponding list is constructed and unified with List.

The following call creates a compound term from the given list:

JIP:- X =.. &#0091;likes,brian,Prolog&#0093;. <enter>  

X = likes(brian, Prolog)

When a single-element list is provided, an atomic term is returned:

JIP:- X =.. &#0091;123&#0093;. <enter>  

X = 123

You can also convert a compound term into a list:

JIP:- foo(bar) =.. L. <enter>  

L = &#0091;foo, bar&#0093;

The conversion can work in both directions at once, filling in any variables automatically:

JIP:- foo(123, A, 789, bar) =.. &#0091;X, Y&#0093;. <enter>  

A = 456 ,  

X = foo ,  

Y = &#0091;789, bar&#0093;

The =../2 predicate is usually called "univ", and is widely used in meta-programming, where terms representing calls are pulled apart, modified as lists, and rebuilt into terms which are then executed.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**!/0**  

_!_

The predicate !/0 always succeeds, but it has the important side effect of removing pending choice points within the current clause and relation. Its purpose is to enable programs to commit to solutions, and to retrieve space that would otherwise be tied up in unnecessary choice points.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>


**&lt;!/0, !&gt;/0**  

_&lt;!, foo, bar, !&gt;_

Snip is a set predicates, delimited by an open snip  
 &lt;! and a close snip !&gt;. It is similar to a cut in that, when it is encountered during backtracking, it affects program execution.
When a snip is encountered during backtracking the interpreter skips over the predicates delimited by snip and program execution continue from the predicate preceding the snip.
Example:

a:- b, &lt;!, c, d, !&gt;, e.

if e fails, backtracking skips over goals c and d and retry goal b

a:- b, c, d, !, e.

if e fails, backtracking encounters the cut and the entire predicate, a fails.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**^/2**  

_X ^ Goal._

Existential quantification. ^/2 means "there exists an X such that Goal is true". This predicate is not really programmed into ^/2 at all: normally this predicate simply calls the given Goal, completely ignoring the value of X. 

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**->/2**  

_goal -> then_

Succeeds if goal succeeds and the then goal also succeeds. It performs a "local cut" after executing its first goal, preventing backtracking into it. 

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**;/2**  

_Either ; Or._

Disjunction. This predicate succeeds if either or both of its goals, Either and Or, are succeed. Either call may itself be a conjunction or disjunction, or a simple goal.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**;/2**  

_If -> Then ; Else._

IF - THEN - ELSE construct. This predicate succeeds if IF succeeds and THEN Succeeds or if IF fails and ELSE succeeds. It performs a "local cut" after executing its first goal, preventing backtracking into it.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**\+/1**  

_\+ Goal._

Logical Not. Fails if goal succeeds.
<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**abolish/1**  

_abolish(Pred)._

Delete all occurrences of the predicate Pred. Pred must be in the format name/arity.

JIP:-abolish(foo/1)

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**abolish_files/1**  

_abolish_files(Files)._

Delete all predicates defined in the files contained in the list Files

`JIP:-abolish_files(&#0091;‘foo1.pl', ‘foo2.pl'|‘foo1.pl', ‘foo2.pl'&#0093;)`

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**abort/0**  

_abort._

Abort the program that is currently being executed.
Because the abort/0 predicate directly resets all internal stacks and forces JIP to stop the execution , it is normally only used to abandon execution of a query when an error has occurred for which there is no other method of recovery. 

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**append/3**  

_append(First, Second, Whole)_

if First and Second are instantiated, the Second list is appended to the end of the First list to give the Whole list

JIP:-append(&#0091;a,b,c,d&#0093;], &#0091;1,2,3,4&#0093;, A ).
A = &#0091;a,b,c,d,1,2,3,4&#0093;.

If Whole is instantiated, the Whole list is split at an arbitrary place to form two new sub-lists First and Second. Alternative solutions will be provided on backtracking.

JIP:-append(First, Second, &#0091;a,b,c,d,1,2,3,4&#0093;).
First = &#0091;&#0093;
Second = &#0091;a,b,c,d,1,2,3,4&#0093;  

Yes. more (y/n): y

First = &#0091;a&#0093;  

Second = &#0091;b,c,d,1,2,3,4&#0093;.

If First and Whole are instantiated and the Whole list starts with the First list, then the remainder of the Whole list is returned as Second.

JIP:-append(&#0091;a,b,c,d&#0093;, Second, &#0091;a,b,c,d,1,2,3,4&#0091;).  

Second = &#0091;1,2,3,4&#0093;.

If Second and Whole are instantiated and the Whole list ends with the Second list then the beginning of the Whole list is returned as First.

JIP:-append(First, &#0091;1,2,3,4&#0093;, &#0091;a,b,c,d,1,2,3,4&#0093;).  

First = &#0091;a,b,c,d&#0093;.

If First, Second and Whole are instantiated, then test that the Whole list begins with the First list and that the remainder of the Whole list is the Second list.

JIP:-append (&#0091;a,b,c,d&#0093;, &#0091;1,2,3,4&#0093;,&#0091;a,b,c,d,1,2,3,4&#0093; ).  

yes.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**arg/3**  

_arg(N, Term, Arg) _

Unifies Arg with the Nth argument of Term. N must be a positive integer, and Term must be a compound term (or a list). The arguments are numbered 1 upwards. 

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**assert/1, assertz/1**  

_assert(clause)_

add clause to the database at the end of the sequence of clauses defining its predicate name.
clause maybe a fact:
  atom
  atom(arg1, arg2, ...)

or a rule (in that case it must be enclosed in parentheses):
   (atom:-term1,term2,...)
   (atom(arg1, arg2, ...):-term1, term2, ...)

Note: a clause defined as built-in predicate cannot be asserted

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**asserta/1**  

_asserta(clause)_

add clause to the database at the beginning of the sequence of clauses defining its predicate name.
clause maybe a fact:
  atom
  atom(arg1, arg2, ...)
or a rule (in that case it must be enclosed in parentheses):
   (atom:-term1,term2, ...)
   (atom(arg1, arg2, ...):-term1, term2, ...)
Note: a clause defined as built-in predicate cannot be asserted

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**atom/1**  

_atom(Atom)_

Succeeds if Atom is currently instantiated to an atom.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**atomic/1**  

_atomic(Term)_

Succeeds if Term is currently instantiated to an integer, float, atom or string. It will fail if term is an unbounded variable or a compound term.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**call/1**  

_call(Call)_

Calls the goal Call. Succeeds if Call succeeds, and fails otherwise.
<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**callable/1**  

_callable(Term)_

Succeeds if Term is an atom or a functor.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**char/1**  

_char(Term)_

Succeeds if Term is a character i.e. is an integer in the range &#0091;0, 255&#0093;

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

chars/1  

char(Term)

Succeeds if Term is a list of character i.e. is a list composed by integers in the range &#0091;0, 255&#0093;.
Ex. &#0091;65,66,67,68&#0093; that is equivalent to “ABCD”.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

clause/2  

clause(Head, Body)

Succeeds if there is a clause in the database whose head matches Head and whose body matches Body. 
It searches through the database until it finds the first clause whose head matches Head. The body of this clause will be unified with Body. If the matching clause is a fact, Body will be unified with the single goal true. 
The clause/2 predicate is non-deterministic. That is, it can be used to backtrack through all the clauses in the database that match a given Head and Body. It will fail when there are no (more) matching clauses. 

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

compare/3  

compare(Rel, Term1, Term2)

Succeeds if Rel is the relationship between Term1 and Term2.
The order is found according to the standard ordering of terms.
If Rel is an unbound variable, it will be bound to =, <, or > according to the relationship between Term1 and Term2 otherwise Rel must be an atom in the set {=, <, >}. In such a case compare/3 will succeed if Rel describes the relationship between Term1 and Term2.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

compile/1  

compile(filename)

Compiles the source file specified by filename. The result is a file with the extension .jip containing the compiled version of  the program specified by filename.
Compiled program can be read and load in JIProlog by load/1 predicate.
compile/1 and load/1 are very useful to distribute your Prolog program in an unreadable format (see the section "How to compile and distribute a Prolog program" in the appendix A) 

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

compound/1  

compound(Term)

Succeeds if Term is currently instantiated to a compound term. It will fail if Term is an atom, integer, float, string or an unbounded variable.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

consult/1, reconsult/1  

consult(filename), consult(&#0091;file1, file2,…&#0093;)

consult/1 loads the source file specified by filename.  

`JIP:- consult('foo.pl').{br}
Yes

JIP:- consult(&#0091;'foo.pl', ‘bar.pl'&#0093;).{br}
Yes`

Filename can be a full path, a relative path or an URL of the type:
- http://www.jiprolog/packages/hanoi.txt
- file:/user/Prolog/foo.pl
- jar://user/Prolog/prologarchive.jar#foo.pl
- loc:/resource/file.pl' for reading file inside jiprolog.jar.
Filename can be also a list of paths.
If Filename doesn't specify any extension, .pl is assumed.
reconsult/1 is identical to consult. It is defined only for compatibility with other Prolog interpreters
Note: JIProlog allows consulting files containing up to 5000 clauses. It is due to the optimization of the memory and the computational speed. If you need to consult a larger file you should declare it as an external database of clauses (see the section "How to consult a very large Prolog file" in the appendix A). 

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

cons/1  
 
cons(Term)

Succeeds if Term is currently instantiated to a list.
<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

current_output/1  

current_ooutput(Stream)

See telling/1

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

current_input/1
current_input(Stream)

See seeing/1

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

current_op/3  

current_op(Prec, Type, Name)

Succeeds when the atom Name is an operator of type Type and precedence Prec. Any of the arguments may be uninstantiated variables. 

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

declare_extern/3  

declare_extern(Bridge, Predicate, Params)

Declare the predicate specified in Predicates as external predicate linked to an external table through the bridge specified in Bridge. Params should be an atom or a string containing additional parameters to pass to the bridge (ex. name of the table).

Currently the supported bridge are:
-	jdbc
-	text
-	prolog
Ex. 

`JIP:-declare_extern(jdbc, employee/5, "sun.jdbc.odbc.JdbcOdbcDriver,jdbc:odbc:EmpoloyeeDSN,table:Employee,user,password").{br}
Yes
`

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

ensure_loaded/1  

ensure_loaded(FileName).

Loads or Consults the file specified in FileName. If FileName refers to a Prolog file it is consulted, if FileName refers to a compiled Prolog if is loaded.
If filename can be a full path, a relative path or an URL of the type:
- http://www.Prolog.com/foo.pl
- file:/user/Prolog/foo.jip
- jar://user/Prolog/prologarchive.jar#foo.pl
- loc:/resource/file.pl' %for reading file inside jiprolog.jar.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

expand_term/2  

expand_term(Term1, Term2)

Succeeds if Term1 is a grammar rule and unifies with Term2 that is the corresponding Prolog representation.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

extern/3  

extern(Pred, DBClassName, DBAttributes).

Declares Pred as an external database of clauses (i.e. a database of clauses not stored in the Prolog database but in an external device such as JDBC database, text database and so on). 
Pred must be in the format name/arity, DBClassName must be derived from JIPClausesDatabase and is the class that implements the functionality to manage the external database of clauses (see the section "How to write an external database of clauses" in the appendix A), DBAttributes specifies some attributes needed to the database (such as db filename, userid and password, etc.).

`JIP:-extern(foo/3, "MyPackage.JDBCdb", "file=foo.db+userid=me+pass=hello").`

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

halt/0, halt/1  

halt.

halt(Code).
Exits from the execution of the interpreter with the code Code.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

fail/0, false/0  


Always fails. Can be used to force backtracking in a query.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

float/1  

float(Term)

Succeeds if Term is currently instantiated to a float number

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

functor/1  

functor(Term)

Succeeds if Term is currently instantiated to a functor

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

functor/3  

functor(Term, Name, Arity)

Succeeds if Term is a functor with the specified Name and Arity.
If Term is an uninstantiated variable, then Name must be an atom and Arity must be an integer greater than 0. If Arity is greater than 0, then Term will be bound to a compound term whose functor is the term Name, and with arity Arity. Each argument of this compound term will be a distinct unbounded variable.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

garbage_collect/0  

garbage_collect.

Invokes the immediate garbage collection of the memory area.
Note: when a program is running automatic garbage collection will always be done.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

get/1  

get(Char)

Read a char from the current input stream and unify it to Char. 

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

ground/1  

ground(Term)

Succeeds if Term has no uninstantiated variables. 

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

integer/1  

integer(Term)

Succeeds if Term is currently instantiated to an integer number.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

is/2  

exp1 is exp2

Evaluates the expression exp2 and unifies the result with the value of the expression exp1.
An arithmetic expression can be a number or an arithmetic function.
Note: if exp2 contains some uninstantiated variable is/2 raise an exception.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

length/2  

length(List, Length)

gets the length of a Prolog term. 
The length/2 predicate can also be used to create a list of either a specified or infinite length.
If Term is unbound and Length is an integer, Term will be unified with a list of variables of the specified Length.

`JIP:- length( Term, 3 ).{br}
Term = &#0091;_32356,_32358,_32360&#0093;{br}
`

If both Term and Length are unbound, Term will be unified, through backtracking, with a list of variables of infinite Length:

`JIP:- length( Term, Length ). 
Term = &#0091;&#0093; ,
Length = 0
Yes. more (y/n)?: y

Term = &#0091;_32580&#0093; ,
Length = 1 ;
Yes. more (y/n)?: y

Term = &#0091;_32580,_34760&#0093; ,
Length = 2`

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

load/1  

load(FileName)

Loads a compiled Prolog file (.jip).
compile/1 and load/1 are very useful to distribute your Prolog program in an unreadable format (see the section "How to compile and distribute a Prolog program" in the appendix A)

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

load_files/1  

load(FileList)

Loads all files in FileList

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

load_library/1  

load_library(FileName)

Load an extensions library. The library should be a valid .jar file containing a set of extension classes.
If in the .jar there is a file named init.pl it is consulted as any other Prolog file. 

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

lst/1  

lst(Term)

Succeeds if Term is currently instantiated to a list.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

member/2  

member(element, list)

Succeeds if element is a member of the list list.
If element is instantiated, member/2 will check that it is a member of the list (if list is a variable, it will be bound to a list that contains element).
If element is a variable, it will be bound to the first element of list. On backtracking, it will be bound to successive elements of list.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

module/2  

:-module(moduleName, ExportList ).

Defines the name of the current module and declares the list of exported predicates.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

module_transparent/1  

:-module_transparent ExportList.

Defines the predicates specified in ExportList as module_transparent.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

multifile/1  

multifile(Pred).

Defines the predicate specified in Pred as a predicate that can be declared in more files.

:-multifile(foo/2).

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

nil/1  

nil(Term)

Succeeds if Term is instantiated to &#0091;&#0093;.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

nl/0  

nl

Writes a carriage return followed by line feed to the current stream.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>
nl/1  
 
nl(Handle)

Writes a line-feed to the output stream pointed by Handle.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

nonvar/1  
 
nonvar(Term)

Succeeds if Term is instantiated to a non variable term.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

not/1, \+/1  

not Term

Logical not. Succeeds if predicate fails and vice versa. It is defined as:

`not(Call):-call(Call), !, fail.
not(Call).`

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

notify/2  

notify(Exp, Term)

Notify the JIPEventListeners that an Event occurred with ID in the expression Exp and term in Term

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

number/1  

number(Term)

Succeeds if Term is instantiated to a float or an integer number.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

op/3  

op(Prec, Type, Name)

Declares an operator with a given type and precedence. The Name argument must be an atom that is the name of the operator. The Prec must be an integer between 0 and 1199, and whose type is Type.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

open/3  

open(File, Mode, Handle)

Opens a file as defined in Mode and unify Handle with an handle to that file.
Mode can assume the following values: 
read to open an input stream
write to open an output stream

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

phrase/2  

phrase(Phrase, List)

Invokes the currently defined grammar rules in order to parse a sequence of symbols.
It succeeds if List is a phrase of type Phrase (according to the current grammar rules).

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

phrase/3  

phrase(Phrase, List, Rest)

Invokes the currently defined grammar rules in order to parse a sequence of symbols.
It succeeds when the list List starts with a phrase of type Phrase, according to the currently defined grammar rules. Rest is that part of List that is left over after you have found the phrase.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

put/1  

put(Char).

Writes to the current output stream the character whose ASCII code is Char.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

read/1  

read(Term)
 
Reads the next term from the current input stream and unifies with Term. In the input stream, the term must be followed by a dot ('.') and at least one white space character. The dot and white space character are read in but are not considered part of the term.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

repeat/0  

repeat

Succeeds when called and on backtracking. Any calls which textually precede the repeat in the body of a clause will never be reached on backtracking. 
It is defined as:

`repeat.
repeat :- repeat.`

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

repeat/1  

repeat(Count)

Succeeds when initially called, and succeeds for the given “Count” of times on backtracking. 

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

retract/1  

retract(clause)

Searches for the first clause in the database that matches clause. If such a clause is found, it is deleted. Any variables in clause are bound as a result of the unification. This predicate is non-deterministic. On backtracking there is an attempt to find and delete another matching clause. This search always starts at the beginning of the list of clauses for the relation name of clause. So all clauses asserted between the retract and the redo of the call (even if added using asserta/1) are candidates for deletion on the redo. The call to retract/1 fails when there are no (more) clauses that match clause.
A clause defined as built-in predicate cannot be retracted.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

retractall/1  

 retractall(head)

Deletes every clause in the database whose head matches head. Variables in head are left uninstantiated by the call. On backtracking there is no attempt to redo the call, even though matching clauses may have been asserted. 
A clause defined as built-in predicate cannot be retracted.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

retractone/1  

retractone(clause)

Searches for the first clause in the database that matches clause. If such a clause is found, it is deleted. Any variables in clause are bound as a result of the unification. Differently from retract This predicate is deterministic. On backtracking there is no attempt to find another matching clause. 

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

reverse/2  

reverse(List, RevList)

Succeeds if RevList unify with is the reverse of List.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

searchpath/1  

searchpath (Path)

Set or get current search path. The search path is the directory where consult/1, load/1, tell/1/2 and see/1/2  search for files. If Path is an unbounded variable Path is bound to the current search path. If Path is an atom representing a valid path the search path is set to its value.
Path can be a relative path or an absolute path of the form
- d:\Prolog\
- http://www.prolog.com
- file:/user/prolog
- jar://user/prolog/prologarchive.jar

`JIP:-searchpath(X).
Yes
X = file:/c:/jiprolog
JIP:-searchpath('c:/code/myprolog/').
Yes`

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

simple/1  

simple(Term)

Succeeds if Term is an atom, a number or a variable.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

true/0  

true

Always succeeds.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

unconsult/1  

unconsult(filename)
 
Abolishes all clauses previously consulted or loaded in the file specified by FileName.  
<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

unify/2  

unify(term1, term2)

Succeeds if Term1 unify with Term2
It is defined as =/2

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

unload/1  

unload(FileName) 
Abolishes all clauses previously consulted or loaded in the file specified by FileName.  

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

var/1  

var(Term).

Succeeds if Term is instantiated to a variable.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

ver/1  

ver(X)

Unifies X with JIProlog version number.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

write/1  
 
write(Term)

Writes the term Term to the current output stream. If Term will be read by read/1 or read/2, the call write(‘.') is needed.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

write_canonical/1  

write_canonical(Term)
   
Writes the Term in canonical way, i.e. without considering any operator definitions.

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

xcall/2  

xcall(ClassName, Params).

Create an instance of the extension class (a class derived from JIPXCall class) specified in ClassName and calls the method JIPXCall.unify passing the Params argument. If unify succeeds the method JIPXCall.unify bind is called to bind Params to some term.
The developer can create your own extension class simply deriving his class from the JIPXCall class 
See the section "How to write a custom predicates"

`xcall(‘my.package.MyRandomNumGen', &#0091;1, 6, Rand&#0093;).`

Creates an instance of the class "my.package.MyRandomNumGen" passing it the list `&#0091;1, 6, Rand&#0093;`

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>
