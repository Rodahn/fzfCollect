# README.md

# fzfCollect

`fzfCollect` is a small, fast, and pragmatic shell tool for interactively building lists of files and directories using `fzf`, with rich previews and zero assumptions about what you intend to *do* with the results.

It does one thing well:

> **Turn large, messy filesystem trees into clean, curated lists for downstream workflows.**

---

## Philosophy

This tool is intentionally minimal in scope.

It does **not**:
- delete files
- move data
- transform media
- enforce workflows

Instead, it acts as a **selection engine** — you decide what happens next.

---

## Features

- 🔍 Recursive indexing of files, directories, or both
- ⚡ Fast interactive filtering via `fzf`
- 👁️ Rich preview pane:
  - File type detection (`file`)
  - Smart text preview (`head` / `tail`)
  - Binary detection (skips useless output)
  - Directory summaries (`ls`, `du`)
- 🧠 Preview caching for responsiveness
- 🧩 Clean output for piping into other tools

---

## Installation

Clone the repository:

```bash
git clone https://github.com/Rodahn/fzfCollect.git
cd fzfCollect
chmod +x fzfCollect
```

### Requirements

* `bash`
* `fzf`
* `find`
* `file`
* `sha1sum` (or `shasum` on macOS)
* coreutils (`ls`, `du`, `head`, `tail`)

---

## Usage

```bash
fzfCollect <root_folder> <mode> <output_file>
```

### Arguments

* `root_folder` — directory to index
* `mode` — one of:

  * `files`
  * `directories`
  * `both`
* `output_file` — where selected paths are appended

---

## Example

```bash
fzfCollect /mnt/media both selection.txt
```

You can then use the resulting list however you like:

```bash
# delete selected files
xargs -a selection.txt rm -v

# move them somewhere else
xargs -a selection.txt -I{} mv "{}" /archive/

# transcode media
xargs -a selection.txt -I{} ffmpeg -i "{}" "{}.mp4"
```

---

## Preview Behavior

* Text files show:

  * file type
  * metadata
  * first 10 lines
  * last 10 lines

* Binary files:

  * identified and skipped (no noisy output)

* Directories show:

  * metadata
  * top contents
  * total size

---

## Design Notes

* Built for **real-world filesystems**, including NFS
* Defensive against:

  * permission errors
  * partial failures
  * non-text files
* Avoids silent exits — errors are surfaced where possible
* Keeps traversal and preview logic simple and predictable

---

## Intended Workflow

`fzfCollect` is best thought of as the **front-end of a pipeline**:

```
filesystem → fzfCollect → selection list → your tooling
```

This separation keeps your workflows:

* modular
* composable
* reversible

---

## Credits

* **Rodahn** — author and maintainer
* **Leo** (based on Claude Haiku via Brave AI) — foundational contribution
* **ChatGPT (GPT-5.3)** — co-development, refinement, and stability work

---

## License

MIT (or your preferred license)

---

## Closing

This tool exists to reduce friction between *finding* and *doing*.

Use it as a scalpel, not a hammer.
