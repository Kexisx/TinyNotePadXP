# TinyNotePadXP

TinyNotePadXP is a tiny Win32 notepad-style text editor written in MASM assembly.

The compiled executable is designed to be extremely small, fitting in around **2.23 KB**, while still providing the core features expected from a basic Windows text editor.

## Features

* New, open, save, and save as
* Cut, copy, paste, delete, undo, and select all
* Find, find next, and replace
* Go to line
* Insert current time and date
* Word wrap toggle
* Font selection
* Status bar with line and column display
* Page setup and printing support
* Keyboard shortcuts
* Command-line file opening

## Keyboard Shortcuts

| Shortcut         | Action           |
| ---------------- | ---------------- |
| Ctrl + N         | New              |
| Ctrl + O         | Open             |
| Ctrl + S         | Save             |
| Ctrl + Shift + S | Save As          |
| Ctrl + P         | Print            |
| Ctrl + F         | Find             |
| Ctrl + H         | Replace          |
| Ctrl + G         | Go To Line       |
| F3               | Find Next        |
| F5               | Insert Time/Date |

## Build Requirements

This project is intended to be built with:

* 32-bit MASM
* MASM32 include files
* Crinkler
* Windows import libraries:

  * `kernel32.lib`
  * `user32.lib`
  * `comdlg32.lib`
  * `gdi32.lib`

## Build

Assemble the source:

```bat
ml /nologo /c /coff /Cp /IC:\masm32\include TinyNotePadXP.masm
```

Link with Crinkler:

```bat
crinkler TinyNotePadXP.obj /OUT:TinyNotePadXP.exe /ENTRY:MainEntry ^
  /SUBSYSTEM:WINDOWS /NOINITIALIZERS /TINYIMPORT /TRANSFORM:CALLS /ORDERTRIES:2000 ^
  kernel32.lib user32.lib comdlg32.lib gdi32.lib
```

## Usage

Run the executable normally:

```bat
TinyNotePadXP.exe
```

Or open a file directly:

```bat
TinyNotePadXP.exe example.txt
```

## Notes

TinyNotePadXP uses the Windows RichEdit control and loads `Msftedit` at startup.

The project is intentionally compact and minimal. It is not intended to replace full-featured editors, but to demonstrate how much functionality can be packed into a very small native Windows executable.

## Licence

No licence has been specified yet. Add a licence before distributing or accepting contributions.
