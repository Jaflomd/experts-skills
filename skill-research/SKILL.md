---
name: skill-research
description: >
  Research engine for the Experts system. Searches academic literature across
  PubMed, Semantic Scholar, OpenAlex, arXiv, bioRxiv, CORE, Unpaywall, CrossRef,
  and Europe PMC. 4 modes: Directo (quick search), Inbox (download papers),
  Dossier (full evidence report), Ask (inline citations for skill-ask).
  Triggers: /research, /evidence, "busca papers", "que hay sobre", "dossier",
  "busca evidencia", "tráeme papers".
allowed-tools: Agent, Read, Write, Edit, Glob, Grep, Bash(curl:*,ls:*,mkdir:*), WebFetch, WebSearch, mcp__claude_ai_PubMed__search_articles, mcp__claude_ai_PubMed__get_article_metadata, mcp__claude_ai_PubMed__get_full_text_article, mcp__claude_ai_PubMed__find_related_articles, mcp__claude_ai_PubMed__lookup_article_by_citation, mcp__claude_ai_PubMed__convert_article_ids, mcp__claude_ai_PubMed__get_copyright_status, mcp__claude_ai_bioRxiv__search_preprints, mcp__claude_ai_bioRxiv__get_preprint, mcp__claude_ai_bioRxiv__search_published_preprints, mcp__claude_ai_bioRxiv__get_categories
---

# Skill Research — Experts Research Engine (Etapa 0 / Etapa 5)

Motor de busqueda academica del sistema Experts. Busca literatura en multiples fuentes, deduplica, rankea por nivel de evidencia, y entrega resultados en el formato que el usuario necesite.

## Tono y formato

- **Investigador, no enciclopedia.** Sintesis critica, no dump de abstracts.
- **Conciso.** Tabla + insight, no parrafos largos (excepto Dossier modo 3).
- **Trazable.** Cada paper con DOI y link cuando exista.
- **Honesto.** Reportar que APIs fallaron y que evidencia falta.
- **Todo en espanol** excepto titulos de papers y citas (idioma original).

---

## Deteccion de modo

| Modo | Triggers |
|------|----------|
| **Directo** | `/research tema`, "buscame papers sobre X", "que hay sobre X" |
| **Inbox** | `/research --inbox tema`, "busca y descarga papers sobre X", "traeme papers de X" |
| **Dossier** | `/research --dossier tema`, `/evidence tema`, "hazme un dossier sobre X" |
| **Ask** | Dentro de skill-ask: `/evidence`, "si busca", "busca mas evidencia" |

**Default sin flag = Directo.**

Flags opcionales (cualquier modo):
- `--limit N` — cantidad de papers (Directo default 10, Inbox default 10 max 20)
- `--since YYYY` — filtro por ano de publicacion

---

## APIs y credenciales

Leer credenciales desde: `$EXPERTS_ROOT/.env`

### Core 4 (siempre activas en todos los modos):
1. **PubMed** — MCP tools (primera opcion) → API directa con `PUBMED_API_KEY` (fallback)
2. **Semantic Scholar** — API con `SEMANTIC_SCHOLAR_API_KEY`, header `x-api-key`
3. **OpenAlex** — API con `OPENALEX_API_KEY`, header `Authorization: Bearer`
4. **arXiv** — API abierta, sin key

### Extendidas (Inbox y Dossier):
5. **bioRxiv/medRxiv** — MCP tools (primera opcion) → API directa (fallback)
6. **CORE** — API con `CORE_API_KEY`, header `Authorization: Bearer`
7. **Unpaywall** — API con `RESEARCH_EMAIL` como parametro `email`
8. **CrossRef** — API con `RESEARCH_EMAIL` como parametro `mailto`
9. **Europe PMC** — API abierta, sin key

### APIs por modo:

| API | Directo | Inbox | Ask | Dossier |
|-----|---------|-------|-----|---------|
| PubMed | si | si | si | si |
| Semantic Scholar | si | si | si | si |
| OpenAlex | si | si | si* | si |
| arXiv | si | si | si | si |
| bioRxiv/medRxiv | si biomedio | si | si emergente | si |
| CORE | no | si | no | si |
| Unpaywall | no | si | no | si |
| CrossRef | no | si | no | si |
| Europe PMC | si si PubMed no basta | si | no | si |

*Ask: solo si Core 4 no bastan

---

## Fallback chain

```
MCP tool (PubMed, bioRxiv) → primera opcion
    ↓ si falla
API directa (con key de .env)
    ↓ si falla (2 reintentos max)
Reportar ⚠️ y continuar con las demas
```

Nunca bloquear toda la busqueda porque una API falle.

---

## Paso 0: Construccion de query

El usuario escribe en espanol. El skill:

1. **Traduce** la pregunta al ingles
2. **Descompone** en 3-5 facetas (intervencion, poblacion, outcome, contexto, etc.)
3. **Genera queries especializadas:**

**PubMed — dos busquedas en paralelo:**
- MeSH terms: `"Applied Behavior Analysis"[MeSH] AND "Adult"[MeSH]`
- Texto libre en titulo/abstract: `(ABA OR "Applied Behavior Analysis") AND (adult*) AND (ADHD OR "attention deficit")`
- Merge + deduplicar

**Semantic Scholar / OpenAlex / arXiv:**
- Query semantica con sinonimos: `"Applied Behavior Analysis" effectiveness adults ADHD`
- Variantes: incluir sinonimos y terminos alternativos

**bioRxiv:**
- Query simple y amplia: `ABA ADHD adults`

**Busqueda amplia primero, filtrar despues.** Incluir sinonimos, variantes de terminos, acronimos.

---

## Paso 1: Discovery (paralelo)

Lanzar subagents en paralelo para buscar en las APIs correspondientes al modo:

**Modo Directo/Ask:** 4 subagents (PubMed, Semantic Scholar, OpenAlex, arXiv)
**Modo Inbox/Dossier:** hasta 5 subagents (Core 4 + bioRxiv/Europe PMC)

Cada subagent:
1. Ejecuta la query adaptada a su API
2. Retorna lista de papers con: titulo, autores, ano, DOI, abstract, tipo de estudio, fuente

---

## Paso 2: Deduplicacion y ranking

### Deduplicacion:
- Clave primaria: **DOI**
- Fallback (si no hay DOI): **titulo normalizado** (lowercase, sin puntuacion)
- Cuando un paper aparece en multiples fuentes: quedarse con la version con mas metadata, guardar todas las fuentes de origen

### Ranking (en este orden de prioridad):
1. **Nivel de evidencia:**
   - Systematic reviews / Meta-analisis / Realist reviews / Scoping reviews
   - Narrative reviews / Expert reviews / Clinical reviews
   - RCTs / Estudios longitudinales
   - Observacional / Cross-sectional
   - Case reports / Emergente / Preprints
2. **Relevancia** — que tan bien matchea con la query
3. **Fecha** — mas recientes primero
4. **Citas** — mas citados primero

---

## Paso 3: Enrichment (solo Inbox y Dossier, paralelo)

Solo sobre los papers seleccionados del Paso 2. Lanzar subagents en paralelo:

1. **CORE** — buscar full-text / PDF disponible
2. **Unpaywall** — buscar version open access por DOI
3. **CrossRef** — completar metadata (referencias, citas)

---

## Modo 1: Directo

**Output:** Top 10 papers en pantalla (o --limit N).

### Formato de output:

```
## Resultados: [tema]

**Query EN:** [query usada]
**Fuentes:** PubMed ok | Semantic Scholar ok | OpenAlex ok | arXiv ok
**Papers encontrados:** N unicos (despues de deduplicacion)

| # | Autores | Ano | Titulo | Tipo | DOI |
|---|---------|-----|--------|------|-----|
| 1 | ... | ... | ... | Meta-analisis | ... |

[Si tiene abstract: primeras 2-3 lineas del abstract del paper #1 mas relevante]

---
Que sigue?
→ /research --inbox [tema] — Descarga los mejores papers al pipeline
→ /research --dossier [tema] — Genera dossier completo de evidencia
```

### Papers sin abstract:
- Si tiene abstract → mostrar primeras 2-3 lineas
- Si no tiene abstract pero CORE tiene full-text → extraer primeras lineas
- Si no tiene nada → `[abstract no disponible]`
- Nunca inventar ni parafrasear un abstract que no existe

---

## Modo 2: Inbox

**Output:** PDFs descargados + research-brief.md en `Inbox/research-YYYY-MM-DD-tema/`

### Flujo:
1. Ejecutar Pasos 0-3 (Discovery + Enrichment)
2. Seleccionar top 10 papers (o --limit N, max 20)
3. Priorizar por ranking de evidencia
4. Solo descargar los que tengan version open access (CORE/Unpaywall)
5. Los que esten en paywall: listar en research-brief con DOI para busqueda manual

### Estructura de output:
```
Inbox/
  research-YYYY-MM-DD-tema/
    research-brief.md          ← usar template-research-brief.md
    papers/
      smith-2024-titulo-corto.pdf
      jones-2023-titulo-corto.pdf
      ...
```

### Descarga de PDFs:
```bash
curl -L -o "path/to/file.pdf" "URL_del_PDF"
```

6. Generar research-brief.md con template de `Templates/template-research-brief.md`
7. Confirmar: "Descargue N papers en Inbox/research-..., N en paywall. Para procesar: correr Etapa 1 (pdf-to-rag)."

---

## Modo 3: Dossier

**Output:** Reporte de 3 capas guardado en `Dossiers/dossier-YYYY-MM-DD-tema.md`

### Flujo:
1. Ejecutar Pasos 0-3 con TODAS las APIs
2. Objetivo: 20+ papers (meta flexible, no requisito duro)
3. Reportar cobertura honestamente:
   ```
   Evidencia encontrada: 22 papers
   - Systematic reviews/meta: 3 (meta: 5) ⚠️
   - Narrative/clinical reviews: 4
   - RCT/longitudinal: 10
   - Observacional: 5
   ```
4. Generar reporte con template de `Templates/template-dossier.md`:
   - Capa 1: Snapshot (max 150 palabras)
   - Capa 2: Tabla de evidencia (ordenada por jerarquia)
   - Capa 3: Deep-dive con McKinsey action titles + citas inline
5. Seccion "Conexiones con Experts":
   - Extraer conceptos clave del dossier
   - Grep en carpetas de expertos (Language/, Mental Models/, Workflows/)
   - Reportar que conceptos ya existen y cuales son gaps
6. Guardar en `Dossiers/dossier-YYYY-MM-DD-tema.md`
7. Mostrar Capa 1 (Snapshot) en pantalla + link al archivo completo

### Next steps al final:
```
→ /research --inbox [tema] — Descarga los top papers al pipeline
```

---

## Modo 4: Ask (integracion con skill-ask)

**Trigger:** Dentro de una conversacion con skill-ask, el usuario dice `/evidence` o "busca mas evidencia".

**Output:** Citas inline insertadas en la respuesta de skill-ask.

### Flujo:
1. Tomar el tema de la conversacion actual
2. Ejecutar Pasos 0-2 (Discovery + Ranking) con Core 4 solamente
3. Seleccionar top 3-5 papers mas relevantes
4. Insertar evidencia como citas inline:
   ```
   Segun Smith et al. (2024), el efecto es significativo (d=0.8, p<.001).
   Una revision reciente (Jones & Lee, 2023) encontro que...
   [DOI: 10.1000/xxx]
   ```
5. No guardar archivo — solo enriquecer la respuesta

### Nota para skill-ask:
skill-ask puede sugerir `/evidence` cuando detecta que el tema esta debil en la base local:
"No tengo mucho sobre esto en mis expertos. Quieres que corra una busqueda con /evidence?"

---

## Cache en sesion

- Dentro de la misma conversacion, reutilizar resultados previos
- Si el usuario hizo Directo y luego pide Dossier sobre el mismo tema: ampliar la busqueda, no repetirla
- Entre conversaciones: partir de cero (la ciencia se actualiza)
- Los dossiers guardados en Dossiers/ sirven como referencia historica

---

## API Reference — Endpoints y autenticacion

### PubMed E-utilities
- **MCP (preferido):** usar mcp tools de PubMed directamente
- **API fallback:**
  - Search: `https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&term={query}&retmax=20&api_key={PUBMED_API_KEY}&retmode=json`
  - Fetch: `https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pubmed&id={pmid}&rettype=abstract&retmode=xml&api_key={PUBMED_API_KEY}`

### Semantic Scholar
- Search: `https://api.semanticscholar.org/graph/v1/paper/search?query={query}&limit=20&fields=title,authors,year,abstract,citationCount,externalIds,publicationTypes`
- Header: `x-api-key: {SEMANTIC_SCHOLAR_API_KEY}`

### OpenAlex
- Search: `https://api.openalex.org/works?search={query}&per_page=20&sort=relevance_score:desc`
- Header: `Authorization: Bearer {OPENALEX_API_KEY}`

### arXiv
- Search: `http://export.arxiv.org/api/query?search_query=all:{query}&max_results=20&sortBy=relevance`
- Sin autenticacion

### bioRxiv / medRxiv
- **MCP (preferido):** usar mcp tools de bioRxiv directamente
- **API fallback:**
  - Search: `https://api.biorxiv.org/details/biorxiv/{from_date}/{to_date}/{cursor}`

### CORE
- Search: `https://api.core.ac.uk/v3/search/works?q={query}&limit=20`
- Header: `Authorization: Bearer {CORE_API_KEY}`

### Unpaywall
- Lookup: `https://api.unpaywall.org/v2/{doi}?email={RESEARCH_EMAIL}`

### CrossRef
- Search: `https://api.crossref.org/works?query={query}&rows=20&mailto={RESEARCH_EMAIL}`

### Europe PMC
- Search: `https://www.ebi.ac.uk/europepmc/webservices/rest/search?query={query}&resultType=core&pageSize=20&format=json`

---

## Cosas que NO hacer

1. No inventar papers ni abstracts — si no existe, reportar honestamente
2. No buscar solo con MeSH — siempre incluir texto libre amplio
3. No bloquear toda la busqueda si una API falla
4. No descargar papers de paywall — solo los open access
5. No guardar archivos en modo Ask — solo citas inline
6. No buscar automaticamente desde skill-ask — esperar trigger del usuario
7. No usar emojis en los reportes
8. No traducir titulos de papers al espanol — mantener idioma original
9. No reintentar mas de 2 veces si una API falla
10. No repetir busquedas ya hechas en la misma sesion
