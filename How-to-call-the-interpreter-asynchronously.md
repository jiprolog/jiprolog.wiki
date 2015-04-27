
    // New instance of Prolog engine
    JIPEngine jip = new JIPEngine();
            
    JIPTerm query = null;
            
    try
    {            
        // parse query
        JIPTermParser parser = jip.getTermParser();
        query = parser.parseTerm("?- write('hello world'), nl.");
    }
    catch(JIPSyntaxErrorException ex)
    {
        // there is a syntax error in the query
        ex.printStackTrace();
        System.exit(0);
    }
    
    // add listeners previously instantiated
    jip.addEventListener(eventListener);
            
    // opens query
    // starts the interpreter and exits immediately
    int m_nQueryHandle = jip.openQuery(query);

        

The result of the query is notified to registered event listeners as showed below

    // open event occurred
    public void openNotified(JIPEvent e)
    {
        System.out.println("Query n." + e.getQueryHandle());
        System.out.println("open");   
    }
    
    // more event occurred
    public void moreNotified(JIPEvent e)
    {
        System.out.println("Query n." + e.getQueryHandle());
        System.out.println("more");
    }
        
    // A solution event occurred
    public void solutionNotified(JIPEvent e)
    {
        System.out.println("Query n." + e.getQueryHandle());
        System.out.println("solution:");
        System.out.println(e.getTerm());
    }
        
    // A Term has been notified with notify/2
    public void termNotified(JIPEvent e)
    {
        System.out.println("Query n." + e.getQueryHandle());
        System.out.println("notified");
    }
        
    // The end has been reached because there wasn't more solutions
    public void endNotified(JIPEvent e)
    {
        System.out.println("Query n." + e.getQueryHandle());
        System.out.println("end");
    
        // get the source of the query
        JIPEngine jip = e.getSource();
             
        // close query
        jip.closeQuery(m_nQueryHandle);
    }
        
    public void closeNotified(JIPEvent e)
    {
        System.out.println("Query n." + e.getQueryHandle());
        System.out.println("close");
    }
    
    // An error (exception) has been raised up by Prolog engine
    public void errorNotified(JIPErrorEvent e)
    {
        System.out.println("Query n." + e.getQueryHandle());
        System.out.println("Error:");
        System.out.println(e.getError());
       
        // get the source of the query
        JIPEngine jip = e.getSource();
              
        // close query
        jip.closeQuery(m_nQueryHandle);   
    }
