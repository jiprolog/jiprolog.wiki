To compile a file you should use `compile/1` predicate:

```logtalk
JIP:-compile('myprologfile.pl').
```

The result is a compiled file called `myprologfile.jip`. To load a compiled file you should use `load/1` predicate:

```logtalk
JIP:-load('myprologfile.jip').
```
