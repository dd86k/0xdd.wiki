## General notes
- Messages are at the same TopPosition as the InfoPanel, so thus why the InfoPanel is showing in fullscreen mode.
- Even if the `using static` feature is wonderful, I try to limit its use because I don't want to be confused with other methods and classes.
- Parameters are expressed with a slashes (e.g. /w 16) in documents.
- Eventually optimization will occur.

## Panels
| Panel | Description |
| --- | --- |
| MenuBarPanel | Menu bar. |
| OffsetPanel | Current offset base, and byte offsets. |
| MainPanel | File data. |
| InfoPanel | Messages and the current positions. |#

## Stolen keys
The conhost, cmd, and other UNIX based terminals have their own set of shortcuts, which we are not allowed to use.

### Windows 10
- F11 : Fullscreen.
- CTRL+F : Search DialogBox.
- CTRL+HOME : Scroll all the way up.
- CTRL+END : Scroll all the way down.
- CTRL+A : Selects all output.
- CTRL+C and CTRL+V : Copy and paste.