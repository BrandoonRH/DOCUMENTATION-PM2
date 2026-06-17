# Servir archivos estáticos por HTTP (Expose static file over http)

Aunque PM2 es famoso por mantener vivas aplicaciones de backend (como APIs en Node.js), también incluye un servidor web estático integrado muy rápido y fácil de usar mediante el comando `pm2 serve`.

Esta característica te permite servir archivos en bruto (HTML, CSS, JS, imágenes) desde una carpeta específica, o desplegar aplicaciones frontend modernas conocidas como SPA (_Single Page Applications_).

> 💡 **Analogía para entender `pm2 serve`:**
> Levantar una API tradicional es como manejar la cocina de un restaurante: el servidor procesa peticiones, cocina los datos y los entrega "a la carta". En cambio, **servir archivos estáticos** es como una máquina expendedora: los archivos (tu sitio web ya compilado) ya están listos, el servidor solo tiene la tarea de entregárselos a quien los pida. PM2 trae su propia "máquina expendedora" integrada, lo que te ahorra tener que instalar y configurar servidores web complejos como Nginx o Apache para sitios sencillos.

---

## 1. Uso por CLI (Línea de Comandos)

Puedes servir tus archivos estáticos a través de HTTP con un comando muy simple:

```bash
pm2 serve <ruta> <puerto>
```

| Argumento  | Descripción                                                                    | Valor por defecto |
| ---------- | ------------------------------------------------------------------------------ | ----------------- |
| `<ruta>`   | Carpeta que contiene los archivos del sitio (`build`, `dist`, `public`, `out`) | Directorio actual |
| `<puerto>` | Puerto de red por donde responderá el servidor                                 | `8080`            |

**Ejemplo avanzado por CLI:**

Puedes combinar `pm2 serve` con las mismas opciones que usarías con cualquier app de PM2, como asignar un nombre al proceso o vigilar cambios:

```bash
pm2 serve ./dist 3000 --name "mi-frontend-web" --watch
```

---

## 2. A través de un Archivo de Procesos (Ecosystem File)

Para entornos de producción, siempre es mejor declarar tu servidor estático dentro de un archivo de procesos (`ecosystem.config.js`). Esto garantiza que la configuración persista y sobreviva a reinicios del servidor.

Para indicar que quieres servir un directorio, el atributo `script` debe tener exactamente el valor `"serve"`. La configuración se pasa mediante variables de entorno en el objeto `env`:

```javascript
module.exports = {
  apps: [
    {
      name: "mi-sitio-estatico",
      script: "serve",
      env: {
        PM2_SERVE_PATH: ".", // Ruta de la carpeta a exponer
        PM2_SERVE_PORT: 8080, // Puerto a utilizar
      },
    },
  ],
};
```

> **Detalle técnico:** `PM2_SERVE_PATH` y `PM2_SERVE_PORT` son opcionales. Si no los defines, PM2 usará el directorio actual y el puerto `8080` como valores por defecto, igual que en la CLI.

---

## 3. Servir aplicaciones SPA

Las SPA (_Single Page Applications_, como las creadas con **React**, **Vue** o **Angular**) gestionan el enrutamiento en el navegador usando JavaScript, no en el servidor.

### El problema

Si un usuario accede directamente a una ruta profunda como `tusitio.com/contacto`, el servidor estático buscará un archivo físico `contacto.html` o una carpeta `contacto/`. Al no encontrarlo, devolverá un **error 404**.

### La solución: `--spa`

La opción `--spa` le indica a PM2: _"si te piden una URL y el archivo no existe físicamente, no devuelvas un 404; devuelve siempre el `index.html`"_. La aplicación frontend tomará el control desde ahí y mostrará la vista correcta según la URL.

```
Petición: /contacto
      │
      ▼
¿Existe el archivo físico?
      │
   No ──▶  Sin --spa: devuelve 404 ❌
      │
      └──▶  Con --spa:  devuelve index.html ✅
                        (el router de React/Vue maneja el resto)
```

### Vía CLI

```bash
pm2 serve ./build 3000 --spa
```

### Vía Archivo de Procesos

```javascript
module.exports = {
  apps: [
    {
      name: "app-react",
      script: "serve",
      env: {
        PM2_SERVE_PATH: "./build",
        PM2_SERVE_PORT: 3000,
        PM2_SERVE_SPA: "true", // Activa el modo SPA
        PM2_SERVE_HOMEPAGE: "./index.html", // Archivo comodín al que se redirige el tráfico
      },
    },
  ],
};
```

---

## 4. Proteger el acceso con contraseña (Basic Auth)

Si alojas documentación interna, un panel privado o un entorno de staging, puedes proteger el acceso rápidamente con **Autenticación Básica HTTP (Basic Auth)**.

Cuando un visitante intente acceder, el navegador mostrará una ventana nativa solicitando usuario y contraseña antes de cargar cualquier archivo.

> ⚠️ **Nota de seguridad:** Basic Auth transmite las credenciales en Base64, que no es cifrado. Úsalo siempre detrás de HTTPS para que las credenciales viajen cifradas.

### Vía CLI

```bash
pm2 serve ./dist 8080 --basic-auth-username admin --basic-auth-password supersecreto123
```

### Vía Archivo de Procesos

```javascript
module.exports = {
  apps: [
    {
      name: "documentacion-privada",
      script: "serve",
      env: {
        PM2_SERVE_PATH: "./docs",
        PM2_SERVE_PORT: 8080,
        PM2_SERVE_BASIC_AUTH: "true", // Activa la protección
        PM2_SERVE_BASIC_AUTH_USERNAME: "admin", // Usuario
        PM2_SERVE_BASIC_AUTH_PASSWORD: "supersecreto123", // Contraseña
      },
    },
  ],
};
```

---

## Resumen de variables de entorno

| Variable                        | Descripción                                       | Valor por defecto |
| ------------------------------- | ------------------------------------------------- | ----------------- |
| `PM2_SERVE_PATH`                | Ruta de la carpeta a servir                       | Directorio actual |
| `PM2_SERVE_PORT`                | Puerto HTTP                                       | `8080`            |
| `PM2_SERVE_SPA`                 | Activa el modo SPA (redirige todo a `index.html`) | `false`           |
| `PM2_SERVE_HOMEPAGE`            | Archivo comodín para el modo SPA                  | `./index.html`    |
| `PM2_SERVE_BASIC_AUTH`          | Activa la autenticación básica HTTP               | `false`           |
| `PM2_SERVE_BASIC_AUTH_USERNAME` | Usuario para Basic Auth                           | —                 |
| `PM2_SERVE_BASIC_AUTH_PASSWORD` | Contraseña para Basic Auth                        | —                 |
