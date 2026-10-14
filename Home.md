# 🌱 SURCO · Wiki del proyecto

**Sistema Unificado de Rotación de Cultivos con datos Orbitales**
Datos satelitales de la NASA convertidos en decisiones claras para los productores de Neiva, Huila.

![Estado](https://img.shields.io/badge/estado-Fase%202%20·%20MVP-E8833A?style=for-the-badge) ![Space Apps](https://img.shields.io/badge/NASA%20Space%20Apps-2026%20·%20Field%20Shift-1F5A8A?style=for-the-badge) ![NEIVA FEST](https://img.shields.io/badge/NEIVA%20FEST-Reto%20Innova%202026-2F6B3B?style=for-the-badge) ![Licencia](https://img.shields.io/badge/licencia-Apache%202.0-14202B?style=for-the-badge)

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-backend-009688?logo=fastapi&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-frontend-000000?logo=nextdotjs&logoColor=white) ![PostGIS](https://img.shields.io/badge/PostgreSQL-PostGIS-4169E1?logo=postgresql&logoColor=white) ![Earth Engine](https://img.shields.io/badge/Google-Earth%20Engine-34A853?logo=google&logoColor=white)

**Accesos rápidos:** [Repositorio](https://github.com/EdwinSteve/Nasa_2026_Nameless) · [Guía de inicio](#10-guía-de-inicio) · [Arquitectura](#6-arquitectura) · [Equipo](#12-equipo)

---

> 📌 **Nota:** esta página es la **fuente de verdad** del equipo. Si una cifra o decisión cambia, se actualiza aquí primero.

## Índice

| Producto y técnica | Equipo y operación |
|---|---|
| [1. Resumen en 30 segundos](#1-resumen-en-30-segundos) | [10. Guía de inicio](#10-guía-de-inicio) |
| [2. Estado del proyecto y hitos](#2-estado-del-proyecto-y-hitos) | [11. Cómo trabajamos](#11-cómo-trabajamos) |
| [3. El problema](#3-el-problema) | [12. Equipo](#12-equipo) |
| [4. La solución](#4-la-solución) | [13. Responsabilidad, privacidad y licencias](#13-responsabilidad-privacidad-y-licencias) |
| [5. Usuarios](#5-usuarios) | [14. Convocatorias y pitch](#14-convocatorias-y-pitch) |
| [6. Arquitectura](#6-arquitectura) | [15. Preguntas frecuentes](#15-preguntas-frecuentes) |
| [7. Datos](#7-datos) | [16. Glosario](#16-glosario) |
| [8. Ciencia y modelos](#8-ciencia-y-modelos) | [17. Bitácora y referencias](#17-bitácora-y-referencias) |
| [9. Diseño UI](#9-diseño-ui) |  |

---

## 1. Resumen en 30 segundos

| 🌎 El problema | 🛰️ La solución | 🌱 El impacto |
|---|---|---|
| Los productores de Neiva siembran y riegan con información incompleta, en un clima cada vez más golpeado por El Niño y La Niña. | SURCO lee los datos satelitales de la NASA del lote y le dice al productor **qué sembrar, cuándo, en qué orden y con cuánta agua**, con una probabilidad de éxito. | Menos pérdidas de cosecha, menos agua y fertilizante, suelos más sanos y decisiones en español sencillo, también por WhatsApp. |

> 💡 **En una frase:** **SURCO en una frase:** el productor dibuja su lote, dice qué le importa y recibe un plan de siembra con la fecha ideal, la probabilidad de que le vaya bien y el dato satelital que justifica cada decisión. Después, lo acompañamos desde el espacio hasta la cosecha.

[↑ Volver al índice](#índice)

---

## 2. Estado del proyecto y hitos

| Indicador | Estado |
|---|---|
| Fase | **Fase 2: desarrollo del MVP** |
| Próximo hito | Motor de datos validado · 16 oct 2026 |
| Sustentación | NEIVA FEST Reto Innova · Pitch Day 30 oct 2026 |
| Hackathon | NASA Space Apps Challenge · 14 y 15 nov 2026 · reto *Field Shift* |
| Repositorio | [EdwinSteve/Nasa_2026_Nameless](https://github.com/EdwinSteve/Nasa_2026_Nameless) |

```mermaid
gantt
    title Ruta de SURCO
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    section Sprints
    S1 Datos validados           :s1, 2026-10-12, 7d
    S2 Motor y modelo de pesos   :s2, 2026-10-19, 7d
    S3 Integración API y mapa    :s3, 2026-10-26, 7d
    S4 Validación y demo         :s4, 2026-11-02, 7d
    Ensayo y congelamiento       :e1, 2026-11-09, 5d
    section Hitos
    Pitch NEIVA FEST             :milestone, 2026-10-30, 0d
    Space Apps                   :crit, h1, 2026-11-14, 2d
```

> ❗ **Importante:** El **9 de noviembre** se congela el alcance. Lo que no esté terminado se presenta como visión, no se improvisa en el hackathon.

[↑ Volver al índice](#índice)

---

## 3. El problema

Neiva combina el valle cálido del Magdalena (arroz, maíz) y las laderas de corregimientos como Vegalarga y San Luis (café, fríjol, frutales). Ambas zonas comparten una alta exposición a la variabilidad climática.

| Cifra | Dato | Fuente |
|---|---|---|
| **312.696 ha** | Área sembrada en el Huila (café, arroz, plátano, maíz, fríjol y cacao a la cabeza) | UPRA, EVA 2022 |
| **82.838 ha** | Frontera agrícola de Neiva, entre las cuatro mayores del departamento | UPRA, SIPRA |
| **Sequía en el Huila** | Déficit hídrico en arroz y maíz durante El Niño 2023-2024 | UPRA, boletín dic. 2023 |
| **~314.000 ha** | Cultivos afectados en Colombia por El Niño 2023-2024 | PMU-UNGRD |

| Causa | Consecuencia |
|---|---|
| Siembra por costumbre o calendario | Ciclos en épocas de alto riesgo y cosechas perdidas |
| Riego sin medir lo que pide el cultivo | Agua y bombeo desperdiciados |
| Monocultivo continuo | Suelo cansado y más fertilizante |
| Datos de la NASA en formato científico | La información existe, pero el campesino no la puede usar |

[↑ Volver al índice](#índice)

---

## 4. La solución

```mermaid
flowchart LR
    A["Decidir<br/>qué sembrar"] --> B["Sembrar<br/>en la ventana óptima"]
    B --> C["Vigilar<br/>desde el satélite"]
    C --> D["Cosechar"]
    D --> E["Aprender<br/>para la próxima temporada"]
    E --> A
```

| Funcionalidad | Qué recibe el productor | MVP |
|---|---|---|
| Registro y lote | Cuenta con su celular; lote dibujado en el mapa, por coordenadas o caminando el borde | ✅ |
| Ficha del lote | Clima, humedad de la tierra, lluvia, verdor y suelo, cada dato con su fuente | ✅ |
| Ranking de cultivos | Qué cultivos le convienen a su lote, de 0 a 1 | ✅ |
| Ventana de siembra | "Siembre entre el 8 y el 22 de marzo: 8 de cada 10 años le va bien" | ✅ |
| Simulador | Qué pasa si llueve menos o hace más calor | ✅ |
| Seguimiento y alertas | Aviso cuando el cultivo va mal o la tierra se seca | ✅ |
| Asistente | Preguntas por texto o voz, en español sencillo | ✅ |
| Salud del suelo | Índice 0–100 actual y con la rotación | ✅ |
| Mi finca desde el espacio | Time-lapse del lote desde 1985 | ✅ |
| Vista regional | Qué se va a sembrar en el municipio, contra la sobreoferta | 🔭 Visión |

**Diferenciales:** ventana de siembra probabilística · plan vivo hasta la cosecha · validación con rendimientos oficiales del Huila · componente de importancia cultural · WhatsApp por voz.

[↑ Volver al índice](#índice)

---

## 5. Usuarios

| Usuario | Qué necesita | Implicación de diseño |
|---|---|---|
| 👨‍🌾 **Productor** (30–65 años, celular Android, uso al sol, señal débil) | Saber qué hacer esta semana y qué sembrar | Una acción por pantalla, letra grande, sin jerga, funciona sin conexión |
| 🧑‍🔬 **Técnico agropecuario** | Acompañar a varios productores | Ver, comentar y ajustar planes |
| 🏛️ **Asociaciones y Alcaldía** | Visión del territorio | Agregados anónimos por municipio |

**Persona de diseño:** Don Ernesto Ramírez, finca "La Esperanza", Fortalecillas, lote de 6,4 ha con maíz. *(Ficticio, para diseño y demo.)*

[↑ Volver al índice](#índice)

---

## 6. Arquitectura

Monolito modular en **FastAPI**: **un solo código** que se despliega como **dos procesos**, la API (atiende al usuario) y el worker (tareas largas y programadas). Cada módulo aplica puertos y adaptadores donde hay entrada o salida; el dominio queda puro y se prueba sin red.

### Contenedores

```mermaid
flowchart TB
    subgraph Usuarios
        PWA["App PWA<br/>Next.js + MapLibre"]
        WA["WhatsApp Business API"]
    end
    subgraph SURCO["SURCO (un solo código)"]
        API["Proceso API<br/>FastAPI"]
        WK["Proceso worker<br/>tareas y programador"]
    end
    subgraph Persistencia
        PG[("PostgreSQL + PostGIS + pgvector<br/>datos, series en caché, documentos RAG")]
        RD[("Redis<br/>cola de tareas y caché caliente")]
        OBJ[("Almacenamiento de objetos<br/>rasters, time-lapse, semilla demo")]
    end
    subgraph Externos
        NASA["NASA POWER · Earth Engine · Earthdata"]
        OTROS["SoilGrids · Open-Meteo · NOAA CPC"]
        LLM["Proveedor LLM"]
    end
    PWA -->|HTTPS| API
    WA -->|webhook| API
    API -->|encola| RD
    RD --> WK
    API --> PG
    WK --> PG
    WK --> OBJ
    WK --> NASA
    WK --> OTROS
    API -->|solo valores del motor| LLM
    WK -->|alertas| WA
```

**Reglas que hacen consistente la arquitectura**
1. **Solo el worker llama a fuentes externas de datos.** La API nunca espera a la NASA: encola la tarea y el cliente ve el progreso.
2. **Los módulos se hablan por su interfaz pública**, nunca leyendo las tablas de otro módulo.
3. **Los datos persistentes viven en PostgreSQL**; Redis es solo cola y caché caliente, y puede vaciarse sin perder nada.
4. **El LLM recibe únicamente valores calculados por el motor**, sin datos personales.

### Flujo: lote nuevo hasta plan

```mermaid
sequenceDiagram
    actor P as Productor
    participant API
    participant RD as Redis
    participant WK as Worker
    participant PG as PostgreSQL
    P->>API: POST /lotes (polígono)
    API->>PG: guarda lote validado
    API->>RD: encola diagnosticar(lote)
    API-->>P: 202 + id de tarea
    WK->>RD: toma la tarea
    WK->>PG: ¿series de la celda en caché?
    WK->>WK: consulta fuentes faltantes y valida (6 capas)
    WK->>PG: guarda diagnóstico versionado
    P->>API: GET /tareas/{id} (progreso)
    API-->>P: diagnóstico listo
    P->>API: POST /lotes/{id}/planes
    API->>RD: encola planificar(lote)
    WK->>PG: guarda plan recomendado
```

### Módulos

| Módulo | Responsabilidad | ¿Toca el exterior? | Corre en |
|---|---|---|---|
| `identidad` | Registro, sesión por celular, roles, consentimiento | No | API |
| `predios` | Fincas, lotes, geometrías e historial | No | API |
| `datos_tierra` | Adaptadores de fuentes, validación, caché por celda | Sí (adaptadores) | Worker |
| `motor_agronomico` | GDD, ET0, balance hídrico, índice IP | No (dominio puro) | Worker |
| `pronostico` | Años análogos, ENSO, ensamble | Usa `datos_tierra` | Worker |
| `planificador` | Rotaciones y ventana de siembra | No | Worker |
| `monitoreo` | Seguimiento semanal programado | Usa `datos_tierra` | Worker |
| `notificaciones` | Alertas por la app y WhatsApp | Sí (adaptador WhatsApp) | Worker |
| `asistente` | LLM con RAG y verificación de cifras | Sí (adaptador LLM) | API |
| `regional` | Agregados anónimos por municipio | No | API (lee su propia vista) |

`regional` no consulta los planes de otros usuarios: recibe el evento *PlanAceptado* y actualiza su propia vista agregada, que solo publica zonas con 5 o más lotes.

| Atributo | Meta | Táctica |
|---|---|---|
| Rendimiento | Ficha básica (POWER + SoilGrids) en menos de 10 s; diagnóstico completo en segundo plano; lote en caché en menos de 1 s | Tareas asíncronas, caché por celda |
| Disponibilidad en demo | Funciona sin internet | Semilla demo cargada en PostgreSQL |
| Trazabilidad | 100 % de valores con procedencia | Campo `procedencia` obligatorio |
| Modificabilidad | Cambiar una fuente sin tocar el dominio | Puertos y adaptadores en `datos_tierra` |

### Decisiones de arquitectura (ADR)

| ADR | Decisión | Motivo |
|---|---|---|
| 001 | Monolito modular | Límites claros con poco costo operativo |
| 002 | Motor explicable + capa probabilística | Validable sin un gran dataset etiquetado |
| 003 | Earth Engine con respaldo en Earthdata | Reducción por polígono en el servidor |
| 004 | Semilla demo en PostgreSQL, no en Redis | Persistente y disponible sin red |
| 005 | El LLM solo narra, el motor calcula | Sin cifras inventadas |
| 006 | PostgreSQL + PostGIS | Geometrías e índices espaciales |
| 007 | Puertos y adaptadores en módulos con E/S | Cambiar una fuente sin tocar el dominio |
| 008 | Puerta agronómica en el índice IP | La cultura no puede imponerse al clima |
| 009 | API y worker: un código, dos procesos | Tareas largas sin bloquear al usuario |
| 010 | pgvector en lugar de ChromaDB | Un componente menos que operar |
| 011 | Diagnóstico asíncrono con progreso | Las fuentes satelitales pueden tardar más de 10 s |
| 012 | Módulos se comunican por interfaz y eventos | Evitar acoplamiento entre tablas |

**Plantilla para un ADR nuevo:** contexto · decisión · consecuencias · alternativas descartadas.

### Modelo de datos

```mermaid
erDiagram
    USUARIO ||--o{ FINCA : posee
    USUARIO ||--|| PREFERENCIAS : define
    FINCA ||--o{ LOTE : contiene
    LOTE ||--o{ HISTORIAL_CULTIVO : registra
    LOTE ||--o{ DIAGNOSTICO : "versiona (fecha)"
    LOTE ||--o{ OBSERVACION : "seguimiento semanal"
    LOTE ||--o{ PLAN_ROTACION : recibe
    PLAN_ROTACION ||--|{ ETAPA_PLAN : compone
    PLAN_ROTACION ||--o{ ESCENARIO : simula
    ETAPA_PLAN }o--|| CULTIVO : usa
    CULTIVO ||--|{ REQ_FENOLOGICO : define
    ETAPA_PLAN ||--o{ ALERTA : genera
    CELDA_CLIMA ||--o{ LOTE : cubre
```

- `DIAGNOSTICO` se **versiona**: un lote tiene varios, uno por fecha de cálculo, y el plan guarda cuál usó.
- `OBSERVACION` cuelga del **lote**, para vigilarlo aunque no tenga plan; se cruza con la etapa por fecha.
- `CELDA_CLIMA` guarda la serie de POWER una vez por celda y la comparten todos los lotes que caen en ella.
- Geometrías en EPSG:4326 · toda columna `jsonb` de datos externos lleva `procedencia` · los datos personales viven solo en `USUARIO`.

### API v1

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/auth/codigo` · `/auth/verificar` | Inicio de sesión con código al celular |
| POST | `/fincas` | Crear finca |
| POST | `/fincas/{id}/lotes` | Crear lote con GeoJSON o coordenadas |
| POST | `/lotes/{id}/diagnostico` | Encola el diagnóstico (202 + id de tarea) |
| GET | `/lotes/{id}/diagnostico` | Último diagnóstico con procedencia |
| GET | `/tareas/{id}` | Progreso de una tarea |
| GET | `/lotes/{id}/ranking-cultivos` | Índice IP por cultivo |
| POST | `/lotes/{id}/planes` | Encola el cálculo de rotaciones |
| GET | `/planes/{id}` | Plan con explicación |
| GET | `/planes/{id}/ventana-siembra?cultivo=` | Probabilidad por fecha |
| POST | `/planes/{id}/escenarios` | Recalcula con lluvia y temperatura |
| POST | `/planes/{id}/aceptar` · `/sembrar` | Cambios de estado |
| GET | `/lotes/{id}/seguimiento` | Verdor real vs. esperado y balance hídrico |
| GET | `/alertas` | Alertas del usuario |
| POST | `/asistente/mensajes` | Chat anclado en el lote |
| POST | `/webhooks/whatsapp` | Mensajes entrantes de WhatsApp |
| GET | `/regional/{municipio}` | Agregado anónimo |

Documentación interactiva en `/docs` con el servidor corriendo.

[↑ Volver al índice](#índice)

---

## 7. Datos

> 📌 **Nota:** **Regla de oro:** ningún dato entra al motor sin procedencia (fuente, versión, resolución y fecha).

| Fuente | Prioridad | Nivel | Para qué |
|---|---|---|---|
| 🛰️ SMAP L4 · humedad del suelo | 93 | 🔴 Crítico | Cuándo regar hoy |
| 🛰️ NASA POWER · clima desde 1981 | 80 | 🔴 Crítico | Grados-día, evapotranspiración, años análogos |
| 📘 Raíz y factor p (FAO-56) | 73 | 🟠 Alto | Agua disponible por cultivo |
| 🛰️ GPM IMERG · lluvia | 73 | 🟠 Alto | Lluvia cercana al lote |
| 🛰️ MODIS NDVI | 66 | 🟠 Alto | Historia de vigor |
| 🛰️ HLS NDVI 30 m | 60 | 🟠 Alto | Seguimiento del lote |
| 🌍 SoilGrids · suelo | 54 | 🟠 Alto (habilitador) | pH, textura y agua que guarda el suelo |
| 🛰️ GRACE-FO · agua regional | 30 | 🟡 Medio | Contexto en el pitch |
| 🛰️ ECOSTRESS | 26 | ⚪ Bajo | Fuera del MVP |

### Detalles técnicos de cada fuente

**NASA POWER** · `https://power.larc.nasa.gov/api/temporal/daily/point` · parámetros `T2M_MAX, T2M_MIN, PRECTOTCORR, RH2M, WS2M, ALLSKY_SFC_SW_DWN, GWETROOT` · siempre `community=AG` · `-999` = vacío · celdas de ~55 km, caché por celda.

**SoilGrids** · `sand, silt, clay, soc, cfvo, bdod, phh2o, cec, nitrogen` hasta 100 cm con percentiles · **no tiene profundidad del suelo** (se usa la raíz del cultivo) · el nitrógeno es total, solo como indicador · factores: pH ÷ 10, soc ÷ 10, nitrogen ÷ 100, bdod ÷ 100, cec ÷ 10, cfvo ÷ 10, texturas ÷ 10.

**Earth Engine** (verificar versiones) · SMAP `NASA/SMAP/SPL4SMGP/...` · IMERG `NASA/GPM_L3/IMERG_V07` · MODIS `MODIS/061/MOD13Q1` y `MOD11A2` · HLS `NASA/HLS/HLSL30/v002` y `HLSS30/v002`.

**Complementarias** · pronóstico de corto plazo (Open-Meteo) · ENSO (NOAA CPC) · rendimientos EVA (UPRA) · precios SIPSA (DANE) · estaciones IDEAM.

### Motor de consulta y validación · Julián, Jhon y Daniela

**Seis capas:** contrato · completitud (alerta si hay más de 5 % vacío) · rangos físicos · unidades · consistencia entre fuentes · procedencia.

| ID | Prueba | Criterio |
|---|---|---|
| CP-01 | POWER Neiva 1981 a hoy | Menos de 1 % vacío |
| CP-02 | POWER fecha de ayer | -999 convertido y marcado |
| CP-03 | pH SoilGrids 0–30 cm | Entre 3,5 y 9 |
| CP-04 | Polígono de 2 ha | Error de área menor a 1 % |
| CP-05 | Polígono que se cruza | Rechazo con mensaje claro |
| CP-06 | Dos lotes, misma celda | Una sola llamada |
| CP-07 | API caída | Caché en menos de 2 s |
| CP-08 | Lluvia POWER vs. IMERG | Correlación mínima de 0,6 (a confirmar) |

**Metas:** ficha básica de un lote nuevo en menos de 10 s · lote en caché en menos de 1 s · 100 % con procedencia · 0 llamadas repetidas por celda.

[↑ Volver al índice](#índice)

---

## 8. Ciencia y modelos

### Índice de prioridad de cultivo

```
IP = 0,45·P + 0,35·M + 0,20·C
```

| Componente | Peso | Qué mide |
|---|---|---|
| **P** · Nivel productivo | 0,45 | Rendimiento esperado en ese sector ÷ percentil 90 del Huila × aptitud del suelo |
| **M** · Clima | 0,35 | Crecimiento (0,20) y floración (0,15) con funciones trapezoidales |
| **C** · Cultura | 0,20 | 0,40·área + 0,30·tradición + 0,30·seguridad alimentaria |

> ⚠️ **Atención:** **Puerta agronómica:** si crecimiento o floración puntúan menos de 0,2, el cultivo queda **no apto**. Ejemplo: café en el valle de Neiva, cultura 0,95 pero crecimiento 0,10.

| Valle (~450 m) | IP | Ladera (~1.300–1.700 m) | IP |
|---|---|---|---|
| Arroz (riego) | 0,83 | Café | 0,88 |
| Maíz | 0,71 | Fríjol | 0,76 |
| Sorgo | 0,67 | Maíz | 0,66 |
| Café | no apto | Arroz | no apto |

*Valores ilustrativos hasta tener los datos reales del motor.*

### Modelo predictivo
40 escenarios climáticos por lote: los primeros 16 días con pronóstico corregido y el resto con **años análogos de POWER (1981 a hoy)** ponderados por la fase de **El Niño o La Niña**. El resultado es la probabilidad de éxito de cada cultivo por fecha de siembra, que se muestra como "8 de cada 10 años". La rotación se optimiza con búsqueda en haz sobre más de 30 millones de combinaciones. La calibración se valida con el puntaje de Brier y con rendimientos EVA.

### Fórmulas del motor agronómico

| Fórmula | Expresión | Para qué |
|---|---|---|
| Grados-día | `max(0, (min(Tmax,Ttope) + max(Tmin,Tbase))/2 − Tbase)` | Etapas y cosecha |
| ET0 FAO-56 | Penman-Monteith con variables de POWER | Agua que pide la atmósfera |
| ET del cultivo | `ETc = Kc · ET0` | Agua que pide el cultivo |
| Lluvia efectiva | `P(125 − 0,2P)/125` si P ≤ 250 mm/mes | Lluvia aprovechable |
| Agua total disponible | `1000·(θ33 − θ1500)·Zr·(1 − cfvo/100)` | Tanque de agua del suelo |
| Agua aprovechable | `RAW = p · TAW` | Cuándo regar |
| Intervalo de riego | `RAW / ETc`; `mm × 10 = m³/ha` | Frecuencia y volumen |
| Balance diario | `Dr = Dr−1 − Pe − I + ETc` | Riego y alertas |
| Estrés | `Ks = (TAW − Dr)/((1 − p)·TAW)` | Cuánto sufre el cultivo |
| NDVI | `(NIR − Rojo)/(NIR + Rojo)` | Verdor del cultivo |

**Referencia (suelo franco, 5 mm/día):** maíz riega cada ~16 días (RAW 78 mm) · fríjol cada ~9 días (RAW 45 mm). Mismo lote, distinto manejo.

### Catálogo de cultivos (valores de referencia por validar)

| Cultivo | T óptima | Agua | Zr | p | Zona |
|---|---|---|---|---|---|
| Arroz (riego) | 25–30 °C | 1.000–1.800 mm/ciclo | 0,5–1,0 m | especial | Valle |
| Maíz | 20–30 °C | 500–800 mm/ciclo | 1,0 m | 0,55 | Valle y ladera |
| Sorgo | 25–32 °C | 400–600 mm/ciclo | 1,0 m | 0,55 | Valle |
| Soya | 20–30 °C | 450–700 mm/ciclo | 0,9 m | 0,50 | Valle |
| Fríjol | 17–25 °C | 300–500 mm/ciclo | 0,7 m | 0,45 | Ladera |
| Cacao | 22–30 °C | 1.500–2.500 mm/año | — | — | Valle húmedo |
| Café arábica | 18–22 °C | 1.600–2.500 mm/año | — | — | 1.200–2.000 m |
| Aguacate Hass | 15–24 °C | 1.200–1.600 mm/año | — | — | Ladera alta |

Archivo fuente: `data/cultivos_catalogo.json`. Validar con Agrosavia, Fedearroz, Fenalce, Cenicafé y un agrónomo.

[↑ Volver al índice](#índice)

---

## 9. Diseño UI

| Principio | En la práctica |
|---|---|
| Una acción por pantalla | Botón grande abajo |
| Sin jerga | "Humedad de la tierra", "verdor del cultivo" |
| Probabilidad como frecuencia | "8 de cada 10 años le va bien" |
| Métricas como logros | "Tu suelo ganó 48 kg de nitrógeno" |
| Datos con fuente | Chip "Dato NASA" en cada valor satelital |
| Uso al sol | Letra de 18 px o más, áreas táctiles de 56 px |

**Paleta**

![](https://img.shields.io/badge/Campo-1F4D2B?style=for-the-badge) ![](https://img.shields.io/badge/Crecimiento-6DBE7A?style=for-the-badge) ![](https://img.shields.io/badge/Sol-E8833A?style=for-the-badge) ![](https://img.shields.io/badge/Agua-4A90C8?style=for-the-badge) ![](https://img.shields.io/badge/Suelo-8B5E34?style=for-the-badge) ![](https://img.shields.io/badge/Crema-F7F3EA?style=for-the-badge&labelColor=F7F3EA&color=F7F3EA)

`#1F4D2B` campo · `#6DBE7A` crecimiento · `#E8833A` sol · `#4A90C8` agua · `#8B5E34` suelo · `#F7F3EA` fondo · `#14202B` texto · Tipografía: Nunito (títulos) e Inter (texto).

**Navegación:** Inicio · Mis lotes · Plan de siembra · Asistente · Perfil. Mockups generados en Stitch.

[↑ Volver al índice](#índice)

---

## 10. Guía de inicio

```bash
git clone https://github.com/EdwinSteve/Nasa_2026_Nameless.git
cd Nasa_2026_Nameless
cp .env.example .env                  # credenciales Earthdata, Earth Engine y LLM
docker compose up -d db redis
cd backend && pip install -r requirements.txt
uvicorn app.api:app --reload        # proceso API
python -m app.worker                 # proceso worker (otra terminal)
cd ../frontend && npm ci && npm run dev
```

| Necesitas | Dónde |
|---|---|
| Python 3.11, Node LTS, Docker | Instalación local |
| Cuenta NASA Earthdata | https://urs.earthdata.nasa.gov |
| Proyecto Google Earth Engine | Registro de uso no comercial |
| Modo sin internet | `SURCO_DEMO_MODE=true` |

> 🚫 **Precaución:** Nunca subas `.env`, credenciales ni datos personales al repositorio.

### Estructura del repositorio

```
Nasa_2026_Nameless/
├── docs/                    documentación técnica y AI_USE.md
├── data/                    cultivos_catalogo.json
├── lecciones/               scripts de aprendizaje
├── backend/
│   ├── app/
│   │   ├── api.py           arranque del proceso API
│   │   ├── worker.py        arranque del proceso worker
│   │   ├── core/            configuración, seguridad, base de datos, cola
│   │   ├── shared/          unidades, procedencia, eventos, errores
│   │   └── modules/         un módulo por dominio
│   ├── seeds/demo/          semilla de lotes demo
│   └── tests/
├── frontend/                Next.js + MapLibre
└── docker-compose.yml       api, worker, db, redis
```
*Estructura objetivo; ajustarla si el repositorio real difiere.*

[↑ Volver al índice](#índice)

---

## 11. Cómo trabajamos

| Tema | Regla |
|---|---|
| Ramas | `main` estable · `feat/g1-adaptador-smap` · `fix/...` · `docs/...` |
| Commits | Conventional Commits en español: `feat(motor): agrega índice IP` |
| Pull requests | Pequeños, con una revisión y la integración continua en verde |
| Issues | Etiquetas `G1-datos` a `G5-pitch`, `bug`, `catalogo`, `docs`; con responsable y criterio de aceptación |
| Código | Python con `black` y `ruff`; TypeScript con `eslint` y `prettier`; sin números mágicos |
| Rituales | Reporte diario asíncrono · integración los viernes (30 min) · planeación los lunes |

**Definición de terminado**
- [ ] En `main` con revisión de otro integrante
- [ ] Pruebas en verde en la integración continua
- [ ] Todo número visible tiene procedencia
- [ ] Funciona en celular (380 px) y con la caché demo
- [ ] Documentación actualizada

**Pruebas:** unitarias del motor (pytest, cobertura mínima del 80 %) · integración de adaptadores con respuestas simuladas · extremo a extremo con Playwright · validación científica con backtesting.

[↑ Volver al índice](#índice)

---

## 12. Equipo

| Integrante | Rol | Grupo |
|---|---|---|
| **Edwin Steve Suarez Rivera** | Representante y líder · arquitectura y modelo de pesos | G2 Motor · G5 Pitch |
| **Julián Enrique Buitrago Charry** | Developer · motor de consulta de datos | G1 Datos |
| **Jhon Alexander Gómez Trujillo** | Developer · motor de consulta de datos | G1 Datos |
| **Carlos Esteban Castro Caicedo** | Developer · plataforma | G3 Producto |
| **Daniela Tovar** | Ingeniera de Datos | G1 Datos |

| Grupo | S1 (12–18 oct) | S2 (19–25 oct) | S3 (26 oct–1 nov) | S4 (2–8 nov) |
|---|---|---|---|---|
| G1 Datos | POWER, SoilGrids y 8 pruebas | SMAP e IMERG | NDVI y caché | 5 lotes demo |
| G2 Motor | GDD, ET0, balance | Índice IP | Rotación y ventana | Calibrar pesos |
| G3 Producto | Wireframes y registro | Mapa con polígono | Ficha y ranking | Simulador y móvil |
| G4 Validación | 5 productores | Encuesta cultural | Backtesting EVA | Prueba con usuarios |
| G5 Pitch | Guion | Página del proyecto | Grabación | Video v1 |

*Grupos propuestos; G4 sin responsable asignado.* Contacto: edwinstevesuarezrivera@gmail.com

[↑ Volver al índice](#índice)

---

## 13. Responsabilidad, privacidad y licencias

| Tema | Compromiso |
|---|---|
| 🔒 Ley 1581 de 2012 | Autorización expresa, datos mínimos, derecho a borrar la cuenta; la ubicación nunca se publica (agregados de 5 o más lotes) |
| ⚖️ Sesgos | Componente cultural, probabilidades con rango, normalización de rendimientos |
| 🤖 LLM | Solo explica números del motor; no recibe datos personales |
| 🧑‍🌾 Supervisión humana | Decide el productor; el técnico puede revisar y ajustar |
| 🧾 Auditoría | Cada recomendación guarda versión, entradas y procedencia |

| Componente | Licencia |
|---|---|
| Código SURCO | Apache 2.0 |
| Datos NASA | Datos abiertos, con citación |
| SoilGrids | CC-BY 4.0 |
| Earth Engine y Open-Meteo | Uso no comercial; uso comercial requiere licencia |

> Datos: NASA POWER, SMAP, GPM IMERG, MODIS, HLS, ISRIC SoilGrids, NOAA CPC, UPRA y DANE. SURCO no es un producto oficial de la NASA. El uso de IA en el desarrollo se registra en `docs/AI_USE.md`.

[↑ Volver al índice](#índice)

---

## 14. Convocatorias y pitch

| | NASA Space Apps 2026 | NEIVA FEST Reto Innova 2026 |
|---|---|---|
| Reto o ámbito | *Field Shift* | Económico & Productivo |
| Fecha clave | 14–15 nov (envío 23:59 del 15) | Pitch Day 30 oct |
| Equipo | Hasta 6 | 5 personas |
| Evalúa | Impact, Creativity, Validity, Relevance, Presentation | Documento técnico, anexos y pitch |
| Entrega | Página, video, repositorio y demo | Anexos 2 a 5 y 10 diapositivas (~6 min 20 s) |

**Demo en tres clics:** abrir un lote demo → ver el plan y su porqué → mover la lluvia a −30 % y ver cómo cambia. **Plan B:** video grabado.

**Metas del piloto (6 meses):** 30 productores · 50 lotes con plan · 20 % menos agua de riego · 80 % entiende la recomendación. **Costos:** prototipo menor a 60 USD; operación de 115 a 335 USD al mes por cada 1.000 usuarios.

> ❗ **Importante:** Las cifras, metas y costos deben ser iguales en todos los documentos. Si cambian, se actualizan primero aquí.

[↑ Volver al índice](#índice)

---

## 15. Preguntas frecuentes

**¿POWER no es muy grueso para un lote?**

Sí. El clima se trata como "de la zona" y el estado del lote viene de HLS a 30 m, con corrección de sesgo usando IMERG y la temperatura de MODIS.

**¿Cómo pronostican el clima a cuatro meses?**

No día a día: con 40 escenarios de años análogos ponderados por el pronóstico de El Niño o La Niña, calibrados con el puntaje de Brier.

**¿El asistente puede inventar algo?**

No decide ni calcula: solo explica números del motor, y una verificación bloquea cifras que no estén en el contexto.

**¿Qué pasa con las nubes?**

Compuestos de varias fechas y MODIS de respaldo; radar como mejora futura.

**¿Cómo se sostiene si es gratis?**

Convenios con la Alcaldía, la Secretaría de Agricultura, la extensión agropecuaria (Ley 1876 de 2017), gremios y banca agropecuaria.

**¿Dónde cambio un parámetro de un cultivo?**

En `data/cultivos_catalogo.json`, con un issue que cite la fuente. Nunca en el código.


[↑ Volver al índice](#índice)

---

## 16. Glosario

### Términos clave

| Término | Significado |
|---|---|
| **Años análogos** | Años pasados con clima parecido al actual |
| **ENSO / ONI** | El Niño-Oscilación del Sur y su índice oficial |
| **ET0 / ETc** | Agua que pide la atmósfera / el cultivo |
| **EVA** | Rendimientos oficiales por municipio |
| **GDD** | Calor acumulado que mueve las etapas del cultivo |
| **HLS** | Landsat y Sentinel-2 armonizados a 30 m |
| **IMERG** | Lluvia satelital de la misión GPM |
| **IP** | Índice de prioridad de cultivo |
| **ISS** | Índice de salud del suelo |
| **Kc** | Coeficiente de agua del cultivo por etapa |
| **NDVI** | Verdor del cultivo |
| **Procedencia** | Fuente, versión, resolución y fecha de un dato |
| **Puerta agronómica** | Regla que descarta cultivos que el clima no permite |
| **RAW / TAW** | Agua aprovechable sin estrés / agua total del suelo para la raíz |
| **SMAP** | Misión NASA de humedad del suelo |

[↑ Volver al índice](#índice)

---

## 17. Bitácora y referencias

| Fecha | Avance |
|---|---|
| Oct 2026 | Wiki del proyecto · prompts de UI en Stitch · pitch NEIVA FEST · anexos 2 a 5 |
| 9 oct 2026 | Plan de validación del motor, modelo de pesos y Fase 2 por grupos |
| Sep–Oct 2026 | Informe de fuentes y fórmulas · módulo NASA POWER |
| 28 sep 2026 | Documentación base: arquitectura, motor, fuentes, viabilidad y plan |

**Referencias:** FAO-56 (Allen et al., 1998) · Saxton y Rawls (2006) · FAO ECOCROP · UPRA, Microanálisis EVA 2023 Huila · UPRA, Boletín Agroclimático dic. 2023 · PMU-UNGRD El Niño 2023-2024 · NASA POWER · NASA Earthdata · ISRIC SoilGrids · NOAA CPC · Ley 1581 de 2012 · Ley 1876 de 2017.

**Documentos del repositorio:** `README.md` · `docs/01` a `docs/08` · `docs/AI_USE.md` · `data/cultivos_catalogo.json`.

**Cómo editar esta página:** si una cifra cambia, se cambia aquí primero · sin documentos, teléfonos ni direcciones · registrar cambios importantes en la bitácora.

[↑ Volver al índice](#índice)

---

**SURCO** · Neiva, Huila · 2026 · Hecho con datos abiertos de la NASA · SURCO no es un producto oficial de la NASA.
