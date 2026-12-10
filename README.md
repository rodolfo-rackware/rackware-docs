# RackWare documents

Customer-facing guides for RackWare RMM, written in Markdown and versioned with git.
PDF and Word files are generated automatically, so the Markdown is the only source to edit.

## Documents

| Document | Source | Current version |
|---|---|---|
| RackWare RMM 7.7 – Getting Started Guide (deploy, migrate, DR) | [docs/getting-started/getting-started.md](docs/getting-started/getting-started.md) | 2.0 |

Copy-and-paste commands for the Getting Started Guide: [docs/getting-started/commands.txt](docs/getting-started/commands.txt)

## Repository layout

```
docs/<name>/<name>.md      the document (GitHub-flavored Markdown)
docs/<name>/images/        its screenshots
docs/<name>/CHANGELOG.md   what changed in each version
docs/<name>/commands.txt   optional plain-text commands, delivered as <name>-commands.txt
build/build.sh             builds output/<name>.pdf and .docx with pandoc + weasyprint
build/pdf.css              PDF look and feel
.github/workflows/         builds the files on GitHub and creates releases
```

## Editing

Edit the Markdown (for example with Claude Code), commit, and push. Boxes use GitHub alert syntax:

```markdown
> [!NOTE]
> Information only. No instructions.

> [!CAUTION]
> Start with the command, then give the risk (damage to data, licenses or services).
```

### Writing standard: ASD-STE100 (Simplified Technical English)

The Getting Started Guide (from version 2.0) is written in [ASD-STE100](https://www.asd-ste100.org/) Issue 9. Keep new text in STE:

- **Words:** use only approved dictionary words, in their approved meaning and part of speech, plus technical nouns (product names, UI labels, ICT terms) and technical verbs for computer actions (click, type, copy, paste, install, download, update, reboot, log in). Common replacements: ensure/verify/confirm → make sure; check (verb) → examine or make sure; perform → do; create → make; allow/enable/permit → let; need/require → must or necessary; should → must; may → can; choose → select; provide → give or supply; obtain → get; display (verb) → show; test (verb) → do a test.
- **Verbs:** imperative, simple present, simple past, simple future, and the past participle as an adjective. Active voice. No "-ing" verbs except in technical names.
- **Sentences:** procedural ≤ 20 words, one instruction each, condition first ("If X, do Y"). Descriptive ≤ 25 words, paragraphs ≤ 6 sentences. Text in bold, quotes, code or parentheses counts as one word. No semicolons, no contractions, no "e.g.", "i.e." or "etc.".
- **Notes and safety:** a NOTE gives information only, never an instruction. A CAUTION is for a risk of damage (data, license, service), a WARNING only for a risk of injury. Start them with the command, then give the risk. Put results and limits in the step itself, not in a note.
- **Terms:** use one term for one thing (source server, target VM, standby VM, web console, OCI Console).

## Building locally (WSL / Linux)

```bash
sudo apt install -y pandoc weasyprint     # once
bash build/build.sh                        # all documents
bash build/build.sh docs/getting-started   # one document
```

Files appear in `output/` (ignored by git).

## Publishing a version

1. Update the version in the document and add an entry to its `CHANGELOG.md`.
2. Commit and push.
3. Tag and push the tag – GitHub builds the files and creates a Release with the PDF and DOCX (and the commands file, if the document has one) attached:

```bash
git tag getting-started-v1.4 && git push origin getting-started-v1.4
```

If you changed a command in the document, update its `commands.txt` too – it is maintained by hand.

Every push to `main` also builds the files; download them from the workflow run (Actions → Build documents → Artifacts).
