# Variables de Entorno en PM2 (Environment Variables)

Las variables de entorno son **pares clave-valor** que le pasan configuración externa a tu aplicación sin tocar el código. Son el mecanismo estándar para manejar valores que cambian entre contextos: la URL de tu base de datos en desarrollo apunta a `localhost`, pero en producción apunta a un servidor real. Tu app no cambia, solo cambian las variables.

> 💡 **Analogía:**
> Piensa en tu aplicación como una cafetera. La cafetera siempre hace lo mismo (prepara café), pero tú decides desde afuera cuánta agua echarle, qué tipo de café usar, o si es para una taza o para seis. Esas instrucciones externas son las variables de entorno. El código de la cafetera no cambia; cambia la configuración con la que la operas.

En Node.js se acceden con `process.env.NOMBRE_VARIABLE`. PM2 se encarga de inyectarlas automáticamente al proceso cuando lo levanta.

---

## ¿Cómo inyecta PM2 las variables de entorno?

Cuando PM2 inicia un proceso, las variables se inyectan en este orden (de menor a mayor prioridad):

```
1. Variables del entorno de tu shell (las que ya existen en tu terminal)
        │
        ▼
2. Variables definidas en el bloque `env` de tu ecosystem.config.js
        │
        ▼
3. Variables del bloque `env_<nombre>` si usas la bandera --env al iniciar
```

Si una variable está definida en más de un nivel, **gana la de mayor prioridad** (la más abajo en la lista). PM2 sobrescribe la del shell si tú defines la misma variable en el ecosystem.

---

## Ejemplo práctico: API REST con base de datos

Imaginemos que tenemos una API en Node.js que se conecta a una base de datos y escucha en un puerto. Así accedería al código a las variables:

```javascript
// app.js
const express = require("express");
const app = express();

const PORT = process.env.PORT || 3000;
const DB_URL = process.env.DB_URL || "mongodb://localhost:27017/miapp";
const NODE_ENV = process.env.NODE_ENV || "development";

console.log(`Iniciando en modo: ${NODE_ENV}`);
console.log(`Conectando a DB: ${DB_URL}`);

app.listen(PORT, () => {
  console.log(`Servidor escuchando en el puerto ${PORT}`);
});
```

El código es **idéntico** en desarrollo y producción. Solo cambian las variables que PM2 le inyecta.

---

## 1. Variables por defecto con `env`

El bloque `env` define las variables que PM2 usará **siempre** que inicies la app, a menos que especifiques otro entorno con `--env`.

```javascript
// ecosystem.config.js
module.exports = {
  apps: [
    {
      name: "mi-api",
      script: "./app.js",
      watch: true,
      env: {
        NODE_ENV: "development",
        PORT: 3000,
        DB_URL: "mongodb://localhost:27017/miapp_dev",
      },
    },
  ],
};
```

Para iniciarlo con este entorno por defecto:

```bash
pm2 start ecosystem.config.js
```

Tu `app.js` recibirá:

- `process.env.NODE_ENV` → `"development"`
- `process.env.PORT` → `"3000"`
- `process.env.DB_URL` → `"mongodb://localhost:27017/miapp_dev"`

---

## 2. Múltiples entornos: `env_<nombre>`

Puedes definir tantos bloques de entorno como necesites usando la convención `env_<nombre>`. El nombre que pongas después de `env_` es el que usarás con la bandera `--env` al lanzar la app.

```javascript
// ecosystem.config.js
module.exports = {
  apps: [
    {
      name: "mi-api",
      script: "./app.js",
      watch: true,

      // Entorno por defecto (desarrollo)
      env: {
        NODE_ENV: "development",
        PORT: 3000,
        DB_URL: "mongodb://localhost:27017/miapp_dev",
        LOG_LEVEL: "debug",
      },

      // Entorno de staging / pruebas
      env_staging: {
        NODE_ENV: "staging",
        PORT: 4000,
        DB_URL: "mongodb://staging-server:27017/miapp_staging",
        LOG_LEVEL: "warn",
      },

      // Entorno de producción
      env_production: {
        NODE_ENV: "production",
        PORT: 80,
        DB_URL: "mongodb://prod-server:27017/miapp_prod",
        LOG_LEVEL: "error",
      },
    },
  ],
};
```

### Comandos para cada entorno

```bash
# Desarrollo (usa el bloque "env" por defecto)
pm2 start ecosystem.config.js

# Staging (usa el bloque "env_staging")
pm2 start ecosystem.config.js --env staging

# Producción (usa el bloque "env_production")
pm2 start ecosystem.config.js --env production
```

### ¿Qué recibe la app en cada caso?

| Variable    | Desarrollo            | Staging                        | Producción               |
| ----------- | --------------------- | ------------------------------ | ------------------------ |
| `NODE_ENV`  | `development`         | `staging`                      | `production`             |
| `PORT`      | `3000`                | `4000`                         | `80`                     |
| `DB_URL`    | `localhost/miapp_dev` | `staging-server/miapp_staging` | `prod-server/miapp_prod` |
| `LOG_LEVEL` | `debug`               | `warn`                         | `error`                  |

> ⚠️ **Importante: las variables de entorno no cambian al hacer `restart` o `reload`.**
> Una vez que PM2 inicia el proceso con un entorno determinado, ese entorno queda fijado. Si quieres cambiar de entorno, debes hacer `pm2 delete mi-api` y volver a lanzar con el `--env` correcto, o usar `pm2 restart mi-api --update-env`.

---

## 3. Variables de entorno especiales de PM2

PM2 inyecta automáticamente algunas variables propias que puedes aprovechar en tu código.

### `NODE_APP_INSTANCE` — Identificador único de instancia

Cuando usas el Modo Clúster y corres múltiples instancias de tu app, cada proceso recibe un número de instancia único: `0`, `1`, `2`, etc. Este número está disponible en `process.env.NODE_APP_INSTANCE`.

**Caso de uso clásico: ejecutar un cron job solo en una instancia**

Sin este control, si tienes 4 instancias corriendo, tu cron job se ejecutaría 4 veces en paralelo (por ejemplo, mandarías 4 emails de reporte). Con `NODE_APP_INSTANCE` puedes restringirlo:

```javascript
// Solo la instancia 0 ejecutará el cron job
if (process.env.NODE_APP_INSTANCE === "0") {
  cron.schedule("0 9 * * *", () => {
    console.log("Enviando reporte diario (solo instancia 0)...");
    enviarReporteDiario();
  });
}
```

Este número es **permanente**: no cambia al hacer `pm2 restart` ni al escalar con `pm2 scale`.

### Renombrar `NODE_APP_INSTANCE` con `instance_var`

La librería [node-config](https://github.com/node-config/node-config) también usa la variable `NODE_APP_INSTANCE` para su propia lógica, lo que puede causar conflictos. Para evitarlo, puedes renombrar la variable de PM2 con la opción `instance_var`:

```javascript
module.exports = {
  apps: [
    {
      name: "mi-api",
      script: "./app.js",
      instance_var: "INSTANCE_ID", // PM2 usará INSTANCE_ID en lugar de NODE_APP_INSTANCE
      env: {
        NODE_ENV: "production",
        PORT: 3000,
      },
    },
  ],
};
```

A partir de ahora, en tu código usas:

```javascript
// En lugar de process.env.NODE_APP_INSTANCE
if (process.env.INSTANCE_ID === "0") {
  // Solo esta instancia ejecuta el cron
}
```

---

## 4. `increment_var` — Incrementar una variable por instancia

Esta opción le dice a PM2 que **incremente automáticamente** el valor de una variable numérica para cada instancia que levante. Es útil cuando necesitas que cada proceso escuche en un puerto diferente.

```javascript
module.exports = {
  apps: [
    {
      name: "mi-api",
      script: "./app.js",
      instances: 3,
      exec_mode: "cluster",
      increment_var: "PORT", // PM2 incrementará PORT en cada instancia
      env: {
        NODE_ENV: "production",
        PORT: 3000, // Valor base (punto de partida)
      },
    },
  ],
};
```

Al ejecutar `pm2 start ecosystem.config.js`, PM2 asigna:

| Instancia   | `PORT` recibido |
| ----------- | --------------- |
| Instancia 0 | `3000`          |
| Instancia 1 | `3001`          |
| Instancia 2 | `3002`          |

Y si luego escalas con `pm2 scale mi-api 5`, las nuevas instancias reciben `3003` y `3004` automáticamente — **PM2 recuerda el último valor asignado y sigue desde ahí**.

> **¿Cuándo usar esto?** Principalmente cuando NO usas el Modo Clúster (que comparte puerto automáticamente) y cada instancia necesita su propio puerto, por ejemplo al usar un balanceador de carga externo como Nginx que redirija tráfico a cada proceso individualmente.

---

## Resumen

| Concepto            | Qué hace                                                           | Cómo se usa                                            |
| ------------------- | ------------------------------------------------------------------ | ------------------------------------------------------ |
| `env`               | Define las variables por defecto                                   | Siempre se aplican al hacer `pm2 start`                |
| `env_<nombre>`      | Define un entorno con nombre (staging, production, etc.)           | Se activa con `pm2 start --env <nombre>`               |
| `--update-env`      | Fuerza que PM2 aplique los cambios del ecosystem al reiniciar      | `pm2 restart mi-api --update-env`                      |
| `NODE_APP_INSTANCE` | Número único de cada instancia en el clúster (0, 1, 2…)            | `process.env.NODE_APP_INSTANCE`                        |
| `instance_var`      | Renombra `NODE_APP_INSTANCE` para evitar conflictos con librerías  | Se define en el ecosystem con `instance_var: "MI_VAR"` |
| `increment_var`     | Incrementa una variable numérica en cada instancia automáticamente | Se define en el ecosystem con `increment_var: "PORT"`  |

### Reglas de oro

1. **Nunca hardcodees** credenciales, URLs de bases de datos o puertos directamente en el código. Siempre usa variables de entorno.
2. **Nunca subas** tu `ecosystem.config.js` con contraseñas reales a un repositorio público. Usa `.gitignore` o variables del sistema operativo para los valores sensibles.
3. **Recuerda** que cambiar el `ecosystem.config.js` no actualiza automáticamente un proceso ya corriendo. Necesitas `pm2 restart --update-env` o `pm2 delete` + `pm2 start` para que los nuevos valores surtan efecto.
