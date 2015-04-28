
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

##compare/3  

compare(Rel, Term1, Term2)

Succeeds if Rel is the relationship between Term1 and Term2.
The order is found according to the standard ordering of terms.
If Rel is an unbound variable, it will be bound to =, <, or > according to the relationship between Term1 and Term2 otherwise Rel must be an atom in the set {=, <, >}. In such a case compare/3 will succeed if Rel describes the relationship between Term1 and Term2.
