JIProlog offers a high degree of compliance with official and de facto Prolog standards. This includes both the ISO/IEC 13211-1 Prolog Standard - General Core (and its latest official revisions) plus work originating from the Prolog Commons initiative.

JIProlog builds are regularly tested with the latest version available of the Prolog conformance suite distributed with [Logtalk](http://logtalk.org/). The contents of this section are expected to reflect the latest build of JIProlog. We plan on fixing most existing compliance issues in future builds.

**Updated for version 4.0.13.2.**

## Deviations from the standard

JIProlog currently allows setting of user-defined stream properties using the `open/4` built-in predicate. This may change in future releases.

The `get_code/1-2` built-in predicates may return the code zero. The ISO standard considers this a character representation error but several Prolog implementations behave as JIProlog.

## Non-supported directives

* `char_conversion/2`
* `discontiguous/1`

## Non-supported built-in predicates

* `set_stream_position/2`
* `char_conversion/2`
* `current_char_conversion/2`


## Non-supported built-in predicate options

The `open/4` built-in predicate `reposition/1` is only supported with the value `false`.

The `write_term/3` built-in predicate standard options are currently not supported. Use as alternative the `write/1-2`, `writeq/1-2`, and `write_canonical/1` built-in predicates.

The `read_term/3` built-in predicate standard options are currently not supported with the exception of the `variables/1` option.
