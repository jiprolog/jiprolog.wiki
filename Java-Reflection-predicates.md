## create_object/3

create_object(ConstructorProto, Params, Handle)

Creates the object specified in `ConstructorProto` calling the constructor whose prototype matches with the given one with the parameters specified in `Params`. If creation succeeds Handle is unified with a reference to the created object.

`ConstructorProto` can be a functor or an atom. In the former case the functor name specifies the class name while the parameters specify the class of the constructor parameters. In the latter case default constructor is used and Params must be `[]`. 

Example:

```logtalk
% this is not needed with JIPrologIDE and JIPConsole
JIP:-load_library('jipxreflect.jar').
Yes

JIP:-create_object('java.lang.String'('java.lang.String'), 'Hello World', Handle).
Yes
Handle = #12345

JIP:-create_object('java.lang.StringBuffer', [], Handle). 
Yes
Handle = #67890`
```

## invoke/4

invoke(Handle, MethodProto, Params, RetVal)

Invokes the method specified in `MethodProto` on the object or class referenced by `Handle` passing the parameters specified in `Params`. If the invocation succeeds RetVal is unified with the value returned by the method. `Handle` can be a reference to an object obtained by `create_object/3` or can be a class name. The former case causes a call to an object method. The latter case causes a call to class method (static).
`MethodProto` can be a functor or an atom. In the former case the functor name specifies the method name while the parameters specify the class of the method parameters. In the latter case method is assumed having no parameters and `Params` must be `[]`.
Es.

```logtalk
JIP:-invoke('#12345', substring(int, int), [0, 5], RetVal).
Yes
RetVal = Hello

JIP:-invoke('java.lang.String', valueOf(int), &#0091;5&#0093, RetVal).
Yes
RetVal = 5
```

## get/3

get(Handle, FieldName, Value)

Gets the value of a field related to the object or class referenced by `Handle`.
`Handle` can be a reference to an object obtained by `create_object/3` or can be a class name (static)

Example:

```logtalk
JIP:-get('#12345', myName, Value).
Yes
Value = Ugo

JIP:-get('java.io.File', separator, Value).
Yes
Value = \`
```

## get_class/2

get_class(Handle, ClassName)

Retrieves the class of the object specified in `Handle`.

Example:

```logtalk
JIP:-get_class('#12345', ClassName).
Yes
ClassName = java.lang.String
```

## get_constructors/2

get_constructors(Handle, MethodList)

Retrieves the constructors of an object or class. `Handle` can be a reference to an object obtained by `create_object/3` or can be a class name.

Example:

```logtalk
JIP:-get_constructors('java.lang.Integer', X).
Yes
X = [java.lang.Integer(java.lang.String), java.lang.Integer(int)]
```


## get_methods/2

get_methods(Handle, MethodList)

Retrieves the methods of an object or class.
Handle can be a reference to an object obtained by create_object/3 or can be a class name.

Example:

```logtalk
JIP:-get_methods('java.lang.Object', MethodList).
Yes
MethodList = [hashCode, getClass, wait(long, int), wait, wait(long), equals(java.lang.Object), toString, notify, notifyAll]
```


## get_fields/2

get_fields(Handle, FieldList)

Retrieves the fields of an object or class.
Handle can be a reference to an object obtained by `create_object/3` or can be a class name.

Example:

```logtalk
JIP:-get_fields('java.lang.String',X).
Yes
X = &#0091;CASE_INSENSITIVE_ORDER&#0093;
```


## set/3

set(Handle, FieldName, Val)

Sets the value of a field related to the object or class referenced by `Handle`.
`Handle` can be a reference to an object obtained by `create_object/3` or can be a class name (static)

Example:

```logtalk
JIP:-set('#12345', myName, ugo).
Yes
```


## release_object/1

release_object(Handle)

Releases the object referenced by `Handle`. The Java Garbage Collector will free the related memory.

```logtalk
JIP:-release_object('#12345').
Yes
```
