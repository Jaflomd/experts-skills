---
name: skill-libro
description: Process book chapters into Adler-style analytical summaries (Etapa 2 of Experts pipeline). Use when the user has RAG chunks from a book and wants to generate chapter summaries, or says "procesa el libro", "etapa 2", "skill-libro", or "summaries Adler".
allowed-tools: Agent, Read, Write, Glob, Bash(python3:*)
---

# Skill Libro — Experts System (Etapa 2: Processing by Type)

Procesa capítulos de libros en summaries analíticos estilo Mortimer Adler. Genera un .md por capítulo en [Expert Name]/Summaries/.

## When to Use This Skill

Use when:
- RAG chunks already exist in `RAG/[Book Name]/` (Etapa 1 completada)
- User says "procesa el libro", "etapa 2", "summaries", "skill-libro"
- User invokes `/skill-libro`

## Prerequisites

- Etapa 1 (pdf-to-rag) debe estar completada
- Los chapter files consolidados deben existir en `RAG/[Book Name]/_chapters/`

## How It Works

### 1. Identify chapter files
```bash
ls "RAG/[Book Name]/_chapters/"
```

### 2. Launch 5 subagents in parallel
Distribute chapters evenly across 5 subagents. Each subagent:
- Reads the consolidated chapter .md files assigned to it
- Generates one Adler summary per chapter
- Writes to `[Expert Name]/Summaries/`

### 3. Subagent distribution example (24 chapters)
| Agente | Capítulos |
|--------|-----------|
| 1 | Prefacios + Cap 1-3 |
| 2 | Cap 4-8 |
| 3 | Cap 9-13 |
| 4 | Cap 14-15 |
| 5 | Apéndices |

## Output Template

Each subagent generates files following this EXACT structure:

### Frontmatter
```yaml
---
source: "RAG/[Book Name]"
chapter: [number]
chapter_title: "[title]"
skill_used: libro
expert_destino: [Expert Name]
status: pending_extraction
generated_knowledge: []
date_processed: YYYY-MM-DD
---
```

### Body (in SPANISH, ~500 tokens, readable in 1-3 minutes)

```markdown
# Cap N: [Title]

## En un párrafo
[Síntesis densa: qué argumenta el capítulo, por qué, y qué concluye]

## Ideas clave
1. **[Idea]**: [explicación concisa]
2. **[Idea]**: [explicación concisa]
(3-6 ideas máximo)

## Estructura narrativa
1. **[Sección]** → [rol en el argumento] (contexto/datos/argumento/matiz)
2. **[Sección]** → ...

## Evaluación crítica
- **Sólido**: [argumentos más fuertes y por qué]
- **Débil**: [gaps, supuestos no examinados]
- **Abierto**: [preguntas sin responder]

## So What?
- [Implicaciones si el autor tiene razón]
- [Conexiones con otros capítulos]
- [Aplicabilidad fuera del libro]

## Datos clave
- [Cifras, estadísticas, fechas clave]
```

## Rules

1. **Idioma**: Siempre español
2. **Largo**: Corto, lectura rápida (1-3 minutos, ~500 tokens por capítulo)
3. **Tono**: Neutro-académico, sin voz personal
4. **Secciones**: Siempre las 6 secciones, incluso en capítulos cortos
5. **Prefacios**: Se procesan igual que capítulos
6. **Apéndices**: Se pueden omitir si son muy breves, pero si se procesan usan el mismo template
7. **Consistencia**: Todas las secciones siempre presentes para que el retrieval funcione uniformemente
8. **Framework**: Basado en las 4 preguntas de Mortimer Adler (How to Read a Book):
   - Q1: ¿De qué trata como un todo? → "En un párrafo"
   - Q2: ¿Qué se dice en detalle y cómo? → "Ideas clave" + "Estructura narrativa"
   - Q3: ¿Es verdad? → "Evaluación crítica"
   - Q4: ¿Y qué? → "So What?"

## File Naming

- Capítulos: `cap-NN-[slug].md` (ej: `cap-01-opportunities-challenges.md`)
- Prefacios: `prefacio-2ed.md`, `prefacio-1ed.md`
- Apéndices: `appendix-NN-[slug].md`

## Subagent Prompt Template

When launching each subagent, use this prompt structure:

```
You are the skill-libro processor. Read the following chapter files
and generate ONE Adler-style analytical summary per chapter.
Write each summary as a .md file in [Expert Name]/Summaries/.

BASE PATH: $EXPERTS_ROOT

READ these chapter files from RAG/[Book Name]/_chapters/:
[list of files]

For EACH chapter, generate a summary following the template above.
Write in SPANISH. Keep SHORT (1-3 min read, ~500 tokens).
Neutral-academic tone.
```

## After Running

This completes **Etapa 2** of the Experts pipeline. Next step:
- **Etapa 3** (`/skill-extraction`): Run extraction prompts (Pareto, Dreyfus, Language Guide) using both Claude subagents AND NotebookLM in parallel, then merge into final reports. Claude is base (depth + fidelity), NotebookLM enriches (archaeology, insider jargon, shibboleths).
- **Etapa 4**: Atomize merged reports into individual expert files (Language/, Mental Models/, Workflows/)

## Performance

- 5 subagents in parallel
- ~2-5 minutes for a 15-chapter book
- Each subagent reads consolidated chapter files (not individual chunks)
