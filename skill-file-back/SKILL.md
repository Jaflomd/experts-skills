---
name: skill-file-back
description: >
  Scan conversation for new knowledge and write it to handoff for filing into the Experts system.
  Two modes: (A) Incremental — detects natural phrases like "esto es interesante", "guárdame esto",
  "anótalo", "qué bueno", "esto es clave", "esto vale la pena" and appends to handoff.
  (B) Final scan — invoked via /file-back or before session end, reviews entire conversation for
  ungathered knowledge. The handoff is processed post-session by a Stop hook that creates/updates
  expert files using the exact same templates as the pipeline.
allowed-tools: Agent, Read, Write, Edit, Glob, Bash(ls:*,wc:*)
---

# Skill File-Back — Experts System (Loop de Retroalimentacion)

Captura conocimiento nuevo generado durante conversaciones y lo archiva de vuelta en los expertos. Convierte el pipeline unidireccional en un loop donde cada interaccion hace al sistema mas inteligente.

## When to Use

### Modo A: Acumulacion incremental
- User dice frases como: "esto es interesante", "guardame esto", "anotalo", "que bueno", "esto es clave", "esto vale la pena", "eso no lo sabia", "buenisimo", "archiva esto"
- Claude detecta la frase y actua sin que el usuario invoque un comando

### Modo B: Scan final
- User dice: "file back", "archiva lo nuevo", "que aprendimos hoy", /file-back
- Tambien se ejecuta automaticamente cuando Claude detecta que la sesion esta por terminar

## Modo A: Acumulacion Incremental

Cuando detectes una frase de interes natural:

### Paso 1: Extraer conocimiento
Identifica que pieza de conocimiento nuevo surgio en la parte reciente de la conversacion. Clasifica:
- **type**: `language` | `mental-model` | `workflow`
- **expert**: Nombre del experto destino. Si no cabe en ningun experto existente, usar `Miscelaneo`

### Paso 2: Determinar experto destino
1. Leer REGISTRY.md para obtener la lista de expertos y sus tags
2. Matchear el conocimiento contra tags y descripciones
3. Si no hay match claro → `Miscelaneo`

### Paso 3: Generar contenido completo
Escribir TODAS las secciones del template correspondiente con contenido sustantivo. No usar placeholders excepto cuando genuinamente falta informacion (en ese caso escribir `[Pendiente — requiere mas informacion]`).

Las secciones por tipo son:

**Language:** Definicion, Etimologia, Dimensiones del constructo, Uso contextualizado, Terminos similares, Que NO es, Campos semanticos relacionados, Taxonomia, Falso amigo

**Mental Model:** Principio destilado, Como funciona, Cuando aplicar (Ed), Cuando falla, Ejemplos, Conexiones cruzadas, Ideas futuras, Reglas

**Workflow:** Bloques con Tareas (Fundamentos, Mal rendimiento, Rendimiento OK, Rendimiento OPTIMO, Registro, Si falla), Indicadores de calidad, Ciclo de mejora continua

### Paso 4: Append al handoff
Leer `/tmp/experts-handoff.json` (o crear si no existe). Append la nueva entrada:

```json
{
  "entries": [
    {
      "name": "nombre-del-concepto",
      "type": "mental-model",
      "expert": "China - Estudio de caso",
      "content": {
        "principio_destilado": "contenido real...",
        "como_funciona": "contenido real...",
        "cuando_aplicar": "contenido real...",
        "cuando_falla": "contenido real...",
        "ejemplos": "contenido real...",
        "conexiones_cruzadas": "contenido real...",
        "ideas_futuras": "contenido real...",
        "reglas": "contenido real..."
      },
      "frontmatter": {
        "expert": "China - Estudio de caso",
        "type": "mental-model",
        "name": "Nombre del modelo",
        "campo_origen": "campo",
        "related_experts": [],
        "related_models": [],
        "dreyfus_level": "3-competent",
        "ed": "Cuando se observa X...",
        "source": ["Conversacion con Claude — 2026-04-03"],
        "extracted_from": "file-back/2026-04-03",
        "raw_chunks": [],
        "last_updated": "2026-04-03"
      },
      "why": "Surgio comparando reforma china con intervencion gradual psiquiatrica",
      "timestamp": "2026-04-03T14:30:00"
    }
  ]
}
```

### Paso 5: Confirmar brevemente
Responder al usuario con una linea:
> Anotado para archivar: **[nombre]** ([type]) → [experto]

No interrumpir el flujo de la conversacion. La confirmacion es minima.

## Modo B: Scan Final

### Paso 1: Revisar toda la conversacion
Identificar TODO el conocimiento nuevo que surgio durante la sesion y que NO fue capturado ya en el handoff (si existe).

### Paso 2: Filtro de calidad
Solo incluir knowledge que cumpla TODOS estos criterios:
1. Es especifico y accionable (no observaciones vagas)
2. Va mas alla de lo que el usuario probablemente ya sabia antes de la conversacion
3. Tiene sustancia para llenar al menos 3 secciones del template correspondiente
4. No es una reformulacion trivial de algo que el usuario dijo

### Paso 3: Clasificar y generar
Para cada pieza de conocimiento nuevo:
1. Clasificar type + expert (mismo proceso que Modo A)
2. Generar contenido completo para todas las secciones del template
3. Agregar al handoff

### Paso 4: Mostrar resumen
Mostrar tabla completa de todo lo que esta en el handoff (incremental + scan final):

```
## Knowledge pendiente de archivar

| # | Type | Name | Expert | Via |
|---|------|------|--------|-----|
| 1 | mental-model | Ley de Yerkes-Dodson | Miscelaneo | incremental |
| 2 | language | Reforzamiento diferencial | TDAH | scan final |
| 3 | workflow | Protocolo de desescalada | Psiquiatria - Delgado | scan final |

Total: 3 piezas nuevas. Se archivaran al cerrar la sesion.
```

### Paso 5: Escribir handoff final
Escribir `/tmp/experts-handoff.json` con todas las entries.

## Reglas Criticas

1. **Mismos templates exactos** que el pipeline. Un mental model es un mental model, venga de donde venga. No marcar origen diferente en el archivo final.
2. **Deteccion natural** — no esperar a que el usuario diga /file-back. Si dice "que interesante", actuar.
3. **No interrumpir** — la anotacion es una linea. No pedir confirmacion, no mostrar menus, no preguntar. Solo anotar y seguir.
4. **El handoff es la interfaz** entre la sesion y el hook post-sesion. Todo lo que no este en el handoff se pierde.
5. **Si la conversacion fue trivial** (file management, preguntas simples, lookups), el scan final debe reportar "No se detecto knowledge nuevo" y no crear handoff.
6. **Multiples expertos** — una sola conversacion puede generar entries para 3 expertos diferentes. El handoff los agrupa todos.

## Deteccion Cross-Expert para Wiki

Cuando el skill anota un concepto para el handoff (Modo A o B), debe verificar si ya existe en otro experto:

1. Glob `Wiki/[concept-name].md`
2. Si existe → leer frontmatter `experts`
3. Si el concepto ya existe en un experto DIFERENTE al destino actual → marcar en el handoff: `"is_cross_expert": true`
4. El procesador post-sesion usara este flag para crear articulo wiki **integrador** automaticamente (en vez de simple)

Si el concepto es nuevo (no existe en Wiki/) → marcar `"is_cross_expert": false`. El procesador creara articulo wiki simple.

## Interaccion con el Hook Post-Sesion

El skill NO crea los archivos .md finales. Solo escribe el handoff JSON. La creacion real de archivos, deduplicacion, actualizacion de indices, Wiki/ y CHANGELOG la ejecuta `fileback-processor.js` (hook Stop) que lanza un `claude --print` post-sesion.

El procesador post-sesion ademas de crear archivos en expertos:
- Crea/actualiza articulo Wiki/ para cada archivo creado
- Si `is_cross_expert: true` → genera articulo integrador
- Actualiza Wiki-Index.md

Esto permite que:
- La sesion del usuario no se alarga con procesamiento pesado
- El filing ocurre de manera silenciosa despues de cerrar
- Si la sesion crashea, el handoff persiste en /tmp y se procesa la proxima vez
