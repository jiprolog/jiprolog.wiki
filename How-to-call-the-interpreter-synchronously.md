```java
    // New instance of Prolog engine
    JIPEngine jip = new JIPEngine();
            
    JIPTerm query = null;
            
    try
    {            
        // parse query
        JIPTermParser parser = jip.getTermParser();
        query = parser.parseTerm("write(‘hello world'), nl.");
    }
    catch(JIPSyntaxErrorException ex)
    {
        // there is a syntax error in the query
        ex.printStackTrace();
        System.exit(0);
    }
                    
    // open a synchronous query
    JIPQuery jipQuery = jip.openSynchronousQuery(query);
    JIPTerm solution;
            
    // Loop while there is another solution
    while (!jipQuery.hasMoreChoicePoints())
    {
        solution = jipQuery.nextSolution();
        System.out.println(solution);
    }
```
