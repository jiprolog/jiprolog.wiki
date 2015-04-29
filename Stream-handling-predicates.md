##close/1-2

close(StreamOrAlias)
close(StreamOrAlias, Options)


##current_output/1  

current_output(Stream)

See also `telling/1`.


##current_input/1

current_input(Stream)

See also `seeing/1`.


##open/3-4

open(File, Mode, Handle)
open(File, Mode, Handle, Options)

Opens a file as defined in `Mode` and unifies `Handle` with an handle to that file.
`Mode` can assume the following values:

- `read` to open an input stream
- `write` to open an output stream
- `append` to open an output stream


##set_output/1  

set_output(StreamOrAlias)

See also `tell/1`.


##set_input/1

set_input(StreamOrAlias)

See also `see/1`.
