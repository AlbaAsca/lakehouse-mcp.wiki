# Wiki de lakehouse-mcp

lakehouse-mcp es un proyecto de portfolio: un pequeño almacén de datos moderno (un [lakehouse](Conceptos#lakehouse)) que corre entero en tu ordenador y que, cuando esté terminado, un [agente de IA](Conceptos#agente) podrá consultar, vigilar y reparar a través de [MCP](Conceptos#mcp).

Piensa en una tienda online. Cada clic es una nota. Las notas llegan por una cinta transportadora (Kafka), un operario las archiva en cajas ordenadas (Iceberg sobre SeaweedFS), un fichero central dice qué hay en cada caja (Polaris) y alguien puede hacer preguntas sobre todo ello sin mover las cajas (DuckDB). Al final de la cadena habrá un ayudante de IA que hace esas preguntas y avisa cuando algo se rompe.

Cada página empieza en lenguaje llano y avanza hasta el detalle técnico. Puedes parar donde quieras.

> **Fecha de esta foto:** 2 de noviembre de 2026, sobre la rama `develop` en el commit `129dee6`. El proyecto se está construyendo mientras se escribe esto: si algo no coincide, mandan el código y [el panel](Agent-Board).

## Dos rutas de lectura

**Empiezo de cero**

1. [Conceptos desde cero](Conceptos): qué es un evento, un topic, un lakehouse, un snapshot.
2. [Arquitectura](Arquitectura), hasta «El viaje de un evento».
3. [Pruébalo tú](Probarlo): levantas el stack y creas una tabla.
4. La página de la pieza que te llame la atención. Lee hasta «Para qué está aquí».

**Ya sé de esto**

1. [Tabla de conexiones y orden de arranque](Arquitectura#tabla-de-conexiones).
2. [Decisiones, alternativas y coste](Decisiones).
3. En cada [componente](#componentes), las secciones «Cómo está configurado aquí» y «Qué puede fallar».
4. [Operación y diagnóstico](Operacion).

## Qué funciona hoy

| | Pieza | Estado real |
|---|---|---|
| ✅ | Stack en Docker Compose con healthchecks | Levantado y comprobado |
| ✅ | Tabla Iceberg creada, escrita y leída desde DuckDB, pasando por Polaris y SeaweedFS | `./mk smoke`, y [el tutorial](Probarlo) |
| ✅ | El catálogo sobrevive a un reinicio de Polaris (T-002, T-005) | Guardado en Postgres. El reinicio no se repitió para esta wiki: consta en la tarjeta T-005 |
| ✅ | Imagen `tools` con JDK, Maven, make, DuckDB y Kaggle | Versiones comprobadas |
| ✅ | Muestra sintética de 50.000 filas para tests | `testdata/synthetic-events.csv.gz` |
| 🚧 | Productor Java (T-008, T-011, T-013) | Lectura, muestreo y orden con tests en verde. Falta cerrar el envío a Kafka. [Detalle](Productor) |
| ⚠️ | Conector hacia Iceberg (T-012, T-072) | Se registra, pero la tarea sale `FAILED` con `NoClassDefFoundError: org/apache/kafka/common/utils/AppInfoParser`. **Hoy no entran datos.** [Detalle](Kafka-Connect) |
| ⬜ | Ingesta de eventos reales de principio a fin (T-015, T-018) | Hoy no hay eventos reales ni tabla `ecommerce.events` |
| ⬜ | [Servidor MCP](Servidor-Mcp), [capa semántica](Capa-Semantica), [agente](Agente) | Solo existen sus `pom.xml` |
| ⬜ | Chaos y self-healing, evals, benchmark, RBAC y auditoría | Planificado. `./mk evals`, `chaos`, `bench` y `demo` responden «not implemented yet» |

No hay ninguna cifra de precisión ni de rendimiento porque todavía no se ha medido nada de eso.

Leyenda: ✅ funciona · 🚧 en curso · ⬜ planificado.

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
| ✅ [Schema Registry](Schema-Registry) | ✅ [Polaris](Polaris) | ⬜ [Servidor MCP](Servidor-Mcp) | ✅ [agent-board](Agent-Board) |
| 🚧 [Kafka Connect e Iceberg sink](Kafka-Connect) | ✅ [Postgres](Postgres) | ⬜ [Capa semántica](Capa-Semantica) | |
| 🚧 [Productor](Productor) | ✅ [SeaweedFS](Seaweedfs) | ⬜ [Agente](Agente) | |
| | | ⬜ [Trino](Trino) | |

Los scripts de apoyo del tutorial están en [`ejemplos/`](https://github.com/AlbaAsca/lakehouse-mcp/blob/main/docs/wiki/ejemplos/lh.sh).
