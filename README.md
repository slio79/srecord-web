# srecord-web

Motorola S-record file editor running entirely in your browser.

**▶ [Open the editor](https://slio79.github.io/srecord-web/)**

Nothing to install, no account, no server: the file is read by the browser and never uploaded.
Saving simply downloads the modified file.

## Features

- Parsing of S0 to S9 records, 16 / 24 / 32-bit addresses, checksum verification and detection of
  address discontinuities.
- Hex view with address, bytes and an **ASCII column on the right**, alongside the raw S-record
  lines coloured field by field. The caret is single and shared: clicking on one side moves the
  other.
- **Data inspector**: binary, signed and unsigned 8 / 16 / 24 / 32 / 64-bit integers, 32 and 64-bit
  floats, character, UTF-8 and UTF-16 strings, with **little-endian and big-endian shown at the same
  time**. Every cell is editable.
- **Editing with automatic checksum recalculation** of the S-record line involved. Edited bytes show
  up in red. Unlimited undo and redo.
- Normal or rectangular (column) selection, search, jump to an address.

## Shortcuts

| Shortcut | Action |
| --- | --- |
| <kbd>Tab</kbd> | Switch hexadecimal / ASCII column |
| <kbd>Alt</kbd>+<kbd>C</kbd> | Rectangular (column) selection |
| <kbd>Ctrl</kbd>+<kbd>A</kbd> | Select all |
| <kbd>Ctrl</kbd>+<kbd>C</kbd> / <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>C</kbd> | Copy as hexadecimal / as ASCII |
| <kbd>Ctrl</kbd>+<kbd>Z</kbd> / <kbd>Ctrl</kbd>+<kbd>Y</kbd> | Undo / redo |
| <kbd>Ctrl</kbd>+<kbd>F</kbd> / <kbd>F3</kbd> | Find / find next |
| <kbd>Ctrl</kbd>+<kbd>G</kbd> | Go to an address |
| <kbd>Ctrl</kbd>+<kbd>S</kbd> | Save the modified file |
| <kbd>Ctrl</kbd>+<kbd>L</kbd> / <kbd>Ctrl</kbd>+<kbd>I</kbd> | Show the S-record lines / the inspector |
| <kbd>F1</kbd> | Help |

## Offline

`index.html` is self-contained: no dependency, no network. Download the file and open it directly,
it behaves identically.

## Windows application

A desktop version written in C# / WinForms also exists, adding a Latin-1 mode and a text hex-dump
export.
