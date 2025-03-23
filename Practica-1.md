# Documentación Técnica

## Descripción General
Este proyecto implementa un servidor HTTP en Node.js utilizando el módulo `http` para servir archivos estáticos desde un directorio `public`. Además, proporciona una funcionalidad adicional para listar archivos en el directorio del proyecto cuando se accede a la ruta `/ls`.

## Tecnologías Utilizadas
- **Node.js** (Módulos `http`, `fs`, `path`, `os`)
- **HTML, CSS y JavaScript**
- **Markdown** (para documentación)

## Requisitos
- Node.js (versión 12 o superior)

## Descripción de los Módulos Utilizados
- `http`: Creación del servidor HTTP.
- `fs`: Lectura y manipulación de archivos.
- `path`: Manejo de rutas de archivos y directorios.
- `os`: Obtención de información del sistema, como la IP local.

## Estructura del Proyecto
```
P1/
├── public/
│   ├── index.html
│   ├── styles.css
│   ├── 404.html
│   ├── cs.html
│   ├── lol.html
│   ├── Cuphead.html
│   ├── eldenring.html
│   ├── minecraft.html
│   ├── fifa.html
│   ├── cs.jpeg
│   ├── lol.jpeg
│   ├── Cuphead.jpeg
│   ├── eldenring.jpeg
│   ├── minecraft.jpeg
│   ├── fifa.jpeg
├── tienda.js
```

# Documentación Técnica - Servidor HTTP en Node.js

## Explicación del Código

### 1. Importación de módulos
```js
const http = require('http');
const fs = require('fs');
const path = require('path');
const os = require('os');
```
Se importan los módulos necesarios para manejar la creación del servidor, el sistema de archivos, las rutas y la obtención de información del sistema.

### 2. Definición de constantes
```js
const PORT = 8001;
const ROOT_DIR = path.join(__dirname, 'public');
```
- `PORT`: Puerto en el que se ejecuta el servidor.
- `ROOT_DIR`: Directorio donde se encuentran los archivos estáticos a servir.

### 3. Obtención de la IP local
```js
function getLocalIP() {
    const interfaces = os.networkInterfaces();
    for (const iface of Object.values(interfaces)) {
        for (const config of iface) {
            if (config.family === 'IPv4' && !config.internal) {
                return config.address;
            }
        }
    }
    return 'localhost';
}
```
Esta función recorre las interfaces de red del sistema y devuelve la IP local de la máquina.

### 4. Definición de tipos MIME
```js
const mimeTypes = {
    '.html': 'text/html',
    '.css': 'text/css',
    '.js': 'application/javascript',
    '.png': 'image/png',
    '.jpg': 'image/jpeg',
    '.jpeg': 'image/jpeg',
    '.gif': 'image/gif',
    '.ico': 'image/x-icon'
};
```
Se define un objeto con los tipos MIME asociados a extensiones de archivos comunes.

### 5. Creación del servidor HTTP
```js
const server = http.createServer((req, res) => {
```
Se crea el servidor HTTP que maneja las peticiones entrantes.

#### a) Normalización de la URL y obtención de la ruta del archivo solicitado
```js
let sanitizedPath = path.normalize(req.url).replace(/^(\.\.[/\\])+/, '');
let filePath = path.join(ROOT_DIR, sanitizedPath);
```
Se normaliza la ruta solicitada para prevenir ataques de acceso a archivos fuera del directorio permitido.

#### b) Listado de archivos al acceder a `/ls`
```js
if (req.url === '/ls') {
    fs.readdir(__dirname, (err, files) => {
        if (err) {
            res.writeHead(500, { 'Content-Type': 'text/plain' });
            return res.end('500 - Error interno del servidor');
        }
```
Si la ruta solicitada es `/ls`, se listan los archivos del directorio del proyecto y se genera una página HTML con enlaces a los mismos.

#### c) Manejo de la página principal (`index.html`)
```js
if (req.url === '/' || req.url === '/index.html') {
    filePath = path.join(ROOT_DIR, "index.html");
}
```
Si el usuario accede a la ruta `/`, se redirige a `index.html`.

#### d) Determinación del tipo de contenido
```js
const extname = path.extname(filePath);
const contentType = mimeTypes[extname] || 'application/octet-stream';
```
Se obtiene la extensión del archivo y se determina el tipo de contenido a devolver en la respuesta HTTP.

#### e) Lectura y respuesta con el archivo solicitado
```js
fs.readFile(filePath, (err, data) => {
    if (err) {
        if (err.code === 'ENOENT') {
            const notFoundPage = path.join(ROOT_DIR, "404.html");
            fs.readFile(notFoundPage, (err404, data404) => {
                if (err404) {
                    res.writeHead(404, { 'Content-Type': 'text/plain' });
                    res.end('404 - Página no encontrada');
                } else {
                    res.writeHead(404, { 'Content-Type': 'text/html' });
                    res.end(data404, 'utf-8');
                }
            });
        } else {
            res.writeHead(500, { 'Content-Type': 'text/plain' });
            res.end('500 - Error interno del servidor');
        }
    } else {
        res.writeHead(200, { 'Content-Type': contentType });
        res.end(data, 'utf-8');
    }
});
```
El servidor intenta leer el archivo solicitado y, en caso de error, maneja respuestas 404 y 500.

### 6. Inicio del servidor
```js
server.listen(PORT, '0.0.0.0', () => {
    const localIP = getLocalIP();
    console.log(`Servidor disponible en:`);
    console.log(`➤ Local:   http://localhost:${PORT}`);
    console.log(`➤ Red:     http://${localIP}:${PORT}`);
});
```
El servidor escucha en todas las interfaces de red y muestra las URLs de acceso en consola.

4. Accede a la tienda en el navegador:
   - **Localmente:** `http://localhost:8001`
   - **En la red:** `http://[IP_LOCAL]:8001`

## Funcionalidades Principales
- Servidor HTTP que responde con archivos estáticos (HTML, CSS, JS, imágenes).
- Manejo de errores con una página 404 personalizada.
- Lista de productos con enlaces a sus respectivas páginas.


## Mejoras Implementadas
- Diseño responsivo con CSS.
- Animaciones en la cabecera.
- listado de todos los ficheros que están en la misma carpeta de nuestra página principal (/ls)
- Uso de favicon.ico para el diseño de la página.
- Se ha añadido 3 productos más para la página.

---

# Manual de Usuario

## Introducción
Bienvenido a **V-Games**, una tienda en línea de videojuegos donde puedes ver información de diferentes juegos y navegar entre sus páginas.

## Acceso a la Tienda
1. Abre un navegador web.
2. Ingresa la dirección de la tienda:
   - Local: `http://localhost:8001`
   - Red: `http://[IP_LOCAL]:8001`

## Navegación
- La página principal muestra un catálogo de videojuegos.
- Cada producto tiene una imagen, un título y un botón "Ver más".
- Haciendo clic en "Ver más" se accede a la página con detalles del producto.
- Se puede regresar a la página principal desde cualquier producto.

## Elementos Adicionales
- Iconos de usuario y carrito (actualmente no funcionales).
- Pie de página con información de contacto.

## Recomendaciones
- Utilizar navegadores modernos como Chrome o Firefox para mejor compatibilidad.
- Si la tienda no carga, asegúrate de que el servidor está en ejecución (`node tienda.js`).

