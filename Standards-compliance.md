JIProlog offers a high degree of compliance with official and de facto Prolog standards. This includes:

- [ISO/IEC 13211-1:1995(en) Information technology — Programming languages — Prolog — Part 1: General core](https://www.iso.org/obp/ui/#iso:std:iso-iec:13211:-1:ed-1:v1:en)
- [ISO/IEC 13211-1:1995/Cor.1:2007(en) Information technology — Programming languages — Prolog — Part 1: General core TECHNICAL CORRIGENDUM 1](https://www.iso.org/obp/ui/#iso:std:iso-iec:13211:-1:ed-1:v1:cor:1:v1:en)
- [ISO/IEC 13211-1:1995/Cor.2:2012(en) Information technology — Programming languages — Prolog — Part 1: General core TECHNICAL CORRIGENDUM 2](https://www.iso.org/obp/ui/#iso:std:iso-iec:13211:-1:ed-1:v1:cor:2:v1:en)
- work originating from the [Prolog Commons initiative](http://www.prolog-commons.org/).

JIProlog builds are regularly tested with the latest version available of the Prolog conformance suite distributed with [Logtalk](http://logtalk.org/). The contents of this section are expected to reflect the latest build of JIProlog. We plan on fixing most existing compliance issues in future builds.

**Updated for version 4.0.17.1.**

##  Deviations from the standard

JIProlog currently allows setting of user-defined stream properties using a `set_stream_property/2` built-in predicate. As a consequence, the standard `stream_property/2` predicate will fail instead of throwing a domain error when called with its second argument instantiated to a unknown property.

The `get_char/1-2`, `get_code/1-2`, `peek_char/1-2` and `peek_code/1-2` built-in predicates can return and peek the character/code zero. The ISO standard considers this a character representation error but several Prolog implementations behave as JIProlog.

In general, no type-checking is applied to **output** arguments (e.g. in the `sort/2` and `keysort/2` ISO standard predicates).

##  Non-supported directives

* `char_conversion/2`
* `discontiguous/1`

##  Non-supported built-in predicates

* `set_stream_position/2` (error checking only as stream repositioning is currently not supported)
* `char_conversion/2` (JIProlog supports US-ASCII and UTF-8)
* `current_char_conversion/2`


##  Non-supported built-in predicate options

The `open/4` built-in predicate `reposition/1` is checked but ignored as stream repositioning is currently not supported.

The `write_term/3` built-in predicate standard options are currently not supported. Use as alternative the `write/1-2`, `writeq/1-2`, and `write_canonical/1` built-in predicates.