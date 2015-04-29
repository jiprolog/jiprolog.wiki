
## phrase/2  

phrase(Phrase, List)

Invokes the currently defined grammar rules in order to parse a sequence of symbols.
It succeeds if `List` is a phrase of type `Phrase` (according to the current grammar rules).

## phrase/3  

phrase(Phrase, List, Rest)

Invokes the currently defined grammar rules in order to parse a sequence of symbols.
It succeeds when the list `List` starts with a phrase of type `Phrase`, according to the currently defined grammar rules. `Rest` is that part of `List` that is left over after you have found the phrase.

#call//1

call(Closure)

Applies the closure `Closure` to the two implicit difference list arguments of the grammar rule where it is called.
