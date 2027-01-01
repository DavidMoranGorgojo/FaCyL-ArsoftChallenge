# Asistente técnico con respuestas citadas para talleres de automoción

Un técnico de taller que busca un par de apriete, un código de avería o un intervalo de mantenimiento tiene que localizarlo entre decenas de manuales, boletines y versiones de vehículo. Este asistente conversacional recibe la pregunta en lenguaje natural y la contesta a partir de esa documentación.

Responde solo con lo que dicen los manuales y cita el documento, la sección y la página de cada fuente. Cuando no encuentra respaldo en la documentación, lo dice en lugar de inventar una respuesta.

Es un prototipo académico, desarrollado para el reto de FACYL y ARSOFT. Trabaja sobre el ThermoDrive HTM-240, un sistema de gestión térmica de vehículo cuya documentación técnica es sintética y fue facilitada por ARSOFT.

## Cómo funciona

```mermaid
sequenceDiagram
    actor T as Técnico
    participant F as Frontend
    participant B as Backend
    participant A1 as Agente 1
    participant A2 as Agente 2
    participant D as Base de datos

    T->>F: Pregunta
    F->>B: Envía la consulta
    B->>A1: Reenvía la pregunta
    A1->>A2: Consulta estructurada
    A2->>B: Búsqueda por significado y por palabras
    B->>D: Consulta el índice de manuales
    D-->>B: Fragmentos
    B-->>A2: Fragmentos candidatos
    A2-->>A1: Evidencias seleccionadas
    A1->>A1: Redacta y comprueba las citas
    A1-->>B: Respuesta con fuentes
    B->>D: Guarda el historial
    B-->>F: Respuesta con fuentes
    F-->>T: Texto, citas y avisos
```

1. **El Agente 1 interpreta la pregunta.** Si falta un dato, pide una aclaración; si no trata sobre el sistema documentado, lo indica.
2. **El Agente 2 busca las evidencias.** Combina búsqueda vectorial y léxica, reordena los resultados con un segundo modelo y tiene en cuenta la versión del vehículo y si el documento ha sido sustituido. No accede directamente a la base de datos: busca a través del Backend.
3. **El Agente 1 redacta y verifica.** Un modelo de lenguaje escribe la respuesta con esas evidencias y después se comprueba que cada afirmación esté respaldada por el fragmento que cita. Si no supera la comprobación, se reintenta una vez; si vuelve a fallar, la respuesta no se muestra.

## Funciones principales

- **Chat con fuentes:** respuestas citadas, historial de conversaciones, dictado por voz y valoración de cada respuesta.
- **Visor de fuentes:** abre el PDF citado con las frases utilizadas subrayadas. [Detalle](docs/VISOR_FUENTES.md)
- **Nivel de criticidad:** señala la urgencia de un código de avería o un testigo cuando está documentada, mediante reglas fijas y sin modelo de lenguaje. [Detalle](docs/CRITICIDAD.md)
- **Modo guiado:** muestra los procedimientos paso a paso con su texto literal y genera un parte de intervención. [Detalle](docs/MODO_GUIADO.md)
- **Incidencias:** registra un caso para que lo revise un especialista y conserva el histórico con su causa y solución. [Detalle](docs/INCIDENCIAS.md)
- **Vehículo simulado:** demostración con lecturas inventadas que se envían al chat como consulta. No hay ningún vehículo conectado. [Detalle](docs/VEHICULO_SIMULADO.md)
- **Administración:** panel de métricas de uso y gestión de usuarios, solo para administradores. [Detalle](docs/PANEL_METRICAS.md)

## Tecnologías

| Capa | Tecnologías |
|---|---|
| Frontend | Aplicación de escritorio en Python con PySide6 (Qt); PyMuPDF para el visor de PDF; faster-whisper para la transcripción local de voz |
| Backend | FastAPI, sesiones con JWT y contraseñas con bcrypt; incluye una interfaz web básica |
| Base de datos | PostgreSQL con pgvector |
| Ingesta de manuales | PyMuPDF para extraer el texto y BGE-M3 para los vectores |
| Agentes | FastAPI; recuperación con BGE-M3, BM25, fusión RRF y el modelo de reordenación bge-reranker-v2-m3 |
| Modelos de lenguaje | Ollama en local (`qwen2.5:14b` por defecto) o los modelos del clúster Legio de la Universidad de León |
| Despliegue | Apptainer en Ubuntu o WSL2; Slurm para ejecutar los Agentes en un clúster |
| Pruebas | pytest |

## Arranque rápido

Hace falta Ubuntu o WSL2 con sesión gráfica y Apptainer instalado ([guía para Windows](apptainer/GUIA_INSTALACION_WINDOWS.md)). En la terminal de Ubuntu:

```bash
git clone https://github.com/DavidMoranGorgojo/Direccion_de_Proyectos.git
cd Direccion_de_Proyectos
bash apptainer/start-all.sh
```

El primer arranque construye las imágenes, por lo que tarda, pide la contraseña de `sudo` y ocupa varios GB. Al terminar se abre la aplicación; se puede entrar con el usuario de desarrollo `usuario1` y la contraseña `usuario123`.

Con esto funcionan la interfaz, el inicio de sesión y el historial. Para obtener respuestas basadas en los manuales hacen falta además:

- los PDF en `data/manuales` (no se incluyen en el repositorio);
- un modelo de lenguaje disponible, con Ollama o con el clúster;
- `USE_REAL_AGENT2=1` en `~/.config/arsoft/agentes.env`, porque la configuración inicial usa un simulador del Agente 2.

Para ver solo la interfaz con respuestas de ejemplo, sin el resto de servicios (usuario `demo`, contraseña `demo1234`):

```bash
bash apptainer/build-all.sh frontend
bash apptainer/run-frontend.sh
```

La guía completa está en [apptainer/README.md](apptainer/README.md). En Mac, la [guía de instalación](apptainer/GUIA_INSTALACION_MAC.md) cubre la demostración de la interfaz.

## Pruebas y resultados

**Pruebas automatizadas.** 1577 superadas y 145 omitidas, sin fallos (Windows, Python 3.12). Las omitidas necesitan, en su mayoría, una base de datos de pruebas. Comprueban el código, a menudo con simuladores de los modelos y servicios, y no miden la calidad de las respuestas.

**Calidad de las respuestas.** Medida del 11-12-2026 con el sistema completo: Agente 2 real y modelos del clúster Legio.

| Prueba | Resultado |
|---|---|
| Batería de 40 preguntas técnicas (CJ-02) | 36 correctas de las 36 puntuadas |
| Preguntas adicionales contrastadas a mano con los manuales | 17 correctas de 18 |
| Tiempo de respuesta en la batería | 5,1 s de mediana y 11,0 s de máximo |

Estas cifras tienen límites importantes:

- Las 40 preguntas se usaron también para ajustar el sistema, así que no indican cómo responderá a preguntas nuevas.
- Cuatro preguntas no se puntúan: tres dependen de un turno anterior y otra requiere provocar un fallo del índice.
- La corrección es automática, con un [criterio propio](Test/test_Models/medir_cj02.py) que busca los datos imprescindibles en cada respuesta. No sustituye la revisión de un técnico.
- No hay una medida equivalente con Ollama en local.
- La documentación es sintética, así que los resultados no se refieren a un vehículo real. La [comprobación manual de la interfaz](Frontend/CHECKLIST_MANUAL_RESULTADOS.md) está incompleta.
- La verificación de citas reduce el riesgo de respuestas inventadas, pero no lo elimina.

El repositorio conserva un [informe anterior](INFORME_BENCHMARK_CJ02.md) con un resultado de 40 sobre 40. Se obtuvo con evidencias simuladas a partir de las respuestas esperadas, por lo que no representa el rendimiento del sistema.

## Estructura del repositorio

| Carpeta | Contenido | Documentación |
|---|---|---|
| `Frontend/` | Aplicación de escritorio | [Frontend/readme.md](Frontend/readme.md) |
| `Backend/` | API, esquema de la base de datos e ingesta de manuales | [Backend/readme.md](Backend/readme.md) · [Ingesta](Backend/ingesta/README.md) |
| `Agents/` | Agente 1, Agente 2 y su servicio HTTP | [Agents/README.md](Agents/README.md) · [Agente 2](Agents/Agent_2/README.md) |
| `apptainer/` | Scripts de arranque, construcción y empaquetado | [apptainer/README.md](apptainer/README.md) |
| `shared/` | Código común de Backend y Agentes | |
| `Test/` | Pruebas automatizadas y batería de preguntas | |
| `scripts/` | Evaluación y diagnóstico | [scripts/README.md](scripts/README.md) |
| `docs/` | Documentación de funciones, informes y evidencias | [Guía de desarrollo](docs/DESARROLLO.md) |

Para trabajar en el código, la [guía de desarrollo](docs/DESARROLLO.md) reúne las rutas, los contratos entre servicios, la gestión de la sesión y la ejecución sin contenedores.

## Contexto y equipo

Proyecto de la asignatura Dirección de Proyectos, de 4.º del Grado en Ingeniería de Datos e Inteligencia Artificial de la Universidad de León, curso 2026-27. Responde a un reto planteado por FACYL y ARSOFT.

Lo ha desarrollado un equipo de 22 personas organizado en Dirección y cuatro departamentos: Agentes, Backend, Frontend y Documentación.

- **Director:** David Morán Gorgojo
- **Adjunto:** Pablo Ruiz Morán
