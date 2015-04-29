```java
public class MyCustomBuiltIn extends JIPXCall
```
and implement two abstract methods:

```java
boolean JIPXCall.unify(JIPCons params, Hashtable varsTbl)

boolean JIPXCall.hasMoreChoicePoints()
```

The first one is called when the interpreter unifies the custom predicate giving the parameter passed in params. The second one is called to check if the predicate has another choice-point on backtracking. For example consider the predicate `sumall/2` that sums all numbers in the list passed as first parameter and unifies the result with the second one. The method unify returns true if the first parameter is a list of numbers and if the second parameter unifies with the sum. Finally, because the sum can be made in only one way, thus it gives only one result, the method `hasMoreChoicePoints()` must return false.

See the section [How to write a custom built-in predicate](How-to-write-a-custom-built-in-predicate) for more information.
