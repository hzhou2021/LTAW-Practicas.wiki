# Documentación Técnica

## Descripción del Proyecto
Este proyecto es una tienda online estática que se ejecuta en un servidor web desarrollado con Node.js sin utilizar frameworks de alto nivel como Express. La aplicación sirve archivos HTML, CSS, JavaScript e imágenes estáticas desde el directorio `public`. Además, cuenta con una página de error 404 y una funcionalidad opcional de listado de archivos en la carpeta principal.

## Tecnologías Utilizadas
- **Node.js** (Módulos `http`, `fs`, `path`, `os`)
- **HTML, CSS y JavaScript**
- **Markdown** (para documentación)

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

## Instalación y Ejecución
1. Tener instalado **Node.js** en tu sistema.
2. Coloca todos los archivos en una carpeta y accede a ella desde la terminal.
3. Ejecuta el servidor con:
   ```sh
   node tienda.js
   ```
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

