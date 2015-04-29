These predicates allow atomic terms to be processed as a list of characters or a list of codes.

##atom_length/2 [ISO]

atom_length(Atom, Length) is true if and only if the integer Length equals the number of characters in the name of the atom Atom.

Templates and modes:

- `atom_length(+atom, ?integer)`


##atom_concat/3 [ISO]

atom_concat(Start, End, Whole) is true if and only if Whole is the atom obtained by concatenating the characters of End to those of First. If Whole is instantiated then all decompositions of Whole can be obtained by back-tracking.

Templates and modes:

- `atom_concat(?atom, ?atom +atom)`
- `atom-concat(+atom, +atom, -atom)`


##atom_chars/2 [ISO]

atom_chars(Atom, List) succeeds if and only if List is a list whose elements are the one character atoms that in order make up Atom.

Templates and modes:

- `atom_chars(+atom, ?character_list)`
- `atom_chars(-atom, +character_list)`


##atom_codes/2 [ISO]

atom_codes(Atom, List) succeeds if and only if List is a list whose elements are the character codes that in order correspond to the characters that make up Atom.

Templates and modes:

- `atom_codes(+atom, ?character_code_list)`
- `atom_codes(-atom, +character_code_list)`


##char_code/2 [ISO]

char_code(Char, Code) succeeds if and only if Code is the character code that corresponds to the character Char.

Templates and modes:

- `char_code(+character, ?character_code)`
- `char_code(-character, +character_code)`


##sub_atom/5 [ISO]

sub_atom(Atom, Before, Length, After, Sub_atom) is true if and only if Sub_atom is the sub atom of Atom of length Length that appears with Before characters preceding it and After characters following. It is re-executable.

Templates and modes:

- `sub_atom(+atom, ?integer, ?integer, ?integer, ?atom)`


##number_chars/2 [ISO]

number_chars(Number, List) succeeds if and only if List is a list whose elements are the one character atoms that in order make up Number.

Templates and modes:

- `number_chars(+number, ?character_list)`
- `number_chars(-number, +character_list)`


##number_codes/2 [ISO]

number_codes(Number, CodeList) succeeds if and only if CodeList is a list whose elements are the codes for the one character atoms that in order make up Number.

Templates and modes:

- `number_codes(+number, ?character_list)`
- `number_codes(-number, +character_list)`
