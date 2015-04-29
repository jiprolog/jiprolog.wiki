##\+/1

\+ Goal

Logical Not. Fails if goal succeeds.


##false/0  

Always fails. Can be used to force backtracking in a query.


##once/1

once(Goal)


##repeat/0  

repeat

Succeeds when called and on backtracking. Any calls which textually precede the repeat in the body of a clause will never be reached on backtracking. 
It is defined as:

```logtalk
repeat.
repeat :- repeat.
```


##repeat/1  

repeat(Count)

Succeeds when initially called, and succeeds for the given `Count` of times on backtracking. 
