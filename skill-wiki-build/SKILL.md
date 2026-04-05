---
name: skill-wiki-build
description: >
  Bootstrap the Wiki/ layer by scanning all expert folders and generating wiki articles for every
  concept. Simple articles (resumen + link) for concepts in 1 expert, integrator articles for concepts
  in 2+ experts. Also generates Wiki-Index.md. Use when user says "wiki build", "construye la wiki",
  "genera wiki", "bootstrap wiki", or when Wiki/ needs to be rebuilt from scratch.
allowed-tools: Agent, Read, Write, Edit, Glob, Bash(ls:*,wc:*)
---

# Skill Wiki-Build — Experts System (Bootstrap Wiki Layer)

Genera la carpeta Wiki/ completa a partir de todos los expertos existentes. Cada archivo de conocimiento atomico (Language, Mental Models, Workflows) obtiene un articulo wiki correspondiente.

## When to Use

- Primera vez que se genera la wiki (bootstrap)
- Cuando se quiere regenerar la wiki desde cero
- User dice: "wiki build", "construye la wiki", "genera wiki", "bootstrap wiki"

## Prerequisites

- Al menos 1 experto con archivos en Language/, Mental Models/, o Workflows/
- Templates/template-wiki-article.md existe

## How It Works

### Paso 1: Inventario

Glob todos los archivos de conocimiento en todos los expertos:

```
🧠 */Language/*.md
🧠 */Mental Models/*.md
🧠 */Workflows/*.md
```

Excluir archivos de indice (los que se llaman igual que la carpeta padre, ej: `China - Estudio de caso.md`).

Para cada archivo, extraer:
- `filename`: nombre del archivo sin path (ej: `ventaja-comparativa.md`)
- `type`: language | mental-model | workflow (segun la carpeta)
- `expert`: nombre del experto (carpeta padre)
- `full_path`: ruta completa

### Paso 2: Agrupar por concepto

Agrupar archivos por `filename`. Esto detecta conceptos compartidos entre expertos:

```
ventaja-comparativa.md → [China]           → SIMPLE
agnosia.md             → [Neuro, Psiq]     → INTEGRADOR
regla-de-oro.md        → [China, Psiq]     → INTEGRADOR (si nombres coinciden)
```

### Paso 3: Lanzar 3 subagentes en paralelo

| Subagente | Procesa | Output |
|-----------|---------|--------|
| Wiki-Language | Todos los terminos de Language/ | Wiki/[term].md por cada uno |
| Wiki-Models | Todos los modelos de Mental Models/ | Wiki/[model].md por cada uno |
| Wiki-Workflows | Todos los workflows de Workflows/ | Wiki/[workflow].md por cada uno |

### Instrucciones para cada subagente:

Para cada concepto asignado:

**Si es SIMPLE (1 solo experto):**
1. Leer el archivo del experto (primeras 30 lineas bastan para el resumen)
2. Extraer la definicion o principio destilado (primera seccion sustantiva)
3. Crear `Wiki/[filename].md` con:

```yaml
---
concept: [nombre del concepto sin extension]
type: [language|mental-model|workflow]
experts: ["[nombre del experto]"]
related_wiki: []
tags: [copiar tags del frontmatter del archivo si existen]
is_integrator: false
last_updated: [fecha de hoy]
---

# [Nombre del concepto]

[Resumen de 2-3 lineas: la definicion o principio destilado del archivo original]

## En expertos
- [🧠 Expert/Type/filename.md]
```

**Si es INTEGRADOR (2+ expertos):**
1. Leer AMBOS (o todos) los archivos del concepto en cada experto
2. Sintetizar una definicion integrada que capture todas las perspectivas
3. Identificar conexiones cross-domain (que revela comparar los enfoques)
4. Crear `Wiki/[filename].md` con:

```yaml
---
concept: [nombre del concepto sin extension]
type: [language|mental-model|workflow]
experts: ["Experto1", "Experto2"]
related_wiki: []
tags: [union de tags de ambos archivos]
is_integrator: true
last_updated: [fecha de hoy]
---

# [Nombre del concepto]

[Definicion integrada — 3-5 lineas que sintetizan las perspectivas]

## Perspectivas por experto

### En [Experto 1]
[Resumen contextualizado de como se usa el concepto en este dominio — 2-3 lineas]
- [🧠 Expert1/Type/filename.md]

### En [Experto 2]
[Resumen contextualizado — 2-3 lineas]
- [🧠 Expert2/Type/filename.md]

## Conexiones cross-domain
[Que revela comparar las perspectivas — el meta-insight. 2-4 lineas]

## Ver tambien
- [otros articulos wiki conceptualmente relacionados]
```

### Paso 4: Generar Wiki-Index.md (secuencial, despues de los 3 subagentes)

Leer todos los archivos recien creados en Wiki/ y generar el indice:

```yaml
---
total_articles: [N]
total_integrators: [N]
total_language: [N]
total_models: [N]
total_workflows: [N]
last_updated: [fecha]
---

# Wiki Index — Indice Maestro

## Estadisticas
- Total articulos: N
- Integradores: N (conceptos compartidos entre expertos)
- Language: N | Mental Models: N | Workflows: N

## Language

| Concepto | Expertos | Integrador |
|----------|----------|------------|
| [nombre] | [lista]  | si/no      |

## Mental Models

| Concepto | Expertos | Integrador |
|----------|----------|------------|
| [nombre] | [lista]  | si/no      |

## Workflows

| Concepto | Expertos | Integrador |
|----------|----------|------------|
| [nombre] | [lista]  | si/no      |
```

## Reglas

1. File naming en Wiki/: MISMO nombre que el archivo del experto (lowercase, hyphens, no accents)
2. Si dos expertos tienen el MISMO filename para un concepto diferente (colision de nombres), agregar sufijo: `concepto--expert1.md` vs `concepto--expert2.md` y crear un articulo integrador `concepto.md` que los linkee
3. No incluir archivos de indice de experto en el inventario
4. Contenido en espanol
5. Los links usan formato relativo: `🧠 Expert/Type/file.md`
6. related_wiki se deja vacio en el bootstrap — wiki-lint lo llena despues con conexiones semanticas

## Performance

- 3 subagentes en paralelo + 1 paso secuencial final
- ~3-7 minutos para ~116 articulos
- Genera ~116 archivos + 1 Wiki-Index.md
