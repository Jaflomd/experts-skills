---
name: skill-normativa
description: Process normative/policy documents (normas técnicas, políticas públicas, guías clínicas, regulaciones) into structured summaries. Replaces skill-libro's Adler summary for normative inputs. Use when the user says "procesa normativa", "etapa 2 normativa", "skill-normativa", or when the input is a policy document, technical norm, clinical guideline, or regulation.
allowed-tools: Agent, Read, Write, Glob, Bash(python3:*)
---

# Skill Normativa — Experts System (Etapa 2: Processing by Type = Normativa)

Procesa documentos normativos en 3 archivos de summary estructurado. Reemplaza el summary Adler (skill-libro) cuando el input es una norma técnica, política pública, guía clínica, o regulación.

## When to Use

Use when the input is:
- Política nacional/sectorial (ej: Política Nacional de Salud Mental)
- Norma técnica (ej: NTS del MINSA)
- Guía de práctica clínica
- Regulación o directiva
- Plan estratégico institucional
- Documento de estándares (ej: ICD-11 diagnostic requirements)

Do NOT use for: libros (usar skill-libro), papers (usar skill-paper), reviews (usar skill-review).

## Prerequisites

- Etapa 1 (pdf-to-rag) completada
- Chapter files consolidados en `RAG/[Source Name]/_chapters/`

## How It Works

### Distribución de subagentes

Para documentos cortos (<100 páginas): 1 subagente que genera los 3 archivos.
Para documentos largos (>100 páginas): 3 subagentes en paralelo, uno por archivo.

### Output: 3 archivos en [Expert Name]/Summaries/

```
[Expert Name]/Summaries/
├── objetivos-prioritarios.md    ← Archivo 1
├── indicadores.md               ← Archivo 2
└── actores.md                   ← Archivo 3
```

## Prompt del Subagente

```
Eres un analista de políticas públicas. A partir del documento normativo,
extrae las 7 dimensiones estructurales en 3 archivos Markdown con frontmatter YAML.
```

### ARCHIVO 1: objetivos-prioritarios.md

```yaml
---
source: "RAG/[Source Name]"
type: summary-normativa
component: objetivos-prioritarios
skill_used: normativa
expert_destino: [Expert Name]
status: pending_extraction
date_processed: YYYY-MM-DD
---
```

Contenido a extraer:

1. **Objetivos Prioritarios (OP)** — cada uno con:
   - Población objetivo
   - Responsable principal
   - Participantes
   - Resultado esperado al año meta

2. **Lineamientos por OP** — tabla con: código, descripción, servicio clave, responsable

3. **Tabla consolidada** — OP × Lineamiento × Servicio × Responsable (una fila por lineamiento)

4. **Alineamiento vertical** (políticas nacionales superiores: Visión 2050, PGG, PEDN, ODS)

5. **Alineamiento horizontal** (otras políticas nacionales relacionadas)

Formato por OP:
```markdown
## OP[N]: [Nombre completo]
- **Población objetivo**: ...
- **Responsable principal**: ...
- **Participantes**: ...
- **Resultado [año]**: ...

### Lineamientos OP[N] ([cantidad])
| Lineamiento | Descripción | Servicio clave | Responsable |
|-------------|-------------|----------------|-------------|
| L[N.M] | ... | ... | ... |
```

### ARCHIVO 2: indicadores.md

```yaml
---
source: "RAG/[Source Name]"
type: summary-normativa
component: indicadores
skill_used: normativa
expert_destino: [Expert Name]
status: pending_extraction
date_processed: YYYY-MM-DD
---
```

Contenido a extraer:

1. **Tabla completa de indicadores** — columnas: N, Indicador, OP, Tipo, Función, LB (año), LB valor, Meta [año final], Fuente, Responsable

2. **Trayectorias por OP** — tabla con hitos intermedios (cada 2 años o según el documento)

3. **Clasificación funcional** del sistema de seguimiento (periodicidad, plazos, herramientas)

4. **Observaciones analíticas** — mínimo 5 observaciones sobre:
   - Metas conservadoras vs ambiciosas
   - Dependencia de fuentes de datos
   - Indicadores cuestionables en su OP
   - Gaps de medición

### ARCHIVO 3: actores.md

```yaml
---
source: "RAG/[Source Name]"
type: summary-normativa
component: actores
skill_used: normativa
expert_destino: [Expert Name]
status: pending_extraction
date_processed: YYYY-MM-DD
---
```

Contenido a extraer:

1. **Tabla de actores por rol** — columnas: Actor, Rol (Rector/Ejecutor/Financiador/Evaluador/Proveedor de datos), Responsabilidad específica

2. **Distribución de responsabilidad por OP** — tabla: OP, Responsable principal, Participantes

3. **Mecanismo de seguimiento y evaluación** — tabla: Componente, Responsable, Periodicidad, Plazo

4. **Programas/instrumentos operativos** — tabla: Programa, Población, OP vinculado, Servicio

5. **Tensiones de coordinación** — mínimo 4 tensiones identificadas entre actores (solapamiento de competencias, dependencia operativa, ausencias, poder de veto)

## Rules

1. **Idioma**: Español
2. **Fidelidad**: Usa SOLO datos del documento. No inventes ni infieras datos no presentes.
3. **Datos faltantes**: Si un dato no está disponible, marca como "No especificado en el documento"
4. **Indicadores**: Incluir unidad de medida y dirección (ascendente/descendente)
5. **Observaciones analíticas**: Deben ser críticas, no descriptivas — señalar incongruencias, gaps, y riesgos reales
6. **Tensiones de coordinación**: Identificar actores específicos y el mecanismo de conflicto
7. **Frontmatter YAML**: Obligatorio en cada archivo

## Adaptación por tipo de normativa

No todas las normativas tienen las 7 dimensiones. Adaptar según el tipo:

| Tipo | Archivo 1 | Archivo 2 | Archivo 3 |
|------|-----------|-----------|-----------|
| Política nacional | Completo | Completo | Completo |
| Norma técnica | Objetivos → Requisitos técnicos | Indicadores → Estándares de calidad | Actores → Responsabilidades operativas |
| Guía clínica | Objetivos → Recomendaciones | Indicadores → Niveles de evidencia | Actores → Equipo clínico y flujos |
| Plan estratégico | Completo | Completo | Completo |
| Directiva | Objetivos → Disposiciones | Indicadores → Plazos y metas | Actores → Cadena de mando |

## After Running

Esto completa **Etapa 2** para normativas. Next steps:
- **Etapa 3** (`/skill-extraction`): Correr los 3 prompts de extracción (Pareto, Dreyfus, Language) sobre los 3 archivos de summary
- **Etapa 4**: Atomizar en archivos individuales del experto

## Performance

- 1-3 subagentes según tamaño del documento
- ~3-5 minutos para una política nacional típica (~100 páginas)
