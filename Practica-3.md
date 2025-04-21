# Documentación Técnica - Aplicación Web de Chat

## Descripción General
Esta aplicación de chat en tiempo real permite a múltiples usuarios comunicarse desde navegadores web. El servidor está desarrollado con **Node.js**, utilizando **Express** para servir los archivos estáticos y **Socket.IO** para el intercambio en tiempo real.

## Tecnologías Utilizadas
- Node.js
- Express.js
- Socket.IO
- HTML, CSS y JavaScript en el cliente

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

## Funcionamiento del Servidor
- Escucha en el puerto `8009`.
- Cada cliente que se conecta recibe un nickname automático (`Usuario-XXXX`) que puede cambiar con `/nick`.
- El servidor maneja mensajes y comandos especiales iniciados por `/`.

### Comandos Soportados
| Comando       | Descripción                                       |
|---------------|---------------------------------------------------|
| `/help`       | Lista todos los comandos disponibles              |
| `/list`       | Muestra los usuarios actualmente conectados       |
| `/hello`      | Saludo personalizado desde el servidor            |
| `/date`       | Devuelve la fecha y hora actual                   |
| `/nick`       | Cambia el nickname del usuario                    |
| `/dm`         | Envia mensaje directo a otro usuario              |

## Eventos WebSocket (Socket.IO)
### Cliente → Servidor
- `message`: Enviar mensaje (general o comando)
- `typing`: Notificación de escritura

### Servidor → Cliente
- `message`: Difusión de mensajes generales
- `privateMessage`: Mensajes directos
- `nickname`: Asignación o cambio de nickname
- `userList`: Lista de usuarios conectados
- `typing`: Usuario escribiendo

## Mejoras Implementadas
- **Nicknames personalizables** mediante el comando `/nick`
- **Mensajes privados** con `/dm`
- **Notificación sonora** al recibir mensajes
- **Indicador de escritura** ("Usuario está escribiendo...")
- **Lista actualizada de usuarios conectados**

## Cómo Ejecutar el Proyecto
npm install  
node chat.js

---

# Manual de Usuario - Chat Web

## Introducción
Bienvenido al Chat Web. Esta aplicación te permite comunicarte en tiempo real con otros usuarios desde tu navegador.

## Acceso
Abre tu navegador e ingresa a la siguiente URL: http://localhost:8009 o http://LocalIP:8009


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

### Funcionalidades Avanzadas
- **Mensajes Privados**: Usa `/dm` para hablar en privado con alguien.
- **Sonidos de notificación**: Se reproducen al recibir mensajes.
- **Indicador de escritura**: Verás cuándo alguien está escribiendo.
- **Lista de usuarios conectados**: Se actualiza en tiempo real.

## Consejos
- Usa `Shift + Enter` para saltos de línea sin enviar el mensaje.
- Mantén abierta la pestaña del navegador para continuar conectado.


