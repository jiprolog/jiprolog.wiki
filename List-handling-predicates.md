
##append/3

_append(First, Second, Whole)_

if First and Second are instantiated, the Second list is appended to the end of the First list to give the Whole list

JIP:-append([a,b,c,d]], [1,2,3,4], A ).
A = [a,b,c,d,1,2,3,4].

If Whole is instantiated, the Whole list is split at an arbitrary place to form two new sub-lists First and Second. Alternative solutions will be provided on backtracking.

JIP:-append(First, Second, [a,b,c,d,1,2,3,4]).
First = []
Second = [a,b,c,d,1,2,3,4]  

Yes. more (y/n): y

First = [a]  

Second = [b,c,d,1,2,3,4].

If First and Whole are instantiated and the Whole list starts with the First list, then the remainder of the Whole list is returned as Second.

JIP:-append([a,b,c,d], Second, [a,b,c,d,1,2,3,4[).  

Second = [1,2,3,4].

If Second and Whole are instantiated and the Whole list ends with the Second list then the beginning of the Whole list is returned as First.

JIP:-append(First, [1,2,3,4], [a,b,c,d,1,2,3,4]).  

First = [a,b,c,d].

If First, Second and Whole are instantiated, then test that the Whole list begins with the First list and that the remainder of the Whole list is the Second list.

JIP:-append ([a,b,c,d], [1,2,3,4],[a,b,c,d,1,2,3,4] ).  

yes.

##cons/1  
 
cons(Term)

Succeeds if Term is currently instantiated to a list.

##length/2  

length(List, Length)

gets the length of a Prolog term. 
The length/2 predicate can also be used to create a list of either a specified or infinite length.
If Term is unbound and Length is an integer, Term will be unified with a list of variables of the specified Length.

`JIP:- length( Term, 3 ).{br}
Term = [_32356,_32358,_32360]{br}
`

If both Term and Length are unbound, Term will be unified, through backtracking, with a list of variables of infinite Length:

`JIP:- length( Term, Length ). 
Term = [] ,
Length = 0
Yes. more (y/n)?: y

Term = [_32580] ,
Length = 1 ;
Yes. more (y/n)?: y

Term = [_32580,_34760] ,
Length = 2`

##lst/1  

lst(Term)

Succeeds if Term is currently instantiated to a list.

##member/2  

member(element, list)

Succeeds if element is a member of the list list.
If element is instantiated, member/2 will check that it is a member of the list (if list is a variable, it will be bound to a list that contains element).
If element is a variable, it will be bound to the first element of list. On backtracking, it will be bound to successive elements of list.

##nil/1  

nil(Term)

Succeeds if Term is instantiated to [].

##reverse/2  

reverse(List, RevList)

Succeeds if RevList unify with is the reverse of List.
