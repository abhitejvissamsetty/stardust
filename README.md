<p align="center">
  <img src="assets/icon/stardust-128.png" width="96" height="96" alt="Stardust icon">
</p>

<h1 align="center">Stardust</h1>

<p align="center">
  An open-source, lightweight browser written in Rust on Chromium, built for creators.<br>
  By <a href="https://ambiqa.in/">Ambiqa</a> · <a href="https://ambiqa.in/blog/stardust-open-source-browser/">Read the introduction</a>
</p>

<p align="center">
  <a href="LICENSE">MPL-2.0</a> · Rust (edition 2024) · CEF 158 (Chromium 158) · Linux and macOS
</p>

---

> **Status: early prototype.** Stardust has run on Linux and macOS. Windows code exists but has never been run.
> It can update itself, but there is no release server yet, so it won't receive security fixes.
> **Don't use it for logins or banking yet.**

## Why Stardust

Creators spend their working day in a browser and bolt on the same dozen extensions to make it work: research overlays, recorders, screenshot and colour tools, clippers and note-takers. Stardust builds that setup in, organises it around projects and channels instead of a pile of tabs, and keeps it private and fast. The plan is in [docs/creator-roadmap.md](docs/creator-roadmap.md).

## Features

### Everyday browsing

- Tabs, windows and **private windows** whose cookies and site data live in memory only
- Downloads, bookmarks, history, settings, find in page and session restore
- Import of bookmarks and history from other browsers
- Saved passwords, kept in the system store
- Permission prompts for camera, microphone and location
- **Chrome extensions** loaded from a folder: background service workers, content scripts, content blocking (`declarativeNetRequest`) and extension pages work. Extensions that act on "the current tab" from a toolbar button mostly don't; see [milestone 5](docs/milestone-5.md#extensions)
- **Tab unloading** to keep many open tabs cheap
- **Signed updates** (Ed25519), built but waiting on a release server

### Built for creators

| Feature | What it does | Shortcut |
|---|---|---|
| Workspaces | Each workspace has its own cookies, logins, site storage and open tabs, so channels and brands stay apart | |
| Vertical tabs | A tab list down the left, collapsible to icons | |
| Split view | Two pages side by side | |
| Side panel | Notes, a to-do list and snippets | Cmd/Ctrl+Shift+E |
| Command bar | Find tabs, workspaces and commands, or type `>` in the address bar | Cmd/Ctrl+Shift+A |
| Web clipper | Save the page and selected text to the side panel | Cmd/Ctrl+Shift+S |
| Screenshot and annotate | Pen, arrow, rectangle, highlight, text, hide with blocks, and crop | |
| Colour picker and font identifier | Pick colours and identify fonts on any page | |
| Asset library | Tags and search over everything you keep | |

Creator features were built and tested on macOS. Details and test notes: [docs/milestone-6.md](docs/milestone-6.md).

## Build and run

Needs Rust, CMake and Ninja. The first build downloads CEF (about 330 MB) for each build type.

```bash
cargo xtask bundle --release
./dist/stardust --url=https://example.com/
```

Making signed releases is described in [docs/releasing.md](docs/releasing.md).

## How it's built

Stardust uses the [Chromium Embedded Framework](https://github.com/chromiumembedded/cef) through [`cef-rs`](https://github.com/tauri-apps/cef-rs), in CEF's Alloy style. All of the browser's own interface (toolbar, tab strip, menus, settings and the side panel) is Stardust's own web pages in `ui/`, which is what makes features like vertical tabs and split view straightforward to draw.

| Path | Purpose |
|---|---|
| `crates/bridge` | Toolbar messages, address parsing and shortcuts, with no CEF dependency |
| `crates/cef-host` | Starts CEF, builds the window and handles its callbacks |
| `crates/shell` | The application binary |
| `crates/storage` | Bookmarks, history and settings in SQLite |
| `crates/extensions` | Reads, unpacks and lists Chrome extensions |
| `crates/import` | Reads bookmarks and history from other browsers |
| `crates/update` | Checks, downloads and installs signed updates |
| `crates/installer` | The installer |
| `crates/perf` | Measures a built browser against budgets, including 20 tabs against Chrome |
| `ui/` | The browser's own pages and [design tokens](docs/design.md) |
| `xtask/` | Builds the bundle in `dist/` and makes signed releases |
| `scripts/measure.sh` | Measures RAM and CPU on a page |
| `scripts/cdp.py` | Drives a running browser for testing through Chromium's debugging protocol |

## Known limitations

- **Windows** has never been run, and macOS builds aren't notarized.
- **No release server** yet, so no security updates reach installed copies.
- **H.264 and AAC video** don't play in the current CEF build; a custom CEF build is needed.
- **Screen sharing and recording** are refused (no picker yet), and web notifications are off.
- **Memory:** with 20 tabs, 767 MB against Chrome's 722 MB in a macOS test. What's known about the gap is in [docs/remaining-work.md](docs/remaining-work.md#2-milestone-3-memory-against-chrome).
- **Chrome Web Store** installs aren't supported; extensions load from a folder.

## Documentation

- Milestones and measured results: [0](docs/milestone-0.md) · [1](docs/milestone-1.md) · [2](docs/milestone-2.md) · [3](docs/milestone-3.md) · [4](docs/milestone-4.md) · [5](docs/milestone-5.md) · [6](docs/milestone-6.md)
- [Roadmap](docs/roadmap.md) and [creator roadmap](docs/creator-roadmap.md)
- [Remaining work](docs/remaining-work.md): a brief for each open item, written for whoever picks it up
- [Design](docs/design.md) · [Releasing](docs/releasing.md)

## Contributing

Issues and pull requests are welcome. Good places to start, each described in [docs/remaining-work.md](docs/remaining-work.md):

- Run Stardust on **Windows** for the first time and fix what breaks
- Close the **memory gap** with Chrome, starting with how CEF shares framework data between renderers
- A **custom CEF build** with H.264 and AAC
- A **screen-sharing picker**
- Use Stardust as your main browser for a week and report what breaks

Please open an issue before starting large changes, so work isn't duplicated.

## License

Stardust's code is licensed under the [Mozilla Public License 2.0](LICENSE). CEF and Chromium have their own licences, listed in `CREDITS.html` in the bundle. The official builds Ambiqa distributes, and the Stardust name and logo, are covered by the [End User Licence Agreement](legal/EULA.txt), which the installer asks people to accept. It defers to the open-source licences for the code they cover.

---

<p align="center">Made by <a href="https://ambiqa.in/">Ambiqa</a>, a custom software and AI development company in Vijayawada, India.</p>
