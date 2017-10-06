# Passing Configuration Parameters

Configuration parameters can either be supplied through a `java.util.Properties` object passed to the connect method: `java.sql.Driver#connect(String, java.util.Properties)`, or directly in the URL as key-value pairs separated by a semi-colon ("`;`"). 

NOTE: The connection string MUST be terminated by a colon ("`:`"), while configuration entries are separated by a semi-colon ("`;`").

For example, the following URL connects to the Java 8 built-in Nashorn JavaScript interpreter and specifies  
`cellSeparator` to be the character `#` and sets `charset` to `UTF-8`: 

`jdbc:dyna4jdbc:scriptengine:JavaScript:cellSeparator=#;charset=UTF-8`

# Available Configuration Parameters
[initScript](#initScript)
[cellSeparator](#cellSeparator)
[skipFirstLine](#skipFirstLine)
[preferMultipleResultSets](#preferMultipleResultSets)
[preferMultipleResultSets](#preferMultipleResultSets)
[charset](#charset)

<a name="initScript"/>
## `initScript`
Path of an initialization script, which will be executed when the connection is established. Default is empty 
### Default value
(none/empty)

<a name="cellSeparator"/>
## `cellSeparator`
The character used as separator character. Default is TAB (`\t`).
### Default value
`\t`

<a name="skipFirstLine"/>
## `skipFirstLine`
If set to true, the first output line is omitted from the result. Default is `false`.
### Default value
`false`

<a name="preferMultipleResultSets"/>
## `preferMultipleResultSets`
If set to true, output with different column count will be considered as a new result set. Default is false.
### Default value
`false`

<a name="charset"/>
## `charset`
The charset used during character conversion. Default is UTF-8.
### Default value
`UTF-8`
## `classpath`
The classpath to use when loading the ScriptEngine. Multiple entries might be supplied, the separator is semicolon ("`;`").
### Default value
(none/empty)

## `endOfDataRegex`
**Used by `process-runner` connection types ONLY.**

The regular expression to detect end of data for interactive console applications.
### Default value
(none/empty)

## `endOfDataTimeoutMs`
**Used by `process-runner` connection types ONLY.**

If an external program does not print anything more, it is considered as finish after this timespan (ms). Default is 3000
### Default value
`3000`