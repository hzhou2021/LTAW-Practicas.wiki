¡Perfecto! Aquí tienes la documentación técnica y el manual de usuario en el **formato exacto** que me mostraste, pero adaptado al nuevo proyecto de la tienda con todas las especificaciones de la práctica 2:

---

```markdown
# Documentación Técnica

## Descripción General
Este proyecto implementa una tienda online llamada **V-Games**, desarrollada con Node.js utilizando el módulo `http`. Sirve archivos estáticos desde un directorio `public`, gestiona usuarios y productos desde un fichero `tienda.json` y permite login, carrito de compras, checkout y búsqueda con autocompletado.

## Tecnologías Utilizadas
- **Node.js** (`http`, `fs`, `path`, `os`)
- **HTML, CSS, JavaScript**
- **JSON** (como base de datos)
- **Markdown** (para documentación)

## Requisitos
- Node.js (versión 12 o superior)

## Descripción de los Módulos Utilizados
- `http`: Manejo de peticiones y respuestas del servidor.
- `fs`: Lectura y escritura de archivos.
- `path`: Resolución de rutas de archivo.
- `os`: Detección de la IP local.
- `URLSearchParams`: Parseo de datos POST.

## Estructura del Proyecto
```
V-Games/
├── public/
│   ├── styles.css
│   ├── checkout.css
│   └── imágenes/
├── tienda.js
├── tienda.json
```

---

# Documentación Técnica - V-Games

## Explicación del Código

### 1. Importación de módulos
```js
const http = require('http');
const fs = require('fs');
const path = require('path');
const os = require('os');
```

### 2. Constantes de configuración
```js
const PORT = 8001;
const ROOT_DIR = path.join(__dirname, 'public');
```

### 3. IP local del servidor
```js
function getLocalIP() {
  // retorna IP local para uso en red
}
```

### 4. Funciones auxiliares
- `slugify(nombre)`: Crea slugs para URLs amigables.
- `getUserFromCookie(req)`: Extrae el usuario de la cookie.
- `getCartForUser(nombreUsuario)`: Devuelve el carrito del usuario desde `tienda.json`.
- `saveCartForUser(nombreUsuario, carritoArray)`: Guarda el carrito.
- `contarCarrito(req)`: Devuelve la cantidad de productos en el carrito.

### 5. Rutas implementadas
#### a) Página principal `/`
- Lista los productos desde `tienda.json`.
- Incluye buscador y botón para login o logout.
- Usa cookies para mostrar sesión activa.

#### b) Login `/login` (POST)
- Verifica nombre y clave del usuario.
- Crea cookie en respuesta HTTP.

#### c) Logout `/logout` (POST)
- Borra la cookie `user`.

#### d) Búsqueda `/buscar?q=...` (GET)
- Devuelve sugerencias con productos cuyo nombre coincide.

#### e) Página de producto `/producto/:slug`
- Muestra detalles del producto.
- Permite añadir al carrito si hay stock y el usuario ha iniciado sesión.

#### f) Añadir al carrito `/add-to-cart`
- Añade el producto al carrito del usuario.

#### g) Eliminar del carrito `/remove-from-cart`
- Permite quitar un producto del carrito desde checkout.

#### h) Checkout `/checkout`
- GET: muestra resumen y formulario.
- POST: procesa el pedido, descuenta stock, guarda en `tienda.json`.

#### i) Listado de archivos `/ls`
- Muestra archivos del proyecto en una lista HTML.

#### j) 404
- Página personalizada con diseño.

---

## Funcionalidades Principales
- Login y logout con validación desde fichero JSON.
- Carrito de compras persistente por usuario.
- Checkout con formulario y validación de stock.
- Búsqueda con autocompletado desde el cliente.
- Visualización de productos por página individual.
- Almacenamiento de pedidos en `tienda.json`.

---

## Mejoras Implementadas
- ✔️ Login con usuario y **contraseña** (campo nuevo en `tienda.json`)
- ✔️ **Control de stock**: no se puede comprar si no hay unidades disponibles
- ✔️ **Checkout dinámico**: resumen de compra, eliminación de productos, y total actualizado
- ✔️ **Buscador autocompletado** con redirección directa al producto
- ✔️ Página 404 con diseño e imagen ilustrativa
- ✔️ Listado de archivos en `/ls`
- ✔️ Diseño limpio y organizado
- ✔️ Uso de cookies seguras con `HttpOnly` y `SameSite=Strict`

---

# Manual de Usuario

## Introducción
Bienvenido a **V-Games**, la tienda online donde podrás explorar juegos, iniciar sesión y realizar compras de forma segura.

## Acceso a la Tienda
1. Abre tu navegador preferido.
2. Visita la tienda con la dirección:
   - Local: `http://localhost:8001`
   - Red: `http://[IP_LOCAL]:8001`

## Iniciar Sesión
1. Haz clic en el ícono 👤 de la cabecera.
2. Introduce tus credenciales:
   - Usuario: `usuario`
   - Clave: `abcd`
3. Si es correcto, verás tu nombre y el icono del carrito.

## Buscar Productos
- Escribe al menos 3 letras en la caja de búsqueda.
- Selecciona el producto sugerido para ir directamente a su página.

## Comprar Productos
1. Accede a un producto desde la página principal o la búsqueda.
2. Si hay stock y estás logueado, verás el botón "Añadir al carrito".
3. El icono 🛒 se actualiza con el número de productos.
4. Haz clic en el icono del carrito para acceder a **Checkout**.

## Finalizar la Compra
1. Revisa tu lista de productos.
2. Si deseas, elimina productos individuales.
3. Introduce tu dirección de envío y número de tarjeta.
4. Confirma la compra.
5. Recibirás un mensaje de agradecimiento y tu pedido quedará registrado.

## Cerrar Sesión
Haz clic en el botón "Salir" para cerrar sesión y eliminar la cookie del navegador.

---

## Recomendaciones
- Usa un navegador moderno (Chrome, Firefox).
- Si el servidor no responde, asegúrate de haber ejecutado `node tienda.js`.

---
```

¿Te gustaría que también lo adapte a un segundo documento separado solo como *manual de usuario*, si se requiere presentarlo por separado?