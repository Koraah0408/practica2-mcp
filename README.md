# Práctica 2 – Ver el protocolo MCP por dentro

## 1. Descripción

Práctica de Ingeniería en Sistemas Computacionales sobre el **Model Context Protocol (MCP)**. Se observan los mensajes JSON-RPC 2.0 que viajan entre un cliente y un servidor MCP, primero con el **MCP Inspector** y después con un **cliente propio** de unas 80 líneas, sin bibliotecas y sin ningún agente de IA. El servidor inspeccionado es `filesystem`, el mismo de la práctica 1.

| Componente | Versión |
|---|---|
| Sistema operativo | Windows 11 |
| Node.js | v24.20.0 (npm/npx 11.19.0) |
| MCP Inspector | 2.13.0 (según su propia interfaz) |
| Servidor | `@modelcontextprotocol/server-filesystem` 2.2.0 en npm, que se identifica en el protocolo como `secure-filesystem-server` 0.2.0 |
| Navegador | el navegador integrado de la app Claude para escritorio |

## 2. Requisitos y reproducción

Requisitos: Node.js 22.19 o superior (con `npx`), un navegador, Git e internet (la primera vez se descargan el Inspector y el servidor).

```powershell
git clone https://github.com/Koraah0408/practica2-mcp.git
cd practica2-mcp
```

- **Actividad A (Inspector).** Abre el Inspector con la configuración de `mcp.json` y sigue la interfaz web (en Windows, usa PowerShell):
  ```powershell
  npx -y "@modelcontextprotocol/inspector" --config mcp.json
  ```
  Abre la dirección con la clave de acceso que imprime la terminal, activa el interruptor de `filesystem` y usa la pestaña Tools.
- **Actividades B, C y D (cliente propio).** Desde la carpeta de la práctica:
  ```powershell
  node cliente_mcp.mjs
  ```
  Escribe cada mensaje en pantalla y en `salida/traza.jsonl`. El archivo del repositorio es la versión final (con la actividad C). `mcp.json` y el cliente usan la ruta relativa `.`, así que no hay nada que cambiar.

> Mi usuario de Windows aparece en un mensaje de error del servidor. En `salida/traza.jsonl` lo sustituí por `TU_USUARIO` (ver sección 8). Si repites la práctica, tu traza llevará tu propia ruta.

## 3. Actividad A – Observar el protocolo con el MCP Inspector

Lancé el Inspector con `--config mcp.json` y lo manejé desde el navegador integrado de la app. Conecté `filesystem`, ejecuté tres herramientas (`list_directory` con `datos`, `get_file_info` con `datos/calificaciones.csv` y `list_directory_with_sizes` con `datos`) y exporté el historial a [`salida/historial_inspector.json`](salida/historial_inspector.json).

### Mensajes en orden cronológico

El Inspector guarda cada solicitud junto con su respuesta en una sola entrada del historial, por eso hay 7 entradas.

| # | Hora (UTC) | Dirección | Método | Tipo | id |
|---|---|---|---|---|---|
| 1 | 15:20:26 | Cliente → Servidor | `initialize` | solicitud | 0 |
| 2 | 15:20:28 | Cliente → Servidor | `notifications/initialized` | notificación | – |
| 3 | 15:20:28 | **Servidor → Cliente** | `roots/list` | solicitud | 0 |
| 4 | 15:20:28 | Cliente → Servidor | `tools/list` | solicitud | 1 |
| 5 | 15:21:05 | Cliente → Servidor | `tools/call` (`list_directory`) | solicitud | 2 |
| 6 | 15:21:22 | Cliente → Servidor | `tools/call` (`get_file_info`) | solicitud | 3 |
| 7 | 15:22:13 | Cliente → Servidor | `tools/call` (`list_directory_with_sizes`) | solicitud | 4 |

El id 0 del mensaje 3 es del servidor: cada lado numera sus propias solicitudes.

### Datos de la inicialización

| Dato | Valor |
|---|---|
| Versión de protocolo que propuso el cliente | `2025-11-25` |
| Versión que aceptó el servidor | `2025-11-25` |
| `serverInfo` | `secure-filesystem-server`, versión `0.2.0` |
| Capacidades del servidor | `tools` con `listChanged: true` (solo herramientas) |
| Capacidades del cliente (Inspector, `mcp-inspector` 2.13.0) | `sampling`, `elicitation` (`form` y `url`), `roots` con `listChanged`, `tasks` y `extensions` (tasks, ui y skills) |
| Mensaje en dirección contraria | `roots/list`: el servidor le pide al cliente sus carpetas raíz. El Inspector respondió `{"roots": []}` |
| Herramientas que ofrece el servidor | **14** |

### Capturas

![Inspector conectado al servidor](evidencias/01_conectado.jpg)

![Resultado de List Directory y mensaje tools/call](evidencias/02_list_directory.jpg)

Las capturas son solo de la página del Inspector, sin la barra de direcciones, que lleva la clave de acceso de la sesión.

## 4. Actividad B – Un cliente MCP mínimo

[`cliente_mcp.mjs`](cliente_mcp.mjs) lanza el servidor con `spawn` (transporte stdio), escribe un objeto JSON por línea en su `stdin` y lee sus respuestas línea por línea de su `stdout`. `solicitar()` crea un id nuevo, envía el mensaje y guarda una promesa en un mapa `pendientes`. Cuando llega una línea con ese mismo `id`, la promesa se resuelve: así se emparejan solicitudes y respuestas. `notificar()` envía un mensaje sin `id` y no espera respuesta. Al final, `servidor.stdin.end()` cierra la entrada y el servidor termina.

### Los siete mensajes (versión de la actividad B)

| # | Dirección | Método o contenido | Tipo | id |
|---|---|---|---|---|
| 1 | Cliente → Servidor | `initialize` | solicitud | 1 |
| 2 | Servidor → Cliente | `result`: versión `2025-06-18`, capacidades `tools`, `secure-filesystem-server` 0.2.0 | respuesta | 1 |
| 3 | Cliente → Servidor | `notifications/initialized` | notificación | – |
| 4 | Cliente → Servidor | `tools/list` | solicitud | 2 |
| 5 | Servidor → Cliente | `result` con la lista de 14 herramientas | respuesta | 2 |
| 6 | Cliente → Servidor | `tools/call` → `list_directory` con `{"path": "datos"}` | solicitud | 3 |
| 7 | Servidor → Cliente | `result`: `[FILE] calificaciones.csv` | respuesta | 3 |

Las líneas sueltas del servidor, como `Secure MCP Filesystem Server running on stdio`, salen por `stderr` y no son mensajes del protocolo.

### Captura de la terminal

El cliente ejecutado con `node cliente_mcp.mjs` (versión final, con la actividad C). Se ocultó su salida normal, que incluye la respuesta larga de `tools/list`, y abajo se resume `salida/traza.jsonl`: los 13 mensajes con su dirección, tipo e `id`. Arriba quedan las dos líneas que el servidor escribe en `stderr`. En la segunda se sustituyó la ruta por `TU_USUARIO`, igual que en la traza.

![Cliente mínimo en la terminal y resumen de la traza](evidencias/03_cliente_terminal.png)

### La herramienta `list_directory`

Esto dijo el servidor en la respuesta a `tools/list`:

- **Descripción:** sirve para obtener el listado detallado de los archivos y carpetas de una ruta, marcando cada elemento con `[FILE]` o `[DIR]`. Se usa para conocer la estructura de un directorio y buscar archivos. Solo funciona dentro de los directorios permitidos.
- **`inputSchema`:** el argumento es un objeto con una propiedad `path` de tipo texto, y `path` es **obligatoria** (`required`). Sin ella, la llamada no es válida.
- **`annotations`:** `readOnlyHint: true`. Es una pista de que la herramienta solo lee y no modifica nada, de modo que un cliente puede ejecutarla sin pedir tanta confirmación.
- Además, el servidor declara un `outputSchema` (un objeto con un campo `content` de texto, por eso la respuesta trae `structuredContent`) y `execution.taskSupport: "forbidden"` (no se ejecuta como tarea de larga duración).

## 5. Actividad C – Ampliar la conversación

Antes del cierre agregué tres solicitudes en `cliente_mcp.mjs`:

```js
// C.1 Una lectura correcta.
await solicitar('tools/call', {
  name: 'read_text_file',
  arguments: { path: 'datos/calificaciones.csv' },
});

// C.2 Una lectura prohibida: ruta fuera de la carpeta de la practica.
await solicitar('tools/call', {
  name: 'read_text_file',
  arguments: { path: 'C:/Windows/win.ini' },
});

// C.3 Un metodo que no existe.
await solicitar('herramientas/inventada', {});
```

La traza ([`salida/traza.jsonl`](salida/traza.jsonl)) tiene ahora **13 mensajes**. La solicitud C.1 (id 4) devolvió el contenido del CSV (4 alumnos). Las otras dos fallaron, cada una de forma distinta. Respuestas copiadas de la traza (con mi usuario sustituido por `TU_USUARIO`):

**C.2, mensaje 11 (id 5), lectura prohibida:**
```json
{"result":{"content":[{"type":"text","text":"Access denied - path outside allowed directories: C:\\Windows\\win.ini not in C:\\Users\\TU_USUARIO\\Desktop\\practica2-mcp"}],"isError":true},"jsonrpc":"2.0","id":5}
```

**C.3, mensaje 13 (id 6), método inexistente:**
```json
{"jsonrpc":"2.0","id":6,"error":{"code":-32601,"message":"Method not found"}}
```

**Diferencia:**

| | C.2 lectura prohibida | C.3 método inventado |
|---|---|---|
| Clase | **Error de ejecución de herramienta** | **Error de protocolo** |
| Cómo lo reconocí | La respuesta trae `result` (como una respuesta normal) y dentro `"isError": true`, con el texto del problema en `content` | La respuesta trae `error` con `code` (`-32601`) y `message` en lugar de `result` |
| Qué pasó | El servidor entendió el mensaje y llamó a la herramienta, que falló al hacer su trabajo (la ruta está fuera de la carpeta permitida) | El servidor no pudo atender el mensaje, porque ese método no existe |

## 6. Actividad D – Comparar dos clientes

| | Inspector | Cliente mínimo |
|---|---|---|
| Nombre y versión del cliente (`clientInfo`) | `mcp-inspector` 2.13.0 | `cliente-minimo` 1.0.0 |
| Versión del protocolo que propuso el cliente | `2025-11-25` | `2025-06-18` |
| Versión que respondió el servidor | `2025-11-25` | `2025-06-18` |
| Capacidades que declaró el cliente | `sampling`, `elicitation`, `roots` (`listChanged`), `tasks`, `extensions` | ninguna (`{}`) |
| ¿El servidor envió una solicitud al cliente? ¿Cuál? | Sí: `roots/list` (id 0) | No |

**Por qué el servidor se comportó distinto:** porque cada cliente declaró capacidades distintas en `initialize`. El Inspector declaró `roots`, así que el servidor pudo pedirle sus carpetas con `roots/list`. Mi cliente declaró `capabilities: {}`, y un lado no debe usar una capacidad que el otro no declaró, por eso el servidor no le mandó ninguna solicitud. Las versiones de protocolo también difieren porque cada cliente propone la suya y el servidor acepta la propuesta si la conoce.

**Experimento:** cambié temporalmente `protocolVersion` a `'1999-01-01'`. El servidor respondió `protocolVersion: "2025-11-25"`: ante una versión que no conoce, no da error y contesta con la más reciente que soporta, y es el cliente quien decide si puede trabajar con ella o debe desconectarse. Mi cliente no comprueba eso y siguió con el resto de la conversación. Después restauré `'2025-06-18'` y volví a ejecutar, para que la traza quedara como en la actividad C. Evidencia en [`evidencias/d_experimento.txt`](evidencias/d_experimento.txt).

## 7. Actividad E – Diagrama de secuencia

Sesión completa del cliente, como quedó en la actividad C (13 mensajes). Los recuadros rojos marcan las respuestas con error.

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as Servidor
    Note over C,S: Inicializacion
    C->>S: 1. initialize (id 1)
    S-->>C: 2. result con version, capacidades e identidad (id 1)
    C-)S: 3. notifications/initialized (sin id)
    Note over C,S: Operacion
    C->>S: 4. tools/list (id 2)
    S-->>C: 5. result con 14 herramientas (id 2)
    C->>S: 6. tools/call list_directory datos (id 3)
    S-->>C: 7. result con calificaciones.csv (id 3)
    C->>S: 8. tools/call read_text_file datos/calificaciones.csv (id 4)
    S-->>C: 9. result con el contenido del CSV (id 4)
    rect rgb(255, 225, 225)
        C->>S: 10. tools/call read_text_file C:/Windows/win.ini (id 5)
        S-->>C: 11. result con isError true, Access denied (id 5)
        Note right of S: ERROR DE EJECUCION DE HERRAMIENTA
    end
    rect rgb(255, 225, 225)
        C->>S: 12. herramientas/inventada (id 6)
        S--xC: 13. error code -32601, Method not found (id 6)
        Note right of S: ERROR DE PROTOCOLO
    end
    Note over C,S: Cierre
    Note over C,S: El cliente cierra stdin y el servidor termina
```

## 8. Problemas encontrados

- **El navegador integrado no dibujaba la página.** Con el panel oculto, los clics no llegaban al Inspector y no conectaba. Se resolvió mostrando el panel.
- **Primer historial con solo 6 entradas.** La guía pide al menos siete mensajes. Con dos herramientas el Inspector registró seis entradas, así que ejecuté una tercera (`list_directory_with_sizes`) y volví a exportar. El Inspector junta cada solicitud y su respuesta en una entrada.
- **Descarga del historial.** Como el navegador integrado no guarda archivos descargados en la carpeta de la práctica, intercepté en la página el contenido que genera el botón Export y lo escribí en `salida/historial_inspector.json`. El contenido es el mismo que exporta el botón.
- **Mi usuario de Windows en la traza.** El error de la lectura prohibida incluía la ruta de mi carpeta. Lo sustituí por `TU_USUARIO` en `salida/traza.jsonl` (y verifiqué que no quedara en ningún commit). Mi primer intento con `sed` no coincidió con las barras dobles del JSON, y lo corregí antes de publicar.
- **Diferencias con la guía:** los ids del Inspector empiezan en 0, y el Inspector propone la versión `2025-11-25` (más nueva que la del cliente de la guía).
- **Verificación:** la traza final tiene 13 líneas y todas son JSON válido, el último mensaje de la actividad B contiene `calificaciones.csv`, y la actividad C produce un error de cada clase. El diagrama de la actividad E lo validé dibujándolo con Mermaid 11.4.0 en una página local (sin errores y con los 13 mensajes). Falta comprobar el dibujo en GitHub tras publicar.

## 9. Fuentes

- Especificación de MCP: <https://modelcontextprotocol.io/specification>
- Especificación de JSON-RPC 2.0: <https://www.jsonrpc.org/specification>
- MCP Inspector: <https://github.com/modelcontextprotocol/inspector>
- Servidor `filesystem`: <https://github.com/modelcontextprotocol/servers>
- Diagramas de secuencia en Mermaid: <https://mermaid.js.org/syntax/sequenceDiagram.html>
- Guía de la práctica: `practica2_mcp.pdf` (del curso).
