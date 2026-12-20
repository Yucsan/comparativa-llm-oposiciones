# 🧪 El experimento: comparativa de modelos de IA

[![CI](https://github.com/Yucsan/comparativa-llm-oposiciones/actions/workflows/ci.yml/badge.svg)](https://github.com/Yucsan/comparativa-llm-oposiciones/actions/workflows/ci.yml)

**[Read this README in English](README.en.md)**

**Aquí medimos qué modelo y qué instrucciones (prompts) funcionan mejor**, con 80 anuncios del BOE
etiquetados a mano. **No es la web.**

👉 La aplicación que funciona está en [buscador-oposiciones-andalucia](https://github.com/Yucsan/buscador-oposiciones-andalucia).

<p align="center">
  <a href="https://yucsan.github.io/buscador-oposiciones-andalucia/"><img src="docs/boton-web.svg" width="440" alt="Ver la web funcionando"></a><br>
  <sub>Se actualiza sola de lunes a sábado. No hay que instalar nada.</sub>
</p>

## Por qué hicimos esto

**El problema:** las oposiciones se publican repartidas entre varios boletines (BOE, BOP, BOJA), en textos
largos y sin un formato común, y revisarlos a mano cada día no es viable. **El objetivo:** un sistema que
lea los anuncios y extraiga solo lo que importa: qué plaza es y si te puedes presentar.

Antes de construir la web había que responder con datos a una pregunta: **¿puede una IA pequeña y gratuita,
en un portátil sin GPU, hacer esto con fiabilidad?** Este repositorio es esa respuesta. Empieza por el BOE;
BOP y BOJA quedan para más adelante.

## Resultados

80 anuncios etiquetados · portátil **sin GPU** (Intel i5-13420H, 16 GB) · Ollama 0.40 · temperatura 0.
Datos completos en [`experimentos/experimentos.csv`](experimentos/experimentos.csv).

| Modelo | Prompt | Acierto 5/5 campos | Categoría | F1 macro categoría | Acceso | "Puedo presentarme" precisión / recall | Rechazadas por guardrail | Latencia media |
|---|---|---|---|---|---|---|---|---|
| Qwen2.5 1.5B | v1 | 4 % | 21 % | 0,15 | 62 % | 91 % / 81 % | 30 % | 13,8 s |
| Qwen2.5 1.5B | v2 | 16 % | 29 % | 0,23 | 38 % | 79 % / 50 % | 50 % | 26,5 s |
| Qwen2.5 1.5B | v3 | 42 % | 57 % | 0,38 | 76 % | 87 % / 87 % | 10 % | 5,6 s |
| Qwen2.5 3B | v1 | 39 % | 42 % | 0,33 | 78 % | 90 % / 90 % | 14 % | 10,4 s |
| Qwen2.5 3B | v2 | 55 % | 62 % | 0,58 | 74 % | 88 % / 85 % | 11 % | 11,0 s |
| **Qwen2.5 3B** | **v3** | **62 %** | **74 %** | **0,63** | **82 %** | **89 % / 98 %** | **1 %** | **11,6 s** |
| Qwen2.5 1.5B | v4 | 29 % | 56 % | 0,45 | 81 % | 83 % / 100 % | 0 % | 5,5 s |
| Qwen2.5 3B | v4 | 46 % | 69 % | 0,54 | 89 % | 92 % / 87 % | 0 % | 9,9 s |

Una respuesta rechazada por el guardrail cuenta como fallo en todas las métricas.

**Lo que se aprende:**

1. **El guardrail encontró el fallo del prompt.** En la primera prueba, el modelo de 1.5B copiaba el ejemplo
   del prompt v2 ("Auxiliar Administrativo/a") como nombre de la plaza en anuncios de otras plazas. La
   validación anti-alucinación lo rechazó (el 50 % de las respuestas). El prompt v3 es v2 sin ese ejemplo:
   el acierto pasa del 16 % al 42 % con el modelo pequeño y del 55 % al 62 % con el de 3B.
2. **Un prompt mejor compensa un modelo más pequeño:** 1.5B + v3 (42 %) supera a 3B + v1 (39 %) y es
   el doble de rápido.
3. **Para el uso real ("¿me puedo presentar?")**, 3B + v3 encuentra el 98 % de las convocatorias abiertas
   (recall), con un 89 % de precisión.
4. **Arreglar los casos que ves no es lo mismo que mejorar (v4, descartado).** v4 añade a v3 tres reglas y
   cuatro ejemplos *inventados* para los fallos de abajo. En 4 casos difíciles escritos a mano, v4 acierta
   más que v3 (varias plazas, turnos mixtos, textos que no son de empleo). Pero en los 80 anuncios reales el
   acierto total **baja del 62 % al 46 %**: el modelo sobregeneraliza los ejemplos. Marca como
   `modificacion` 10 convocatorias que solo mencionan que sus bases "fueron rectificadas", llama
   `funcionario` a 13 plazas laborales y pone `varias` a anuncios con varias plazas de la misma categoría.
   **El prompt por defecto sigue siendo v3.**

**Errores más frecuentes de 3B + v3** (de `experimentos/predicciones/`):

- Clasifica como `administrativo` 7 plazas técnicas (arquitecto, inspector urbanístico, TAG, jefaturas):
  se deja llevar por la fórmula "perteneciente a la escala de **Administración** General/Especial" que
  repiten todos los anuncios.
- **Rellena lo que el texto no dice:** pone `libre` u `oposicion` en anuncios que no los mencionan, en vez
  de `no_consta`.
- No reconoce 4 de los 6 anuncios de **modificación** (rectificaciones de bases).
- Las 2 plazas de **informática** las clasifica como `tecnico`.

Siguientes pasos posibles: devolver una **lista de plazas** por anuncio en vez de una categoría `varias`,
separar un conjunto de test que no se use para ajustar prompts y probar un modelo de 7–9B en una máquina
con GPU.

## Qué hace

Lee un anuncio de oposiciones del BOE y devuelve, validado:

| Campo | Ejemplo |
|---|---|
| `tipo_anuncio` | convocatoria / modificacion |
| `categoria` | peon_limpieza_subalterno, administrativo, informatica, policia_bomberos… |
| `sistema` | oposicion / concurso_oposicion / concurso… |
| `acceso` | libre / promocion_interna / movilidad / mixto |
| `personal` | funcionario / laboral |
| `plaza` | nombre literal de la plaza, copiado del anuncio |

Con eso, una regla de negocio fija (no la decide el LLM) responde **¿puedo presentarme?**
(`convocatoria` + turno `libre` o `mixto`).

## Arquitectura

```
anuncio ──► POST /clasificar ──► prompt (v1 … v4) ──► Ollama (Qwen2.5, CPU)
                                                         │  salida restringida a JSON Schema
                                                         ▼
                                 guardrails Pydantic ◄── JSON
                                 · campos y valores cerrados (extra="forbid", Literal)
                                 · la plaza citada debe aparecer en el texto (anti-alucinación)
                                 · si falla: 1 reintento explicando el error; si vuelve a fallar → 502
                                                         │
                                 /metrics (Prometheus) · logs JSON · x-request-id
```

| Carpeta | Contenido |
|---|---|
| `app/` | API FastAPI, esquema y guardrails, prompts, cliente Ollama y LLM simulado, métricas |
| `scripts/descargar_boe.py` | descarga anuncios de la API de datos abiertos del BOE |
| `scripts/evaluar.py` | evaluación A/B offline y registro de experimentos |
| `data/` | 201 anuncios públicos; 80 etiquetados a mano ([guía de etiquetado](data/GUIA_ETIQUETADO.md)) |
| `experimentos/experimentos.csv` | una fila por experimento: fecha, commit, modelo, prompt y métricas |
| `tests/` | tests con LLM simulado (sin GPU ni Ollama) |

## Uso

Requisitos: Python 3.12+ y [Ollama](https://ollama.com).

```bash
ollama pull hf.co/Qwen/Qwen2.5-3B-Instruct-GGUF:Q4_K_M
python -m venv .venv && .venv/Scripts/pip install -r requirements-dev.txt   # Linux/Mac: .venv/bin/pip
uvicorn app.main:app --port 8000          # documentación interactiva en http://localhost:8000/docs
```

```bash
curl -X POST localhost:8000/clasificar -H "Content-Type: application/json" \
  -d '{"texto": "Se han publicado las bases para proveer: Dos plazas de Peón de Limpieza de la plantilla de personal laboral fijo, por el sistema de concurso-oposición, en turno libre."}'
```

Con Docker (usa el Ollama del equipo anfitrión): `docker compose up --build`.

Variables: `OLLAMA_URL`, `OLLAMA_MODEL`, `PROMPT_VERSION` (v1 a v4; por defecto v3) y `LOG_LEVEL`.

### Evaluación

```bash
python scripts/evaluar.py --config "hf.co/Qwen/Qwen2.5-3B-Instruct-GGUF:Q4_K_M:v3" \
                          --config "hf.co/Qwen/Qwen2.5-1.5B-Instruct-GGUF:Q4_K_M:v3"
```

Cada `--config` es `modelo:prompt`. Se añade una fila a `experimentos/experimentos.csv` y se guardan las
predicciones (también las fallidas, con el error del guardrail) en `experimentos/predicciones/`.

### Tests y lint

```bash
ruff check . && ruff format --check . && pytest
```

## Limitaciones

- 80 ejemplos de validación: sirven para comparar configuraciones, no para dar una cifra con mucha
  precisión. Algunas categorías tienen solo 2 o 3 ejemplos.
- Los prompts v2 y v3 se ajustaron viendo errores sobre este mismo conjunto: no hay un conjunto de test
  separado.
- Solo anuncios del BOE (sección II.B, Administración Local de Andalucía), que siguen una plantilla muy
  regular. Los textos del BOP o del BOJA son más largos y variados.
- Ejecución en CPU (portátil sin GPU): la latencia es la de un i5-13420H, no la de un servidor.
