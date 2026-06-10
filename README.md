# LLM Wiki

A personal knowledge base maintained by [Claude Code](https://claude.com/claude-code), based on [Andrej Karpathy's LLM Wiki pattern](https://gist.github.com/karpathy).

Instead of RAG at query time, the LLM pre-digests your sources into a structured, interlinked markdown wiki at ingest time. You curate sources and ask questions; Claude maintains the wiki. Works great up to ~100 sources — needs more architecture beyond that.

## How it works

Three operations, all defined in [CLAUDE.md](CLAUDE.md):

- **Ingest** — drop a source document into `raw/`, ask Claude to ingest it. Claude discusses takeaways with you, then writes a summary page plus concept pages, all interlinked with `[[wiki-links]]`.
- **Query** — ask a question. Claude reads the index, synthesizes an answer from wiki pages with citations, and offers to file valuable answers back into the wiki so knowledge compounds.
- **Lint** — ask Claude to audit the wiki for contradictions, orphan pages, missing concept pages, and outdated claims.

## Structure

```
raw/          -- source documents (immutable -- never modified)
wiki/         -- markdown pages maintained by Claude
wiki/index.md -- table of contents for the entire wiki
wiki/log.md   -- append-only record of all operations
CLAUDE.md     -- the schema: workflows, page format, citation rules
```

## Getting started

1. Clone this repo (it also works as an [Obsidian](https://obsidian.md) vault — wiki-links and the graph view light up automatically).
2. Open the folder in Claude Code.
3. Drop a PDF, article, or notes file into `raw/`.
4. Ask Claude: *"Ingest the new source in raw/."*
5. Ask it questions. Lint occasionally.

The wiki grows one source at a time. Every claim cites its source file, contradictions between sources are flagged explicitly, and `wiki/log.md` keeps an auditable record of every change.
