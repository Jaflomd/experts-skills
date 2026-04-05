---
name: skill-atomize
description: Atomize the 3 extraction reports (Pareto, Dreyfus, Language Guide) into individual .md files in the expert's Language/, Mental Models/, and Workflows/ folders. This is Etapa 4 of the Experts pipeline. Use when user says "etapa 4", "atomiza", "crea los archivos individuales", or after skill-extraction completes.
allowed-tools: Agent, Read, Write, Edit, Glob, Bash(ls:*,wc:*)
---

# Skill Atomize — Experts System (Etapa 4: Atomización)

Descompone los 3 reportes de extracción en archivos individuales dentro del experto destino. Luego ejecuta automáticamente el hook post-processing.

## When to Use

- Después de Etapa 3 (skill-extraction) completada
- User says "etapa 4", "atomiza", "crea archivos individuales"

## Prerequisites

- 3 reportes finales en [Expert Name]/Extraction/:
  - `reporte-pareto.md`
  - `reporte-dreyfus.md`
  - `reporte-language-guide.md`
- Experto destino ya creado con carpetas Language/, Mental Models/, Workflows/
- Usuario aprobó el experto destino

## How It Works

### Lanzar 3 subagentes en paralelo:

| Subagente | Lee | Genera | Destino |
|-----------|-----|--------|---------|
| Atomizer-Language | `reporte-language-guide.md` | 15-25 archivos de términos | `[Expert]/Language/` |
| Atomizer-Models | `reporte-dreyfus.md` | 15-20 archivos de modelos | `[Expert]/Mental Models/` |
| Atomizer-Workflows | `reporte-pareto.md` | 5-8 archivos de workflows | `[Expert]/Workflows/` |

### Después de los 3 subagentes — Generar Summary:

Crear `[Expert]/Summaries/[source-slug].md` usando `Templates/template-summary.md`:

1. Leer los 3 reportes (pareto, dreyfus, language-guide) para extraer la tesis central y las ideas clave
2. Leer los chapter summaries de [Expert Name]/Summaries/ para la estructura de la fuente
3. Cada idea clave debe linkear a los archivos atómicos recién creados usando paths relativos (`../Language/filename.md`, `../Mental Models/filename.md`, `../Workflows/filename.md`)
4. La tabla "Conocimiento generado" debe listar TODOS los archivos creados por los 3 subagentes con links navegables
5. La tabla "Capítulos procesados" debe listar TODOS los chapter summaries con links a `../Summaries/filename.md`
6. El frontmatter `generated_knowledge` lista todos los filenames sin extensión

**El Summary es el índice vivo de la fuente** — el punto de entrada que permite entender la fuente en 30 segundos y navegar a cualquier pieza con un click.

### Subagente Language — Template por término:

```yaml
---
expert: [Expert Name]
type: language
name: [Term]
related_terms: []
level: 1-supervivencia | 2-conversacional | 3-profesional | 4-nativo
source: ["[Book/Paper source]"]
extracted_from: "[Expert Name]/Extraction/reporte-language-guide.md"
raw_chunks: []
last_updated: YYYY-MM-DD
---

# [Término]

## Definición
## Etimología
## Dimensiones del constructo
## Uso contextualizado
## Términos similares
## Qué NO es
## Campos semánticos relacionados
## Taxonomía
## Falso amigo ⚠️
```

**Reglas:**
- Crear archivos para TODOS los términos del reporte, de TODOS los niveles (1, 2, 3 y 4)
- Incluir falsos amigos, jerga insider, shibboleths, collocations y términos técnicos como archivos individuales
- NUNCA limitar la cantidad de términos — si el reporte tiene 70 términos, se crean 70 archivos
- File naming: lowercase, hyphens, no accents (ej: `ventaja-comparativa.md`)

### Subagente Models — Template por modelo:

```yaml
---
expert: [Expert Name]
type: mental-model
name: [Model Name]
campo_origen: [field]
related_experts: []
related_models: []
dreyfus_level: 1-novice | 2-advanced-beginner | 3-competent | 4-proficient | 5-expert
ed: "[cuándo se activa]"
source: ["[source]"]
extracted_from: "[Expert Name]/Extraction/reporte-dreyfus.md"
raw_chunks: []
last_updated: YYYY-MM-DD
---

# [Modelo]

## Principio destilado
## Cómo funciona
## Cuándo aplicar (Ed)
## Cuándo falla
## Ejemplos
## Conexiones cruzadas
## Ideas futuras
## Reglas
```

**Reglas:**
- 15-20 modelos, cubriendo los 5 niveles Dreyfus (mínimo 2-3 por nivel)
- File naming: lowercase, hyphens (ej: `trinidad-sistema-planificado.md`)

### Subagente Workflows — Template por workflow:

```yaml
---
expert: [Expert Name]
type: workflow
name: [Workflow Name]
checklist_type: DO-CONFIRM
risk_level: medio
estimated_time: "[varies]"
responsible: "[role]"
related_experts: []
related_models: []
ed: "[cuándo ejecutar]"
source: ["[source]"]
extracted_from: "[Expert Name]/Extraction/reporte-pareto.md"
raw_chunks: []
review_cycle: anual
last_updated: YYYY-MM-DD
---

# [Workflow]

## Bloque 1: [Nombre]
### [ ] Tarea 1.1: [Tarea]
**📚 Fundamentos:**
**🔴 Mal rendimiento:**
**🟡 Rendimiento OK:**
**🟢 Rendimiento ÓPTIMO:**
**📝 Registro:**
**⚠️ Si falla:**

## Indicadores de calidad
| Indicador | Fórmula | Meta |
```

**Reglas:**
- 5-8 workflows, priorizando CAPA 3 del Pareto
- Incluir LA REGLA DE ORO como workflow propio
- File naming: lowercase, hyphens (ej: `diagnostico-dotacion-factorial.md`)

### Cada subagente además:
- Actualiza el índice del experto (`[Expert]/[Expert].md`) agregando la lista de archivos creados bajo la sección correspondiente

## No-Duplicación

Antes de crear un archivo, verificar si ya existe uno con el mismo nombre o concepto similar en el experto:
- Si existe → **actualizar**, no duplicar
- Si es nuevo → **crear**
- Si contradice → actualizar mostrando evolución

## After Running — Wiki Layer Update

Al completar los 3 subagentes, ANTES del hook post-processing, actualizar la Wiki/:

Para cada archivo creado en el experto:
1. Verificar si existe `Wiki/[filename].md`
2. Si NO existe → crear articulo wiki **simple** (leer las primeras lineas del archivo recien creado, extraer resumen de 2-3 lineas, generar wiki article con template-wiki-article.md)
3. Si existe y tiene `is_integrator: false` → verificar si ahora el concepto vive en 2+ expertos (leer frontmatter `experts`). Si si → convertir a **integrador** (leer ambos archivos, sintetizar definicion unificada, agregar perspectivas)
4. Si existe y tiene `is_integrator: true` → agregar nueva perspectiva del experto nuevo
5. Actualizar `Wiki/Wiki-Index.md` con los nuevos articulos

## After Running — Hook Automático

Al completar la actualizacion de Wiki/, ejecutar automáticamente `/skill-post-processing`:
1. Mover raw de Inbox/ → Archive/
2. Actualizar REGISTRY.md
3. Verificar índice del experto

## Performance

- 3 subagentes en paralelo
- ~3-5 minutos total
- Genera ~40-53 archivos individuales en el experto
