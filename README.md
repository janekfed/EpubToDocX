# EpubToDocX

**English version | [Polska wersja](README_PL.md)**

EpubToDocX is a lightweight Windows desktop application that converts EPUB ebooks into editable Microsoft Word DOCX documents using Pandoc.

The application was designed to make ebook conversion simple, convenient, and accessible. It combines automatic Pandoc detection and setup, sequential batch processing, drag-and-drop support, a dedicated dark graphical interface, and automatic output organization.

All document conversions are performed locally on the user's computer. Original EPUB files remain untouched, existing DOCX documents are protected against overwriting, and diagnostic logs are maintained separately from converted documents.

## Quick Start

1. Download `EpubToDocX_v1.4_EN.zip` from the [Releases](../../releases) section and extract the complete application folder.
2. Run `Create shortcut with icon.cmd` from the main application folder. The application creates an `EpubToDocX` shortcut with its dedicated icon in the application folder and on your Desktop.
3. Drag one or more EPUB files onto the `EpubToDocX` shortcut. Alternatively, launch the shortcut without selecting files to open the standard Windows file picker.
4. Select multiple EPUB documents if needed. The application processes them sequentially.
5. Follow the progress in the graphical interface. After successful conversion, the output folder opens automatically and the application closes.

## Desktop Window

![EpubToDocX – English desktop interface](docs/screenshots/main-en.png)

EpubToDocX uses a dedicated Windows Forms graphical interface with a dark appearance consistent with the visual style of the AudDownloader application.

The main window provides:

- **Application header** – displays the EpubToDocX name and version.
- **Subtitle** – identifies the EPUB-to-Word conversion function.
- **Status label** – displays the current operation or the file being processed.
- **Progress bar** – visualizes preparation and batch conversion progress.
- **Activity log** – presents detailed operational messages, Pandoc checks, file processing results, and error information.

The interface uses a dark graphite background, light typography, a blue progress indicator, and a dedicated details panel.

The activity log is read-only, supports word wrapping and vertical scrolling, and automatically follows the latest messages.

EPUB files can also be dragged directly onto the application window. Pressing `Esc` closes the application when no conversion is running. While processing, the window cannot be closed accidentally.

## EPUB and DOCX Files

### Input Files

The application accepts standard `.epub` documents.

Files can be supplied in two ways:

- **Drag and drop:** Drop one or more EPUB files directly onto the application shortcut or its open window.
- **File picker:** Launch EpubToDocX without input files to open the standard Windows file selection dialog. Multiple documents can be selected in one operation.

All selected documents are processed sequentially, one after another.

### Output Filenames

The original filename is retained whenever possible. Only the extension changes from `.epub` to `.docx`.

Example:

```text
Example Book.epub
    ↓
Example Book.docx
```

If a document with the same name already exists, EpubToDocX automatically generates a unique filename instead of overwriting the existing document.

```text
Example Book.docx
Example Book (2).docx
Example Book (3).docx
```

Original EPUB files are never modified or deleted.

## Conversion Engine – Pandoc

EpubToDocX uses [Pandoc](https://pandoc.org/) as its document conversion engine.

Pandoc converts EPUB input directly into DOCX using its EPUB reader and Microsoft Word document writer.

The conversion is performed using the following operation:

```powershell
pandoc --from=epub --to=docx --output="output.docx" "input.epub"
```

### Automatic Pandoc Detection and Setup

No separate manual installation of Pandoc is required.

Before conversion, EpubToDocX checks for an available Pandoc executable in the following order:

1. **Portable application copy:** Checks the application's local `_Support/Pandoc` directory.
2. **System installation:** Checks whether Pandoc is already available through the Windows PATH environment variable.
3. **Automatic download:** If neither option is available, retrieves the latest official Windows release from the Pandoc GitHub repository.

When a download is required, the application:

- Retrieves release information from the official GitHub API.
- Identifies the Windows x86_64 ZIP package.
- Checks that the download address uses the official GitHub host.
- Downloads the archive into the application's `Installers` directory.
- Verifies its SHA-256 checksum when the release provides one.
- Extracts Pandoc into a temporary directory.
- Locates `pandoc.exe` and prepares the portable application copy.
- Removes the temporary extraction directory after successful preparation.

The downloaded installer archive is retained for future use. The extracted Pandoc executable is reused during subsequent conversions, avoiding unnecessary downloads.

## Output Directory and File Organization

EpubToDocX automatically detects the actual Windows Downloads directory instead of relying exclusively on a fixed user profile path.

The application uses the Windows Known Folder mechanism, with additional fallback methods when necessary.

All converted DOCX documents are saved in:

```text
Downloads/
└── EpubToDocX/
```

The application maintains a separate support directory:

```text
Downloads/
└── EpubToDocX/
    │
    ├── Converted Book.docx
    ├── Another Book.docx
    │
    └── _Support/
        │
        ├── Pandoc/
        │   └── Portable Pandoc files
        │
        ├── Installers/
        │   └── Downloaded Pandoc ZIP archives
        │
        └── Logs/
            └── Conversion session logs
```

This structure keeps converted documents separate from application dependencies, downloaded installation packages, and diagnostic information.

## Processing, Validation and Error Handling

EpubToDocX uses a sequential conversion workflow with individual validation for every selected document.

For each file, the application:

1. Checks whether the input file exists.
2. Verifies that the file has the `.epub` extension.
3. Determines an available output filename.
4. Creates a temporary DOCX output file.
5. Executes the Pandoc conversion process.
6. Checks the Pandoc exit code.
7. Verifies that the resulting document exists and is not empty.
8. Moves the verified document to its final destination.

If an individual document cannot be converted, the application reports the error and continues processing the remaining selected files.

At the end of the operation, a summary displays the number of successfully converted documents and the number of files with errors.

### Successful Completion

When all selected files have been converted successfully:

- The application confirms successful completion.
- The output folder opens automatically.
- The graphical application closes.

### Conversion Errors

If one or more conversions fail:

- The error is recorded in the activity log.
- An error notification is displayed.
- The application window remains open.
- The output folder is not opened automatically.
- Temporary output files from failed conversions are removed.

This allows the user to review the reported problem without losing diagnostic information.

## Diagnostic Logs

Each conversion session generates an individual diagnostic log.

Logs are stored in:

```text
Downloads/EpubToDocX/_Support/Logs/
```

They contain the PowerShell session transcript, including operational messages generated during the preparation process, Pandoc detection and setup, individual conversions, successful operations, and reported errors.

If the diagnostic log cannot be initialized, the application reports the issue and continues with conversion.

## Configuration and Requirements

EpubToDocX does not require:

- An API key.
- Account registration.
- Microsoft Word.
- An online conversion service.
- A separate manual Pandoc installation.
- Python.

**System requirements:**

- Windows 10 or Windows 11.
- 64-bit Windows (x64 or ARM64) for automatic Pandoc setup.
- Windows PowerShell 5.1.
- Internet access when Pandoc needs to be downloaded.

The application uses Windows Forms for its graphical interface and Pandoc for document conversion.

## Privacy and File Safety

All EPUB-to-DOCX conversions are performed locally on the user's computer.

EPUB documents are not uploaded to external conversion websites or online processing services.

Original input files remain unchanged, and existing DOCX documents are not overwritten.

Pandoc is downloaded directly from its official GitHub release repository only when a suitable local or system installation cannot be found.

## Feedback

For bug reports, questions, or suggestions, please use the repository's [Issues](../../issues) section.

Your feedback helps improve EpubToDocX and its future releases.

## ☕ Support

If you find this tool useful, consider buying me a coffee!

[![Send caffeine](https://img.buymeacoffee.com/button-api/?text=Send%20caffeine&slug=janfedorowicz&button_colour=46bfc8&font_colour=000000&font_family=Comic&outline_colour=000000&coffee_colour=FFDD00)](https://www.buymeacoffee.com/janfedorowicz)
