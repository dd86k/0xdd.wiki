It's possible to give direct commands to 0xdd. Note that both slashes (/) and dashes (-) are accepted for parameters.

`0xdd [<Options>] <file>`

| Parameter | Description and use |
| :--: | :--: |
| `/v` | Starting offset view. Default: Hexadecimal |
| `/dump` | Dump data of t he file instead. |

### Examples

- `0xdd /v d /dump NOTEPAD.EXE`

Dump the data from `NOTEPAD.EXE` to NOTEPAD.EXE.hexdmp with the decimal offset view.