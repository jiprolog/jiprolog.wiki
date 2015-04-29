
## abolish_files/1

abolish_files(Files)

Delete all predicates defined in the files contained in the list `Files`.

```logtalk
JIP:-abolish_files(['foo.pl', 'bar.pl'])
```

## compile/1  

compile(File)

Compiles the source file specified by filename. The result is a file with the extension `.jip` containing the compiled version of  the program specified by filename.
Compiled program can be read and load in JIProlog using the `load/1` predicate.
The `compile/1` and `load/1` predicates are useful to distribute your Prolog program in an unreadable format (see the section [How to compile and distribute a Prolog program](How-to-compile-and-distribute-a-Prolog-program)). 

## consult/1, reconsult/1

consult(File)
consult([File1, File2, ...])

Loads a source file or a list of source files.  

```logtalk
JIP:- consult('foo.pl').
Yes

JIP:- consult(['foo.pl', 'bar.pl']).
Yes
```

A file can be specified using a full path, a relative path, or an URL of the type:

- `http://www.jiprolog.com/packages/hanoi.txt`
- `file:/user/Prolog/foo.pl`
- `jar://user/Prolog/prologarchive.jar#foo.pl`
- `loc:/resource/file.pl` for reading file inside jiprolog.jar.

If no file name extension is specified, `.p`l is assumed.
The predicate `reconsult/1` is identical to `consult/1`. It is defined only for compatibility with other Prolog interpreters.

Note: JIProlog allows consulting files containing up to 5000 clauses. It is due to the optimization of the memory and the computational speed. If you need to consult a larger file you can declare it as an external database of clauses (see the section [How to compile and distribute a Prolog program](How-to-compile-and-distribute-a-Prolog-program)). 


## ensure_loaded/1  

ensure_loaded(File)

Loads or consults the file specified in `File`. If `File` refers to a Prolog file it is consulted. If `File` refers to a compiled Prolog if is loaded.
The filename can be a full path, a relative path, or an URL of the type:

- `http://www.Prolog.com/foo.pl`
- `file:/user/Prolog/foo.jip`
- `jar://user/Prolog/prologarchive.jar#foo.pl`
- `loc:/resource/file.pl` for reading file inside jiprolog.jar.


## load/1

load(File)

Loads a compiled Prolog file (`.jip`).
The `compile/1` and `load/1` predicates are useful for distributing a Prolog program in an unreadable format (see the section [How to compile and distribute a Prolog program](How-to-compile-and-distribute-a-Prolog-program)).

## load_files/1

load_files(Files)

Loads all files in the list `Files`.

## load_library/1

load_library(File)

Load an extensions library. The library should be a valid `.jar` file containing a set of extension classes. If in the `.jar` there is a file named `init.pl` it is consulted as any other Prolog file. 

## searchpath/1  

searchpath(Path)

Set or get the current search path. The search path is the directory where `consult/1`, `load/1`, `tell/1-2`, and `see/1-2`  search for files. If `Path` is an unbounded variable, `Path` will be bound to the current search path. If `Path` is an atom representing a valid path the search path is set to its value. `Path` can be a relative path or an absolute path of the form:

- `d:\Prolog\`
- `http://www.prolog.com`
- `file:/user/prolog`
- `jar://user/prolog/prologarchive.jar`

```logtalk
JIP:-searchpath(X).
Yes
X = file:/c:/jiprolog
JIP:-searchpath('c:/code/myprolog/').
Yes
```

## unconsult/1  

unconsult(File)
 
Abolishes all clauses previously consulted or loaded in the file specified by `File`.  


## unload/1  

unload(File)

Abolishes all clauses previously consulted or loaded in the file specified by `File`.  
