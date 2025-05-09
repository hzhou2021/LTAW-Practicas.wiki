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

### `main.js` - Proceso Principal

- Inicia la aplicación Electron.
- Lanza el servidor del chat importando `chatServer.js`.
- Crea la ventana de administración (`BrowserWindow`) con Node.js habilitado.
- Usa `ipcMain` para recibir eventos desde el renderer (por ejemplo, botón de prueba).
- Envía información como versiones y dirección IP al renderer.

### `chatServer.js` - Servidor de Chat

- Levanta un servidor Express y un Socket.IO en el puerto 8009.
- Sirve el cliente web desde la carpeta `public/`.
- Administra usuarios, mensajes, comandos (`/help`, `/nick`, `/dm`, etc.).
- Exporta funciones para emitir mensajes globales desde el proceso principal.

### `renderer.js` - Proceso de Renderizado

- Recibe la información enviada desde `main.js` (versiones, URL).
- Muestra dicha información en la interfaz (`index.html`).
- Genera un código QR escaneable con la URL del servidor.
- Muestra mensajes del administrador en un log visual.
- Permite enviar mensajes de prueba al servidor con un botón.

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

```bash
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
- Ver un indicador de “usuario está escribiendo...”.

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


