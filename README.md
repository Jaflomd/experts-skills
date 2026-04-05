# Experts Skills for Claude Code

A collection of 12 skills (prompt-driven automations) for [Claude Code](https://claude.com/claude-code) that power the **Experts** personal knowledge management system.

Experts is a RAG-based system that processes books, academic papers, and normative documents into a structured, queryable knowledge base organized by domain experts.

## What are these?

Each skill is a `.claude/skills/` SKILL.md file that teaches Claude Code how to execute a specific stage of the knowledge pipeline — from PDF ingestion to atomic knowledge extraction.

## The Pipeline

```
Etapa 0  skill-research      Search academic literature (PubMed, Semantic Scholar, OpenAlex, arXiv, bioRxiv, CORE, Unpaywall, CrossRef, Europe PMC)
Etapa 1  pdf-to-rag           Convert PDFs into RAG-ready markdown chunks
Etapa 2  skill-libro           Process book chapters → Adler-style analytical summaries
         skill-paper           Process academic papers → structured summaries (primary studies & systematic reviews)
         skill-normativa       Process policy/normative documents → structured summaries
Etapa 3  skill-extraction      Extract knowledge (Pareto concepts, Dreyfus skill levels, Language Guide)
Etapa 4  skill-atomize         Decompose extraction reports into individual files (Language/, Mental Models/, Workflows/)
         skill-post-processing Housekeeping: archive inputs, update registry, verify completeness
Wiki     skill-wiki-build      Generate wiki articles from all expert knowledge
         skill-wiki-lint       Health check: find orphans, missing entries, potential integrators
Q&A      skill-ask             Query the knowledge base (multi-expert perspective, retrieval, learning modes)
Loop     skill-file-back       Capture new knowledge from conversations back into the system
```

## Setup

### 1. Set your project root

These skills reference `$EXPERTS_ROOT` for file paths. Set it to wherever your Experts project lives:

```bash
# In your shell profile (~/.zshrc, ~/.bashrc, etc.)
export EXPERTS_ROOT="/path/to/your/experts/project"
```

### 2. Install skills

Copy the skill folders into your project's `.claude/skills/` directory:

```bash
mkdir -p "$EXPERTS_ROOT/.claude/skills"
cp -R */ "$EXPERTS_ROOT/.claude/skills/"
```

### 3. API keys (for skill-research)

`skill-research` searches 9 academic APIs. Create a `.env` file at your project root:

```bash
# $EXPERTS_ROOT/.env
PUBMED_API_KEY=your_key_here
SEMANTIC_SCHOLAR_API_KEY=your_key_here
OPENALEX_API_KEY=your_key_here
CORE_API_KEY=your_key_here
RESEARCH_EMAIL=your_email_here    # for Unpaywall and CrossRef
```

arXiv, bioRxiv, and Europe PMC are open APIs (no key needed).

### 4. Python dependencies (for pdf-to-rag)

```bash
pip install pymupdf tiktoken
```

## How to use

Once installed, invoke skills from Claude Code:

- `/pdf-to-rag` — chunk a PDF
- `/skill-libro` — process a book
- `/skill-paper` — process academic papers
- `/skill-research` — search literature
- `/skill-ask` — query your knowledge base
- ...and so on

Claude Code auto-detects when to use each skill based on your request.

## Design principles

- **Spanish-first**: All outputs in Spanish (technical terms in English italics)
- **Traceable**: Every piece of knowledge links back to its source
- **Parallel**: Heavy stages launch multiple subagents for speed
- **Honest**: Quality assessments use GRADE framework; gaps are reported, not hidden
- **Atomic**: Knowledge is broken into individual, retrievable files

## License

MIT
