# Usage

The pre-Vista and post-Vista recycle bin formats
[are so different][tech] that
2 separate programs are used to read in each case:

Program        | Recycle bin from OS |
---------------|---------------------|
`rifiuti-vista`|Vista or Server 2008 &mdash; newest desktop or server |
`rifiuti`      |Windows 95 &mdash; XP or Server 2003|

For normal usage, most people would want to use `rifiuti-vista` (or `rifiuti-vista.exe` on Windows). Note that both utilities are console
programs, so Windows users should run them under Command Prompt
or PowerShell, though they can show GUI help dialog as a hint.

Both utilities return success upon completion, and
[non-zero exit status](Exit-Status) when difficulties are encountered.

[tech]: https://abelcheung.github.io/rifiuti2/technical/


## Output sample

By default, both programs dump tab-delimited field text,
which can be viewed on screen or imported into spreadsheet
program:

```
> rifiuti-vista dir-win10
Recycle bin path: 'dir-win10'
Version: 2
OS Guess: Windows 10 or above
Time zone: UTC [+0000]

Index   Deleted Time    Size    Path
$IKEGS1G        2015-04-04 17:19:52 0       C:\Users\user\123
$IQ7LAXT.png    2015-04-04 17:20:01 6455    C:\Users\user\Pictures\web-canvas.png
$I7R52EG.txt    2015-04-04 17:24:09 14      C:\Temp\dummy.txt
$IHO61YT        2015-04-07 23:32:07 12884901888     C:\Temp\largefile
$IROMPZ0.exe    2015-04-19 10:49:59 1761792 C:\Some\secret.exe
```

Index field has different meaning for pre-Vista
and post-Vista versions:

- `INFO2` file uses a number to indicate chronological order of items
- For Vista or above, this is the index file name inside recycle bin folder, which matches the original file extension but prepended by some random alphanumeric characters

Deleted time is in UTC time by default, differ slightly under different
output mode:

|       Mode        |   Time format   |  (3PM at 2014 X'mas)   |
| ----------------- | --------------- | ---------------------- |
| Text (default)    | spreadsheet     | `2014-12-25 15:00:00`  |
| XML (`-x` option) | [ISO 8601][iso] | `2014-12-25T15:00:00Z` |

[iso]: https://www.iso.org/iso-8601-date-and-time-format.html

File size and file path are self-explanatory.

## Command options

**`-o FILE`**<br/>**`--output=FILE`**

Write output to `FILE`.


**`-x`**<br/>**`--xml`**

Output in XML format instead of tab-delimited values.
With XML mode, all [plain text options](#plain-text-options)
are disallowed, and result is always in UTF-8 encoding.


**`-l CODEPAGE`**<br/>
**`--legacy-filename=CODEPAGE`**<br/>
_(Only available in_ `rifiuti` _)_

Show legacy filename if available (like `D:\Progra~1\`),
and specify the [Code Page][cp] used in the Windows system producing
this `INFO2` file. Any encodings supported by **`iconv`** can be used,
but for maximum accuracy of file name results, it is better to
stick with [Microsoft code pages][cpi]:

- `CP850` or `CP1252` for west European Windows
- `CP932` for Japanese, etc.

[cp]: https://learn.microsoft.com/en-us/windows/win32/intl/code-pages
[cpi]: https://learn.microsoft.com/en-us/windows/win32/intl/code-page-identifiers

**NOTE**: This option is mandatory if `INFO2` file is created by
Windows 95, 98 or ME, since recycle bin records don't have any
unicode file name. This option does not exist in `rifiuti-vista`,
which _only_ uses unicode.


**`-z`**<br/>**`--localtime`**

Present deletion time in numeric time zone of local system. UTC time
is shown if option is not provided, which is the time
value recorded in index files. Using the X'mas example above, the
time for Berlin (without daylight saving time) would be
`2014-12-25T16:00:00+0100`.


### Plain Text Options

**`-t STRING`**<br/>**`--delimiter=STRING`**

String to use as delimiter (<kbd>TAB</kbd> by default). Other than
normal ASCII characters (comma is a pretty common choice),
several escape sequences are also recognised:

| Character |     Meaning     |
| --------- | --------------- |
| `\r`      | carriage return |
| `\n`      | line feed       |
| `\t`      | tab             |
| `\e`      | escape          |


**`-n`**<br/>**`--no-heading`**

Only show entries; no metadata or field headers


### Miscellaneous options

**`-v`**<br/>**`--version`**

Print version information

**`-h`**<br/>**`--help`**

Show common help options

**`--help-all`**

Show all help options

**`--help-text`**

Show plain text output options


### Deprecated options

**`-8`**<br/>
**`--always-utf8`**<br/>
_(Deprecated since 0.7.0, removed in 0.8.0)_

Force output content to use UTF-8 text encoding


# Examples

`rifiuti-vista.exe -x -z -o .\result.xml C:\case\S-1-2-3\`

Scan for index files under `C:\case\S-1-2-3\`, adjust all deletion
time for local time zone, and write XML output to `result.xml`


`rifiuti-vista -n /case/S-1-2-3/`

Show tab-delimited result on screen without header and metadata

`rifiuti-vista -t '\n' /case/S-1-2-3/$IF96NJ3.rtf`

Only analyse a single index file and print each field in its own line

`rifiuti -t ',' -o result.csv INFO2`

Write comma-delimited result to `result.csv`

`rifiuti -l CP1255 -n INFO2`

Assuming `INFO2` from Hebrew version of Windows, display entries
using 8.3 file names without header and metadata
