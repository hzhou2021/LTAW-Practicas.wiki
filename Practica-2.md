# Documentación Técnica

## Descripción General
Este proyecto implementa una tienda online llamada V-Games, desarrollada con Node.js utilizando el módulo http. Genera páginas HTML de forma dinámica a partir de los datos en el fichero tienda.json, incluyendo productos, usuarios y pedidos. Además, sirve recursos estáticos desde el directorio public, y permite funcionalidades como login, carrito de compras, checkout y búsqueda con autocompletado.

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

## Estructura del Proyecto
```
V-Games/
├── public/
│   ├── styles.css
│   ├── checkout.css
│   ├── styles_404.css
│   ├── imágenes
│   └── favicon.ico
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
- Base de datos en fichero JSON con usuarios, productos y pedidos
- Front-end con una página principal y sus respectivas páginas para cada producto (6). También tiene un login y un checkout.
- Usuarios En la tienda debe haber al menos dos usuarios: root y otro, que ya están previamente registrados y son los que usaremos para las pruebas. La primera vez que te conectas la tienda mostrará su página principal, donde estará la opción de acceder a tu cuenta (login). Si no has accedido a tu cuenta no podrás realizar ninguna compra, aunque sí navegador por ella de forma anónima
- Login El acceso a tu cuenta se hará mediante una opción disponible en la página principal. Al acceder a esa opción se pedirá que introduzcas el nombre del usuario. Si el usuario es correcto, aparecerá la página principal y se te indicará que estás conectado como el usuario tal (por simplicidad el acceso será sólo con el nombre del usuario. Pedir un password se deja como mejora)
- Carrito de la compra Se implementará un carrito de la compra donde se irán añadiendo todos los productos. Para simplificar, no habrá opción de quitar del carrito
- Procesamiento de la compra Una vez que el usuario ya ha metido productos en el carrito, pinchará en una opción para finalizar la compra. La tienda mostrará una página con el contenido actual del carrito y un formulario para solicituar al usuario los siguientes datos adicionales: dirección de envío y número de tarjeta
- Búsqueda con autocompletado La página principal debe ofrecer la opción de buscar un producto mediante una caja de búsqueda. Al escribir 3 ó más caracteres, aparecerá un menú desplegable con las opciones posibles. Al apretar el botón de buscar se enviará esta inforamción, y el servidor devolverá una página con información sobre el producto (o ir directamente a la página del producto)

---

## Mejoras Implementadas
- ✔️ Login con usuario y **contraseña** (campo nuevo en `tienda.json`)
- ✔️ Logout para intercambiar entre usuarios.
- ✔️ **Control de stock**: al realizar finalizar la compra se decrementa el stock y se almacene en la base de datos. Si el stock de un producto es 0, no aparecer la opción de añadir al carrito.
- ✔️ **Carrito**: Muestra en la parte superior derecha el número de productos añadidos en este mismo instante y cada usuario tendrá un carrito propio. 
- ✔️ **Checkout dinámico**: resumen de compra, eliminación de productos, y total actualizado.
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
   - Usuario: `usuario1`
   - Clave: `1234`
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