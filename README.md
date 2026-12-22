# fmXwin


Converts FileMaker script steps between **clipboard XML** and **readable plain text**, in both directions, and formats (beautifies) both. It is a single portable file: `fmXwin.exe`, or `fmXwin.py` with Python 3.10+ and nothing else installed.

## Download

| File | Version | Size | Platform | Download |
|---|---|---|---|---|
| **fmXwin.exe** | 1.0.1 | 11.3 MB | Windows 10 / 11 (64-bit) | [⬇ Download fmXwin.exe](https://github.com/ameesami/fmXwin/raw/main/fmXwin.exe) |

- **No installation needed.** Download it and double-click to start. It's a single portable file.
- **Open a file directly:** drop a `.xml` or `.txt` file onto `fmXwin.exe`.
- **Windows SmartScreen** may warn about an unknown app, because the exe is not code-signed. Click **More info → Run anyway**.
- **SHA-256** (to check the file is genuine):
  `24b19700d5b1113fec90ac576fd3f8c104be4511fab6360c60e845024219cbdf`

  To check it, run this in PowerShell: `Get-FileHash .\fmXwin.exe`

Two panels: **FileMaker XML** on the left, **Plain text** on the right. The icon buttons in the middle do the work, and every button shows a tooltip.

| Button | What it does | Shortcut |
|---|---|---|
| → | XML → plain text | Ctrl+Enter (in the XML panel) |
| ← | Plain text → XML | Ctrl+Enter (in the plain panel) |
| ≡ | Format / beautify both panels | Ctrl+Shift+F |
| Paste | Paste from FileMaker and convert | Ctrl+Shift+V |
| Copy | Copy for FileMaker (then Ctrl+V in Script Workspace) | Ctrl+Shift+C |
| Open | Open a `.xml` or `.txt` file (it goes to the matching panel and is converted) | Ctrl+O |
| Save | Save the active panel | Ctrl+S, Save as: Ctrl+Shift+S |
| Clear | Clear both panels (Ctrl+Z restores) | – |
| Sun / Moon | Light / dark theme (One Light / One Dark, like Atom) | Ctrl+T |
| i | Help & shortcuts | F1 |

More details:

- In the XML panel, a plain **Ctrl+V** takes script steps straight from FileMaker's clipboard.
- Editor font size: Ctrl + / Ctrl − / Ctrl 0, or Ctrl + mouse wheel. Tab / Shift+Tab indents and outdents lines.
- You can drop a `.xml` or `.txt` file onto `fmXwin.exe` to open it.

## Typical use

1. In FileMaker's Script Workspace, select steps and press Ctrl+C.
2. In fmXwin, press **Paste from FileMaker**. The XML and the plain text both appear.
3. Edit the plain text and press **←**, then **Copy for FileMaker**, then press Ctrl+V in Script Workspace.

## Plain text format

The plain text follows FileMaker's own script text:

```
# comment
Set Error Capture [ On ]
If [ Get ( FoundCount ) = 0 ]
    Show Custom Dialog [ "Title" ; "Message" ]
    Exit Script [ Text Result: False ]
End If
Set Variable [ $stamp ; Value:
    Year ( $ts )
    & Right ( "0" & Month ( $ts ) ; 2 ) ]
// Beep                        ← disabled step
=== Script: “Name” ===         ← start of a whole script (XMSC)
```

- **Blank line**: an empty comment step.
- **Indentation**: cosmetic. Formatting re-indents If / Else / Loop blocks.
- **Multi-line calculations**: start on the line after the label.
- **Unchanged lines**: steps you did not edit go back to the **exact original XML**, even for options the text does not show.
- **Built-in steps**: about 55 common steps are converted field by field, e.g. Set Variable, Set Field, If, Loop, Perform Script, Go to Layout, Show Custom Dialog and Commit Records.
- **Other steps**: their options appear as `Tag: value`, or as a small piece of raw XML, so nothing is lost.
- **Step ids**: FileMaker needs a step id. fmXwin knows the ids of the built-in steps and **learns** others from any FileMaker XML you convert. A step it cannot place is underlined red, and you get a warning.

## Clipboard

FileMaker on Windows uses its own clipboard formats:

- `Mac-XMSS` for script steps
- `Mac-XMSC` for whole scripts

fmXwin reads and writes both. The data is UTF-8 XML preceded by a 4-byte length.

## Settings

The theme, font size, window size and learned step ids are saved in `%APPDATA%\fmXwin\settings.json`. Delete that file to reset.

## Safety

- fmXwin works offline: no network access and no telemetry.
- XML with `DOCTYPE` / `ENTITY` declarations is refused.

This runs the self test, installs PyInstaller (user scope) and writes `dist\fmXwin.exe`.

To run the self test alone: `python fmXwin.py --selftest`.

`tools\make_icon.py` redraws `fmXwin.ico` and needs Pillow, at build time only.
