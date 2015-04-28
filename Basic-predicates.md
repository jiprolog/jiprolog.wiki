##=/2

_term1 = term2_

Succeeds if term1 and term2 unify.
The following example tests that two given lists can be unified, and binds the variables as required:

JIP:- [1,X,Y] = [Z,2,3].  

yes  

X = 2  

Y = 3  

Z = 1

##\=/2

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

## (#)/2

_term1  term2_

Succeeds if term1 is identical to term2. No variables in term1 and term2 are bound as a result of the testing.
The following call succeeds because both given terms are identical:

JIP:- foo(A,B) #  foo(A,B).  

A = _? ,  

B = _?  


The following call fails, because the terms are not identical:

JIP:- foo(A,a)  foo(A,B).  

no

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

**>/2, </2, >=/2, <=/2, =:=/2, =\=/2**  

_exp1 > exp2_

Succeeds if the relation between arithmetic expression exp1 exp2 is the same as indicated by the operator.
An arithmetic expression can be a number or an arithmetic function.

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

**=../2**  

_Term =.. List_

List is a list whose first element is the functor of the Term, and whose tail is the list of arguments of Term. 
If Term is an uninstantiated variable, then List must be instantiated to a list of determinate length. A compound term will be constructed from the list. The functor of the term will be the head of the list, while the arguments of the term will be the tail of the list. If Term is not a variable, then the corresponding list is constructed and unified with List.

The following call creates a compound term from the given list:

JIP:- X =.. [likes,brian,Prolog]. <enter>  

X = likes(brian, Prolog)

When a single-element list is provided, an atomic term is returned:

JIP:- X =.. [123]. <enter>  

X = 123

You can also convert a compound term into a list:

JIP:- foo(bar) =.. L. <enter>  

L = [foo, bar]

The conversion can work in both directions at once, filling in any variables automatically:

JIP:- foo(123, A, 789, bar) =.. [X, Y]. <enter>  

A = 456 ,  

X = foo ,  

Y = [789, bar]

The =../2 predicate is usually called "univ", and is widely used in meta-programming, where terms representing calls are pulled apart, modified as lists, and rebuilt into terms which are then executed.

**!/0**  

_!_

The predicate !/0 always succeeds, but it has the important side effect of removing pending choice points within the current clause and relation. Its purpose is to enable programs to commit to solutions, and to retrieve space that would otherwise be tied up in unnecessary choice points.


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

**^/2**  

_X ^ Goal._

Existential quantification. ^/2 means "there exists an X such that Goal is true". This predicate is not really programmed into ^/2 at all: normally this predicate simply calls the given Goal, completely ignoring the value of X. 

**->/2**  

_goal -> then_

Succeeds if goal succeeds and the then goal also succeeds. It performs a "local cut" after executing its first goal, preventing backtracking into it. 

**;/2**  

_Either ; Or._

Disjunction. This predicate succeeds if either or both of its goals, Either and Or, are succeed. Either call may itself be a conjunction or disjunction, or a simple goal.

**;/2**  

_If -> Then ; Else._

IF - THEN - ELSE construct. This predicate succeeds if IF succeeds and THEN Succeeds or if IF fails and ELSE succeeds. It performs a "local cut" after executing its first goal, preventing backtracking into it.

**\+/1**  

_\+ Goal._

Logical Not. Fails if goal succeeds.

##abort/0

_abort._

Abort the program that is currently being executed.
Because the abort/0 predicate directly resets all internal stacks and forces JIP to stop the execution , it is normally only used to abandon execution of a query when an error has occurred for which there is no other method of recovery. 

##arg/3

_arg(N, Term, Arg) _

Unifies Arg with the Nth argument of Term. N must be a positive integer, and Term must be a compound term (or a list). The arguments are numbered 1 upwards. 

##call/1

_call(Call)_

Calls the goal Call. Succeeds if Call succeeds, and fails otherwise.

##compare/3  

compare(Rel, Term1, Term2)

Succeeds if Rel is the relationship between Term1 and Term2.
The order is found according to the standard ordering of terms.
If Rel is an unbound variable, it will be bound to =, <, or > according to the relationship between Term1 and Term2 otherwise Rel must be an atom in the set {=, <, >}. In such a case compare/3 will succeed if Rel describes the relationship between Term1 and Term2.

##current_output/1  

current_output(Stream)

See telling/1

##current_input/1

current_input(Stream)

See seeing/1

##current_op/3  

current_op(Prec, Type, Name)

Succeeds when the atom Name is an operator of type Type and precedence Prec. Any of the arguments may be uninstantiated variables. 

##declare_extern/3  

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

##ensure_loaded/1  

ensure_loaded(FileName).

Loads or Consults the file specified in FileName. If FileName refers to a Prolog file it is consulted, if FileName refers to a compiled Prolog if is loaded.
If filename can be a full path, a relative path or an URL of the type:
- http://www.Prolog.com/foo.pl
- file:/user/Prolog/foo.jip
- jar://user/Prolog/prologarchive.jar#foo.pl
- loc:/resource/file.pl' %for reading file inside jiprolog.jar.

##expand_term/2  

expand_term(Term1, Term2)

Succeeds if Term1 is a grammar rule and unifies with Term2 that is the corresponding Prolog representation.

##extern/3  

extern(Pred, DBClassName, DBAttributes).

Declares Pred as an external database of clauses (i.e. a database of clauses not stored in the Prolog database but in an external device such as JDBC database, text database and so on). 
Pred must be in the format name/arity, DBClassName must be derived from JIPClausesDatabase and is the class that implements the functionality to manage the external database of clauses (see the section "How to write an external database of clauses" in the appendix A), DBAttributes specifies some attributes needed to the database (such as db filename, userid and password, etc.).

`JIP:-extern(foo/3, "MyPackage.JDBCdb", "file=foo.db+userid=me+pass=hello").`

##halt/0, halt/1  

halt.

halt(Code).
Exits from the execution of the interpreter with the code Code.

##fail/0, false/0  


Always fails. Can be used to force backtracking in a query.

##functor/3  

functor(Term, Name, Arity)

Succeeds if Term is a functor with the specified Name and Arity.
If Term is an uninstantiated variable, then Name must be an atom and Arity must be an integer greater than 0. If Arity is greater than 0, then Term will be bound to a compound term whose functor is the term Name, and with arity Arity. Each argument of this compound term will be a distinct unbounded variable.

##garbage_collect/0  

garbage_collect.

Invokes the immediate garbage collection of the memory area.
Note: when a program is running automatic garbage collection will always be done.

##is/2  

exp1 is exp2

Evaluates the expression exp2 and unifies the result with the value of the expression exp1.
An arithmetic expression can be a number or an arithmetic function.
Note: if exp2 contains some uninstantiated variable is/2 raise an exception.

##module/2  

:-module(moduleName, ExportList ).

Defines the name of the current module and declares the list of exported predicates.

##module_transparent/1  

:-module_transparent ExportList.

Defines the predicates specified in ExportList as module_transparent.

##multifile/1  

multifile(Pred).

Defines the predicate specified in Pred as a predicate that can be declared in more files.

:-multifile(foo/2).

##nl/0  

nl

Writes a carriage return followed by line feed to the current stream.

##nl/1  
 
nl(Handle)

Writes a line-feed to the output stream pointed by Handle.

##not/1, \+/1  

not Term

Logical not. Succeeds if predicate fails and vice versa. It is defined as:

`not(Call):-call(Call), !, fail.
not(Call).`

##notify/2  

notify(Exp, Term)

Notify the JIPEventListeners that an Event occurred with ID in the expression Exp and term in Term

##op/3  

op(Prec, Type, Name)

Declares an operator with a given type and precedence. The Name argument must be an atom that is the name of the operator. The Prec must be an integer between 0 and 1199, and whose type is Type.

##open/3  

open(File, Mode, Handle)

Opens a file as defined in Mode and unify Handle with an handle to that file.
Mode can assume the following values: 
read to open an input stream
write to open an output stream

##read/1  

read(Term)
 
Reads the next term from the current input stream and unifies with Term. In the input stream, the term must be followed by a dot ('.') and at least one white space character. The dot and white space character are read in but are not considered part of the term.

##repeat/0  

repeat

Succeeds when called and on backtracking. Any calls which textually precede the repeat in the body of a clause will never be reached on backtracking. 
It is defined as:

`repeat.
repeat :- repeat.`

##repeat/1  

repeat(Count)

Succeeds when initially called, and succeeds for the given “Count” of times on backtracking. 

##unify/2  

unify(term1, term2)

Succeeds if Term1 unify with Term2
It is defined as =/2

##ver/1  

ver(X)

Unifies X with JIProlog version number.

##write/1  
 
write(Term)

Writes the term Term to the current output stream. If Term will be read by read/1 or read/2, the call write('.') is needed.

##write_canonical/1  

write_canonical(Term)
   
Writes the Term in canonical way, i.e. without considering any operator definitions.

##xcall/2  

xcall(ClassName, Params).

Create an instance of the extension class (a class derived from JIPXCall class) specified in ClassName and calls the method JIPXCall.unify passing the Params argument. If unify succeeds the method JIPXCall.unify bind is called to bind Params to some term.
The developer can create your own extension class simply deriving his class from the JIPXCall class 
See the section "How to write a custom predicates"

`xcall('my.package.MyRandomNumGen', [1, 6, Rand]).`

Creates an instance of the class "my.package.MyRandomNumGen" passing it the list `[1, 6, Rand]`
