# Plataforma Académica: 5 Módulos Algorítmicos

> **Nota para el equipo:** los textos entre `[CORCHETES]` son datos que solo ustedes conocen. Reemplácenlos y revisen que rutas, nombres de archivos y endpoints coincidan con su código antes de entregar.

## Identificación del proyecto

| Campo | Valor |
|---|---|
| **Nombre del proyecto** | Plataforma Académica: 5 Módulos Algorítmicos `[o el nombre propuesto por el equipo]` |
| **Materia / Grupo** | `[materia]` / `[grupo]` |
| **Profesor** | `[nombre del profesor]` |
| **Repositorio compartido con** | p.daniel.vazquez@gmail.com |

### Integrantes del equipo

| # | Nombre completo | Matrícula | Rol / Módulos a cargo |
|---|---|---|---|
| 1 | `[nombre]` | `[matrícula]` | `[rol]` |
| 2 | `[nombre]` | `[matrícula]` | `[rol]` |
| 3 | `[nombre]` | `[matrícula]` | `[rol]` |
| 4 | `[nombre]` | `[matrícula]` | `[rol]` |

---

## 1. Descripción

Aplicación web interactiva para estudiar algoritmos clásicos. Cada módulo recibe datos del usuario, ejecuta el algoritmo en el backend de forma determinista, mide tiempo y memoria, y muestra resultados y gráficas en la interfaz. Una capa de explicabilidad con IA traduce las trazas JSON a explicaciones para principiantes, con plantillas deterministas de respaldo si el LLM no está disponible.

## 2. Módulos

| # | Módulo | Qué hace | Ejemplo verificado |
|---|---|---|---|
| 1 | **Autómatas y Regex** | Operaciones con lenguajes y conversión Regex → AFN-ε (Thompson) → AFD (subconjuntos), con simulación de cadenas y traza de estados | `(a\|b)*abb` con la cadena `aabb` |
| 2 | **Rutas y Grafos** | Compara Dijkstra, A*, Greedy, BFS, DFS y Hill-Climbing: camino, costo, nodos, tiempo (ms) y memoria (KB) | A → E: Dijkstra y A* costo 8; BFS costo 11 |
| 3 | **Complejidad y AST** | Benchmark P vs NP vs NSPACE con límite de 5 s y auditoría estática de bucles anidados con `ast` | TSP voraz 0.1064 ms vs TSP exacto abortado a 5000 ms (n = 10) |
| 4 | **Corte de Varillas** | Tabulación O(n²) con reconstrucción de cortes frente a recursión O(2ⁿ) | n = 8, ingreso máximo $22, cortes 2 + 6 |
| 5 | **Probabilistas** | Miller-Rabin (Monte Carlo, k rondas) vs Quicksort aleatorizado (Las Vegas) | n = 104729, k = 6, cota de error 4⁻⁶ = 2.44e-4 |

## 3. Arquitectura

```
┌─────────────────────────┐   JSON (HTTP)   ┌───────────────────────────────┐
│ frontend/               │ ──────────────► │ backend/ (FastAPI)            │
│ Bootstrap, Chart.js,    │ ◄────────────── │ ├─ main.py                    │
│ Cytoscape (grafos)      │                 │ ├─ schemas.py (Pydantic)      │
└─────────────────────────┘                 │ ├─ routers/ (1 por módulo)    │
                                            │ └─ core/ (lógica y métricas)  │
                                            └──────────────┬────────────────┘
                                                           │ httpx
                                            ┌──────────────▼────────────────┐
                                            │ explicador/ (cliente_ollama + │
                                            │ servicio con fallback)        │
                                            └───────────────────────────────┘
```

Principios de diseño:

- **Desacoplamiento:** cada módulo tiene su propio router REST en `backend/routers/` (`lenguajes`, `rutas`, `complejidad`, `varillas`, `probabilistas`, `explicar`). La lógica algorítmica no depende de FastAPI ni de la interfaz, y el frontend solo consume JSON.
- **Validación con Pydantic:** todos los endpoints definen modelos de entrada y salida con tipos estrictos y restricciones (rangos, longitudes, formatos). Las entradas inválidas devuelven errores 422 claros, que la UI muestra de forma legible.
- **Determinismo:** los algoritmos devuelven siempre una traza estructurada. Las semillas son configurables (campo *Semilla*) para reproducir los benchmarks.

### Instrumentación de métricas

| Métrica | Herramienta | Unidad |
|---|---|---|
| Análisis sintáctico (bucles anidados) | `ast` | profundidad / complejidad estimada |
| Tiempo de ejecución | `time.perf_counter` | ms |
| Memoria pico | `tracemalloc` | KB |

## 4. Explicabilidad asistida por IA

1. El backend produce una **traza JSON determinista** del algoritmo (estados visitados, relajaciones, cortes, rondas, etc.).
2. La traza se envía al LLM con un prompt que le exige explicar **solo lo que aparece en la traza**, en lenguaje para principiantes. Esto limita las alucinaciones.
3. **Fallback:** si el LLM o la API falla, o se simula la desconexión, el sistema usa **plantillas deterministas** que rellenan la explicación con los datos de la traza. La interfaz indica qué fuente generó el texto.

El LLM se consume con `httpx` desde `explicador/cliente_ollama.py` (Ollama, ejecución local). El estado del servicio se consulta en `GET /api/explicar/estado`. `[Indicar el modelo de Ollama usado y cómo simular la desconexión]`.

## 5. Requisitos

- Python 3.10 o superior (probado en Windows con Python 3.15)
- `pip` y entorno virtual (`venv`)
- [Ollama](https://ollama.com) con un modelo descargado `[nombre del modelo]` (opcional: sin él se usa el fallback)

## 6. Instalación y despliegue

**Windows (PowerShell)**

```powershell
# 1. Clonar
git clone [URL_DEL_REPOSITORIO]
cd [NOMBRE_DEL_REPOSITORIO]

# 2. Entorno virtual
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# 3. Dependencias (fastapi, uvicorn, pydantic, httpx, pytest)
python -m pip install -r requirements.txt

# 4. Ejecutar desde la raíz del repositorio
python -m uvicorn backend.main:app --reload --port 8000
```

**macOS / Linux**

```bash
python3 -m venv .venv && source .venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn backend.main:app --reload --port 8000
```

Notas:

- Ejecutar el comando **desde la raíz** del repositorio: el módulo es `backend.main:app`, no `main:app`.
- Usar `python -m uvicorn` evita el error "uvicorn no se reconoce" cuando la carpeta `Scripts` no está en el PATH.
- Si PowerShell bloquea la activación del entorno virtual: `Set-ExecutionPolicy -Scope Process Bypass`.

Abrir <http://127.0.0.1:8000/> para la interfaz y <http://127.0.0.1:8000/docs> para la documentación interactiva (Swagger) de la API.

### Pruebas

```bash
python -m pytest                    # pruebas en tests/
```

## 7. API REST

> Los routers corresponden a los archivos de `backend/routers/`. Verificar el prefijo exacto de cada ruta en `/docs`; el único endpoint confirmado es `GET /api/explicar/estado`.

| Módulo | Método y ruta | Entrada (Pydantic) | Salida |
|---|---|---|---|
| 1 | `POST /api/[automatas/...]` | regex, cadena de prueba / lenguajes y operación | AFN-ε, AFD, traza, aceptada o rechazada |
| 2 | `POST /api/[grafos/...]` | aristas, origen, destino, algoritmos, heurística | camino, costo, nodos, ms, KB por algoritmo |
| 3 | `POST /api/[complejidad/benchmark]`, `POST /api/[complejidad/ast]` | algoritmos, n, semilla / código Python | tiempos, estado (completo o abortado) / análisis AST |
| 4 | `POST /api/[varillas/...]` | n, precios, tope recursivo | ingreso máximo, cortes, dp[j], tiempos |
| 5 | `POST /api/[probabilistas/...]` | n, k, tamaño del arreglo, corridas, semilla | veredicto, cota de error, métricas por corrida |
| IA | `POST /api/[explicar]` | traza JSON | explicación y fuente (`llm` o `fallback`) |

## 8. Experiencia de usuario

- Pestañas por módulo con carga de ejemplos de un clic.
- Visualización interactiva de autómatas (con navegación paso a paso y animación de traza), grafos (ruta resaltada y animación del orden de visita) y gráficas dinámicas de tiempo y error.
- Indicadores de carga durante las ejecuciones largas y mensajes de error limpios ante entradas inválidas.
- Los algoritmos exponenciales tienen límites de tamaño y tiempo (5 s) para no bloquear el servidor.

## 9. Estructura del repositorio

```
.
├── backend/
│   ├── main.py            # app FastAPI, registra routers y sirve el frontend
│   ├── schemas.py         # modelos Pydantic
│   ├── routers/           # complejidad, explicar, lenguajes, probabilistas, rutas, varillas
│   └── core/              # algoritmos y métricas
├── explicador/            # cliente_ollama.py y servicio (LLM + fallback)
├── frontend/              # index.html, css/, js/ (app.js, api.js, modulos_extra.js), vendor/
├── tests/
├── requirements.txt
└── README.md
```

## 10. Guía para la revisión técnica (10 min)

| Min | Qué mostrar | Criterio |
|---|---|---|
| 0:00–1:00 | Estructura del repo, routers y esquemas Pydantic; `/docs` | 1.1, 1.2, 6 |
| 1:00–2:00 | Instrumentación: `ast`, `perf_counter`, `tracemalloc` en el código | 1.3 |
| 2:00–3:30 | Módulo 1: `(a\|b)*abb`, cadena aceptada y rechazada con traza | 2.1 |
| 3:30–4:30 | Módulo 2: comparar A*, Dijkstra, BFS y DFS en vivo | 2.2 |
| 4:30–5:30 | Módulo 3: auditoría AST y TSP exacto vs voraz | 2.3 |
| 5:30–6:30 | Módulo 4: tabulación con cortes vs recursión | 3.1 |
| 6:30–7:30 | Módulo 5: Miller-Rabin vs Quicksort Las Vegas | 3.2 |
| 7:30–8:30 | Explicación con IA y luego con el LLM desconectado (fallback) | 4.1, 4.2 |
| 8:30–9:30 | Entradas inválidas, spinners y mensajes de error | 5.2 |
| 9:30–10:00 | Cierre y preguntas | 5.1 |

## 11. Autoevaluación contra la rúbrica

- [ ] 1.1 Routers REST independientes del frontend
- [ ] 1.2 Pydantic en todos los endpoints (entrada y salida)
- [ ] 1.3 `ast`, `perf_counter` y `tracemalloc` en uso real
- [ ] 2.1 Regex → AFN-ε → AFD con traza de estados
- [ ] 2.2 A*, Dijkstra, BFS y DFS con costo, KB y ms
- [ ] 2.3 Auditoría de bucles y TSP O(n!) vs O(n²)
- [ ] 3.1 Tabulación con reconstrucción de cortes vs recursión
- [ ] 3.2 Miller-Rabin (k rondas) vs Quicksort Las Vegas
- [ ] 4.1 Explicaciones con LLM basadas solo en la traza
- [ ] 4.2 Fallback automático con plantillas deterministas
- [ ] 5.1 Visualizaciones fluidas e interactivas
- [ ] 5.2 Spinners y errores claros
- [ ] 6.1 Repositorio compartido con p.daniel.vazquez@gmail.com
- [ ] 6.2 README completo y actualizado

## 12. Licencia y créditos

Proyecto académico. `[Institución, curso y periodo]`.

