# EpubToDocX

**English version | [Polska wersja](README_PL.md)**

EpubToDocX is a lightweight Windows desktop application for converting EPUB ebooks into editable Microsoft Word DOCX documents.

The application was designed to make ebook conversion simple and convenient, with support for multiple files, drag-and-drop operation, automatic Pandoc setup, and a dedicated graphical interface.

It processes files locally, preserves the original EPUB documents, prevents accidental overwriting of existing DOCX files, and automatically organizes converted documents and application support files.

## Quick Start

1. Download `EpubToDocX_v1.4_EN.zip` from the [Releases](../../releases) section and extract the entire archive to a folder of your choice.
2. Run `Create shortcut with icon.cmd`. The application creates an `EpubToDocX` shortcut in the application folder and on your Desktop.
3. Drag one or more EPUB files onto the shortcut, or launch the application and select files using the file picker.
4. The application opens its dark graphical interface and starts converting the selected files sequentially.
5. Once all files have been converted successfully, the output folder opens automatically and the application closes.

## Desktop Application

EpubToDocX uses a dedicated dark Windows Forms interface designed for clear feedback during conversion.

The window provides:

- Application name and description.
- Current operation status.
- Progress bar showing batch conversion progress.
- Live activity log with conversion messages and diagnostic details.
- Automatic scrolling to the latest messages.
- Error information when a conversion fails.

The interface displays the current file being processed and updates the progress bar as individual documents are completed.

The application prevents accidental window closure while conversion is running. After successful completion, it closes automatically. If an error occurs, the window remains open so that the user can inspect the reported details.

## Conversion Workflow

### Input Selection

The application supports two ways of selecting files:

- **Drag and drop:** Drop one or multiple EPUB files directly onto the EpubToDocX shortcut.
- **File picker:** Launch the application without input files to open the standard Windows file selection dialog. Multiple files can be selected in one operation.

Selected files are processed sequentially, one after another.

### EPUB to DOCX Conversion

EpubToDocX uses **Pandoc** as its conversion engine.

For each selected file, the application:

1. Checks whether the input file exists and has the EPUB extension.
2. Determines a unique output filename.
3. Converts the EPUB document into DOCX format using Pandoc.
4. Checks the conversion exit code.
5. Verifies that the output document exists and is not empty.
6. Moves the verified temporary document to its final destination.

The resulting DOCX document uses the original EPUB filename whenever possible.

### Output File Protection

Existing documents are never overwritten.

If a DOCX file with the same name already exists, the application automatically generates a unique filename by adding a numerical suffix.

For example:

```text
Example Book.epub
    ↓
Example Book.docx
Example Book (2).docx
Example Book (3).docx
```

Original EPUB files remain unchanged.

## Automatic Pandoc Setup

Pandoc is the conversion engine responsible for transforming EPUB files into DOCX documents.

EpubToDocX automatically checks whether Pandoc is available before starting conversion.

The detection and setup process follows this order:

1. Checks for a portable Pandoc version inside the application's support directory.
2. Checks whether Pandoc is already installed and available through the Windows PATH environment variable.
3. If neither version is available, retrieves the latest official Windows release from the Pandoc GitHub repository.
4. Downloads the official Windows archive.
5. Verifies the SHA-256 checksum when a checksum is provided by the release.
6. Extracts Pandoc into the application's support directory.
7. Uses the extracted executable for conversion.

No separate Pandoc installation or manual configuration is required.

The downloaded archive is retained in the Installers directory, while the extracted executable is stored separately for future use.

Automatic Pandoc setup supports Windows x64 and ARM64 systems.

## Output and Folder Structure

All converted documents are automatically saved in a dedicated `EpubToDocX` folder inside the user's system Downloads directory.

The application detects the actual Windows Downloads location rather than assuming a fixed folder path.

The resulting structure is:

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
        │   └── Downloaded Pandoc archives
        │
        └── Logs/
            └── Conversion session logs
```

The `_Support` directory keeps application-related files separate from the converted documents.

### Diagnostic Logging

Each conversion session generates its own diagnostic log.

Logs include the conversion process, selected files, Pandoc availability and setup, successful operations, and reported errors.

The log files are stored in `_Support/Logs` and can be used for troubleshooting.

## Error Handling and Recovery

EpubToDocX includes several validation and error-handling mechanisms.

- Missing or invalid input files are reported.
- Files with unsupported extensions are rejected.
- Pandoc download and archive extraction errors are reported.
- SHA-256 verification failures prevent an unverified archive from being used.
- Missing or empty output documents are treated as conversion failures.
- Existing DOCX files are protected against accidental overwriting.
- Temporary output files are removed when a conversion fails.

A failure affecting one file does not prevent the application from attempting to convert the remaining selected files.

At the end of the operation, the application displays a summary containing the number of successfully converted files and the number of files with errors.

If any conversion fails, the output folder is not opened automatically and the application window remains available for reviewing the error details.

## Configuration, History and Requirements

EpubToDocX does not require an API key, account registration, or external conversion service.

**Requirements:**

- Windows 10 or Windows 11.
- Windows PowerShell 5.1.
- Windows x64 or ARM64 for automatic Pandoc setup.
- Internet access when Pandoc needs to be downloaded.

Microsoft Word does not need to be installed.

The conversion itself is performed locally using Pandoc. EPUB files are not uploaded to online conversion services.

## Conversion Notes

EPUB and DOCX are different document formats. Although Pandoc handles the conversion automatically, complex ebook layouts may require additional formatting adjustments in Word.

EpubToDocX focuses on reliable batch conversion, simple operation, safe file handling, and keeping the output directory organized.

## Feedback

If you encounter an issue or have a suggestion for improvement, please report it through the repository's [Issues](../../issues) section.
