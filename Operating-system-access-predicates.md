
# File-system built-in predicates

## dir/0

Lists all file in the current directory.


## dir/1

dir(Directory)

Lists all file in the the directory `Directory`.


## chdir/1

chdir(Directory)

Changes the current directory to `Directory`.


## delete_directory/1

delete_directory(Directory)


## exists_directory/1

exists_directory(Directory)

True of the directory `Directory` exists.


## make_directory/1

Makes a new `Directory` directory.


## working_directory/2

working_directory(Old, New)

Unifies `Old` with the current directory and sets the current directory to `New`.


## delete_file/1

delete_file(File)


## exists_file/1

exists_file(File)

True if the file `File` exists.


## file_attributes/7

file_attributes(File, Name, Extension, Directory, Path, Size, Time)


## file_directory_name/2

file_directory_name(File, Directory)


## file_base_name/2

file_base_name(File, Basename)


## file_name_extension/2

file_name_extension(File, Extension)


# Shell and process built-in predicates

## getenv/2

getenv(Variable, Value)

Unifies `Value` with the value of the environment variable `Variable`. Fails if the environment variable is not defined.


## pid/1

pid(PID)

Unifies `PID` with the identifier of the current process.


## shell/2

shell(Command, Status)

Executes the command `Command` in a new shell and unifies`Status` with its exit status.


## shell/1

shell(Command)

Executes the command `Command` in a new shell.


## sleep/1

sleep(Milliseconds)

Sleeps the current process the specified number of mili-seconds.


## wait/1

Same as `sleep/1`.


# Date and time built-in predicates

## get_time/1

get_time(Time)

Returns the current time.


## time/1

Same as `get_time/1`.


## time/8

time(Time, Year, Month, Day, Hours, Minutes, Seconds, Milliseconds)


## time/7

time(Year, Month, Day, Hours, Minutes, Seconds, Milliseconds)


## time/5

time(Time, Hours, Minutes, Seconds, Milliseconds)


## time/4

time(Hours, Minutes, Seconds, Milliseconds)


## convert_time/8

convert_time(Time, Year, Month, Day, Hours, Minutes, Seconds, Milliseconds)


## date/4

date(Time, Year, Month, Day)


## date/3

date(Year, Month, Day)


# Runtime statistics built-in predicates

## ms/2

ms(Call, Milliseconds)

Unifies `Milliseconds` with the time required to prove `Goal`.

## statistics/0

statistics

Prints runtime statistics.

