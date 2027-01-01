# Guía de desarrollo

Notas de integración y detalle técnico para quien trabaja en el código. La presentación del proyecto está en el [README](../README.md).

- [Estado de integración con Backend y Agentes](#estado-de-integración-con-backend-y-agentes)
- [Servicios y funciones](#servicios-y-funciones)
- [Rutas confirmadas (Frontend → Backend)](#rutas-confirmadas-frontend--backend)
- [Arranque oficial con Apptainer](#arranque-oficial-con-apptainer)
- [Desarrollo de los Agentes sin contenedor](#desarrollo-de-los-agentes-sin-contenedor)
- [Modos del Frontend](#modos-del-frontend)
- [Pruebas](#pruebas)
- [Paquete del Frontend](#paquete-del-frontend)

## Estado de integración con Backend y Agentes

Estado y acuerdos técnicos confirmados con las **personas 1 (Agentes)** y **2 (Backend)** tras la validación de la suite de pruebas del Frontend:

1. **Rutas (endpoints HTTP)**:
   - **Consulta al asistente (CTR-001)**: ruta definitiva `POST /consulta` entre Frontend y Backend. `/agentes/consulta` es únicamente la ruta interna Backend → Agentes.
   - **Historial de conversaciones (CTR-006)**: Frontend lista con `GET /chats`, renombra con `PATCH /chats/{id}` y elimina con `DELETE /chats/{id}` (Backend avisa a Agentes).
   - **Autenticación (CTR-005)**: ruta confirmada en `POST /auth/login`. Devuelve `token` (JWT), objeto `usuario` y tiempo de expiración `expires_in`.

2. **Identificador de la conversación (`conversacion_id`)**:
   - **Generación y preservación**: el cliente puede enviar un ID o dejarlo vacío; el Backend lo reserva y devuelve el identificador oficial.
   - **Continuidad multiturno**: al continuar un chat recuperado del historial, el chat debe propagar su identificador para mantener la memoria contextual en Backend y Agentes sin crear chats duplicados.

3. **Mecanismo de sesión**:
   - **Método**: cabecera HTTP `Authorization: Bearer <token>`.
   - **Control de expiración y errores**: el código HTTP 401 indica sesión caducada o credenciales inválidas (provoca redirección al login en Frontend). El código HTTP 403 indica permisos insuficientes (`acceso_denegado`). Límite de 5 intentos fallidos antes de bloqueo HTTP 429 durante 5 minutos.

## Servicios y funciones

Asistente técnico conversacional sobre la documentación de ThermoDrive HTM-240.

| Carpeta | Servicio |
|---|---|
| `Frontend/` | Aplicación de escritorio PySide6 (chat y herramientas de taller). Ver [`Frontend/readme.md`](../Frontend/readme.md). |
| `Backend/` | FastAPI (login, chats, consulta, registro, incidencias, métricas, usuarios y documentos), PostgreSQL con pgvector e ingesta. Ver [`Backend/readme.md`](../Backend/readme.md). |
| `Agents/` | Agentes (RAG con Ollama o con el clúster Legio) y su adaptador HTTP. Ver [`Agents/README.md`](../Agents/README.md). |
| `apptainer/` | Imágenes, scripts de arranque y empaquetado. Ver [`apptainer/README.md`](../apptainer/README.md). |

Qué hace la aplicación y quién puede usar cada función:

| Función | Quién | Documento |
|---|---|---|
| Chat con respuestas citadas, historial, entrada por voz y valoración positiva o negativa (voto fijo, motivo opcional en la negativa) | todos | [`Frontend/readme.md`](../Frontend/readme.md) |
| Distintivo de criticidad en las respuestas | todos | [`CRITICIDAD.md`](CRITICIDAD.md) |
| Visor de fuentes (el PDF con las frases subrayadas) | todos | [`VISOR_FUENTES.md`](VISOR_FUENTES.md) |
| Modo guiado de procedimientos y parte de intervención (PDF o texto) | todos | [`MODO_GUIADO.md`](MODO_GUIADO.md) |
| Vehículo simulado (demostración: no hay coche conectado) | todos | [`VEHICULO_SIMULADO.md`](VEHICULO_SIMULADO.md) |
| Escalado a especialista e histórico de incidencias | todos | [`INCIDENCIAS.md`](INCIDENCIAS.md) |
| Panel de métricas, uso de tokens y valoraciones negativas | `admin` | [`PANEL_METRICAS.md`](PANEL_METRICAS.md) |
| Alta y baja (desactivación) de usuarios | `admin` | [`Backend/readme.md`](../Backend/readme.md) |

## Rutas confirmadas (Frontend → Backend)

| Contrato | Ruta | Notas |
|---|---|---|
| CTR-005 Login | `POST /auth/login` | Devuelve un JWT; el Frontend lo envía como `Authorization: Bearer <token>`. |
| CTR-001 Consulta | `POST /consulta` | `/agentes/consulta` es la ruta interna Backend → Agentes; el Frontend no la usa. |
| CTR-006 Historial | `GET /chats` | Cada usuario solo ve sus chats. |

- **`conversacion_id`:** la primera pregunta de un chat nuevo lo lleva vacío; el Backend lo genera y lo devuelve, y el Frontend lo reutiliza. Un chat del historial se continúa con su propio ID.
- **Sesión:** Bearer JWT (480 min por defecto, sin renovación ni revocación en el servidor). 401/403 → «Tu sesión ha caducado» y vuelta al login. Otros errores de la consulta: 404 conversación no disponible, 422 entrada inválida, 429 demasiadas consultas, 5xx error genérico.
- Detalle de errores y respuestas: [`Backend/readme.md`](../Backend/readme.md) y [`apptainer/INTEGRACION_CONTRATOS.md`](../apptainer/INTEGRACION_CONTRATOS.md).

## Arranque oficial con Apptainer

Es el único camino de despliegue. ARSOFT se despliega **solo con Apptainer** (Ubuntu/WSL2 o clúster Slurm). No se usa Docker ni Docker Compose para desplegar (los `.def` solo toman imágenes base de un registro; las imágenes `.sif` se construyen con Apptainer). Para levantar PostgreSQL con pgvector, Backend, Agentes y Frontend, en Ubuntu/WSL2 con Apptainer instalado y WSLg activo:

```bash
bash apptainer/start-all.sh
```

El primer arranque crea credenciales locales seguras, construye las imágenes que falten y levanta PostgreSQL con pgvector, Backend, Agentes y Frontend. Si hay PDF en `data/manuales` (o en `ARSOFT_MANUALES_DIR`), ejecuta la ingesta; si no, la omite y avisa. También prepara usuarios de desarrollo (`usuario1` / `usuario123`) para probar login e historial. Cierra la ventana o pulsa Ctrl+C para detener las instancias que inició el comando.

Un modelo conversacional (Ollama, o el clúster Legio por túnel SSH) es necesario para probar respuestas del asistente; los PDF son necesarios para probar recuperación RAG. La interfaz, el login y el historial se pueden comprobar sin ellos.

Detalles, ingesta, paquete del Frontend y Slurm en [`apptainer/README.md`](../apptainer/README.md). Instalación de Apptainer: [Windows](../apptainer/GUIA_INSTALACION_WINDOWS.md) o [Mac](../apptainer/GUIA_INSTALACION_MAC.md).

Las secciones siguientes que usan `uvicorn`, `python -m` o `pytest` son para **desarrollar y probar sin contenedor**; no son el modo de arranque del sistema.

## Desarrollo de los Agentes sin contenedor

El módulo `Agents/` contiene el asistente técnico completo (Agente 1 y Agente 2). Los comandos se ejecutan desde la raíz del repositorio. El servicio importa `arsoft_http` desde `shared/`, por lo que necesita `PYTHONPATH=shared`, y responde 503 a todas las peticiones si no se define `ARSOFT_SERVICE_TOKEN`.

- **Servicio HTTP conjunto (FastAPI en el puerto 8001):**

  ```bash
  # Modo rápido con simulador de Agente 2:
  PYTHONPATH=shared ARSOFT_SERVICE_TOKEN="tu-token-secreto" uvicorn Agents.service:app --host 0.0.0.0 --port 8001

  # Modo real conectado a Backend y Agente 2 (recuperación vectorial y reranker):
  PYTHONPATH=shared USE_REAL_AGENT2=1 ARSOFT_SERVICE_TOKEN="tu-token-secreto" uvicorn Agents.service:app --host 0.0.0.0 --port 8001
  ```

- **Modo interactivo en consola (Agente 1 paso a paso):**

  ```bash
  python -m Agents.agente1.core
  ```

- **Pruebas de Agentes (pytest):**

  ```bash
  pytest Test/test_Agents -v
  ```

- **Benchmark CJ-02 (40 preguntas) con evidencias simuladas:**

  ```bash
  python scripts/ejecutar_benchmark_cj02_real.py
  ```

  Este script fabrica las evidencias a partir de las respuestas esperadas, sin pasar por el Agente 2, y si no encuentra Ollama también simula el modelo de lenguaje. Su resultado no mide el rendimiento del sistema.

- **Medida CJ-02 sobre el sistema en marcha** (Backend y Agentes levantados, con `USE_REAL_AGENT2=1`):

  ```bash
  ARSOFT_USUARIO=usuario1 ARSOFT_CONTRASENA=usuario123 python Test/test_Models/medir_cj02.py resultados.json
  ```

Detalles completos de configuración y variables de entorno en [`Agents/README.md`](../Agents/README.md) y [`INFORME_BENCHMARK_CJ02.md`](../INFORME_BENCHMARK_CJ02.md).

## Modos del Frontend

- **Simulado (demo):** sin `ARSOFT_API_URL`. Respuestas de ejemplo; no necesita Backend ni Agentes. Usuario `demo` / `demo1234`.
- **Real:** con `ARSOFT_API_URL` (o `ARSOFT_MODO=real`). Habla con el Backend, que reenvía a Agentes. Ver [`Frontend/readme.md`](../Frontend/readme.md#23-pasar-a-modo-real-con-backend).

## Pruebas

- **Automatizadas (12-12-2026, Windows, Python 3.12, sin base de datos de pruebas):** `pytest Test/test_Agents Test/test_Frontend Test/test_Backend Agents/Agent_2/tests/unit` → 1577 passed, 145 skipped.
- **Calidad de las respuestas (CJ-02 y tandas a mano):** ver [`Agents/README.md`](../Agents/README.md).
- **Lista de comprobación manual del Frontend:** [`Frontend/CHECKLIST_MANUAL.md`](../Frontend/CHECKLIST_MANUAL.md).

## Paquete del Frontend

`bash apptainer/package-frontend.sh` genera `dist/arsoft-frontend-<versión>.tar.gz` (imagen `.sif`, `run-frontend.sh`, `verificar.sh`, sumas SHA-256 y `LEEME.txt`). Ver [`apptainer/README.md`](../apptainer/README.md#paquete-final-del-frontend).
