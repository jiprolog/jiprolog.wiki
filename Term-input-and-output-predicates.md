
##read/1  

read(Term)
 
Reads the next term from the current input stream and unifies with Term. In the input stream, the term must be followed by a dot ('.') and at least one white space character. The dot and white space character are read in but are not considered part of the term.


##read_term/3


##write/1  
 
write(Term)

Writes the term Term to the current output stream. If Term will be read by read/1 or read/2, the call write('.') is needed.

##writeq/1  
 
writeq(Term)

Writes the term Term to the current output stream. If Term will be read by read/1 or read/2, the call write('.') is needed.

##write_canonical/1  

write_canonical(Term)
   
Writes the Term in canonical way, i.e. without considering any operator definitions.

##write_term/3
