# Servir archivos estáticos por HTTP (Expose static file over HTTP)

Además de gestionar procesos de backend en Node.js, PM2 incluye un servidor web estático integrado muy eficiente a través del comando `pm2 serve`.

Esta funcionalidad está diseñada para servir archivos crudos (HTML, CSS, JS, imágenes) desde una carpeta específica, o para alojar aplicaciones frontend (SPA - _Single Page Applications_). Es una excelente alternativa cuando necesitas levantar un sitio estático rápidamente sin tener que instalar y configurar servidores web completos (como Nginx o Apache).

## 1. Uso básico por CLI (Línea de Comandos)

Para levantar un servidor HTTP que exponga tus archivos estáticos, el comando base es:

```bash
pm2 serve <ruta_del_directorio> <puerto>
```

- **`<ruta_del_directorio>`**: Es la carpeta que contiene los archivos compilados de tu frontend (por ejemplo, `./dist`, `./build` o `./out`). Si omites este valor, PM2 servirá la carpeta actual (`.`).
- **`<puerto>`**: El puerto TCP por el cual se podrá acceder al sitio. Si lo omites, PM2 usará el puerto `8080` por defecto.

**Ejemplo práctico:**
Al igual que con cualquier otra aplicación en PM2, puedes concatenar opciones estándar. Si quieres servir tu carpeta `build` en el puerto `3000`, asignarle un nombre al proceso para identificarlo en `pm2 list` y habilitar el reinicio automático si cambian los archivos (`--watch`), usarías:

```bash
pm2 serve ./build 3000 --name "mi-frontend" --watch
```

## 2. Configuración mediante Archivo de Procesos (Ecosystem File)

Para entornos de producción o flujos de integración continua, siempre es mejor declarar la configuración en un archivo `ecosystem.config.js` en lugar de usar la terminal.

Para indicar que este proceso es un servidor estático, la propiedad `script` debe tener el valor estricto `"serve"`. Las configuraciones de ruta y puerto se pasan inyectando variables de entorno nativas de PM2:

```javascript
module.exports = {
  apps: [
    {
      name: "mi-sitio-estatico",
      script: "serve",
      env: {
        PM2_SERVE_PATH: "./public", // Carpeta que se va a exponer
        PM2_SERVE_PORT: 8080, // Puerto del servidor
      },
    },
  ],
};
```

_Nota: Si no declaras `PM2_SERVE_PATH` o `PM2_SERVE_PORT`, PM2 aplicará los mismos valores por defecto que en la CLI (directorio actual y puerto 8080)._

## 3. Servir aplicaciones SPA (Single Page Applications)

Si estás trabajando con aplicaciones de una sola página (como las construidas con React o las exportaciones estáticas de Next.js), el enrutamiento interno lo maneja el JavaScript del lado del cliente, no el servidor.

**El problema:** Si un usuario entra directamente a `tusitio.com/dashboard`, un servidor estático normal buscará un archivo físico llamado `dashboard.html`. Al no encontrarlo, arrojará un error 404.

**La solución de PM2:** Utilizar la opción `--spa`. Esto instruye a PM2 para que intercepte cualquier solicitud a una ruta que no exista físicamente y la redirija de forma transparente al archivo `index.html`. Una vez cargado el `index.html`, tu código frontend leerá la URL y mostrará la vista correcta de `/dashboard`.

**Vía CLI:**

```bash
pm2 serve ./build 3000 --spa
```

**Vía Archivo de Procesos:**
Para lograr este comportamiento en tu `ecosystem.config.js`, debes habilitar la variable booleana de SPA y, opcionalmente, especificar cuál es el archivo de entrada (por defecto es `./index.html`).

```javascript
module.exports = {
  apps: [
    {
      name: "mi-app-react",
      script: "serve",
      env: {
        PM2_SERVE_PATH: "./build",
        PM2_SERVE_PORT: 3000,
        PM2_SERVE_SPA: "true", // Activa el modo Single Page Application
        PM2_SERVE_HOMEPAGE: "./index.html", // Archivo comodín al que se redirigen los 404
      },
    },
  ],
};
```

## 4. Proteger el acceso con contraseña (Basic Auth)

Es muy común utilizar `pm2 serve` para exponer versiones de prueba (staging), paneles de administración internos o documentación que no debe ser pública. Para esto, PM2 incluye soporte nativo para **Basic Auth** (Autenticación Básica HTTP).

Al activarlo, cualquier usuario que intente acceder a la IP o dominio protegido verá una ventana emergente nativa del navegador solicitando un usuario y contraseña.

**Vía CLI:**
Puedes definir las credenciales directamente usando las banderas de autenticación:

```bash
pm2 serve ./build 8080 --basic-auth-username desarrollador --basic-auth-password temporal123
```

**Vía Archivo de Procesos:**
En el archivo de ecosistema, esta protección se habilita mediante tres variables de entorno específicas:

```javascript
module.exports = {
  apps: [
    {
      name: "panel-privado",
      script: "serve",
      env: {
        PM2_SERVE_PATH: "./dist",
        PM2_SERVE_PORT: 8080,
        PM2_SERVE_BASIC_AUTH: "true", // Enciende el escudo de autenticación
        PM2_SERVE_BASIC_AUTH_USERNAME: "desarrollador", // Define el usuario permitido
        PM2_SERVE_BASIC_AUTH_PASSWORD: "temporal123", // Define la contraseña
      },
    },
  ],
};
```
