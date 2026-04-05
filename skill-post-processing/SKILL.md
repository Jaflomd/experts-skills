---
name: skill-post-processing
description: Housekeeping hook that runs after Etapa 4 (atomization) completes. Moves raw input from Inbox to Archive, updates REGISTRY.md, and verifies the expert index is complete. Use when atomization is done, or user says "post-processing", "limpia", "actualiza registry", or "archiva".
allowed-tools: Read, Write, Edit, Glob, Bash(mv:*,ls:*,wc:*,python3:*)
---

# Skill Post-Processing — Experts System (Hook Post-Etapa 4)

Se ejecuta automáticamente al completar la Etapa 4 (atomización). Realiza 3 tareas de housekeeping.

## When to Use

- Automáticamente después de que Etapa 4 termine
- Manualmente si el usuario dice "archiva", "limpia inbox", "actualiza registry"

## What It Does

### 1. Inbox → Archive

Mover el archivo raw original de `Inbox/` a `Archive/`:

```bash
mv "Inbox/[filename]" "Archive/[filename]"
```

- Si es una carpeta (ej: curso con múltiples PDFs), mover toda la carpeta
- Verificar que el archivo ya no está en Inbox/
- Inbox debe reflejar solo lo pendiente por procesar

### 2. Actualizar REGISTRY.md

Leer el estado actual del experto y actualizar REGISTRY.md en la raíz:

```markdown
## Experts
| Expert | Parent | Granularity | Terms | Models | Workflows | Tags |
|--------|--------|-------------|-------|--------|-----------|------|
| China - Estudio de caso | null | expert | 20 | 18 | 6 | china, desarrollo, reforma, ventaja-comparativa |

## Tag Index
| Tag | Aparece en expertos |
|-----|---------------------|
| china | China - Estudio de caso |
| reforma | China - Estudio de caso |
...

## Fuentes procesadas
| Fuente | Ubicación | Expertos alimentados | Fecha |
|--------|-----------|----------------------|-------|
| Demystifying the Chinese Economy - Lin 2025 | Archive/[filename] | China - Estudio de caso | 2026-04-03 |
```

Para obtener los conteos:
```bash
ls "China - Estudio de caso/Language/" | wc -l      # terms
ls "China - Estudio de caso/Mental Models/" | wc -l  # models
ls "China - Estudio de caso/Workflows/" | wc -l      # workflows
```

### 3. Verificar índice del experto

Leer `[Expert]/[Expert].md` y verificar que:
- Todas las entradas en Language/, Mental Models/, Workflows/ están listadas en el índice
- Los conteos en el frontmatter (`total_terms`, `total_models`, `total_workflows`) son correctos
- `last_updated` está actualizado

Si hay discrepancias, corregir automáticamente el índice.

### 4. Regenerar Wiki-Index.md (auto-mantenimiento)

Regenerar `Wiki/Wiki-Index.md` para reflejar el estado actual de la wiki:

1. Contar archivos por tipo en Wiki/:
```bash
grep -l "type: language" Wiki/*.md | wc -l
grep -l "type: mental-model" Wiki/*.md | wc -l
grep -l "type: workflow" Wiki/*.md | wc -l
grep -l "is_integrator: true" Wiki/*.md | wc -l
```

2. Actualizar el frontmatter de Wiki-Index.md con los conteos nuevos
3. Regenerar las tablas de Language, Mental Models, y Workflows:
   - Para cada archivo wiki, leer solo las lineas de frontmatter (concept, experts, is_integrator)
   - Listar alfabeticamente en la tabla correspondiente
4. Actualizar `last_updated`

Esto mantiene el Wiki-Index siempre sincronizado sin necesidad de correr wiki-build. El indice se auto-mantiene con cada procesamiento.

### 5. Autolink — insertar [[wikilinks]] entre notas

Correr el script de autolinking para que los archivos nuevos (y los existentes que mencionen conceptos nuevos) queden interconectados en Obsidian:

```bash
python3 "_tools/autolink.py"
```

- El script es **idempotente**: no duplica links existentes
- **Zero tokens**: es Python local puro, sin API calls
- Escanea todos los archivos en Language/, Mental Models/, Workflows/
- Inserta `[[slug|texto visible]]` cuando encuentra menciones de conceptos que existen como archivos
- Agrega sección `## Véase también` con links de `related_models` del frontmatter
- Solo linkea dentro del mismo experto (cross-expert solo si el nombre tiene >20 chars)
- Mínimo 12 caracteres para evitar false positives con palabras genéricas

## Output

No genera archivos nuevos de conocimiento. Solo mueve, actualiza, verifica, regenera el indice wiki, y enriquece los wikilinks.

## Checklist de verificación

- [ ] Inbox/ ya no contiene el archivo raw procesado
- [ ] Archive/ contiene el archivo raw
- [ ] REGISTRY.md tiene el experto con conteos correctos
- [ ] REGISTRY.md tiene la fuente en "Fuentes procesadas"
- [ ] REGISTRY.md tiene los tags en "Tag Index"
- [ ] El índice del experto lista todos los archivos de Language/
- [ ] El índice del experto lista todos los archivos de Mental Models/
- [ ] El índice del experto lista todos los archivos de Workflows/
- [ ] Frontmatter del índice tiene conteos correctos
- [ ] Wiki-Index.md tiene conteos actualizados y tablas completas
- [ ] Autolink ejecutado: wikilinks insertados en archivos nuevos y existentes
