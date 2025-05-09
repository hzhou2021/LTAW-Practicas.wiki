# Documentación Técnica - Aplicación de Escritorio: Servidor de Chat Local con Electron

## Descripción General
Esta aplicación convierte un servidor de chat web en una aplicación de escritorio nativa multiplataforma. Gracias a Electron, usuarios sin conocimientos técnicos pueden ejecutar un servidor local y permitir que dispositivos de la misma red (PCs, móviles, tablets) se conecten al chat. La interfaz principal muestra información del sistema, la URL de conexión, un botón para emitir mensajes de prueba y un código QR escaneable para facilitar el acceso desde móviles.

---

## Tecnologías Utilizadas
- **Node.js**: Entorno de ejecución para el backend y control del servidor.
- **Electron**: Plataforma para aplicaciones de escritorio basadas en Chromium y Node.js.
- **Express**: Servidor HTTP para alojar la interfaz cliente.
- **Socket.IO**: Comunicación en tiempo real mediante WebSockets.
- **QRCode**: Generación de código QR para facilitar la conexión.
- **HTML/CSS/JavaScript**: Construcción de la interfaz administrativa (renderer).

---

## Estructura del Proyecto


```
electron-chat-app/
├── main.js # Proceso principal de Electron
├── chatServer.js # Lógica del servidor Socket.IO
├── package.json
├── public/ # Cliente web del chat (se sirve al navegador)
│ ├── index.html
│ ├── script.js
│ └── chat.css
├── renderer/ # Interfaz gráfica para el administrador (Electron)
│ ├── index.html
│ ├── renderer.js
│ └── style.css

```

---
## Explicación del Código

---

### `main.js` – Proceso Principal de Electron

Este archivo representa el **punto de entrada** de la aplicación. Controla tanto la interfaz gráfica (ventana) como el lanzamiento del servidor de chat.

```js
const { app, BrowserWindow, ipcMain } = require('electron');
const { startChatServer, sendTestMessage } = require('./chatServer');
```
Se importa el núcleo de Electron y las funciones del módulo `chatServer.js`.

```js
app.whenReady().then(() => { ... });
```
Este evento se ejecuta cuando Electron está listo. Dentro de este bloque:
- Se lanza el servidor del chat.
- Se abre una ventana gráfica para la interfaz de administración.

```js
const win = new BrowserWindow({
  width: 800,
  height: 600,
  webPreferences: {
    nodeIntegration: true,
    contextIsolation: false
  }
});
```
Se crea una ventana con acceso a Node.js desde el proceso de renderizado (necesario para usar `process`, `ipcRenderer`, etc.).

```js
win.loadFile('renderer/index.html');
```
Se carga el archivo HTML que contiene la GUI del administrador del servidor.

```js
win.webContents.send('server-info', {...});
```
Una vez que la ventana está lista, se envía al render información útil como:
- Versiones de Node, Electron y Chrome.
- IP y puerto del servidor.

```js
ipcMain.on('send-test-message', (event, msg) => {
  sendTestMessage(msg);
});
```
Se recibe un mensaje desde el render (por ejemplo, al hacer clic en un botón), y se reenvía a todos los clientes conectados al chat mediante `Socket.IO`.

---

### `chatServer.js` – Lógica del Servidor

Este archivo contiene la lógica principal del servidor de chat, y se expone como módulo reutilizable.

```js
const express = require('express');
const http = require('http');
const socketIO = require('socket.io');
```
Se importan los módulos necesarios para crear el servidor web y de WebSockets.

```js
const app = express();
const server = http.createServer(app);
const io = socketIO(server);
```
Se configura Express como servidor HTTP y se conecta con `Socket.IO`.

```js
app.use(express.static(__dirname + '/public'));
```
Se sirve la carpeta `public/` como sitio web para los clientes que se conecten desde un navegador.

```js
let users = {};
```
Estructura para almacenar los usuarios conectados y su información.

```js
io.on('connection', (socket) => {
  // Asignación de nickname, eventos de conexión, mensajes y desconexión
});
```
Se gestionan todos los eventos relacionados con los clientes:
 - Asignación de nombre automático.
 - Difusión de mensajes generales y privados.
 - Recepción de comandos como `/nick`, `/list`, `/dm`, etc.
 - Estado de escritura (`typing`).
 - Desconexiones.

```js
function sendTestMessage(msg) {
  io.emit('message', msg);
}
```
Función exportada que permite al proceso principal (Electron) enviar un mensaje a todos los clientes.

---

### `renderer.js` – Interfaz de Administración

Este script se ejecuta dentro de la ventana principal de Electron y gestiona la interacción visual del usuario con el sistema.

```js
const { ipcRenderer } = require('electron');
const QRCode = require('qrcode');
```
Se importa `ipcRenderer` para comunicarse con `main.js`.
Se importa `qrcode` para generar códigos QR dinámicamente.

```js
ipcRenderer.on('server-info', (event, data) => {
  // Mostrar versiones, IP, puerto y generar el QR
});
```
Se actualiza la interfaz con la información del servidor y se genera un QR con la URL de conexión.

```js
testBtn.addEventListener('click', () => {
  ipcRenderer.send('send-test-message', "Mensaje de prueba...");
});
```
Al pulsar el botón en la interfaz, se envía un evento al proceso principal para que este reenvíe el mensaje a todos los clientes.

```js
archEl.textContent = process.arch;
platformEl.textContent = process.platform;
cwdEl.textContent = process.cwd();
```
Muestra información del entorno del sistema directamente desde el proceso de Node.js.

```js
function addMessageToLog(text) { ... }
```
Añade líneas al área de log visual en la interfaz de administración.

---

### `public/index.html` y `script.js` – Cliente Web del Chat

- El archivo `index.html` define la interfaz del cliente.
- `script.js` gestiona toda la lógica del lado cliente:
  - Recepción de mensajes y notificaciones.
  - Ejecución de comandos.
  - Comunicación con el servidor mediante `Socket.IO`.
  - Indicadores de escritura, lista de usuarios, chats privados, etc.

---

## Comandos Implementados en el Chat

- `/help`: Lista de comandos disponibles.
- `/list`: Usuarios conectados actualmente.
- `/hello`: Saludo del servidor.
- `/date`: Fecha y hora actual.
- `/nick nuevo_nombre`: Cambiar el nickname.
- `/dm usuario mensaje`: Mensaje privado a un usuario.

---

## Eventos entre Procesos

| Dirección              | Evento                 | Descripción                                  |
|------------------------|------------------------|----------------------------------------------|
| Renderer → Main        | `send-test-message`    | Envía un mensaje de prueba a los clientes    |
| Main → Renderer        | `server-info`          | Envío de IP, puerto y versiones a la GUI     |
| Cliente (web) ↔ Servidor | `message`, `typing`, etc. | Comunicación en tiempo real vía Socket.IO |

---

## Mejoras Implementadas
- ✅ Información del sistema (Node, Electron, plataforma, arquitectura).
- ✅ Código QR
- ✅ Empaquetado (no he podido subir el mio debido a que pesaba más de 100 MB pero con npm run dist te crea el ejecutable)

---

# Manual de Usuario - Servidor de Chat Electron

## Introducción
Esta aplicación te permite iniciar un servidor de chat local fácilmente. Podrás conectarte desde cualquier dispositivo en tu red y comunicarte con otros usuarios.

## Instalación

1. Asegúrate de tener Node.js instalado.
2. Clona el repositorio o descarga los archivos del proyecto.
3. Abre una terminal en el directorio del proyecto.
4. Ejecuta los siguientes comandos:

npm install
npm start

## Uso del Panel de Administración

Al iniciar la app, se abrirá una ventana con:

- Información técnica (versiones de Node, Electron, Chrome; arquitectura, plataforma y ruta).
- La URL a la que deben conectarse los clientes.
- Un **código QR** para escanear desde dispositivos móviles.
- Un **botón** para enviar mensajes de prueba a todos los usuarios conectados.
- Un **log visual** con los eventos enviados desde el servidor.

---

## Conexión de Clientes

1. Asegúrate de estar conectado a la **misma red local** (WiFi o Ethernet).
2. Desde un navegador en otro dispositivo, abre la **URL** que aparece en el panel de administración.
3. La interfaz web del chat se cargará automáticamente.
4. Podrás comunicarte en tiempo real con otros usuarios conectados a la red.

---

## Funcionalidad del Cliente Web

- Enviar y recibir mensajes en tiempo real.
- Cambiar de nombre de usuario con `/nick`.
- Ver quién está conectado con `/list`.
- Enviar mensajes privados con `/dm usuario mensaje`.
- Para ver todos los comandos y más usa `/help`.

---

## Consejos

- Escanea el código QR desde tu móvil para evitar escribir la dirección.
- Puedes conectar múltiples dispositivos al mismo tiempo.
- Si cierras la aplicación, el servidor se detiene y todos los usuarios serán desconectados.

---

## Empaquetado

Si deseas generar un ejecutable para tu sistema operativo, ejecuta en la terminal:

```bash
npm run dist


