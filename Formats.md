## Working with formats

Formats are a powerful way to get information about a running tmux server and
control the output of various commands.

They are used widely, for example:

- Displaying information (`display-message`).

- The format of text on the status lines, the terminal title
  (`set-titles-string`), and automatic rename (`automatic-rename-format`).

- The output of list commands (`-F` flags to `list-clients`, `list-commands`,
  `list-sessions`, `list-windows`, `list-panes`, `list-buffers`).

- Targets printed by and arguments passed to new window and session (`-F` and
  `-c` flags to `new-session`, `break-pane`, `new-window`, `split-window`).

- Displayed text and filters in choose modes (`-F` and `-f` to `choose-client`,
  `choose-tree`, `choose-buffer`, as well as the `f` key).

- Setting option values (`-F` flag to `set-option`).

- Running commands (`-F` flag to `if-shell` and `run-shell`).

- Menu content (`display-menu`).

- Conditionals in the configuration file (`%if`).

This document gives a description of their syntax with examples.

Formats are also documented in the manual
[here](https://man.openbsd.org/tmux.1#FORMATS), together with a list of all the
variables.

### Basic use

A format is a string containing special directives contained in `#{}` which
tmux will expand (note that this is different from `#[]` which is used for
embedded styles). Each `#{}` can reference named variables with some
information about the server, session, client or similar. Not all variables are
always present - an unknown or missing variable is replaced with nothing.

The simplest use is to display some information, for example to get the tmux
server PID using `display-message` (the `-p` flag prints the result rather than
displaying it in the status line):

~~~~
$ tmux display -p '#{pid}'
98764
~~~~

Or to modify the `list-windows` output:

~~~~
$ tmux lsw -F '#{window_id} #{window_name}'
@0 irssi
@1 mutt
@3 emacs
@4 ksh
~~~~

`display-message` is a useful command for working with formats. The `-a` flag
lists the formats it knows about:

~~~~
$ tmux display -a|fgrep width=
client_width=143
pane_width=143
window_width=143
~~~~

`-v` prints verbose information on how the format is evaluated to help spot
mistakes:

~~~~
$ tmux display -vp '#{pid}'
# expanding format: #{pid}
# found #{}: pid
# format 'pid' found: 98764
# replaced 'pid' with '98764'
# result is: 98764
98764
~~~~

Because `#` is special in formats, it needs to be doubled (`##`) to include a
`#`:

~~~~
$ tmux display -p '##{pid}'
#{pid}
~~~~

A few formats have a single-character alias, such as `#S` for
`#{session_name}`, but these can't be used with modifiers and their use is not
encouraged.

### Options and environment variables

As well as format variables, a `#{}` in a format can contain the name of a tmux
option, such as a user option:

~~~~
$ tmux set @foo 'hello'
$ tmux display -p 'hello #{@foo}'
hello hello
~~~~

Or the name of an environment variable in the global environment:

~~~~
$ tmux showenv -g USER
USER=nicholas
$ tmux display -p '#{USER}'
nicholas
~~~~

Most of the examples below use user options (such as `@v`) but any format
variable or option or environment variable may be used instead.

### Simple modifiers

The result of expanding a variable can be changed with modifiers.

There are a few different forms of modifier, but most consist of an operator
with zero or more arguments separated by a punctuation character (`|` or `/`
are most usual), followed by a colon and one or more additional arguments which
are the variables or formats the modifier is applied to.

The simplest modifiers take no arguments and a single variable to modify. The
`t` modifier displays a time variable as a human readable string:

~~~~
$ tmux lsw -F '#{t:window_activity}'
Fri Nov 29 13:52:35 2019
Fri Nov 29 13:37:53 2019
Fri Nov 29 12:06:46 2019
Thu Nov 28 15:51:20 2019
Thu Nov 28 07:41:05 2019
~~~~

The `t` modifier can also take flags. `p` uses a concise human readable format,
`r` shows a time relative to now, `d` shows the difference from now in seconds,
and `f` uses a custom *strftime(3)*
format:

~~~~
$ tmux display -p '#{t/p:window_activity}'
Fri13
$ tmux display -p '#{t/r:window_activity}'
2h15m
$ tmux display -p '#{t/d:window_activity}'
8120
$ tmux display -p '#{t/f/%H#:%M:window_activity}'
13:52
~~~~

`b` and `d` trim the file and directory name from a path:

~~~~
$ tmux set @p `pwd`
$ tmux display -p '#{d:@p}'
/usr/src/usr.bin
$ tmux display -p '#{b:@p}'
tmux
~~~~

### Trimming and padding

Format variables may be trimmed or padded. The `=` modifier trims and the `p`
modifier pads. They both take at least one argument, the width - a positive
width means to trim on the left or pad on the right and a negative the
opposite:

~~~~
$ tmux set @v "foobar"
$ tmux display -p '#{=3:@v}'
foo
$ tmux display -p '#{=-3:@v}'
bar
$ tmux display -p '#{p9:@v}baz'
foobar   baz
$ tmux display -p '#{p-9:@v}baz'
   foobarbaz
~~~~

Multiple modifiers can be applied together by separating them with a `;`, for
example:

~~~~
$ tmux set @v "foobar"
$ tmux display -p '#{=3;p-6:@v}'
   foo
~~~~

The `=` trim modifier accepts a second argument which is a string to append or
prepend to the result to show it has been trimmed. When giving more than one
argument to a modifier, they must be separated by a punctuation character,
including one right after the operator. `/` or `|` are most common separators:

~~~~
$ tmux set @v "foobar"
$ tmux display -p '#{=|6|...:@v}'  # nothing trimmed
foobar
$ tmux display -p '#{=|5|...:@v}'  # trimmed on the right
fooba...
$ tmux display -p '#{=|-5|...:@v}' # trimmed on the left
...oobar
~~~~

The `n` modifier gives the length in bytes and `w` gives the display width:

~~~~
$ tmux set @v "foobar"
$ tmux display -p '#{n:@v}'
6
$ tmux display -p '#{w:@v}'
6
~~~~

### Comparisons

For comparison purposes, tmux considers the result of a format to be either
true or false. The result is true if it is not empty and not a single zero
(`0`), otherwise it is false.

There are several comparison operators available. Rather than the single
variable given to `t` and `b`, these take two variables to compare, separated
by a comma. Both of these may be formats themselves rather than variables.

`==`, `!=`, `<`, `>`, `<=` and `>=` are string comparisons:

~~~~
$ tmux set @v foo
$ tmux display -p '#{==:#{@v}bar,foobar}'
1
$ tmux display -p '#{!=:#{@v}bar,foobar}'
0
$ tmux display -p '#{<:#{@v},bar}'
0
~~~~

`||` is true if either of its arguments are true and `&&` if both are:

~~~~
$ tmux set @v foo
$ tmux display -p '#{||:0,#{@v}}'
1
$ tmux display -p '#{&&:0,#{@v}}'
0
~~~~

They can take more than two arguments. `||` is true if any argument is true,
and `&&` is true only if every argument is true:

~~~~
$ tmux display -p '#{||:0,,1,0}'
1
$ tmux display -p '#{&&:1,yes,0}'
0
~~~~

`!` reverses a true or false value, and `!!` changes any value to `1` or `0`:

~~~~
$ tmux display -p '#{!:0}'
1
$ tmux display -p '#{!!:hello}'
1
~~~~

A ternary choice operator `?` is also available. This is slightly different
from the other comparison modifiers (it was implemented earlier) and has no
colon between the operator and the condition to check. The condition is
followed by two result formats, the first is chosen if the condition is true
and the second if it is false. Either may be empty. For example:

~~~~
$ tmux set @v 0
$ tmux display -p '#{?@v,yes,no}'
no
$ tmux display -p '#{?#{==:#{@v},0},yes,no}'
yes
$ tmux display -p '#{?#{==:#{@v},0},#{@v} is zero,#{@v} is not zero}'
0 is zero
~~~~

The `?` operator can also check several conditions. The first true condition is
used, and a final unpaired value is used if no condition is true:

~~~~
$ tmux display -p '#{?0,no,#{l:1},yes,unknown}'
yes
$ tmux display -p '#{?0,no,,also no,unknown}'
unknown
~~~~

Inside the results of the choice operator, a comma can be inserted by escaping
it as `#,`.

### Substitution

Formats support substitution through the `s` modifier. This is similar to
*sed(1)* substitution and takes two or three arguments - a regular expression
to search for, the string to replace it with and a set of flags. Both the
regular expression to search for and the string to replace with may be formats
themselves. Patterns in brackets are expanded in the replacement by number
(`\1`, `\2` and so on). Examples are:

~~~~
$ tmux set @v foobar
$ tmux display -p '#{s|foo|bar|:@v}'
barbar
$ tmux display -p '#{s|(foo)(bar)|\2\1|:@v}'
barfoo
$ tmux set @w foo
$ tmux display -p '#{s|#{@w}|xxx|:@v}'
xxxbar
~~~~

The third argument supports one flag, `i`, which means the regular expression
is case insensitive:

~~~~
$ tmux set @v foobar
$ tmux display -p '#{s|FOO|xxx|:@v}'
foobar
$ tmux display -p '#{s|FOO|xxx|i:@v}'
xxxbar
~~~~

Multiple substitutions may be done in series by separating them with `;`, like
so:

~~~~
$ tmux set @v foobar
$ tmux display -p '#{s|foo|xxx|;s|bar|yyy|:@v}'
xxxyyy
~~~~

### Expressions

Some mathematical operations are available as format modifiers. These are given
using the `e` modifier. The first argument is one of:

Argument|Operation
---|---
`+`|Add
`-`|Subtract
`*`|Multiply
`/`|Divide
`m`|Modulus
`%`|Modulus
`==`|Equal
`!=`|Not equal
`<`|Less than
`>`|Greater than
`<=`|Less than or equal
`>=`|Greater than or equal

The second argument can be the flag `f` to use floating point numbers otherwise
integers are used. The third argument is the number of decimal places to show
in the result - the default is zero for integers and two for floating point
numbers.

For example:

~~~~
$ tmux display -p '#{e|+|:1,1}'
2
$ tmux display -p '#{e|/|f|4:10,3}'
3.3333
$ tmux display -p '#{e|>=|:10,3}'
1
~~~~

The `N` modifier checks for a window name in the current session. With the `s`
flag it checks for a session name instead:

~~~~
$ tmux display -p '#{N/w:#{window_name}}'
1
$ tmux display -p '#{N/s:mysession}'
0
~~~~

### Matching and searching

The matching modifier `m` is similar to the comparison modifiers and compares
two formats - the first is a pattern matched against the second. By default
this expects an *fnmatch(3)* pattern, but the `r` flag specifies a regular
expression. The `i` flag means case insensitive:

~~~~
$ tmux set @v foobar
$ tmux display -p '#{m:*foo*,#{@v}}'
1
$ tmux display -p '#{m|ri:^FOO,#{@v}}'
1
~~~~

The `z` flag does a fuzzy match. This means each character must appear in order,
but not necessarily together. The `p` flag also does a fuzzy match, but returns
the matched positions:

~~~~
$ tmux display -p '#{m/z:fbr,foobar}'
1
$ tmux display -p '#{m/p:fbr,foobar}'
0,3,5
~~~~

The `C` modifier searches for the given format in the pane content and returns
the line number or zero if not found. Like `m`, the `r` flag uses a regular
expression and the `i` flag ignores case.

~~~~
$ # xyz
$ tmux display -p '#{C:x*z}'
4
$ tmux display -p '#{C|r:x.z}'
2
~~~~

### String conversions

The `a` modifier converts a number to an ASCII character:

~~~~
$ tmux display -p '#{a:98}'
b
~~~~

The `c` modifier converts a colour to a six-digit RGB value. With the `f` or
`b` flag it gives the escape sequence to set the foreground or background
colour:

~~~~
$ tmux display -p '#{c:#ff0000}'
ff0000
$ tmux display -p '#{c/f:red}text'
text
~~~~

The `R` modifier repeats a format. The first argument is the format to repeat
and the second is the number of times:

~~~~
$ tmux display -p '#{R:a,3}'
aaa
~~~~

The `A` modifier shows one of a list of frames in turn. Each frame is shown for
one period of 100 milliseconds, or for more periods if a count is given:

~~~~
$ tmux set -g status-left '#{A/2:|,/,-,\\} '
~~~~

`A` only applies to formats used in a status line.

### Loops

The `S`, `W`, `P` and `L` modifiers loop over every session, every window in the
current session, every pane in the current window and every client and expand
the given format for each. `S`, `W` or `P` may be given a second format which is
used for the active session, current window or active pane. For example:

~~~~
$ tmux display -p '#{W:#{window_name} }'
irssi mutt emacs ksh ksh ksh ksh ksh ksh emacs emacs ksh ksh ksh ksh ksh
$ tmux display -p '#{W:#{window_name} ,--- }'
irssi mutt emacs ksh ksh ksh ksh ksh --- emacs emacs ksh ksh ksh ksh ksh
~~~~

Inside a loop, `loop_index` is the position in the loop and `loop_last_flag` is
true for the last item:

~~~~
$ tmux display -p '#{W:#{loop_index}:#{window_name}#{?loop_last_flag,,#, }}'
0:irssi, 1:mutt, 2:emacs
~~~~

The loop modifiers can also take sort flags. `i` sorts by index, `n` by name,
`t` by activity time and `r` reverses the order. Panes may also use `z` to sort
by z-index:

~~~~
$ tmux display -p '#{S/n:#{session_name} }'
0 work
$ tmux display -p '#{P/ir:#{pane_index} }'
2 1 0
~~~~

### Option and environment loops

The `O` modifier loops over options. By default this means session options, but
flags can be used to choose session (`s`), window (`w`), pane (`p`) or server
(`v`) options. The `g` flag uses global options:

~~~~
$ tmux set -gw @myoption value
$ tmux display -p '#{O/gw:#{?#{==:#{option_name},@myoption},#{option_name}=#{option_value},}}'
@myoption=value
~~~~

Array options are looped once for each array item. The `option_array_key`,
`option_array_index`, `option_array_first`, `option_array_last` and
`option_array_count` formats describe the array item:

~~~~
$ tmux display -p '#{O/v:#{?#{&&:#{==:#{option_name},command-alias},#{option_array_first}},#{option_name}[#{option_array_key}],}}'
command-alias[0]
~~~~

The `V` modifier loops over environment variables. By default this means the
session environment; `g` uses the global environment and `c` uses the client
environment:

~~~~
$ tmux set-environment -g FOO bar
$ tmux display -p '#{V/g:#{?#{==:#{environ_name},FOO},#{environ_name}=#{environ_value},}}'
FOO=bar
~~~~

### Literals and quoting

The `l` modifier results in the literal string given to it, this can be used
for a literal as the first argument to the `?` choice modifier, for example:

~~~~
$ tmux display -p '#{?#{l:1},a,b}'
a
~~~~

The `q` modifier quotes any special characters, typically used if the result is
being passed as an argument to another command:

~~~~
$ tmux set @v '()'
$ tmux display -p '#{q:@v}'
\(\)
~~~~

Flags change what is quoted. The `h` flag quotes hash characters for another
format expansion, `a` quotes as tmux command arguments and `s` uses POSIX shell
single quotes:

~~~~
$ tmux set @v '#{pane_title}'
$ tmux display -p '#{q/h:@v}'
##{pane_title}
$ tmux set @v 'one two'
$ tmux display -p '#{q/a:@v}'
"one two"
$ tmux display -p '#{q/s:@v}'
'one two'
~~~~

### Multiple expansion

tmux has two modifiers which expand their result twice: `E` and `T`.
`#{E:status-left}` will expand the contents of the `status-left` option. `T` is
the same but also expands *strftime(3)*
conversion specifiers (like `%H` and `%M`).

~~~~
$ tmux display -p '#{status-left}'
[#{session_name}]
$ tmux display -p '#{T:status-left}'
[0]
~~~~

### Client lookups

The `I` modifier looks at the client attached to the command. It expands to
nothing if there is no client. `I/f` checks for a terminal feature, `I/c` checks
for a terminfo capability and `I/e` gets a client environment variable:

~~~~
$ tmux display -p '#{I/f:RGB}'
1
$ tmux display -p '#{I/c:smcup}'
1
$ tmux display -p '#{I/e:SHELL}'
/bin/ksh
~~~~

### Using formats together

Often formats are nested and used together in much more complicated ways than
the examples here. For example, here is part of the default `status-format[0]`:

~~~~
#{?#{&&:#{||:#{window_activity_flag},#{window_silence_flag}},#{!=:#{window-status-activity-style},default}}, #{window-status-activity-style},}
~~~~

This expands to the content of the `window-status-activity-style` option if
either of `window_activity_flag` or `window_silence_flag` is true and the
`window-status-activity-style` option is not `default`.

### Choose modes and formats

Formats are used for two purposes in the three choose modes: for the format of
each line and for filters.

The format of each line is specified with `-F` to `choose-buffer`,
`choose-tree` or `choose-client`. The default formats are themselves available
in formats:

~~~~
$ tmux display -p '#{client_mode_format}'
session #{session_name} (#{client_width}x#{client_height}, #{t:client_activity})
$ tmux lsc -F '#{E:client_mode_format}'
session 0 (143x44, Mon Dec  2 12:51:29 2019)
session 0 (81x24, Mon Dec  2 12:51:26 2019)
~~~~

`choose-tree` is the most complicated because it may be used for a line
containing a session, a window or a pane. The same format does all three by
using the `pane_format`, `window_format` and `session_format` variables. The
first is true for all three types of line; the second only for panes and
windows; and the third only for sessions.

All three modes support filters using the `-f` flag or by pressing the `f` key.
A filter is a format which is expanded for each line, if it is true then the
line is included in the list and if false it is not. For example to only show
sessions named `mysession`:

~~~~
$ tmux choose-tree -sf '#{==:#{session_name},mysession}'
~~~~

Or only windows with a pane containing the text `foo`:

~~~~
$ tmux choose-tree -wf '#{C:foo}'
~~~~

The `find-window` command works by automatically generating a filter like this.

### Summary of modifiers

The tables below show the syntax of the modifiers. The following fields are
used:

- `variable` means a variable name only, such as `session_name` or `@foo`. This
  is not expanded and can't contain `#{}`.

- `format` means a string fully expanded as a format, such as `abc` or
  `abc#{@foo}`. Variables must be included in `#{}` or they are not expanded:
  `session_name` is the literal string `session_name`, it must be
  `#{session_name}` to expand it.

- `single` means a single format or a variable, but not a string, so `#{session_name}`
  or `session_name` will both be expanded but `abc#{session_name}` will not.

- `string` means a string that is not expanded, such as `abc`.

- `list` means comma-separated formats.

- `operator` means one of the operators shown in the description.

- `flag` is a single character argument which changes the modifier behaviour.

#### Time

Format|Description|Version
---|---|---
`#{t:variable}`|Convert a time to a human readable string|2.2
`#{t/p:variable}`|Use a concise human readable format|3.2
`#{t/r:variable}`|Show time relative to the current time|3.8
`#{t/d:variable}`|Show the difference from the time to the current time in seconds|3.8
`#{t/f/format:variable}`|Convert a time using a *strftime(3)* format|3.2

#### Strings

Format|Description|Version
---|---|---
`#{b:variable}`|File name of path (as from *basename(3)*)|2.2
`#{d:variable}`|Directory name of path (as from *dirname(3)*)|2.2
`#{=N:variable}`|Trim to width N|1.9
`#{=/N/format:variable}`|Trim to width N with a marker if trimmed|3.0
`#{pN:variable}`|Pad to width N|3.1
`#{n:single}`|Length in bytes|3.2
`#{w:single}`|Display width|3.2
`#{s/format/format:variable}`|Substitute pattern with a string|2.2
`#{s/format/format/i:variable}`|Substitute pattern with a string, ignoring case|3.0
`#{l:string}`|Literal string|2.9
`#{q:variable}`|Quote shell special characters|2.9
`#{q/h:variable}`|Quote hash characters|3.2
`#{q/a:variable}`|Quote as tmux command arguments|3.6
`#{q/s:variable}`|Quote with POSIX shell single quotes|3.8
`#{E:variable}`|Expand variable content|2.9
`#{T:variable}`|Expand variable content with *strftime(3)* conversion specifiers|2.9
`#{R:format,N}`|Repeat format N times|3.6
`#{A:string,string...}`|Show one of a list of frames in turn|3.8
`#{A/N:string,string...}`|Show each frame for N periods of 100 milliseconds|3.8
`#{a:format}`|Convert a number to an ASCII character|3.2
`#{c:format}`|Convert a colour to six-digit hexadecimal RGB|3.3
`#{c/f:format}`|Convert a colour to an SGR escape sequence for the foreground|3.8
`#{c/b:format}`|Convert a colour to an SGR escape sequence for the background|3.8

#### Conditions

Format|Description|Version
---|---|---
`#{?single,format,format}`|Choose from two formats|1.6
`#{?single,format[,single,format...][,format]}`|Choose from multiple condition and result pairs, with optional default|3.6
`#{==:format,format}`|Check if the first string is equal to the second|2.4
`#{!=:format,format}`|Check if the first string is not equal to the second|2.4
`#{<:format,format}`|Check if the first string is less than the second|3.0
`#{>:format,format}`|Check if the first string is greater than the second|3.0
`#{<=:format,format}`|Check if the first string is less than or equal to the second|3.0
`#{>=:format,format}`|Check if the first string is greater than or equal to the second|3.0
`#{&&:list}`|Boolean AND of one or more formats|3.6
<code>#{&#124;&#124;:list}</code>|Boolean OR of one or more formats|3.6
`#{!:format}`|Boolean NOT|3.6
`#{!!:format}`|Convert to `1` or `0`|3.6

#### Matching and searching

Format|Description|Version
---|---|---
`#{m:format,format}`|Match a glob pattern against a format|2.6
`#{m/r:format,format}`|Match a regular expression against a format|3.0
`#{m/i:format,format}`|Match ignoring case|3.0
`#{m/z:format,format}`|Fuzzy match a pattern against a format|3.8
`#{m/p:format,format}`|Fuzzy match and return matched positions|3.8
`#{C:format}`|Search for a glob pattern in pane content|2.6
`#{C/r:format}`|Search for a regular expression in pane content|3.0
`#{C/i:format}`|Search in pane content ignoring case|3.0

#### Expressions

Format|Description|Version
---|---|---
<code>#{e&#124;+&#124;:format,format}</code>|Add two numbers|3.2
<code>#{e&#124;-&#124;:format,format}</code>|Subtract two numbers|3.2
<code>#{e&#124;*&#124;:format,format}</code>|Multiply two numbers|3.2
<code>#{e&#124;/&#124;:format,format}</code>|Divide two numbers|3.2
<code>#{e&#124;m&#124;:format,format}</code>|Calculate the modulus of two numbers|3.2
<code>#{e&#124;%&#124;:format,format}</code>|Calculate the modulus of two numbers|3.2
<code>#{e&#124;==&#124;:format,format}</code>|Check if the first number is equal to the second|3.2
<code>#{e&#124;!=&#124;:format,format}</code>|Check if the first number is not equal to the second|3.2
<code>#{e&#124;&lt;&#124;:format,format}</code>|Check if the first number is less than the second|3.2
<code>#{e&#124;&gt;&#124;:format,format}</code>|Check if the first number is greater than the second|3.2
<code>#{e&#124;&lt;=&#124;:format,format}</code>|Check if the first number is less than or equal to the second|3.2
<code>#{e&#124;&gt;=&#124;:format,format}</code>|Check if the first number is greater than or equal to the second|3.2
<code>#{e&#124;operator&#124;f:format,format}</code>|Use floating point numbers|3.2
<code>#{e&#124;operator&#124;f&#124;N:format,format}</code>|Use floating point numbers with N decimal places|3.2
`#{N:format}`|Check if a window name exists|3.2
`#{N/w:format}`|Check if a window name exists|3.2
`#{N/s:format}`|Check if a session name exists|3.2

#### Loops

Format|Description|Version
---|---|---
`#{S:format}`|Loop over each session|2.9
`#{S/i:format}`|Loop over sessions sorted by index|3.6
`#{S/n:format}`|Loop over sessions sorted by name|3.6
`#{S/t:format}`|Loop over sessions sorted by last activity time|3.6
`#{S/r:format}`|Loop over sessions in reverse order|3.6
`#{S:format,format}`|Loop over sessions with a format for the active session|2.9
`#{W:format}`|Loop over each window|2.9
`#{W/i:format}`|Loop over windows sorted by index|3.6
`#{W/n:format}`|Loop over windows sorted by name|3.6
`#{W/t:format}`|Loop over windows sorted by last activity time|3.6
`#{W/r:format}`|Loop over windows in reverse order|3.6
`#{W:format,format}`|Loop over windows with a format for the current window|2.9
`#{P:format}`|Loop over each pane|2.9
`#{P/i:format}`|Loop over panes sorted by index|3.6
`#{P/z:format}`|Loop over panes sorted by z-index|3.8
`#{P/r:format}`|Loop over panes in reverse order|3.6
`#{P:format,format}`|Loop over panes with a format for the active pane|2.9
`#{L:format}`|Loop over each client|3.4
`#{L/i:format}`|Loop over clients sorted by index|3.6
`#{L/n:format}`|Loop over clients sorted by name|3.6
`#{L/t:format}`|Loop over clients sorted by activity time|3.6
`#{L/r:format}`|Loop over clients in reverse order|3.6
`#{O:format}`|Loop over each session option|3.8
`#{O/s:format}`|Loop over session options|3.8
`#{O/w:format}`|Loop over window options|3.8
`#{O/p:format}`|Loop over pane options|3.8
`#{O/v:format}`|Loop over server options|3.8
`#{O/g:format}`|Loop over global session options|3.8
`#{O/gw:format}`|Loop over global window options|3.8
`#{V:format}`|Loop over each session environment variable|3.8
`#{V/s:format}`|Loop over session environment variables|3.8
`#{V/g:format}`|Loop over global environment variables|3.8
`#{V/c:format}`|Loop over client environment variables|3.8

#### Clients

Format|Description|Version
---|---|---
`#{I/f:string}`|Check if the client supports a terminal feature|3.8
`#{I/c:string}`|Check if the client has a terminfo capability|3.8
`#{I/e:string}`|Get a client environment name|3.8
