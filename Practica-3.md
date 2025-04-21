# Documentación Técnica - Aplicación Web de Chat

## Descripción General
Esta aplicación de chat permite la comunicación en tiempo real entre múltiples usuarios desde navegadores web. El servidor, desarrollado con Node.js y Express, gestiona conexiones y mensajes mediante la biblioteca Socket.IO. La interfaz de usuario es dinámica y está escrita en HTML, CSS y JavaScript.

---

## Tecnologías Utilizadas
- **Node.js**: Entorno de ejecución del servidor.
- **Express**: Framework web para Node.js, para servir contenido estático.
- **Socket.IO**: Comunicación en tiempo real mediante WebSockets.
- **HTML/CSS/JavaScript**: Para la construcción del cliente web.

---

## Estructura del Proyecto

```
CHAT/
├── node_modules  
├── public/  
│   ├── index.html # Interfaz del cliente   
│   ├──script.js # Lógica cliente   
│   ├── styles.css # Estilos  
│   └── sonido_notificacion.mp3 # Sonido de notificación  
├── chat.js (servidor)  
├── package-lock.json
├── package.json
```

---

## Explicación del Código

### 🔧 `chat.js` - Código del Servidor

```js
const express = require('express');
const http = require('http');
const socketIO = require('socket.io');
```
- Se importan los módulos necesarios: Express para el servidor web, HTTP para el servidor base y Socket.IO para WebSockets.

```js
const PORT = 8009;
const app = express();
const server = http.createServer(app);
const io = socketIO(server);
```
- Se configura el servidor para escuchar en el puerto 8009 y se asocia a Socket.IO.

```js
app.use(express.static(__dirname + '/public'));
```
- Se sirve la carpeta `public` como contenido estático para el cliente.

```js
let users = {};  // Lista de usuarios conectados
```

```js
io.on('connection', (socket) => {
  users[socket.id] = 'Usuario-' + socket.id.substring(0, 4);
```
- Al conectarse un nuevo cliente, se le asigna un nombre automático basado en su ID de socket.

```js
  socket.emit("nickname", users[socket.id]);  // Se envía al cliente su nickname
```

```js
  socket.emit('message', `Bienvenido...`);
  socket.broadcast.emit('message', `${users[socket.id]} se ha conectado`);
```
- Se envía un mensaje privado de bienvenida al nuevo usuario y se notifica a los demás sobre su llegada.

```js
  socket.on('message', (msg) => {
    if (msg.startsWith('/')) {
      // Procesamiento de comandos
    } else {
      io.emit('message', `${users[socket.id]}: ${msg}`);
    }
  });
```
- Si el mensaje inicia con `/`, se interpreta como comando y no se reenvía al resto.
- De lo contrario, se difunde a todos los usuarios.

#### Comandos Implementados

- `/help`: Lista de comandos disponibles.
- `/list`: Lista de usuarios conectados.
- `/hello`: Saludo del servidor.
- `/date`: Muestra la fecha y hora actual.
- `/nick nuevo_nombre`: Permite cambiar el nickname del usuario.
- `/dm usuario mensaje`: Envía un mensaje directo (privado) a otro usuario.

```js
socket.on('typing', (status) => { ... });
```
- Se transmite el estado de escritura a otros usuarios para mostrar “usuario está escribiendo...”.

```js
socket.on('disconnect', () => {
  // Se notifica desconexión y se elimina el usuario
});
```

---

### 💻 `script.js` - Lógica del Cliente

```js
const socket = io();
```
- Se establece la conexión con el servidor mediante Socket.IO.

```js
socket.on("nickname", (nick) => {
  myName = nick;
});
```
- Recibe y almacena el nickname asignado por el servidor.

```js
socket.on("message", (msg) => {
  addMessage("General", msg);
});
```
- Agrega el mensaje recibido al chat general.

```js
socket.on("privateMessage", ({ from, to, text }) => {
  // Mensaje directo recibido
});
```
- Maneja mensajes privados, creando un nuevo canal exclusivo entre emisor y receptor.

```js
socket.on("typing", ({ user, status }) => {
  typingIndicator.innerText = status ? `${user} está escribiendo...` : '';
});
```
- Muestra un indicador en pantalla cuando un usuario está escribiendo.

```js
chatForm.addEventListener("submit", (e) => {
  // Envío de mensaje por formulario (Enter)
});
```

```js
msgEntry.addEventListener("input", () => {
  // Detecta cuando el usuario empieza o deja de escribir
});
```

---

## Eventos entre Cliente y Servidor

| Dirección | Evento            | Descripción                                           |
|----------|-------------------|-------------------------------------------------------|
| Cliente → Servidor | `message`          | Enviar mensaje o comando                           |
| Cliente → Servidor | `typing`           | Indicar estado de escritura                        |
| Servidor → Cliente | `message`          | Mensajes generales (broadcast)                     |
| Servidor → Cliente | `privateMessage`   | Mensaje privado a un usuario                       |
| Servidor → Cliente | `nickname`         | Nickname asignado o actualizado                    |
| Servidor → Cliente | `userList`         | Lista actualizada de usuarios conectados           |
| Servidor → Cliente | `typing`           | Estado de escritura de otro usuario                |

---

## Mejoras Implementadas
- ✅ Cambio de nickname con `/nick`
- ✅ Mensajes privados con `/dm`
- ✅ Indicador de escritura
- ✅ Lista de usuarios en tiempo real
- ✅ Sonido de notificación al recibir mensajes
- ✅ Sistema de chats organizados (general y privados)

---

## Cómo Ejecutar el Proyecto

1. Instalar dependencias:
```bash
npm install
```

2. Ejecutar servidor:
```bash
node chat.js
```

3. Abrir en el navegador:
```
http://localhost:8009 o http://[IP_LOCAL]:8009
```

---

# Manual de Usuario - Chat Web

## Introducción
Bienvenido al Chat Web. Esta aplicación te permite comunicarte en tiempo real con otros usuarios desde tu navegador.

## Acceso
Abre tu navegador e ingresa a la siguiente URL: http://localhost:8009 o http://[IP_LOCAL]:8009

## Interfaz Principal
- **Panel izquierdo**: Lista de usuarios conectados y chats disponibles.
- **Zona central**: Historial de mensajes del chat activo.
- **Entrada de texto**: Escribe tus mensajes aquí. Presiona `Enter` para enviar y `Shift + Enter` para salto de línea.
- **Indicador**: Muestra cuando otro usuario está escribiendo.

## Uso Básico
Al ingresar, se te asignará un nombre automático como "Usuario-XXXX", visible para los demás. Puedes cambiarlo con `/nick`.

### Enviar Mensajes
1. Escribe tu mensaje en la caja inferior.
2. Presiona `Enter` para enviar.

### Comandos Disponibles
- `/help`: Muestra todos los comandos.
- `/list`: Muestra los usuarios conectados.
- `/hello`: Recibe un saludo del servidor.
- `/date`: Muestra la fecha y hora actuales.
- `/nick nuevo_nombre`: Cambia tu nombre.
- `/dm nombre_usuario mensaje`: Envia un mensaje privado a ese usuario.

## Consejos
- Usa `Shift + Enter` para saltos de línea sin enviar el mensaje.
- Mantén abierta la pestaña del navegador para continuar conectado.
- Si cierras o reinicias la página se borrará todo los mensajes y te conectarás como un nuevo usuario.


