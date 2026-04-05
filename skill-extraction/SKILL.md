---
name: skill-extraction
description: Run the 3 extraction prompts (Pareto, Dreyfus, Language Guide) on Processing summaries, using both Claude subagents AND NotebookLM, then merge the best of both into final reports. This is Etapa 3 of the Experts pipeline. Use when the user says "etapa 3", "extraction", "extrae knowledge", or after skill-libro completes.
allowed-tools: Agent, Read, Write, Glob, Bash(python3:*)
---

# Skill Extraction — Experts System (Etapa 3: Knowledge Extraction + Merge)

Corre los 3 prompts de extracción (Pareto, Dreyfus, Language Guide) en paralelo usando **dos fuentes** (Claude + NotebookLM), luego mergea los resultados en reportes finales.

## When to Use This Skill

Use when:
- Etapa 2 (skill-libro) completada — summaries Adler existen en [Expert Name]/Summaries/
- User says "etapa 3", "extraction", "extrae knowledge", "corre los 3 prompts"

## Prerequisites

- Summaries Adler en `[Expert Name]/Summaries/`
- NotebookLM Python package instalado (`notebooklm`)
- Auth de NotebookLM en `~/.notebooklm/storage_state.json`

## Pipeline (3 pasos)

### Paso 1: Correr ambas fuentes en paralelo

**Claude (3 subagentes en paralelo):**
Cada subagente lee TODOS los summaries en [Expert Name]/Summaries/ y genera un reporte:
- Subagente 1 → `reporte-pareto.md` (Prompt Pareto del Experto)
- Subagente 2 → `reporte-dreyfus.md` (Prompt Mental Models Dreyfus)
- Subagente 3 → `reporte-language-guide.md` (Prompt Field Language Guide)

**NotebookLM (script Python, secuencial):**
```python
# 1. Crear notebook y subir summaries
# 2. Correr los 3 prompts via ChatAPI
# 3. Guardar como reporte-*-notebooklm.md
```

Script de referencia:
```python
import asyncio
from notebooklm import NotebookLMClient
from notebooklm._notebooks import NotebooksAPI
from notebooklm._sources import SourcesAPI
from notebooklm._chat import ChatAPI
import os

async def main():
    client = await NotebookLMClient.from_storage()
    async with client:
        # Create notebook
        notebooks = NotebooksAPI(client._core)
        sources = SourcesAPI(client._core)
        chat = ChatAPI(client._core)

        nb = await notebooks.create(title="[Book Name]")

        # Upload all summaries
        for f in sorted(os.listdir(processing_dir)):
            if f.endswith('.md'):
                await sources.add_file(notebook_id=nb.id, file_path=os.path.join(processing_dir, f))

        # Run 3 prompts sequentially
        for name, question, output_file in prompts:
            result = await chat.ask(notebook_id=nb.id, question=question)
            with open(output_file, 'w') as f:
                f.write(frontmatter + result.answer)

asyncio.run(main())
```

### Paso 2: Comparar y Merge

Lanzar un subagente comparador que:
1. Lee los 6 reportes (3 Claude + 3 NotebookLM)
2. Identifica qué aporta cada uno
3. Genera reportes finales mergeados

**Regla de merge:**
- **Claude como base** (mayor profundidad, fidelidad, datos verificables)
- **Enriquecer con NotebookLM** en estos aspectos:
  - Arqueología del campo (evolución semántica) → Language Guide
  - Jerga insider y acrónimos únicos → Language Guide
  - Shibboleths de Nivel 4 → Language Guide
  - Cross-references sistemáticas (🔗) → Pareto
  - Modelos que NLM captura como categorías separadas → Dreyfus

### Paso 3: Guardar reportes finales

Los reportes finales mergeados se guardan como:
```
[Expert Name]/Extraction/
├── reporte-pareto.md              ← Claude (se mantiene, ya puede ser final)
├── reporte-pareto-notebooklm.md   ← NLM (referencia)
├── reporte-dreyfus.md             ← Claude (se mantiene, ya puede ser final)
├── reporte-dreyfus-notebooklm.md  ← NLM (referencia)
├── reporte-language-guide.md      ← MERGED (Claude base + NLM enrichments)
└── reporte-language-guide-notebooklm.md ← NLM (referencia)
```

Los archivos `-notebooklm.md` se conservan como referencia pero los reportes sin sufijo son los finales.

## Diagnóstico Claude vs NotebookLM

| Dimensión | Claude | NotebookLM |
|-----------|--------|------------|
| Profundidad | ✅ Mayor | Menor |
| Fidelidad a fuente | ✅ Citas a capítulos | Referencias genéricas |
| Cobertura | ✅ Más modelos/términos | Menos pero más compacto |
| Cross-references | Buenas | ✅ Más sistemáticas |
| Nivel 4 (experto) | Bueno | ✅ Arqueología semántica única |
| Jerga insider | Buena | ✅ Acrónimos y shorthand únicos |
| Accionabilidad | ✅ Pasos más concretos | Más abstractos |

**Resumen: Claude extrae y construye. NotebookLM organiza y comprime. Juntos producen el mejor resultado.**

## Prompts de Referencia

Los 3 prompts están definidos en el PRD.md del proyecto. Versiones cortas para subagentes:

### Pareto
"Identifica el 20% de prácticas que producen el 80% de resultados. 4 capas: Decisiones (5-7), Ejecución (5-7), Workflows (3-5), Meta-prácticas (2-3). Cada práctica: Nombre, Qué es, Por qué Pareto, Cómo se ve, Así se hace, Error inverso. Cierra con REGLA DE ORO."

### Dreyfus
"Destila modelos mentales en 5 niveles Dreyfus (3-7 por nivel). Cada modelo: Nombre, Descripción, Problema, Cómo funciona, Cuándo aplicar, Cuándo falla, Ejemplo. Modelos implícitos con 🔍. Cierra con MAPA DE EVOLUCIÓN."

### Language Guide
"Guía de idioma en 4 niveles: Supervivencia (15-20 términos, falsos amigos, frases), Conversacional (20-25 términos, collocations, gramática), Profesional (15-20 técnicos, jerga, debates), Nativo (shibboleths, modelos implícitos, arqueología)."

## After Running

Esto completa **Etapa 3**. Next step:
- **Etapa 4**: Atomización — descomponer reportes en archivos individuales en el Experto (Language/, Mental Models/, Workflows/)

## Performance

- Claude: 3 subagentes paralelos, ~5-7 min
- NotebookLM: 3 prompts secuenciales, ~3-5 min
- Merge: 1 subagente, ~2-3 min
- Total: ~10-15 min
