# ChromeCacheView

Reads the on-disk HTTP cache of Chrome, Chromium, Edge, Brave and other
Chromium browsers — as a native macOS window, a web page, or a command line.
It reads both cache formats Chromium uses (Simple Cache and blockfile), decodes
the stored response headers and bodies, and can extract, filter, and — only
when asked — delete or edit entries.

It reads *your own* browser cache, which is a record of what you have browsed.
Nothing is sent anywhere; everything runs on this machine.

```
        ┌───────────────┐   ┌──────────────────┐   ┌────────────────┐
        │  ccv (CLI)    │   │ ccv serve        │   │ ChromeCacheView│
        │  terminal     │   │ browser tab      │   │ .app  (window) │
        └───────┬───────┘   └────────┬─────────┘   └───────┬────────┘
                └────────────────────┼─────────────────────┘
                          same cache, same columns, same filters
```

## Layout

```
0.0.1/
  macos/          ChromeCacheView-<version>.dmg  the window (Apple Silicon)
                  ccv                            the command line
  linux-arm64/    ccv                   static — runs on any distribution
  linux-x86_64/   ccv                   static — runs on any distribution
  windows-arm64/  ccv.exe + README.txt  needs the Swift runtime (see README.txt)
  windows-x86_64/ ccv.exe + README.txt  needs the Swift runtime (see README.txt)
```

---

# 1 · The macOS window

Open **`ChromeCacheView-<version>.dmg`** and drag the app to Applications, then
launch it.

![The ChromeCacheView window on macOS](./images/screenshot-macos.png)

Down the left is a sidebar of **browsers** and, below them, the **hosts** in the
cache with a count each. Across the top is a bar of **type chips** (All, HTML,
Image, JS, CSS, JSON, Media, Font, Other), then the **list of entries**, and a
**detail pane** underneath for the selected row.

Click a **host** in the sidebar or a **type chip** to narrow the list; the
numbers on the chips and the hosts follow each other (select a host and each
chip shows how many of *that host's* entries it holds). The search box at the
top filters within whatever is selected.

## Three ways to open a cache

**1 · Automatically, at launch.** In **Settings**, *Startup* has three choices:

```
  ○ Open a cache            reads a browser cache as soon as the window opens
  ● List caches, open none  lists the browsers/profiles here, opens nothing  (default)
  ○ Show nothing            does not look at this machine at all
```

Set it to *Open a cache* and the window reads one the moment it opens.

**2 · From the menu.** **File › Open Cache Folder…** opens a folder picker. Point
it at any cache directory — one you copied off another machine, a forensic
image, a `Cache` folder from a backup — and it reads that instead of the local
browser.

**3 · By dragging.** Drop a cache folder anywhere onto the window and it opens
it. Same as the menu, without the dialog.

> Modes 2 and 3 are how you read a cache that is **not** this machine's own
> browser — the app is not limited to the browsers installed here.

## Gatekeeper (important for a downloaded copy)

This build is **ad-hoc signed, not notarized** — it carries no Apple Developer
identity. A copy you downloaded is quarantined, and Gatekeeper will refuse it
("cannot be opened because the developer cannot be verified", or "damaged").
That is the signature, not the program. To run it:

- Right-click the app in Applications → **Open**, then confirm (once per
  machine); or
- clear the quarantine flag from a terminal:

      xattr -dr com.apple.quarantine /Applications/ChromeCacheView.app

---

# 2 · The command line — `ccv`

    ./ccv                          # = ccv profiles
    ./ccv profiles                 # browsers and profiles with a readable cache
    ./ccv list                     # list the entries in the first cache found
    ./ccv info <cache-name>        # every field of one entry, all headers
    ./ccv extract -d ./out         # write cached bodies to a directory
    ./ccv verify                   # recompute Chromium's stored checksums
    ./ccv serve                    # open the cache in a web browser
    ./ccv delete  … --yes          # remove entries          (writes)
    ./ccv edit    … -b body.js     # replace a body / headers (writes)

Every subcommand reads the local browser by default. Two options choose *where*
to read, and are common to all of them:

| option | meaning |
|---|---|
| `--folder <path>` | read this cache folder directly, instead of discovering one |
| `--browser <name>` | `chrome`, `edge`, `brave`, … or `all` |
| `--profile <name>` | profile directory name, or `all` (default: `all`) |

## Selecting entries

`list`, `extract`, `delete` and `edit` share one set of filters. Give several
and they combine (AND):

| option | selects |
|---|---|
| `--url <text>` | entries whose URL contains this text |
| `--type <text>` | entries whose content type contains this text |
| `--status <code>` | entries with this HTTP status code |
| `--min-size <n>` / `--max-size <n>` | body at least / at most this big — `512k`, `1m` |
| `--since <when>` / `--until <when>` | fetched after / before — `7d`, `24h`, ISO 8601 |
| `--limit <n>` | stop after this many |
| `--where "<expr>"` | an expression over any column, AND-ed with the flags above |

### `--where`, the query language

The flags cover one field each; `--where` composes conditions the flags cannot:

    ccv list --where "status >= 400 and size > 1m"
    ccv list --where "host like '*.cdn.com' or server ~ '^nginx'"
    ccv list --where "eTag is null and lastAccessed < now - 30d"

- Column names are the same everywhere (`ccv list --columns all` lists them).
- `like` is a case-insensitive glob; `~` is a regex; `is null` / `is not null`
  distinguishes "no such header" from "the header is empty".
- `and`, `or`, `not` and parentheses nest, up to 64 levels deep.

## Output — `list`

| option | meaning |
|---|---|
| `--format <fmt>` | one of the six below (default `table`; `jsonl` when piped) |
| `--columns <a,b,c>` | which columns to show; `all` for every one |
| `--sort <col>[:asc\|desc]` | order by a column, e.g. `size:desc` |
| `-o, --output <file>` | write to a file instead of stdout |

### Supported formats

`--format` takes one of:

| format | what it is |
|---|---|
| `table` | aligned columns for a terminal — the default when the output is a TTY |
| `jsonl` | **JSON**, one object per line ([JSON Lines](https://jsonlines.org)) — the default when piped; streams into `jq` without loading the whole cache into memory |
| `csv` | comma-separated, with a header row — for a spreadsheet |
| `tsv` | tab-separated, with a header row |
| `html` | a standalone HTML table |
| `xml` | one `<entry>` element per row |

There is **no `--json` flag and no `json` format** — the JSON output is `jsonl`
(one object per line). A 130,000-entry cache as a single `[ … ]` array would
have to be read whole before its first line; `jsonl` streams. When the output
is piped, `jsonl` is already the default, so `ccv list … | jq` just works.

    ccv list --type image --sort size:desc --limit 20
    ccv list --where "status = 200" --format jsonl | jq .url
    ccv list --where "status >= 200 and size > 1m" --format jsonl
    ccv list --format csv -o entries.csv

## Extract — `extract`

| option | meaning |
|---|---|
| `-d, --dest <dir>` | directory to write into (required) |
| `--layout <flat\|site\|path>` | flat / one dir per site / full URL path |
| `--name <url\|cache\|both>` | how to name each file |
| `--decompress` / `--no-decompress` | decode gzip/brotli/zstd, or keep raw (default: decode) |
| `--preserve-mtime` | set each file's mtime from `Last-Modified` |
| `--on-conflict <skip\|rename\|overwrite>` | when a name already exists |

    ccv extract -d ./out --type image --layout site

## Writing — `delete` and `edit`

Off by default and kept in their own subcommands. They refuse a cache the
browser is currently using, copy the original aside first, and re-read what
they wrote to check it. Reading never changes anything.

`delete` — the set is chosen, summarised, and confirmed:

| option | meaning |
|---|---|
| `--yes` | answer the confirmation prompt (required for non-interactive use) |
| `--dry-run` | print what would change and stop |
| `--backup-dir <dir>` | copy originals here before removing |

    ccv delete --where "host = 'ads.example.com'" --dry-run
    ccv delete --url tracking --yes

`edit` — body and headers change in one write:

| option | meaning |
|---|---|
| `-b, --body <file>` | file whose contents become the new body |
| `--set-header "<name: value>"` | set a response header, replacing any it has |
| `--remove-header <name>` | remove every occurrence of a header |
| `--dry-run`, `--backup-dir <dir>` | as above |

    ccv edit --url app.js -b patched.js
    ccv edit --url page.html --set-header "Cache-Control: no-store"

---

# 3 · The web page — `ccv serve`

    ./ccv serve

Starts a small web server and opens a browser at it. It is the same view as the
window — sidebar, chips, list, detail — for a machine that has no window
(Linux, Windows, a remote box over SSH).

| option | meaning |
|---|---|
| `--port <n>` | port to listen on; `0` asks the system for a free one |
| `--host <addr>` | address to bind; loopback unless `--anyone` is also given |
| `--allow-write` | allow deleting and editing entries through the page |
| `--backup-dir <dir>` | where the page copies originals before a write |
| `--no-open` | do not open a browser |
| `--folder <path>` | serve this cache folder as well as the ones found |

It binds **loopback only** and puts everything behind a one-time token in the
URL — a browsing history is not something to expose on a network. Serving on a
public address needs `--anyone` typed on purpose.

## Linux

Statically linked — no runtime to install, runs on any distribution including
Alpine (musl):

    chmod +x ccv
    ./ccv serve

Pick `linux-arm64` or `linux-x86_64` to match the machine.

## Windows

`ccv.exe` needs the Swift 6.3.3 runtime, which it does not carry. The
`README.txt` beside it has the one-line install and the
`CCV_WINDOWS_BUNDLE_RUNTIME=1` alternative that bundles the libraries.
