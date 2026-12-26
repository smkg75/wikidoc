# 📚 wikidoc

Sort your documents into a corpus you can actually query.

wikidoc files your documents, sorts them by what they contain, and writes down
what each one is. Once that's done, you stop digging through folders, you ask.

## 🔍 What people use it for

- 🧾 **Answering a tax claim.** The tax office says a payment was never credited — pull the transfer proof, the return it belongs to, and the dates, in one question.
- 📊 **Feeding the accountant.** Every document for one company and one fiscal year, already in the right folder, before they have to ask twice.
- 🏠 **Property paperwork.** Rent receipts, charge statements, insurance, management reports — see what exists and what's missing.
- 📮 **Forwarding receipts.** Supplier invoices found and sent to your accounting inbox without opening a folder.
- 🧠 **Giving an assistant real context.** An LLM that knows which company existed when, who you worked with, and what you decided — because it's all written down.

## 📥 Install

```bash
git clone https://github.com/smkg75/wikidoc
claude plugin marketplace add ./wikidoc
claude plugin install wikidoc@wikidoc
```

## 🧭 Commands

| Command | What it does |
|---|---|
| `/wikidoc:setup` | once per machine: config from your own documents, the wiki anchored, the inboxes swept |
| `/wikidoc:tri` | one filing pass: collect, read, route, decide, apply, learn |
| `/wikidoc:quick-tri` | the quick pass: `tri` sized on the inboxes alone, Desktop and Downloads first |
| `/wikidoc:wiki` | answers from the wiki, finds a document, writes a fact down — fires on its own |
| `/wikidoc:tidy` | the regular clean of the wiki, done alone: what is false goes, what is costly to read is made cheaper, in git commits you can read and revert, and the questions it could not settle |
| `/wikidoc:help` | the flow, and where your workspace stands |

## 🚀 First run

No config yet? `/wikidoc:setup` does it:

1. Checks what your machine can do.
2. Reads a sample of your documents: company IDs, dates, who keeps sending you things.
3. Asks you only what it couldn't work out on its own: *"this company ID shows up in 47 files — whose is it?"*
4. Writes your config, in plain YAML you can read and edit.
5. Dry run: shows what it would move, moves nothing.

About ten minutes, once.

## ⚙️ How a pass works

Text gets extracted from your files first. Then a router sorts each document
into one of three lanes:

- **route** — a rule recognised it. The agent double-checks and files it.
- **propose** — sensitive, or unclear. The agent opens the file before doing anything.
- **residual** — a scan, or genuinely ambiguous. Vision agents read it properly.

Rules live in your `config.yaml`. After each pass the agent suggests new ones
from what it just learned, and you decide whether to keep them — so the same
kind of document doesn't need thinking about twice.

## 📦 What goes where

| Place | Holds |
|---|---|
| **the plugin** | the commands and the scripts — the same for everyone |
| **your workspace** | `config.yaml` · `memory.jsonl` · `logs/` · `wiki/` — yours, in plain text, versioned in a local git repository that never leaves your machine |

The workspace is where your setup, your history and everything the agent learned
about your documents lives. Copy it to another machine and you keep all of it.
It is yours to extend — your own notes, reports and scripts live happily beside
the tool's files, and each install grows the wiki its owner needs.

## 🛟 Safety

- Files are sorted by what's inside them, not by their name.
- Nothing is ever deleted — things go to the bin, and you can put them back.
- Nothing goes to the bin at all until your config says what's protected.
- Sensitive documents are never proposed for deletion.
- Every move is checked afterwards.
- The agent reads a file before touching it.
- The first pass is a dry run.

Rules are optional. A config that says only where your documents live is a
working install — every file goes to the careful lane and the agent reads it.
You add a rule when you've decided the same thing twice, not before.

## 🛠️ Development

Interfaces and incident memory live in [`CONTRACTS.md`](CONTRACTS.md);
why the plugin is shaped this way in [`DECISIONS.md`](DECISIONS.md); deferred
work in [`BACKLOG.md`](BACKLOG.md). At runtime the plugin loads only `skills/`,
`config.example.yaml` and `scripts/`. After cloning, enable the version hook:
`git config core.hooksPath .githooks`.

## 💸 Token costs

The scripts are free — they are Python. Hundreds of files get walked, hashed and
extracted without ever entering the conversation. What costs is what an agent has
to read itself.

Cheapest to dearest: `collect` · `route` · `apply` and memory queries (nothing) →
**route** lane, where a rule matched and the agent only confirms → **propose**,
where it opens the file → **residual**, where it reads to find out → **vision**,
page images, and one scan can outweigh all the rest.

So keep files out of vision. Install `pypdf` and `pypdfium2` and every PDF with a
text layer extracts for free; give scans a pass of their own; promote rules, since
each one moves a class of document from *residual* to *route* for good. Nothing is
ever read twice — `memory.jsonl` skips on the hash.

Two habits: **one pass per context window, freshly started**, because a pass
carries your config, the ledger and every decision along the way. And **one pass
per five-hour window** if you are working alongside it — subscriptions meter usage
in rolling windows. Leftovers wait in `wiki/state.md`.

## 💻 Platforms

macOS, Windows and Linux. Needs Python 3.9+ and PyYAML.

Three more packages are optional and worth having: `pypdf` and `pypdfium2` read
PDFs, `send2trash` uses the real bin. Without them PDFs go to the careful lane
and removals land in a folder inside your workspace — slower, never destructive.

On macOS it also writes Finder comments and tags, so Spotlight finds a document
by what it says rather than what it's called. On Windows and Linux, search goes
through the memory instead (`memory.py find <text>`).
