
Properties of procedures:  

`dynamic/1, multifile/1, discontiguous/1, set_prolog_flag/1 `

format and syntax of read-terms

`op/3, char_conversion/2`

A goal to be executed after the Prolog file has been prepared for execution:

`initialization/1`

Another unit of Prolog file to be prepared for execution:

`include/1, ensure_loaded/1`

`:- dynamic(PI).`

PI is a predicate indicator, predicate indicator sequence, or predicate indicator list. Each procedure identified by PI is dynamic. 

The predicates abolish/1, clause/2, asserta/1, assertz/1 and retract/1 may be applied to these predicates without raising a permission_error.

`:- multifile(PI).`

PI is a predicate indicator, predicate indicator sequence, or predicate indicator list. Each procedure identified by PI may be defined by clauses that are contained in more than one Prolog file.

`:- discontiguous(PI).`

PI is a predicate indicator, predicate indicator sequence, or predicate indicator list. Each procedure identified by PI may be defined by clauses which are not consecutive in the Prolog file.

`:- op(Priority, OpSpecifier, Operator).`

The arguments Priority, OpSpecifier, and Operator are as the corresponding arguments of the built-in predicate op/3. The effect on the operator table is to be the same.

`:- char_conversion(InChar,OutChar).`

The arguments InChar and OutChar are as for the builtin predicate char_conversion/2, the effect on the character conversion table is the same.

A live example using this directive.

`:- initialization(Goal).`

The goal Goal is to be executed immediately after the Prolog text has been prepared for execution. If there are several such directives the order in which the goals is executed is implementation defined.

`:- include(PrologFile).`

The Prolog text identified by PrologText is to be textually included at this point of the current Prolog text.

`:- ensure_loaded(PrologFile)`

The Prolog text identified by PrologText must be prepared for execution (exactly once) with the current Prolog text. This directive is idempotent.

`:- set_prolog_flag(Flag, Value)`

The Prolog flag Flag shall have is value set to Value.
