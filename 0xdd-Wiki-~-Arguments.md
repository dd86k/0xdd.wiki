It's possible to give direct commands to 0xdd. Note that slashes (/) can be replaced by dashes (-) for parameters. Both can work at the same time.

The order of the arguments may matter, but the last argument must be the file to open:

`0xdd [/v {h|d|o}] [/w {<Number>|auto}] [/U] [/dump] <file>`

`/v` : Define the offset view as Hexadecimal, Decimal, or Octal. Example: `/v d`

`/w` : Define the number of bytes to show in a single row. It's possible to let 0xdd automatically adjust the size with the `auto` option.
Example: `/w 8`, `/w a`

`/U` : Update 0xdd. __Not available.__
   
`/dump` : Dump specified `<file>` in plain text and exit. If `auto` has been specified to `/w`, 16 will be used by defaut.

Examples:

- `0xdd /v d /dump NOTEPAD.EXE` - Dump the data from NOTEPAD.EXE to NOTEPAD.EXE.datdmp with the decimal offset view.