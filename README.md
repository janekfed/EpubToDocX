# EpubToDocX

[English version](README.md) · [Wersja polska](README_PL.md)

**From EPUB to editable Word documents.**

EpubToDocX is a lightweight Windows utility that converts EPUB books to
DOCX files. Select one book or convert several in a single batch. You can
edit the resulting documents in Word or another DOCX editor.

[Download EpubToDocX](https://github.com/janekfed/EpubToDocX/releases/latest)

## Quick Start

1. Download the Windows ZIP from **Assets** and extract the entire archive.
2. Open the extracted `EpubConverter` folder.
3. Run `EpubToDocX-EN.exe` for English or `EpubToDocX-PL.exe` for Polish.
   Keep the `EpubToDocX_Data` folder beside the executables.
4. Select one or more EPUB files. You can also drag them directly onto
   either EXE.

Find the converted documents in `Downloads\EpubToDocX`. If you moved or
redirected your Windows Downloads folder, the application uses that location.

## Key Features

- Convert multiple EPUB files in sequence.
- Choose files in a dialog or drag them onto the executable.
- Find the Windows Downloads folder automatically.
- Preserve existing DOCX files by adding a number when a filename is already in use.
- See conversion progress and a summary of any failures.
- Use the application in English or Polish.

## How It Works

EpubToDocX uses Pandoc for conversion and looks for a local copy first.
If Pandoc is unavailable, the application downloads a portable copy from
the official Pandoc project and stores it in
`Downloads\EpubToDocX\_Support` for future runs.

When every file converts successfully, EpubToDocX opens the output folder
and closes. If a file fails, the application continues with the remaining
files. At the end, it shows the error details and waits for you to press
Enter before closing.

## Privacy and Conversion Quality

Conversion runs on your computer. The application uses internet access
to obtain Pandoc when needed. Your EPUB files stay on your computer.

The DOCX output is intended for editing. Complex EPUB layouts may need
manual adjustments after conversion.

## Requirements

- Windows 10 or Windows 11, 64-bit.
- Windows PowerShell 5.1.
- Internet access if Pandoc needs to be downloaded.

## Third-Party Software

- [Pandoc](https://github.com/jgm/pandoc) handles document conversion.
- ExeFoundry packages the English and Polish launchers. Its license and
  the third-party notices are included in `EpubToDocX_Data`.

## Feedback

If conversion fails, include your Windows version, EpubToDocX version,
and the error text when [opening an issue](https://github.com/janekfed/EpubToDocX/issues).

### ☕ Support

If you find this tool useful, consider buying me a coffee!

<a href="https://www.buymeacoffee.com/janfedorowicz"><img src="https://img.buymeacoffee.com/button-api/?text=Send caffeine&emoji=&slug=janfedorowicz&button_colour=46bfc8&font_colour=000000&font_family=Comic&outline_colour=000000&coffee_colour=FFDD00" /></a>
