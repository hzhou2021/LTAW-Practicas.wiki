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