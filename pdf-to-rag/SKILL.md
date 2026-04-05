---
name: pdf-to-rag
description: Convert PDF files (books, papers, courses) into RAG-ready markdown chunks with frontmatter. Use this skill when the user uploads a PDF to the Experts Inbox, asks to chunk/process a PDF, or says "procesa este PDF" or "chunkea esto". This is Stage 1 of the Experts pipeline.
allowed-tools: Bash(python3:*), Read, Write, Glob
---

# PDF to RAG Chunker — Experts System (Etapa 1)

Convierte PDFs en chunks de markdown listos para RAG, con frontmatter estandarizado, detección automática de capítulos, y tags.

## When to Use This Skill

Use when:
- User uploads a PDF to `Inbox/` and wants to process it
- User says "procesa", "chunkea", "convierte a RAG", "etapa 1"
- A new PDF appears in the Inbox that needs chunking
- User invokes `/pdf-to-rag`

## How to Run

```bash
cd "$EXPERTS_ROOT"
python3 scripts/pdf_to_rag.py "Inbox/[filename].pdf" -o "RAG/[Book or Source Name]"
```

### Parameters

| Flag | Default | Description |
|------|---------|-------------|
| `--output` / `-o` | Auto-generated | Output directory in RAG/ |
| `--target-tokens` | 1000 | Target chunk size in tokens |
| `--min-tokens` | 400 | Minimum chunk size |
| `--max-tokens` | 1500 | Maximum chunk size |

### Examples

```bash
# Book
python3 scripts/pdf_to_rag.py "Inbox/Mi-Libro.pdf" -o "RAG/Mi Libro"

# Paper (smaller chunks)
python3 scripts/pdf_to_rag.py "Inbox/paper.pdf" -o "RAG/Paper - Titulo" --target-tokens 800

# Course module
python3 scripts/pdf_to_rag.py "Inbox/Curso-X/modulo-1.pdf" -o "RAG/Curso X"
```

## What It Does

1. **Extracts text** from PDF using pymupdf (fitz)
2. **Detects chapters/sections** by font size (headings) + regex patterns
3. **Chunks** text into 500-1500 token pieces with 10% overlap, respecting paragraph boundaries
4. **Generates frontmatter** for each chunk: source, chapter, page, tokens, auto-tags
5. **Writes .md chunk files** to the specified RAG/ subdirectory
6. **Writes consolidated chapter files** to `RAG/[Book Name]/_chapters/` — one .md per chapter with the full text, ready for skill-libro (Etapa 2)

## Output Structure

```
RAG/[Book Name]/
├── chapter-slug-chunk-01.md      ← individual chunks (for RAG retrieval)
├── chapter-slug-chunk-02.md
├── ...
└── _chapters/                    ← consolidated chapters (for skill-libro)
    ├── 01-front-matter.md
    ├── 02-chapter-title.md
    └── ...
```

## Chunk File Format

Each chunk file has this structure:

```yaml
---
source: "Inbox/filename.pdf"
chunk: 18 of 382
chapter: "Chapter Title"
chapter_chunk: 1 of 19
start_page: 40
tokens: ~957
tags: ['china', 'economia', 'desarrollo']
date_processed: 2026-04-03
---

[chunk content here]
```

## Chapter File Format

Each consolidated chapter file in `_chapters/` has this structure:

```yaml
---
source: "Inbox/filename.pdf"
chapter_number: 6
chapter_title: "Opportunities and Challenges"
start_page: 40
tokens: ~12000
tags: ['china', 'economia', 'desarrollo']
date_processed: 2026-04-03
---

[full chapter text here — used by skill-libro for Etapa 2]
```

## Performance

- ~2-5 seconds for a 400-page book
- ~382 chunks + ~24 chapter files for a typical academic book
- Dependencies: pymupdf (fitz), tiktoken (both pre-installed)

## After Running

This completes **Etapa 1** of the Experts pipeline. Next steps:
- **Etapa 2**: Process chunks with type-specific skill (paper, libro, normativa, review)
- **Etapa 3**: Run extraction prompts (Pareto, Dreyfus, Language Guide)
- **Etapa 4**: Atomize into individual expert files

## Script Location

`$EXPERTS_ROOT/scripts/pdf_to_rag.py`
