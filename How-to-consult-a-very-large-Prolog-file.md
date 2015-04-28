```logtalk
JIP:- extern(yourpredicate/n, 'com.ugos.JIProlog.extensions.database.PrologClausesDatabase'
"yourprologfile.pl").
yes
```

In this way `yourpredicate/n` is linked to the facts in `yourprologfile.pl` and can be used as a standard predicate.

Note that in this version Prolog file should contain only facts without comments or rules. See the example `database` in the `samples` directory.
