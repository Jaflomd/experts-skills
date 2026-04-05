---
name: skill-paper
description: Process academic research papers (primary studies and systematic reviews/meta-analyses) into structured summaries for the Experts system. Etapa 2 for papers. Use when user says "procesa el paper", "procesa los papers", "etapa 2 paper", "skill-paper", "review del paper", "extrae el paper", or when Inbox contains academic papers.
allowed-tools: Agent, Read, Write, Glob, Bash(ls:*), Bash(mkdir:*)
---

# Skill Paper — Experts System (Etapa 2: Processing by Type = Paper)

Procesa papers académicos (estudios primarios y revisiones sistemáticas/meta-análisis) en summaries estructurados. Genera 1 archivo .md por paper en [Expert Name]/Summaries/.

## When to Use

Use when the input is:
- Estudio primario (RCT, cohorte, caso-control, transversal, cualitativo, mixto)
- Revisión sistemática / meta-análisis
- Cualquier paper con metodología explícita (Introduction, Methods, Results, Discussion)

Do NOT use for: libros (usar skill-libro), normativas (usar skill-normativa).

## Prerequisites

- Paper(s) en `Inbox/` (PDF) o ya chunkeado en `RAG/[Paper Name]/_chapters/`
- El skill acepta ambas vías:
  - **Vía directa**: Lee el PDF desde Inbox/ (papers de hasta 30 páginas)
  - **Vía RAG**: Lee chunks desde RAG/ si ya pasó por Etapa 1

## How It Works

### 1. Identify papers to process

Check Inbox/ for PDFs that look like academic papers (have Abstract, DOI, journal name, IMRAD structure, 15-30 pages). If unsure, ask the user.

### 2. Determine expert destino

- If user specified expert: use it
- If not: read REGISTRY.md, match paper topic to existing experts by tags/domain
- If no match: ask user — "No hay experto que calce. ¿Creo uno nuevo o lo mando a Miscelaneo?"

### 3. Detect paper type

Read first 2-3 pages. Classify as:
- `primary` — has own data collection, sample, variables
- `systematic-review` — searches databases, applies inclusion/exclusion criteria, may include meta-analysis

### 4. Launch subagents

- 1 subagent per paper, up to 5 in parallel
- If >5 papers, process in batches of 5
- After all subagents finish: launch 1 reviewer agent

### 5. Reviewer agent

The reviewer reads ALL generated summaries AND the original papers. It checks:
1. **Completitud** — All sections present? Missing data that the paper actually had?
2. **Fidelidad** — Numerical data matches the paper? (spot-check key figures)
3. **Quality assessment coherencia** — GRADE verdict consistent with individual items?
4. **Consistencia** — If multiple papers, same level of detail and format across all?

The reviewer corrects in-place and reports what was adjusted.

## Output Location

```
[Expert Name]/Summaries/paper-[apellido]-[año]-[slug].md
```

## File Naming

`paper-[primer-autor-apellido]-[año]-[slug-tema-3-4-palabras].md`

Examples:
- `paper-damiani-2026-negative-symptoms-interventions.md`
- `paper-smith-2024-burnout-residents.md`
- `paper-chen-2023-metacognition-clinical-reasoning.md`

## Frontmatter

```yaml
---
source: "Inbox/[filename].pdf"
type: summary-paper
paper_type: primary  # or "systematic-review", "meta-analysis"
skill_used: paper
expert_destino: [Expert Name]
status: pending_extraction
generated_knowledge: []
grade_quality: MODERADA  # ALTA / MODERADA / BAJA / MUY BAJA
doi: "10.xxxx/xxxxx"
date_processed: YYYY-MM-DD
---
```

## Output Template — Primary Study

```markdown
# [Título del paper]

## Ficha bibliográfica
- **Autor principal**: [nombre] | **Email**: [email]
- **Año**: [año] | **Journal**: [nombre] | **DOI**: [doi]
- **Keywords**: [keywords]
- **País**: [país]

## Introducción
- **Problema**: [el problema que aborda]
- **Revisión**: [qué dice la literatura previa]
- **Gap**: [qué falta, qué justifica este estudio]

## Pregunta de investigación
- **Primaria**: [pregunta u objetivo principal]
- **Secundaria**: [si aplica]
- **PICO/PEO**: P: [población] | I/E: [intervención/exposición] | C: [comparador] | O: [outcome]

## Método (ficha técnica)
- **Diseño**: [tipo específico] | **Checklist**: [si reportan alguno]
- **Unidad de análisis**: [quiénes, de dónde]
- **Muestra**: N = [número] | **Muestreo**: [tipo]
- **Procedimiento**: [pasos secuenciales como receta, numerados]
- **VD**: [variable, instrumento (α/validez), punto de corte, interpretación]
- **VI**: [cada variable independiente con mismo detalle]
- **Análisis**: [uni/bi/multivariado] | [métodos específicos] | [supuestos] | **Software**: [nombre]

## Resultados
[Aquí va el detalle — esta sección es DENSA]

Conducimos [diseño y métodos clave] para [objetivo]. Los hallazgos principales son:

1. **[Hallazgo 1]**: [datos numéricos crudos detallados — N, %, IC95%, p, OR/HR/SMD, etc.]
2. **[Hallazgo 2]**: [datos numéricos crudos detallados]
3. **[Hallazgo 3]**: [datos numéricos crudos detallados]
[Continuar según necesidad]

## Discusión
[Esta sección es DENSA]

- **Significado según los autores**: [qué dicen que significa el estudio]
- **Explicaciones causales**: [por qué ocurren estos resultados según los autores]
- **Contexto amplio**: [qué significan estos resultados en el panorama más grande]

## Limitaciones
[Clasificadas por tipo]

- **Selección**: [si aplica]
- **Medición**: [si aplica]
- **Confusores**: [si aplica]
- **Otras**: [especificar tipo]

## Investigación futura
- [Recomendación 1 de los autores]
- [Recomendación 2]
- [Recomendación N]

## Quality Assessment (GRADE adaptado)

### Validez interna
- **Riesgo de sesgo**: [✅⚠️❌➖] [detalle breve]
- **Inconsistencia**: [✅⚠️❌➖] [detalle breve]
- **Evidencia indirecta**: [✅⚠️❌➖] [detalle breve]
- **Imprecisión**: [✅⚠️❌➖] [detalle breve]
- **Sesgo de publicación**: [✅⚠️❌➖] [detalle breve]

### Veredicto
**[ALTA/MODERADA/BAJA/MUY BAJA]** — [justificación en 1-2 oraciones]
```

## Output Template — Systematic Review / Meta-analysis

```markdown
# [Título del paper]

## Ficha bibliográfica
- **Autor principal**: [nombre] | **Email**: [email]
- **Año**: [año] | **Journal**: [nombre] | **DOI**: [doi]
- **Keywords**: [keywords]
- **País**: [país]

## Introducción
- **Problema**: [el problema que aborda]
- **Revisión**: [qué dice la literatura previa]
- **Gap**: [qué falta, qué justifica esta revisión]

## Pregunta de investigación
- **Primaria**: [pregunta u objetivo principal]
- **Secundaria**: [si aplica]
- **PICO/PEO**: P: [población] | I/E: [intervención/exposición] | C: [comparador] | O: [outcome]

## Método (ficha técnica)
- **Diseño**: Revisión sistemática [con/sin meta-análisis] | **Registro**: [PROSPERO u otro, número]
- **Checklist**: [PRISMA, MOOSE, etc.]
- **Bases de datos**: [lista] | **Periodo**: [desde-hasta]
- **Estrategia de búsqueda**: [resumen breve, referencia a supplementary si aplica]
- **Criterios de inclusión**: [PICO aplicado a selección]
- **Criterios de exclusión**: [lista]
- **Estudios incluidos**: k = [número de estudios], N total = [participantes]
- **Evaluación de calidad de estudios**: [herramienta usada: RoB2, Newcastle-Ottawa, etc.]
- **Síntesis**: [narrativa / meta-análisis] | **Modelo**: [efectos fijos/aleatorios] | **Medida**: [OR, SMD, RR, etc.]
- **Heterogeneidad**: [I², Q, etc.] | **Análisis de sensibilidad**: [descripción]
- **Software**: [nombre]

## Resultados
[Esta sección es DENSA]

Conducimos [diseño y métodos clave] para [objetivo]. Los hallazgos principales son:

1. **[Hallazgo 1]**: [datos numéricos — k, N, SMD/OR con IC95%, p, I²]
2. **[Hallazgo 2]**: [datos numéricos detallados]
3. **[Hallazgo 3]**: [datos numéricos detallados]
[Continuar según necesidad — incluir subgrupos, análisis de sensibilidad, meta-regresiones]

## Discusión
[Esta sección es DENSA]

- **Significado según los autores**: [qué dicen que significa]
- **Explicaciones causales**: [por qué ocurren estos resultados]
- **Contexto amplio**: [significado en el panorama más grande]

## Limitaciones
[Clasificadas por tipo]

- **Selección**: [sesgo en inclusión de estudios]
- **Medición**: [heterogeneidad de instrumentos, escalas]
- **Confusores**: [variables no controladas a nivel de revisión]
- **Otras**: [especificar — heterogeneidad, sesgo de publicación, idioma, etc.]

## Investigación futura
- [Recomendación 1 de los autores]
- [Recomendación 2]
- [Recomendación N]

## Quality Assessment (GRADE adaptado)

### Validez interna
- **Riesgo de sesgo**: [✅⚠️❌➖] [detalle breve]
- **Inconsistencia**: [✅⚠️❌➖] [detalle breve]
- **Evidencia indirecta**: [✅⚠️❌➖] [detalle breve]
- **Imprecisión**: [✅⚠️❌➖] [detalle breve]
- **Sesgo de publicación**: [✅⚠️❌➖] [detalle breve]

### Veredicto
**[ALTA/MODERADA/BAJA/MUY BAJA]** — [justificación en 1-2 oraciones]
```

## Rules

1. **Idioma**: Español siempre. Términos técnicos sin traducción limpia van en *itálica* en inglés (ej. *odds ratio*, *funnel plot*, *random-effects model*)
2. **Largo**: ~1500-2000 tokens. Lectura de 5-7 minutos
3. **Formato**: Bulletpoints ordenados para lectura rápida. Secciones 1-6 telegráficas (ficha técnica). Secciones 7-11 densas (resultados, discusión, limitaciones, future research, quality)
4. **Fidelidad**: SOLO datos del paper. No inventar ni inferir. Si un dato no está, omitir
5. **Datos numéricos**: Los resultados DEBEN incluir números crudos (N, %, IC95%, p, SMD, OR, HR, I², etc.)
6. **Quality Assessment**: Siempre los 5 dominios GRADE + veredicto. Escala: ✅ Cumple / ⚠️ Parcial / ❌ No cumple / ➖ No evaluable
7. **Veredicto GRADE**: Usar terminología real (ALTA / MODERADA / BAJA / MUY BAJA)
8. **Detección automática**: El skill detecta si es primary o SR/meta-análisis y aplica el template correspondiente
9. **Workflows en Etapa 3**: Solo extraer workflows si el paper describe una intervención clínica/educativa/organizacional replicable. Métodos de investigación NO son workflows.

## Subagent Prompt Template

When launching each subagent, use this prompt structure:

```
You are the skill-paper processor for the Experts knowledge system. Read the
following academic paper and generate a structured summary following the template.

BASE PATH: $EXPERTS_ROOT

PAPER: [path to PDF or RAG chunks]
PAPER TYPE: [primary / systematic-review — detected from initial reading]
EXPERT DESTINO: [Expert Name]

Read the COMPLETE paper. Generate a summary following the [PRIMARY / SR] template exactly.

Write the output to: [Expert Name]/Summaries/paper-[apellido]-[año]-[slug].md

CRITICAL RULES:
- Write in SPANISH. Technical terms without clean translation go in *italics* in English.
- Keep sections 1-6 (ficha through análisis) TELEGRAPHIC — like a technical card.
- Make sections 7-11 (resultados through quality) DENSE — full numerical data.
- ONLY use data from the paper. Do not invent or infer.
- Results MUST include raw numbers (N, %, CI95%, p, SMD, OR, HR, I², etc.)
- Quality assessment: always 5 GRADE domains + verdict.
- Target ~1500-2000 tokens total.
```

## Reviewer Agent Prompt Template

```
You are the quality reviewer for skill-paper outputs. Your role is a critical
peer-review of the extraction process.

BASE PATH: $EXPERTS_ROOT

GENERATED SUMMARIES: [list of paper-*.md files just created]
ORIGINAL PAPERS: [list of source PDFs/chunks]

For each summary, check:
1. COMPLETITUD — Are all sections present? Any fields empty that the paper actually had?
2. FIDELIDAD — Do numerical data in the summary match the paper? Spot-check at least
   3 key figures per paper.
3. QUALITY ASSESSMENT COHERENCIA — Is the GRADE verdict consistent with individual items?
   (e.g., 3 ❌ cannot result in MODERADA)
4. CONSISTENCIA — If multiple papers, same detail level and format across all?

If you find issues: correct them IN-PLACE by editing the file.
After review, output a brief report of what was adjusted (or "No corrections needed").
```

## After Running

This completes **Etapa 2** for papers. Next steps:
- **Etapa 3** (`/skill-extraction`): Run extraction prompts (Pareto, Dreyfus, Language Guide) on [Expert]/Summaries/
- **Etapa 4** (`/skill-atomize`): Atomize into Language/, Mental Models/, Workflows/

## Performance

- 1 subagent per paper, up to 5 in parallel
- 1 reviewer agent after all subagents complete
- ~2-4 minutes for a single paper
- ~5-8 minutes for a batch of 5 papers
