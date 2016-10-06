In 0xdd, navigation happens when a user changes the position to read in a file.

## Main application

```
 File  Edit  Search  View  Options  ?                                       <─ 1.
Offset h  00 01 02 03 04 05 06 07 08 09 0A 0B 0C 0D 0E 0F                   <─ 2.
00004C40  01 03 00 05 FF 06 01 07 FF 02 00 00 02 01 FE 06  ................ <─┐
00004C50  00 07 01 07 FE 02 03 03 FE FF 00 00 02 07 FC 0A  ................   |
00004C60  05 42 FB 59 04 46 FE 08 01 CA FF AF 01 C2 FF DD  .B.Y.F..........   |
00004C70  00 F3 01 D5 FF A1 01 91 FF 99 00 B8 01 D5 FF E5  ................   |
00004C80  00 F1 00 00 00 18 01 32 FF 41 00 42 00 4C 00 5E  .......2.A.B.L.^   |
00004C90  00 6D 01 71 FD 65 04 5C FD 51 02 50 FF 4D 00 3C  .m.q.e.\.Q.P.M.<   |
00004CA0  FF 0E 02 DE FF B3 00 9F 01 9A FE 95 01 8F 01 8B  ................   |
00004CB0  FE 8B 02 91 FE 95 01 9F 01 AA FE B7 02 D0 FE F0  ................   |
00004CC0  02 09 FE 1B 01 25 01 2B FE 2F 02 38 FE 3B 01 38  .....%.+./.8.;.8   |
00004CD0  00 30 00 2D 00 22 00 1C FF 16 01 09 01 FB FE EC  .0.-."..........   ├ 3.
00004CE0  02 E9 FE E5 01 E8 02 EB FD EA 03 EF FD F4 03 F9  ................   |
00004CF0  FD 00 03 03 FE 06 01 0B 00 11 FF 17 01 1C FF 1D  ................   |
00004D00  02 18 FE 14 01 11 00 0F FF 0A 02 07 FF 02 FF FF  ................   |
00004D10  02 FB FE F8 02 F9 FE F6 02 F5 FE F4 01 F5 00 F7  ................   |
00004D20  FF F8 02 FD FD FF 03 00 FD FF 03 00 FD FF 03 00  ................   |
00004D30  FD FC 03 FB FD F8 03 F5 FD F4 03 F1 FE EE 00 EB  ................   |
00004D40  01 E8 FF E7 00 E6 01 E6 FF E7 01 E8 FF E8 00 EB  ................   |
00004D50  01 EF FF F0 01 F5 FF F8 01 FB FE FF 04 01 FB 02  ................   |
00004D60  04 07 FE 06 01 07 FF 06 01 07 FF 06 02 05 FE 02  ................   |
00004D70  01 03 FF 00 01 00 01 00 FE FF 01 FD FF FA 00 FB  ................ <─┘
  DEC: 00019520 | HEX: 00004C40 | OCT: 00046100                    POS: 43% <─ 4.
```

1. Menu bar (MenuBarPanel)
2. Byte offset with header (OffsetPanel)
3. File data (MainPanel)
  - Offset (Left)
  - Byte data (Middle)
  - ASCII data (Right)
4. Current position (InfoPanel)

To move by...
- One byte: **Left** and **right** arrow key.
- One line: **Up** and **down** arrow keys.
- One page: **PageUp** and **PageDown** keys.

To move to...
- The beginning of the file: **HOME** key.
- The beginning of a line: To be decided. Planned to implement.
- The end of the file: **END** key.
- A specific position in the file: **CTRL+G** shortcut.

To align to the view width, hold **CTRL** and hit either the right or left arrow key.

0xdd's view will stay within the file's length.

## Menu

To enter the menu, press the Escape key.

The right and left arrow keys will switch columns.

The up and down arrow keys will switch rows.

The Enter key is used to activate menu items.