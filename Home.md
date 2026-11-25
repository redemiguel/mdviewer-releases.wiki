# MDViewer

MDViewer is a native macOS app for reading and editing the files in a project folder. It was made for working next to AI coding agents: open a folder and what the agent writes appears rendered, and refreshes as the file changes on disk.

Download it from the [latest release](https://github.com/redemiguel/mdviewer-releases/releases/latest). It needs macOS 15 or later on a Mac with Apple silicon.

## A quick tour

1. **Open a folder** with ⌘O (or run `mdv .` in a terminal). The file tree on the left shows git status.
2. **Click a file** and it opens in a tab with the view that suits its type. A single click opens a preview tab that the next click replaces; double-click to keep it.
3. **Edit if you want to.** Markdown, JSON, XML, CSV and HTML have Preview, Edit and, for markdown, Split modes. ⌘S saves.
4. **Leave it open.** When a file changes on disk, the tab updates by itself.

## What each kind of file looks like

| File | What you get |
|---|---|
| Markdown | GitHub-style rendering with tables, task lists, footnotes, highlighted code, Mermaid diagrams and KaTeX math, plus an outline panel. Export to HTML or PDF. |
| draw.io (`.drawio`, `.dio`) | The diagram as draw.io draws it, in a tab or embedded in markdown with `![](diagram.drawio)`. Zoom, pan, pages and layers. |
| JSON and XML | A tree with collapsible nodes, a filter by key, value, tag or attribute, and the path of the selected node. Comments and trailing commas are fine. |
| CSV | A sortable, filterable table. Long values wrap in their cells and column widths can be dragged. |
| HTML | The page itself, with its stylesheets, images and scripts from the folder, in a sandbox with no network access. |
| PDF, Word, Excel, RTF | Native previews you can zoom. |
| Anything else | Syntax-highlighted code; images are shown as images. |

## Finding and copying text

- **Find in the document**: ⌘F in any tab, ⌘G for the next match and ⇧⌘G for the previous one. It also searches every row of a CSV or a JSON/XML tree, not only the rows on screen. In the text editor, ⌘F opens the editor's own search.
- **Find in files**: ⇧⌘F searches the whole folder.
- **Go to file**: ⌘P jumps to any file by name.
- **Copy**: drag to highlight text in any tab, including Word, Excel and PDF pages, then press ⌘C.

## Keyboard shortcuts

| Shortcut | Action |
|---|---|
| ⌘O | Open a folder |
| ⌘S | Save |
| ⌘W | Close the tab |
| ⇧⌘[ and ⇧⌘] | Previous and next tab |
| ⌘P | Go to file |
| ⇧⌘F | Find in files |
| ⌘F, ⌘G, ⇧⌘G | Find, next, previous |
| ⌘B | Show or hide the sidebar |
| ⌥⌘O | Show or hide the outline |
| ⌥⌘1, ⌥⌘2, ⌥⌘3 | Preview, Edit, Split |
| ⌘=, ⌘−, ⌘0, ⌘1 | Zoom in, zoom out, fit, actual size (PDF, Word, Excel, RTF, draw.io) |
| ⇧⌘E and ⌥⇧⌘E | Export markdown as HTML or PDF |

## Updates

**MDViewer ▸ Check for Updates…** looks for a newer version, shows what changed and, if you agree, downloads it, checks it against the checksum GitHub publishes, replaces the app and relaunches. The app also looks once a day; turn that off with **MDViewer ▸ Check for Updates Automatically**. Versions up to 0.4.11 can't update themselves, so install 0.4.12 or later by hand once.

## Privacy

The app works fully offline and your documents never leave your machine. The only thing it contacts is GitHub, once a day, for the update check. HTML previews run in a sandbox with no network access.

## If macOS blocks the first launch

The app is signed ad hoc rather than with a paid developer certificate. Open System Settings → Privacy & Security and click **Open Anyway**, or run:

```sh
xattr -dr com.apple.quarantine /Applications/MDViewer.app
```

## Versions

Every version and its notes are on the [releases page](https://github.com/redemiguel/mdviewer-releases/releases).
