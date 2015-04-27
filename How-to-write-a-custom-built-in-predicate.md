
```java
public boolean unify(JIPCons params, Hashtable varsTbl)
```

```java
public boolean hasMoreChoicePoints()
```

The method unify must return true if the corresponding predicate succeeds (i.e. unifies) given the arguments in params. 

The parameter varsTbl on exit  will contain all variables instantiated during unification

The method hasMoreChoicePoints must return true if the corresponding predicate has more choice-points on backtracking. 

The following is an implementation of a custom predicate that generates random numbers in the range &#0091;min, max&#0093;:

```java
    import com.ugos.jiprolog.engine.*;
    import java.util.*;
    
    public class RandomNumberGen3 extends JIPXCall
    {
        Random m_random;
    
        int m_nMin = -1
        m_nMax = -1;
      
        public boolean unify(JIPCons input, Hashtable varsTbl)
        {
            // input is a List like [Min, Max, Rand]
    
            // set min max parameters only the first time
            if(m_random == null)
            {
    	    // initialize the parameters
                m_random = new Random()
    
                JIPTerm term = input.getNth(1);
                if(term instanceof JIPVariable)
                    term = ((JIPVariable)term).getValue();
                
                JIPNumber min = (JIPNumber)term;
                
                term = input.getNth(2);
                if(term instanceof JIPVariable)
                    term = ((JIPVariable)term).getValue();
                
                JIPNumber max = (JIPNumber)term;
                
                m_nMin = (int)min.getValue();
                m_nMax = (int)max.getValue();
            }
                
            int n = (int)(m_random.nextDouble() * (m_nMax - m_nMin)) + m_nMin;
            JIPNumber rand = JIPNumber.create(n);
    
            return input.getNth(3).unify(rand, varsTbl);
        }
    
        public boolean hasMoreChoicePoints()
        {
            return true;
        }
    }
```

Compile your class and put the .class file in myjar.jar archive, then load it by load_library/1

```logtalk
JIP:-load_library('myjar.jar')
yes
```

Now call your custom predicate by typing:

```logtalk
JIP:-xcall("RandomNumberGen3", [1, 10, X]).
yes
X = 8
more (y/n):
```

For a smart usage you can attach your custom predicate to a Prolog predicate by defining the following clause (1):

```logtalk
randomNumberGen(Min, Max, Rand):-
       xcall("RandomNumberGen3", [Min, Max, Rand]).
```

Note that `load_library/1` loads the library specified and consults the file init.pl if in the .jar file there is one. Thus, if the definition (1) is added into your `init.pl`, when the library is loaded the new class is automatically linked to the related Prolog predicate.

See the samples RandomNumberGen in samples supplied with the SDK 