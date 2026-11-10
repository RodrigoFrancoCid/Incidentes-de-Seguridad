# 🧠 Local RAG

Aplicación web para **chatear con tus propios documentos** usando [Ollama](https://ollama.com) en local. Subes archivos (`.txt`, `.md`, `.pdf`, `.docx`), la app los indexa y puedes hacerles preguntas en un chat. Las respuestas se basan en el contenido de tus documentos e indican las fuentes.

Todo funciona en tu ordenador: **no usa OpenAI, Gemini, Anthropic ni ningún servicio externo, y los documentos nunca salen del equipo**.

> Basado en la lógica RAG de [Extension_Chrome_Ollama_RAG](https://github.com/jesusninoc/Extension_Chrome_Ollama_RAG), convertida en una página web independiente.

## Contenido

1. [Qué necesitas](#1-qué-necesitas)
2. [Instalación paso a paso](#2-instalación-paso-a-paso)
3. [Uso de la aplicación](#3-uso-de-la-aplicación)
4. [Cómo funciona](#4-cómo-funciona)
5. [Estructura del proyecto](#5-estructura-del-proyecto)
6. [Configuración y rendimiento](#6-configuración-y-rendimiento)
7. [CORS y OLLAMA_ORIGINS](#7-cors-y-ollama_origins)
8. [Solución de problemas](#8-solución-de-problemas)

---

## 1. Qué necesitas

| Requisito | Para qué sirve | Dónde conseguirlo |
|---|---|---|
| **Node.js 18 o superior** (incluye `npm`) | Ejecuta el servidor local de la web | https://nodejs.org (versión LTS) |
| **Ollama** | Ejecuta los modelos de IA en tu equipo | https://ollama.com/download |
| **Modelo de chat** (p. ej. `llama3`) | Genera las respuestas | `ollama pull llama3` |
| **Modelo de embeddings** `nomic-embed-text` | Convierte textos en vectores para buscar | `ollama pull nomic-embed-text` |
| Un navegador moderno | Chrome, Edge, Firefox o Safari | — |

Recursos orientativos: 8 GB de RAM o más para modelos de 3B–8B. Con GPU las respuestas son mucho más rápidas.

---

## 2. Instalación paso a paso

### 2.1 Instalar Node.js

Descarga el instalador **LTS** desde https://nodejs.org y ejecútalo con las opciones por defecto (deja marcado "Add to PATH"). **Cierra y vuelve a abrir la terminal** y comprueba:

```bash
node -v
npm -v
```

### 2.2 Instalar Ollama

- **Windows / macOS:** descarga el instalador desde https://ollama.com/download.
- **Linux:**
  ```bash
  curl -fsSL https://ollama.com/install.sh | sh
  ```

Comprueba que funciona:

```bash
ollama list
```

### 2.3 Descargar los modelos en Ollama

Se necesitan **dos modelos**: uno para chatear y otro para los embeddings. Sin el segundo no se pueden indexar documentos.

```bash
ollama pull llama3
ollama pull nomic-embed-text
```

- `llama3` puede sustituirse por cualquier modelo de chat (`mistral`, `gemma`, `qwen`, `llama3.2:3b`…). Los que tengas instalados aparecerán solos en el selector de la web.
- `nomic-embed-text` pesa unos 270 MB.

Verifica que ambos aparecen:

```bash
ollama list
```

### 2.4 Descargar el proyecto e instalar dependencias

```bash
git clone <URL-DE-ESTE-REPOSITORIO>
cd local-rag
npm install
```

Si descargaste el proyecto como `.zip`: **extráelo** (clic derecho → *Extraer todo…*) y entra en la carpeta que contiene `package.json`. Ojo: a veces queda una carpeta `local-rag` dentro de otra `local-rag`.

`npm install` descarga `express`, `pdfjs-dist` y `mammoth`. Es lo único que necesita Internet, y solo una vez.

### 2.5 Arrancar

```bash
npm start
```

Verás `Local RAG listo en http://localhost:3000`. Deja esa terminal abierta mientras uses la app.

### 2.6 Abrir la aplicación

👉 **http://localhost:3000**

> No abras `index.html` con doble clic (`file://`): la app necesita servirse por HTTP.

---

## 3. Uso de la aplicación

1. Abre http://localhost:3000.
2. Comprueba que arriba pone **🟢 Ollama conectado**.
3. Elige el modelo en el selector de la barra superior.
4. Pulsa **+ Subir documento** (o arrastra archivos). Puedes subir varios.
5. Espera a que cada documento muestre **✓ Indexado**.
6. Escribe tu pregunta y pulsa **Enviar** o **Enter** (Mayús+Enter para salto de línea).
7. La respuesta aparece en streaming, con las **fuentes utilizadas** debajo.

### Funcionalidades

**Interfaz**
- Barra superior con el estado de Ollama, el selector de modelo y el acceso a la configuración.
- Panel lateral de documentos y zona de chat. Diseño oscuro y adaptable a pantallas pequeñas.

**Documentos**
- Formatos: `.txt`, `.md`, `.pdf`, `.docx`. Subida múltiple con botón o arrastrando.
- Progreso visible: documento leído, texto extraído, chunks creados, embeddings generados, indexado.
- Por documento: **Preguntar** (limita la búsqueda a ese archivo), **Reindexar** y **Eliminar** (borra también sus embeddings). También **Eliminar todos**.
- Se guardan en el navegador (IndexedDB): al cerrar y reabrir la página siguen ahí.

**Chat**
- Respuestas en streaming y siempre completas, sin recortes.
- Historial y contexto de la conversación (se pueden hacer preguntas de seguimiento).
- Botones para **Detener** la generación y **Limpiar conversación**.
- Cada respuesta cita los documentos y las páginas (en PDF) usados, y permite ver los fragmentos recuperados con su similitud.

**Errores claros:** avisos con la acción a seguir cuando Ollama está apagado, falta un modelo, no se puede leer un documento o fallan los embeddings.

---

## 4. Cómo funciona

```
DOCUMENTO → texto → chunks → embeddings → IndexedDB

PREGUNTA → embedding → similitud coseno → TOP_K chunks
        → prompt RAG → Ollama (streaming) → respuesta + fuentes
```

1. El texto del documento se extrae (PDF.js para PDF, Mammoth.js para DOCX) y se divide en **chunks** de 1000 caracteres con 200 de solapamiento.
2. Cada chunk se convierte en un vector con `nomic-embed-text` y se guarda en **IndexedDB**.
3. Al preguntar, la pregunta se convierte en vector y se comparan con los chunks por **similitud coseno**. Se eligen los `TOP_K = 5` más parecidos.
4. Esos fragmentos se envían a Ollama junto con la pregunta y el historial, indicándole que use el contexto y que no invente.
5. La respuesta llega por streaming (`/api/chat`) y se muestra al instante.

---

## 5. Estructura del proyecto

```
local-rag/
├── package.json
├── server.js              Servidor local: web, librerías PDF/DOCX y proxy a Ollama
├── README.md
└── public/
    ├── index.html
    ├── css/styles.css
    └── js/
        ├── app.js         Arranque e interfaz
        ├── chat.js        Chat, streaming, historial y fuentes
        ├── ollama.js      Comunicación con la API de Ollama
        ├── rag.js         Recuperación por similitud y prompt RAG
        ├── embeddings.js  Embeddings y similitud coseno
        ├── documents.js   Lectura e indexación de documentos
        ├── chunking.js    División en fragmentos
        ├── storage.js     IndexedDB
        ├── config.js      Parámetros por defecto
        └── utils.js       Utilidades (markdown seguro, errores…)
```

Tecnologías: HTML5, CSS3, JavaScript (ES6+) sin frameworks, Node.js + Express, PDF.js, Mammoth.js e IndexedDB.

---

## 6. Configuración y rendimiento

Se cambia desde el botón ⚙ de la web (valores por defecto en `public/js/config.js`):

| Ajuste | Por defecto | Qué hace |
|---|---|---|
| Modelo LLM | autodetectado | Modelo de chat |
| Modelo de embeddings | `nomic-embed-text` | Si lo cambias, pulsa **Reindexar** en cada documento |
| `TOP_K` | 5 | Chunks enviados como contexto |
| Chunk size | 1000 | Caracteres por chunk |
| Chunk overlap | 200 | Solapamiento entre chunks |
| `num_ctx` | 8192 | Ventana de contexto pedida a Ollama |

**Para respuestas más rápidas**
- Usa un modelo más pequeño (p. ej. `llama3.2:3b`) y evita los que "razonan" (`qwen3`, `deepseek-r1`).
- Comprueba con `ollama ps` que usa la GPU (`100% GPU`).
- Baja `TOP_K` a 3 y `num_ctx` a 4096.
- Para que el modelo no se descargue de memoria: `setx OLLAMA_KEEP_ALIVE "1h"` (Windows; reinicia Ollama después).

**Para respuestas más detalladas:** sube `TOP_K` (6–8), usa un modelo mayor y escribe documentos con encabezados claros por tema.

---

## 7. CORS y OLLAMA_ORIGINS

El navegador solo deja que una web hable con `http://localhost:11434` si Ollama acepta su origen.

- Con la app en `http://localhost:3000` **normalmente no hay que hacer nada**: Ollama acepta por defecto los orígenes `localhost`.
- Si la conexión directa falla, la web usa automáticamente el **proxy `/ollama`** del servidor local (el indicador mostrará "Ollama conectado (proxy)").
- Si abres la app desde otro origen (otra IP de la red, otro dominio…), configura `OLLAMA_ORIGINS` con ese origen y reinicia Ollama:

**Windows:** cierra Ollama, crea la variable de entorno de usuario `OLLAMA_ORIGINS` con el valor `http://localhost:3000` y vuelve a abrir Ollama.

**macOS:**
```bash
launchctl setenv OLLAMA_ORIGINS "http://localhost:3000"
```
y reinicia Ollama.

**Linux (systemd):** `sudo systemctl edit ollama.service` y añade
```ini
[Service]
Environment="OLLAMA_ORIGINS=http://localhost:3000"
```
después `sudo systemctl daemon-reload && sudo systemctl restart ollama`.

Evita `OLLAMA_ORIGINS="*"`, porque permitiría que cualquier web abierta en tu navegador hable con tu Ollama.

---

## 8. Solución de problemas

| Problema | Causa y solución |
|---|---|
| `"npm" no se reconoce como un comando` | Node.js no está instalado o la terminal se abrió antes de instalarlo. Instálalo, **cierra y abre una terminal nueva** y prueba `npm -v`. |
| `npm error ENOENT ... package.json` | Estás en la carpeta equivocada. Entra en la que contiene `package.json` (a veces hay un `local-rag` dentro de otro). |
| 🔴 *Ollama desconectado* | Inicia Ollama (abre la app o `ollama serve`). Prueba `curl http://localhost:11434/api/tags`. Si funciona en la terminal pero no en la web, revisa la sección CORS. |
| Aviso rojo: *"El modelo de embeddings no está instalado"* | Ejecuta `ollama pull nomic-embed-text`. El aviso desaparece solo en unos 10 segundos. |
| *"El modelo … no está instalado"* al preguntar | Ejecuta `ollama pull <modelo>` o elige otro en el selector. |
| El documento sale con error | Pulsa **Reindexar** una vez resuelto el problema (p. ej. instalar el modelo de embeddings). |
| El PDF no se puede leer | Si es un PDF escaneado (solo imágenes) no tiene texto: necesita OCR. Si tiene contraseña, quítala. |
| Respuesta vacía o muy genérica | Prueba otro modelo, sube `TOP_K` o revisa en *Ver fragmentos recuperados* si los trozos tienen relación con la pregunta. |
| *"No se ha encontrado información relevante"* | Reformula la pregunta, busca en todos los documentos o baja `MIN_SIMILARITY` en `config.js`. |
| Va lento | Mira la sección de rendimiento: modelo más pequeño, GPU y menos contexto. |

---

## Limitaciones

- La calidad de las respuestas depende del contenido del documento y del tamaño del modelo.
- Los PDF escaneados requieren OCR previo.
- No sustituye a un experto: en temas delicados (por ejemplo, respuesta a incidentes de seguridad) hay que verificar los consejos.

## Autor

_______________________ — _______________________ (asignatura / curso)
