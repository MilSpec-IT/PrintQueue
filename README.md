# Print Queue

A small Windows desktop app for **dragging a batch of documents onto a print
queue**, choosing a printer, and letting it print one job after another.

Drop files or whole folders anywhere on the window. Each document shows up in
the queue with its status; press **Print Queue** and the app feeds them to
Windows one at a time. Pause, cancel, reorder, and watch progress in the
activity log.

![Print Queue](assets/screenshot.png)

## Features

- **Drag & drop batches** of files *and* folders anywhere on the window
  (`tkinterdnd2` is used when installed, with a built-in Windows shell
  fallback so drag & drop works either way).
- **Queue management**: add files/folders, remove, clear, move up/down,
  duplicate detection, folder scanning with a sensible document filter.
- **Printer picker** with live refresh, copy count, delay between jobs, dry-run
  mode, pause/resume, and cancellation.
- **Per-document status**: Queued, Printing, Printed, Failed, Cancelled,
  Missing — plus a timestamped activity log.
- **PDF support without Acrobat**: PDFs are rendered with `pypdfium2` and sent
  straight to the printer through GDI when Windows has no PDF print handler
  (and as a fallback if the installed handler fails).
- Remembers the printer, copies, gap, and window position between runs.
- Accepts files on the command line, so dropping files onto the launcher
  (or using *Send to*) queues them immediately. `--print` starts the batch.

## Requirements

- Windows 10 or 11
- Python 3.10+ (the app is tested with Python 3.15 / Tk 9)
- Optional Python packages (recommended):

  ```
  pip install -r requirements.txt
  ```

  `tkinterdnd2` gives smooth native drag & drop; without it the app falls back
  to the Windows `WM_DROPFILES` API, which still covers dropping files/folders
  anywhere on the window. `pypdfium2` enables direct PDF printing; without it,
  PDFs are handed to the installed PDF application (if it registers a print
  action).

## Run it

Double-click **`run.bat`**, or:

```
python main.py
```

A prebuilt **`dist\PrintQueue.exe`** is included in this folder, so you can
also just run that (no Python required).

Add a batch:

```
python main.py "C:\Docs\Q3 report.pdf" "C:\Docs\Invoices"
```

Print immediately:

```
python main.py --print "C:\Docs\Q3 report.pdf"
```

## Build a standalone .exe

```
build_exe.bat
```

The result is `dist\PrintQueue.exe` (no Python needed on the target machine).
PyInstaller bundles `tkinterdnd2` and `pypdfium2` when they are installed.

## How printing works

Print Queue hands each document to Windows using the shell `printto`/`print`
verbs — the same mechanism as right-clicking a file and choosing **Print**.
That means:

- **Office documents, text, images, HTML, …** are printed by whatever app is
  registered for the file type. Word/Excel/PowerPoint print silently; some
  apps show their own progress window or print dialog.
- **PDFs** use their registered PDF application. If none is registered (or the
  handler fails) and `pypdfium2` is installed, the built-in renderer prints the
  PDF directly, with no extra application involved.
- **File types with no print handler** are reported as failed with a clear
  message. Install the app that owns that file type (Office, a PDF reader,
  etc.) to print it.
- **Copies** are sent as repeated print jobs. Set the copy count on the printer
  driver as well if you need collated sets.
- **"Allow print dialogs"** must be on for apps that insist on showing a
  dialog (for example, a PDF reader with no silent print support). With it off,
  the app asks Windows to suppress UI, which is what you want for unattended
  batches.
- **Microsoft Print to PDF** will still prompt for an output filename — that
  prompt comes from the Windows PDF port, not from Print Queue.

The **Dry run** checkbox walks the whole queue, updates every status, and logs
what would be sent without contacting a printer. It is the safest way to check
a queue.

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `Ctrl+O` | Add files |
| `Ctrl+Shift+O` | Add folder |
| `Ctrl+Enter` | Start the queue |
| `Delete` | Remove selected documents |
| `Ctrl+A` | Select all documents |
| `F5` | Refresh the printer list |
| `Ctrl+V` | Paste file paths into the queue |

Double-click a row to open the document; right-click for a context menu
(open, show in Explorer, move, remove, clear).

## Settings

Settings are stored in `%APPDATA%\PrintQueue\settings.json`. The main options
are also in the UI; a few advanced keys can be edited by hand:

| Key | Meaning |
| --- | --- |
| `printer`, `copies`, `gap`, `dry_run`, `allow_dialogs` | The visible options |
| `direct_pdf` | `true` = allow the built-in PDF renderer (`pypdfium2`) |
| `fallback_default` | Retry with the Windows default printer when `printto` fails (off by default) |
| `wait_for_app` | Wait for the spawned print app to exit (slower, useful for some drivers) |
| `job_timeout` | Timeout in seconds for `wait_for_app` |
| `extensions` | File extensions included when a folder is dropped |
| `geometry`, `log_visible`, `last_dir` | Window/UI state |

## Troubleshooting

- **"No print handler registered for .docx"** — Word (or another app that
  registers the print verb) is not installed. Windows cannot print that file
  type by itself.
- **PDFs fail** — install `pypdfium2` (`pip install pypdfium2`) to use the
  built-in renderer, or install a PDF reader that registers a print action.
- **Nothing arrives at the printer** — open *Settings → Bluetooth & devices →
  Printers & scanners* and check the Windows print queue; the document may be
  paused or the printer offline. Try a dry run and enable
  *Allow print dialogs* to see the app's own UI.
- **Drag & drop does nothing** — if Print Queue was started as administrator and
  Explorer is not (or vice versa), Windows blocks drops between privilege
  levels. Run both at the same level, or use **Add files**.
- **Something else is wrong** — run `PrintQueue.exe --diagnose`. It writes
  `%APPDATA%\PrintQueue\diagnose.txt` with the app version, whether the PDF
  renderer loaded, installed/default printers, relevant settings, and which
  file types have Windows print handlers. It never sends a job to a printer.
- **Every run is logged** — the Activity panel is also saved to
  `%APPDATA%\PrintQueue\activity.log`, including the build path, Python
  version, and whether the built-in PDF renderer loaded. Attach that file when
  reporting a printing problem.

## Development

```
python main.py --self-test        # build the UI, queue files, run a dry-run batch
python main.py --diagnose         # write a troubleshooting report (see below)
python -m unittest discover -s tests -v
python tools/make_icon.py         # regenerate assets/printer.ico / .png
```

Layout:

```
main.py                  entry point / CLI
printqueue/app.py        Tkinter UI, drag & drop, queue editing
printqueue/model.py      queue model, file filters
printqueue/engine.py     background print worker
printqueue/winprint.py   printer enumeration + shell print verbs
printqueue/directprint.py  GDI PDF printing via pypdfium2
printqueue/windnd.py     native WM_DROPFILES fallback
printqueue/settings.py   JSON settings
printqueue/theme.py      colours and ttk styles
printqueue/selftest.py   smoke test
printqueue/diagnostics.py  environment report (--diagnose)
```

## License and origin

Print Queue is **free and open source**, released under the [MIT
License](LICENSE). It was written entirely with the OpenCode coding agent and a
local large language model, is not copied from another program, and is a
not-for-profit project. See [`ORIGIN.md`](ORIGIN.md) for the full statement.

