
_JIPTerm JIPTermParser.parseTerm(String strTerm)_

creates a Prolog term from a string if it represents a valid Prolog term, otherwise it raises a JIPSyntaxErrorException.

The following are valid parsing procedures:


''JIPEngine engine = new JIPEngine();


JIPTermParser termParser = engine.getTermParser();


Atom atom = (JIPAtom)termParser.parseTerm(“hello”);


JIPAtom atom = (JIPAtom)termParser.parseTerm(“hello”);


JIPAtom quotedAtom = (JIPAtom)termParser.parseTerm(“'Hello World'”);


JIPFunctor functor = (JIPFunctor)termParser.parseTerm(“write('Hello World')”);


JIPList list = (JIPList)termParser.parseTerm(“&#0091;‘Hello World'&#0093;”);
