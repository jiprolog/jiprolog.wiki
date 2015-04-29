
```java
Enumeration JIPTermParser.parseStream(InputStream ins, String strStreamName)
```

creates an enumeration of Prolog terms from the given Prolog stream (if in the stream there is a syntax error  it raises a `JIPSyntaxErrorException`).

The following is a valid parsing procedure:

```java
JIPEngine engine = new JIPEngine();

JIPTermParser termParser = engine.getTermParser();

FileInputStream fins = new FileInputStream("myprologfile.pl");

Enumeration enum = termParser.parseStream(fins, "myprologfile.pl");
```
