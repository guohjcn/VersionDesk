<div align="center">
  <img src="images/logo.png" width="96" alt="VersionDesk logo">
</div>

<div align="center">
  
  <h1>VersionDesk</h1>
</div>

<div align="center"> 
  <p><strong>Manage your Git &amp; SVN projects as easily as browsing folders</strong></p>    
</div>

<div align="center">
  <b>English</b> · <a href="README_cn.md">简体中文</a>
</div>

<div align="center">
  
 <a href="https://github.com/guohjcn/VersionDesk/releases/latest"><b>Download latest release</b></a>
    &nbsp;·&nbsp;
    <a href="#screenshots">Screenshots</a>
    &nbsp;·&nbsp;
    <a href="#quick-start">Quick start</a>
    &nbsp;·&nbsp;
    <a href="#faq">FAQ</a>
</div>

---

**VersionDesk** is a standalone Git &amp; SVN desktop client for Windows. It does not ask you to memorize a pile of commands: there is a familiar folder tree on the left, a file list in the middle, and a detail pane on the right. Which files were modified, added, deleted, or are not under version control yet is visible at a glance. To commit, just tick the files you want. For a closer comparison, you can hand files to Beyond Compare, WinMerge or another external tool you already use.

It supports both **Git** and **SVN**, and it does not lock your repository into a proprietary format. VersionDesk works with the Git / SVN already installed on your computer, and every operation remains a standard version-control operation.

![VersionDesk main window: file-browser workspace and inspector](images/main.jpg)

## Why VersionDesk

- **Git and SVN in one familiar interface.** Whether you open a Git repository or an SVN working copy, browsing, history, commits and updates work the same way—no jumping between two different tools.
- **As approachable as a file manager.** Folder tree, breadcrumbs, search box, status pills, sortable columns and context menus—it feels very much like everyday file browsing.
- **Look first, act second.** Files and folders are colour-coded by status, previews are syntax-highlighted, and commits let you tick exactly which files to include, so you never accidentally commit something you did not mean to.
- **The version-control essentials are all here.** Commit, update / pull, push, create / switch / merge / delete branches, line-by-line blame, mark conflicts as resolved, create a repository, check out / clone a repository, relocate an SVN working copy—the daily tasks are covered.
- **Works with the tools you already like.** Keep using Beyond Compare, WinMerge or any external compare / merge tool, opened in its own window when you need it.
- **Easy on the eyes, day and night.** Light and dark themes are both carefully designed; switching instantly re-skins the main window, dialogs and previews.
- **Speaks your language.** The interface is available in Simplified Chinese, English, Japanese, French, German, Spanish and Portuguese. Switch any time in Settings > General—no restart needed.

## Highlights

| Feature | What it lets you do |
| --- | --- |
| **File-browser workspace** | The folder tree shows status colours and change counts. The file area offers breadcrumbs, in-folder search, status pills (All / Modified / Added / Deleted / Untracked / Conflicted / Ignored / Clean) and sortable columns (Name, Status, Modified, Size). Ctrl / Shift multi-selection and batch actions are supported through context menus. |
| **Tortoise-style status colours** | Clean is green, modified is red, added is purple, deleted is deep red, untracked is blue (shown as "unversioned" for SVN), conflicted is amber, and ignored is grey. Only real versioned changes turn a parent folder red and are counted—an ignored subfolder never makes an ordinary folder look ignored. |
| **Preview tab** | Read the first 100 lines without opening an editor—no line-number gutter, syntax-highlighted by file type and theme-aware. Binary files or files missing from disk get a clear explanation. |
| **History that reads naturally** | The left side lists commits (short hash, branches / tags, time, subject, author); the right side shows the full message, author, commit, branch, time, refs and changed-file statistics. An over-long first line is not mistaken for a bold title—it is shown as regular body text. Comment text can be selected and copied. |
| **Blame** | A separate window lists, line by line, the commit, author, date and content of the last change to each line—for both Git and SVN. |
| **Commit only what you choose** | Tick the files to include, or multi-select first and click "Commit selected (N)". Untracked or conflicted files are folded into a single summary line that expands on demand, so the dialog stays tidy. Commit messages hold up to 4,000 characters, support multiple lines, show a live counter and submit with `Ctrl + Enter`. |
| **Branches and sync** | The branch manager creates (optionally switching immediately), switches, merges into the current branch and deletes branches, with grouped names such as `feature/login` displayed neatly. Toolbar and context menus cover update / pull, push, revert, add, ignore, stop tracking, rename and delete. |
| **Conflict handling** | Conflicted files are marked in amber. Hand them to an external merge tool, then click "Mark as resolved" when finished. |
| **Folder inspector** | Selecting a folder no longer leaves the right side blank: it shows the name, path, merge state, a summary of child folders / files, and up to 200 child entries with status, modified time and size—plus "Open location" and "Revert changes in folder" actions. |
| **Create, check out and relocate** | Create a Git repository right inside VersionDesk (optionally with a `.gitignore` template), clone / check out a Git or SVN repository into a chosen folder, or relocate an SVN working copy to a new repository URL. |
| **Settings and external tools** | Git / SVN paths can be auto-detected or set manually. Compare / merge presets include Beyond Compare, WinMerge and custom tools opened in their own window. Commit identity, auto refresh, history limit and more are configurable too. |
| **Light and dark themes** | Switch from the View menu or Settings > General. The main window, inspector, scroll bars, preview and dialogs opened later re-skin immediately, and the preference is remembered. |
| **Seven interface languages** | Simplified Chinese, English, Japanese, French, German, Spanish and Portuguese. Switch in Settings > General and every open window, menu and dialog updates instantly; the choice is remembered. |

## Screenshots

**Main window and inspector** — Folder tree, status pills, file list and the inspector all live in one window. Click any file to see its status and details.

![Main window](images/main.jpg)

**A modified source file selected** — Status pills and folder badges tell you how many kinds of changes the current folder contains, while the inspector shows details for the selected file.

![Workspace and inspector](images/main-diff.jpg)

**Preview tab** — Read the first 100 lines without touching the file, with syntax highlighting that re-colours itself when the theme changes.

![Syntax-highlighted preview](images/preview.jpg)

**Commit history** — Commit list on the left, full detail on the right; the message can be selected and copied, and changed files are easy to scan.

| History (regular message) | History (long first line stays regular body text) |
| --- | --- |
| ![Commit history](images/history.jpg) | ![Long first-line message](images/history-long.jpg) |

**Commit dialog** — Tick the files you want to commit; untracked files are folded into a single summary line, and the commit message supports multiple lines.

![Commit dialog](images/commit.jpg)

**Branch manager and blame** — Create, switch, merge and delete branches in one window; blame traces where every line came from.

| Branch manager | Blame |
| --- | --- |
| ![Branch manager](images/branches.jpg) | ![Blame](images/blame.jpg) |

**Folder inspector and dark theme** — Selecting a folder shows a directory summary and child entries; in dark mode the whole interface changes together.

| Folder inspector | Dark theme |
| --- | --- |
| ![Folder inspector](images/folder-inspector.jpg) | ![Dark theme](images/dark.jpg) |

**Settings and About** — Tool paths, external compare / merge tools, appearance and commit identity are all managed here. The About tab includes a direct link to the GitHub project page.


## Quick start

1. **Download and run.** Grab the latest release from [Releases](https://github.com/guohjcn/VersionDesk/releases/latest), extract it and run it. No installer is required.
2. **Check your local tools.** VersionDesk works with the Git / SVN installed on your PC, so make sure at least one of them is available. They are usually detected automatically; if they live in an unusual location, open **Settings > Version Control Tools**, point to Git / SVN and click Test.
3. **Open a repository.** Use the welcome page or the File menu to open a repository folder (you can pick a subfolder—VersionDesk locates the repository root automatically). You can also create a new Git repository or check out / clone a repository into a folder. Recently opened repositories stay available from the switcher at the top of the sidebar.
4. **Get to work.** Click a file to view its details or preview, tick files and click Commit or Commit selected, use Pull / Update and Push when syncing, and open Branches when you need branch operations. For file comparison, pair VersionDesk with Beyond Compare, WinMerge or another external tool.

### System requirements

- Windows 10 / 11
- Git and / or SVN installed locally (used to perform the actual version-control operations)
- Optional: Beyond Compare, WinMerge or another third-party diff / merge tool

## FAQ

**Do I need to know Git / SVN commands?**
No. VersionDesk turns everyday operations into buttons and context menus, while every action underneath is still a standard version-control operation—you can keep using the same repository from the command line or any other tool at any time.

**Can I use Git and SVN at the same time?**
Yes. VersionDesk supports both. Switch between recent repositories from the top of the sidebar; the interface adapts to the repository type (for example, SVN shows "unversioned" and "revision" wording and offers Relocate).

**Will it change my system environment?**
No. VersionDesk does not modify the system PATH or global Git / SVN configuration. Its settings live only on your computer in `%AppData%\VersionDesk\settings.json`.

**Will large or binary files make it hang?**
The preview tab reads only the first 100 lines and shows a clear notice for binary files. Recently viewed history and previews are cached, so switching back and forth stays smooth.

**Which languages does the interface support?**
Simplified Chinese, English, Japanese, French, German, Spanish and Portuguese. Choose the language in Settings > General; the interface switches immediately without restarting, and the choice is saved on this computer.


---

<div align="center">
  <sub>VersionDesk · Making Git &amp; SVN as easy as a file manager</sub>
</div>
