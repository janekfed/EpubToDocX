# EpubToDocX Universal

**Free conversion. Local processing. Complete control.**

**English** | [Polski](README_PL.md)

---

## From EPUB to editable Word documents. Without unnecessary complications.

Why pay for document conversion, accept artificial limitations, or upload your private files to external servers when your own computer can perform the same operation?

**EpubToDocX Universal** is a free, lightweight Windows application designed to convert EPUB ebooks into editable DOCX documents quickly and conveniently.

Simply drag one or more EPUB files onto the application icon. EpubToDocX automatically prepares the required software, converts your documents, and opens the folder containing the converted files.

**No subscriptions. No registration. No advertising. No artificial conversion limits.**

Your files. Your computer. Your freedom.

### [Download EpubToDocX Universal](../../releases/latest)

---

## Why EpubToDocX?

Document conversion should be a simple operation, not another subscription service.

EpubToDocX was created as a practical alternative to online converters that introduce unnecessary costs, file size restrictions, daily conversion limits, or privacy concerns.

| Benefit | What you gain |
|---|---|
| **Freedom** | Use the application without subscriptions or registration. |
| **Privacy** | Convert documents directly on your computer. |
| **Simplicity** | Drag, drop, and convert without entering commands. |
| **Automation** | Required conversion components are prepared automatically. |
| **Efficiency** | Convert multiple ebooks in a single operation. |
| **Control** | Keep your original files and previously converted documents. |
| **Clarity** | Understand what the application is doing, why, and where files are stored. |
| **Independence** | Convert files offline once the required components are available. |

Whether you are an author, editor, publisher, translator, researcher, student, or simply someone who prefers editable documents, EpubToDocX makes everyday document conversion more convenient.

---

## Quick Start

Getting started requires no technical knowledge.

1. Download the latest version from the [Releases](../../releases) section.
2. Extract the complete archive to a folder of your choice.
3. Choose your preferred language:
   - **EpubToDocX-EN.exe** – English
   - **EpubToDocX-PL.exe** – Polish
4. Drag one or more EPUB files onto the application icon, or launch the application and select your documents manually.
5. Your converted documents will appear in the **EpubToDocX** folder inside your Windows Downloads directory.

The application automatically prepares any missing conversion components.

After successful conversion, the output folder opens and the application closes automatically.

### Simple workflow

**Select EPUB files → Drag and drop → Automatic conversion → Open converted documents**

You can also create a desktop shortcut to your preferred executable. The application icon is embedded directly into the EXE file.

> **Important:** Keep the `EpubToDocX_Data` folder together with the executables. Shortcuts can be placed in other locations.

---

## Key Features

### Batch conversion

Convert individual books or entire collections without repeatedly launching the application.

Selected files are processed sequentially, one after another, during a single operation.

### Drag-and-drop support

Select multiple compatible EPUB files and drag them directly onto the application executable.

There is no need to enter file paths, configure parameters, or use command-line instructions.

### Automatic dependency setup

EpubToDocX automatically checks whether the required Pandoc conversion engine is available. If necessary, it downloads and prepares the official portable package.

Users do not normally need to configure additional software manually.

### Automatic Downloads folder detection

The application dynamically identifies the Windows Downloads folder instead of relying on a fixed username, drive letter, or operating system language.

This allows it to work with supported relocated and redirected Downloads directories.

### Organized file management

Converted documents are stored in a dedicated `EpubToDocX` folder.

Installation packages, conversion components, and operation logs are kept together in a separate support directory, preventing unnecessary clutter in the Downloads folder.

### Protection against overwriting

Existing DOCX documents are preserved.

If a document with the same filename already exists, the application generates an alternative filename rather than replacing the previous document.

### Automatic completion handling

After successful conversion of all selected files, the application automatically opens the output folder and closes.

If an error occurs, it displays an error notification and keeps the console available for reviewing the problem.

### Human-readable progress information

The application explains what it is doing, why a particular component is required, where files are being downloaded, and where converted documents are saved.

Information is organized into logical sections with appropriate indentation and recognizable success and error messages.

No unnecessary timestamps, unreadable commands, or excessive technical information.

### Multilingual support

Separate English and Polish executables provide the same core functionality regardless of the selected language.

---

## How It Works

EpubToDocX automates the complete conversion process – from preparing the environment to delivering the converted documents.

### Stage 1 – Preparation

- Detects the Windows Downloads directory.
- Creates the required output and support folders.
- Checks whether Pandoc is available.

### Stage 2 – Dependency setup, only when required

- Locates the latest official Pandoc release.
- Downloads the required package.
- Verifies its SHA-256 integrity when a checksum is available.
- Extracts and prepares the portable conversion engine.
- Retains downloaded components for subsequent use.

### Stage 3 – Conversion

- Processes selected EPUB files sequentially.
- Creates editable DOCX documents.
- Verifies that output files have been created.
- Protects previously converted documents against overwriting.

### Stage 4 – Completion

- Displays a summary of successful and unsuccessful conversions.
- Opens the output directory only when all conversions succeed.
- Closes automatically after successful completion.
- Displays an error notification and keeps the window open if a problem occurs.

---

## Privacy and Security

**Your documents should remain under your control.**

EpubToDocX performs document conversion locally on your computer instead of uploading your ebooks to an online conversion platform.

- No user account is required.
- No cloud-based conversion service is required.
- EPUB documents are processed locally.
- Previously downloaded components are reused.
- Subsequent conversions can operate offline when all required components are available.

Internet access is required when the application needs to retrieve missing software components.

Operation logs may contain local filenames, file paths, and diagnostic information. These logs are stored locally and should be reviewed before being shared publicly.

---

## Readability and Accessibility

EpubToDocX is designed for users who want to convert documents without requiring technical or programming knowledge.

The messages displayed during operation answer the most important questions:

- What is the application currently doing?
- Why is a particular operation necessary?
- Which components are being downloaded?
- Where are files being stored?
- Which document is currently being converted?
- Has the operation completed successfully?
- What went wrong if an error occurred?

Logical sections, appropriate indentation, and clear textual messages make it easier to follow the conversion process.

The application prioritizes functionality, readability, and ease of use over unnecessary visual complexity.

---

## Conversion Quality

EpubToDocX uses the established Pandoc document conversion engine to transform structured EPUB content into editable Word documents.

Depending on the structure and formatting of the original publication, conversion can preserve the following elements:

| Publication element | Support |
|---|---|
| Chapters and headings | Supported |
| Paragraphs | Supported |
| Bold and italic text | Supported |
| Numbered and bulleted lists | Supported |
| Tables | Depending on structure |
| Embedded illustrations | Depending on format |
| Hyperlinks | Supported |
| Footnotes | Depending on structure |
| Advanced CSS styling | Limited |
| Custom typography | Limited |

The objective is to produce usable, editable documents rather than static representations of ebook pages.

Complex layouts, advanced CSS styling, custom typography, and certain EPUB-specific elements may require manual adjustments after conversion.

The application is intended for compatible, DRM-free EPUB publications.

---

## Languages

| Language | Application |
|---|---|
| English | `EpubToDocX-EN.exe` |
| Polish | `EpubToDocX-PL.exe` |

Both language versions use the same conversion engine and provide the same core functionality.

---

## System Requirements

| Component | Requirement |
|---|---|
| Operating system | Windows 10 or Windows 11 |
| Architecture | 64-bit Windows, primarily x64 |
| PowerShell | Windows PowerShell 5.1 |
| Internet connection | Required when missing components need to be downloaded |
| Disk space | Sufficient space for Pandoc and converted documents |
| Administrator privileges | Normally not required |
| Microsoft Word | Not required for conversion |
| User account | Not required |
| Subscription | Not required |

---

## Technical Information

<details>
<summary><strong>Application folder structure</strong></summary>

The application is organized to keep its primary executables easily accessible while separating supporting components.

```text
EpubConverter/
│
├── EpubToDocX-EN.exe
├── EpubToDocX-PL.exe
│
└── EpubToDocX_Data/
    └── Application support files
```

Keep the complete application directory intact when moving it to another location.

Do not move the executables separately from their support folder.

</details>

<details>
<summary><strong>Output and dependency folder structure</strong></summary>

The Windows Downloads directory is detected automatically.

```text
Downloads/
│
└── EpubToDocX/
    │
    ├── Book 1.docx
    ├── Book 2.docx
    ├── Book 3.docx
    │
    └── _Support/
        ├── Installers/
        ├── Pandoc/
        └── Logs/
```

Converted documents are stored directly inside the `EpubToDocX` folder.

Downloaded installation packages, portable conversion components, and diagnostic logs are organized inside the `_Support` directory.

</details>

<details>
<summary><strong>Error handling and recovery</strong></summary>

### Successful completion

If all selected files are converted successfully:

- The output folder opens automatically.
- The application finishes processing.
- The application window closes.

### Unsuccessful conversion

If one or more errors occur:

- An error notification is displayed.
- The output folder is not opened automatically.
- The console remains available for reviewing the problem.
- Diagnostic information is retained in the operation log when logging is available.
- Successfully converted documents are preserved.

The application does not treat a partially unsuccessful conversion batch as a complete success.

</details>

<details>
<summary><strong>Diagnostic logs</strong></summary>

Operation logs are designed to be understandable without programming knowledge.

They provide information about:

- Downloads directory detection.
- Application folder preparation.
- Pandoc availability.
- Dependency download sources and destinations.
- The purpose of required software components.
- Package integrity verification.
- Preparation of the conversion engine.
- Individual file conversion results.
- Output document locations.
- Successful and unsuccessful conversions.

Logs are stored locally inside:

```text
Downloads/EpubToDocX/_Support/Logs/
```

Individual session logs make subsequent troubleshooting easier.

</details>

<details>
<summary><strong>Frequently asked questions</strong></summary>

### Is EpubToDocX free?

Yes. The application is intended to be available without subscription fees or artificial conversion limits.

### Do I need to install Pandoc manually?

Normally, no. The application automatically checks for Pandoc and prepares the required components when necessary.

### Do I need Microsoft Word?

No. Microsoft Word is not required to perform the conversion. The resulting documents can be opened in compatible DOCX editors.

### Can I convert multiple EPUB files?

Yes. Select multiple EPUB files and drag them onto the application icon or use the file selection window.

### Can I convert files without an internet connection?

Yes, provided that the required conversion components are already available locally.

### Are my files uploaded to the internet?

The application performs conversion locally and does not rely on external document conversion services.

### Will my existing documents be overwritten?

The application is designed to preserve existing DOCX documents by generating alternative filenames when necessary.

### Will my original EPUB files be deleted?

No. The application creates new DOCX documents while leaving the original EPUB files unchanged.

### Does EpubToDocX remove DRM protection?

No. It is intended for compatible, DRM-free EPUB publications.

### Will the converted document look exactly like the original ebook?

Not necessarily. The application converts structured ebook content into editable documents. Some advanced formatting elements may require manual adjustments.

### Can I create a desktop shortcut?

Yes. Simply create a shortcut to your preferred language version of the application.

### Does the application impose file size limits?

The application does not impose artificial document size limits. However, the ability to process exceptionally large files depends on available computer resources and the capabilities of the Pandoc conversion engine.

</details>

---

## Third-Party Software and Licensing

EpubToDocX uses **Pandoc**, an established open-source document conversion engine.

- Official website: [pandoc.org](https://pandoc.org/)
- Source code: [github.com/jgm/pandoc](https://github.com/jgm/pandoc)
- Pandoc license: [GNU General Public License, version 2 or later](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html)

Pandoc remains subject to its own licensing conditions. EpubToDocX retrieves the required Pandoc package directly from its official distribution source when necessary.

EpubToDocX is an independent project and is not officially affiliated with or endorsed by Pandoc or Microsoft.

The availability of EpubToDocX free of charge does not automatically imply that its own source code is distributed under an open-source license.

---

## Feedback and Development

Suggestions, bug reports, and constructive feedback are welcome.

If you encounter a problem, please use the [Issues](../../issues) section and include:

- Your Windows version.
- The application version.
- A description of the problem.
- The relevant error message or diagnostic log.

Please remove personal information and confidential filenames before sharing logs publicly.

If you find the application useful, consider giving the repository a star on GitHub to help others discover it.

---

## Project Philosophy

Software should solve problems, not create unnecessary dependencies.

EpubToDocX was created with a straightforward purpose: to make essential document conversion available without unnecessary costs, restrictions, or loss of control over personal files.

The project is built around six fundamental values:

- **Simplicity** – minimizing the actions required from the user.
- **Privacy** – processing documents locally.
- **Automation** – eliminating unnecessary and repetitive operations.
- **Readability** – providing understandable information about application activity.
- **Accessibility** – removing unnecessary financial and technical barriers.
- **Independence** – enabling users to work without relying on paid online services.

Technology should adapt to the user – not the other way around.

---

## EpubToDocX Universal

**Free conversion. Local processing. Complete control.**

**Your files. Your computer. Your freedom.**

[Back to top](#epubtodocx-universal) | [Download application](../../releases/latest) | [Polish version](README_PL.md)
