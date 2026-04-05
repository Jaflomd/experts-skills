---
name: skill-wiki-lint
description: >
  Health check for the Wiki/ layer. Finds orphaned articles, missing wiki entries, potential
  integrators, semantic connections, and regenerates Wiki-Index.md. Use periodically or when
  user says "wiki lint", "health check wiki", "revisa la wiki", "limpia wiki".
allowed-tools: Agent, Read, Write, Edit, Glob, Bash(ls:*,wc:*)
---

# Skill Wiki-Lint — Experts System (Wiki Health Check)

Escanea la Wiki/ y los expertos para detectar inconsistencias, articulos faltantes, oportunidades de integracion, y conexiones semanticas. Mantiene la wiki sincronizada y saludable.

## When to Use

- Periodicamente (recomendado: despues de cada nueva fuente procesada)
- Cuando se sospecha que la wiki esta desactualizada
- User dice: "wiki lint", "health check wiki", "revisa la wiki", "limpia wiki"

## Prerequisites

- Wiki/ existe con al menos algunos articulos
- Al menos 1 experto con archivos

## How It Works

### Check 1: Articulos huerfanos (experto sin wiki)

1. Glob todos los archivos en `🧠 */Language/*.md`, `🧠 */Mental Models/*.md`, `🧠 */Workflows/*.md`
2. Para cada archivo, verificar si existe `Wiki/[filename].md`
3. Si NO existe → **crear articulo wiki simple** (leer archivo, extraer resumen, generar wiki article)
4. Reportar: "N articulos huerfanos encontrados y corregidos"

### Check 2: Wiki sin respaldo (wiki sin experto)

1. Glob todos los archivos en `Wiki/*.md` (excepto Wiki-Index.md)
2. Para cada articulo wiki, leer frontmatter `experts` y verificar que los archivos de experto referenciados existan
3. Si un archivo de experto ya no existe:
   - Si el articulo tiene otros expertos validos → actualizar (remover referencia rota)
   - Si no tiene ningun experto valido → eliminar el articulo wiki
4. Reportar: "N articulos wiki sin respaldo encontrados y limpiados"

### Check 3: Nuevos integradores (mismo nombre, multiples expertos)

1. Glob todos los archivos de expertos y agrupar por filename
2. Para cada filename que aparece en 2+ expertos:
   - Verificar si `Wiki/[filename].md` tiene `is_integrator: true`
   - Si es `false` → **convertir a integrador**: leer ambos archivos, generar definicion integrada, agregar perspectivas
3. Reportar: "N articulos convertidos a integradores"

### Check 4: Conexiones semanticas (meta-patrones)

Este es el check mas valioso y el que requiere mas inteligencia:

1. Leer todos los articulos wiki (o al menos sus frontmatters + primera seccion)
2. Buscar patrones como:
   - Nombres diferentes, misma estructura (ej: "regla-de-oro-dotacion-factorial" en China y "la-regla-de-oro" en Psiquiatria)
   - Conceptos que se mencionan mutuamente en sus secciones de "conexiones cruzadas"
   - Tags compartidos entre articulos de diferentes expertos
3. Para cada conexion detectada:
   - Agregar al campo `related_wiki` de ambos articulos
   - Si la conexion es fuerte (mismo principio, diferente dominio) → **proponer articulo integrador meta-patr\u00f3n**
   - Mostrar al usuario: "Conexion detectada: [concepto A] en [Experto X] <-> [concepto B] en [Experto Y]: [razon]"
4. Reportar: "N conexiones semanticas detectadas, M related_wiki actualizados"

### Check 5: Tags inconsistentes

1. Leer REGISTRY.md tags
2. Leer tags de todos los articulos wiki
3. Verificar consistencia:
   - Tags en wiki que no estan en REGISTRY → agregar a REGISTRY
   - Tags en REGISTRY que no aparecen en ningun wiki → reportar como potencialmente obsoletos

### Check 6: Regenerar Wiki-Index.md

1. Glob todos los archivos en Wiki/ (excepto Wiki-Index.md)
2. Leer frontmatter de cada uno
3. Regenerar Wiki-Index.md con:
   - Conteos actualizados
   - Tablas por tipo (Language, Models, Workflows)
   - Marca de integradores
   - Lista de conexiones semanticas detectadas

## Output

### En consola:
```
Wiki Lint Report — YYYY-MM-DD
================================
Check 1 — Huerfanos:        N encontrados, N corregidos
Check 2 — Sin respaldo:     N encontrados, N limpiados
Check 3 — Integradores:     N convertidos
Check 4 — Conexiones:       N detectadas, M related_wiki actualizados
Check 5 — Tags:             N inconsistencias
Check 6 — Wiki-Index:       Regenerado (N articulos total)
================================
CHANGELOG: N entries agregadas
```

### En CHANGELOG.md:
Append una entrada por cada archivo creado/actualizado/eliminado con motivo "wiki-lint".

## Reglas

1. **No destruir contenido** — si un articulo wiki tiene contenido manual agregado por el usuario, preservarlo al actualizar
2. **Check 4 es heuristico** — las conexiones semanticas pueden tener falsos positivos. Reportarlos pero dejar que el usuario decida si crear integradores para patrones no obvios
3. **Idempotente** — correr wiki-lint 2 veces seguidas debe dar el mismo resultado (sin cambios en la segunda corrida)
4. **Contenido en espanol**

## Performance

- Checks 1-3, 5-6: rapidos (solo glob + frontmatter reads)
- Check 4: mas lento (requiere leer contenido de articulos para comparar semanticamente)
- Total estimado: ~2-5 minutos dependiendo del tamano de la wiki
