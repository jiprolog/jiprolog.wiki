
`create_object(ConstructorProto, Params, Handle)`

Creates the object specified in ConstructorProto calling the constructor whose prototype matches with the given one with the parameters specified in Params. If creation succeeds Handle is unified with a reference to the created object.

ConstructorProto can be a functor or an Atom. In the former case the functor name specifies the class name while the parameters specify the class of the constroctor parameters. In the latter case default constructor is used and Params must be &#0091;&#0093;.

Es.:

`JIP:-load_library(‘jipxreflect.jar') % this is not needed with JIPrologIDE and JIPConsole{br}
Yes

JIP:-create_object(‘java.lang.String'(‘java.lang.String'), &#0091;‘Hello World'&#0093;, Handle).{br} 
Yes{br}
Handle = #12345

JIP:-create_object(‘java.lang.StringBuffer', &#0091;&#0093;, Handle).{br} 
Yes{br}
Handle = #67890`

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**invoke/4**

`invoke(Handle, MethodProto, Params, RetVal)`

Invokes the method specified in MethodProto on the object or class referenced by Handle passing the parameters specified in Params. If the invocation succeeds RetVal is unified with the value returned by the method.
Handle can be a reference to an object obtained by create_object/3 or can be a class name. The former case causes a call to an object method. The latter case causes a call to class method (static).
MethodProto can be a functor or an Atom. In the former case the functor name specifies the method name while the parameters specify the class of the method parameters. In the latter case method is assumed having no parameters and Params must be &#0091;&#0093;.
Es.

`JIP:-invoke(‘#12345', substring(int, int), &#0091;0, 5&#0093;, RetVal).{br}
Yes{br}
RetVal = Hello

JIP:-invoke(‘java.lang.String', valueOf(int), &#0091;5&#0093, RetVal).{br}
Yes{br}
RetVal = 5`

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**get/3**

`get(Handle, FieldName, Val)`

Gets the value of a field related to the object or class referenced by Handle.
Handle can be a reference to an object obtained by create_object/3 or can be a class name (static)

Es.:

`JIP:-get(‘#12345', myName, Val).{br}
Yes{br}
Val = Ugo

JIP:-get(‘java.io.File', separator, Val).{br}
Yes{br}
Val = \`

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**get_class/2**

`get_class(Handle, ClassName)`

Retrieves the class of the object specified in Handle

Es.:

`JIP:-get_class(‘#12345', ClassName).{br}
Yes{br}
ClassName = java.lang.String
`

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>_

**get_constructors/2**

`get_constructors(Handle, MethodList)`

Retrieves the constructors of an object or class.
Handle can be a reference to an object obtained by create_object/3 or can be a class name.

Es.:

`JIP:-get_constructors('java.lang.Integer', X).{br}
Yes{br}
X = &#0091;java.lang.Integer(java.lang.String), java.lang.Integer(int)&#0093;
`

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**get_methods/2**

`get_methods(Handle, MethodList)`

Retrieves the methods of an object or class.
Handle can be a reference to an object obtained by create_object/3 or can be a class name.

`Es.:

JIP:-get_methods('java.lang.Object', MethodList).{br}
Yes{br}
MethodList = &#0091;hashCode, getClass, wait(long, int), wait, wait(long), equals(java.lang.Object), toString, notify, notifyAll&#0093;
`

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**get_fields/2**

`get_fields(Handle, FieldList)`

Retrieves the fields of an object or class.
Handle can be a reference to an object obtained by create_object/3 or can be a class name.

Es.:

`JIP:-get_fields('java.lang.String',X).{br}
Yes{br}
X = &#0091;CASE_INSENSITIVE_ORDER&#0093;
`

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**set/3**

`set(Handle, FieldName, Val)`

Sets the value of a field related to the object or class referenced by Handle.
Handle can be a reference to an object obtained by create_object/3 or can be a class name (static)

Es.:

`JIP:-set(‘#12345', myName, ugo).
Yes
`

<span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span><span style="text-decoration:underline">_</span>

**release_object/1**

`release_object(Handle)`

Releases the object referenced by Handle. Java Garbage Collector will free the related memory.

`JIP:-release_object(‘#12345').{br}
Yes
`
