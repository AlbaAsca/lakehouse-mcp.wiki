# Wiki de lakehouse-mcp

lakehouse-mcp es un proyecto de portfolio: un pequeño almacén de datos moderno (un [lakehouse](Conceptos#lakehouse)) que corre entero en tu ordenador y que, cuando esté terminado, un [agente de IA](Conceptos#agente) podrá consultar, vigilar y reparar a través de [MCP](Conceptos#mcp).

Piensa en una tienda online. Cada clic es una nota. Las notas llegan por una cinta transportadora (Kafka), un operario las archiva en cajas ordenadas (Iceberg sobre SeaweedFS), un fichero central dice qué hay en cada caja (Polaris) y alguien puede hacer preguntas sobre todo ello sin mover las cajas (DuckDB). Al final de la cadena habrá un ayudante de IA que hace esas preguntas y avisa cuando algo se rompe.

Cada página empieza en lenguaje llano y avanza hasta el detalle técnico. Puedes parar donde quieras.

> **Fecha de esta foto:** 8 de noviembre de 2026, versión 0.1.0 (rama `release/0.1.0`). El proyecto se está construyendo mientras se escribe esto: si algo no coincide, mandan el código y [el panel](Agent-Board).

## Dos rutas de lectura

**Empiezo de cero**

1. [Conceptos desde cero](Conceptos): qué es un evento, un topic, un lakehouse, un snapshot.
2. [Arquitectura](Arquitectura), hasta «El viaje de un evento».
3. [Pruébalo tú](Probarlo): levantas el stack y creas una tabla.
   Después, [la demo](Demo): una pregunta al agente, de principio a fin, con dibujos.
4. La página de la pieza que te llame la atención. Lee hasta «Para qué está aquí».

**Ya sé de esto**

1. [Tabla de conexiones y orden de arranque](Arquitectura#tabla-de-conexiones).
2. [Decisiones, alternativas y coste](Decisiones).
3. En cada [componente](#componentes), las secciones «Cómo está configurado aquí» y «Qué puede fallar».
4. [Operación y diagnóstico](Operacion).

## Qué funciona hoy

| | Pieza | Estado en una línea (el detalle y lo «sin probar» están en su página) |
|---|---|---|
| ✅ | Stack en Docker Compose, tabla Iceberg escrita y leída desde DuckDB | `./mk smoke` y [el tutorial](Probarlo) |
| ✅ | Catálogo persistente, imagen `tools`, muestra sintética | [Polaris](Polaris), [Postgres](Postgres), [Imagen tools](Imagen-Tools) |
| ✅ | Conector hacia Iceberg | [Kafka Connect](Kafka-Connect) |
| 🚧 | Productor y ingesta de principio a fin | [Productor](Productor) |
| ✅ | Servidor MCP: nueve herramientas, validador de SQL, lectura del catálogo y roles por clave | [Servidor MCP](Servidor-Mcp), [DuckDB](Duckdb#dentro-del-servidor-mcp) |
| ✅ | Capa semántica: métricas en YAML y `get_metric` | [Capa semántica](Capa-Semantica) |
| 🟡 | Agente: contesta por MCP; ensayado con Gemini, falta el GIF real | [Agente](Agente), [la demo](Demo) |
| 🟡 | Chaos y self-healing (hecho el ciclo de duplicados), seguridad (falta auditoría) | Planificado el resto: `./mk chaos` completo y `./mk demo` |

Solo hay una comprobación puntual: las cinco marcas de la demo coinciden con su referencia (8-nov). No hay cifras de precisión ni de rendimiento medidas.

Leyenda: ✅ funciona · 🟡 funciona en parte (mira «Sin probar») · 🚧 en curso · ⬜ planificado.

## Índice

- [01. Conceptos y glosario](Conceptos)
- [02. Arquitectura](Arquitectura)
- [03. Pruébalo tú](Probarlo)
- [04. Operación y diagnóstico](Operacion)
- [05. Decisiones](Decisiones)

### Componentes

| Transporte | Almacén | Consulta y agente | Entorno |
|---|---|---|---|
| ✅ [Kafka](Kafka) | ✅ [Iceberg](Iceberg) | ✅ [DuckDB](Duckdb) | ✅ [Imagen tools](Imagen-Tools) |
| ✅ [Schema Registry](Schema-Registry) | ✅ [Polaris](Polaris) | 🟡 [Servidor MCP](Servidor-Mcp) | ✅ [agent-board](Agent-Board) |
| ✅ [Kafka Connect e Iceberg sink](Kafka-Connect) | ✅ [Postgres](Postgres) | ⬜ [Capa semántica](Capa-Semantica) | |
| 🚧 [Productor](Productor) | ✅ [SeaweedFS](Seaweedfs) | 🟡 [Agente](Agente) | ✅ [Testkit](Testkit) |
| | | 🚧 [Evals](Evals) | ✅ [Mantenimiento](Maintenance) |

Los scripts de apoyo del tutorial están en [`ejemplos/`](https://github.com/AlbaAsca/lakehouse-mcp/blob/main/docs/wiki/ejemplos/lh.sh).
