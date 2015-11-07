- Messages are at the same TopPosition as the InfoPanel, so thus why the InfoPanel is showing in fullscreen mode.
- Even if the `using static` feature is wonderful, I try to limit its use because I don't want to be confused with other methods and classes.
- Parameters are expressed with a slashes (e.g. /w 16) in documents.

| Panel | Description |
| --- | --- |
| MainPanel | Main panel with the offsets base, bytes and data as ASCII. |
| InfoPanel | Where messages and the current positions are shown. |
| OffsetPanel | Current offset base, and byte offsets. |
| ControlPanel | Actions and shortcuts. |

- Eventually optimization will occur.

- When doing commits, I try to stick with the following legend for descriptions:
  - `+` : Addition
  - `*` : Fix
  - `~` : Notes
  - `-` : Removal