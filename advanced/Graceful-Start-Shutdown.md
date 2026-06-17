# Inicio y Apagado Controlado (Graceful Start / Shutdown)

Cuando PM2 reinicia, recarga o detiene tu aplicación, por defecto lo hace de forma abrupta: mata el proceso sin darle tiempo de terminar lo que estaba haciendo. Esto puede causar:

- Peticiones HTTP que se cortan a la mitad y el cliente recibe un error
- Transacciones de base de datos que quedan incompletas o corruptas
- Conexiones abiertas que no se cierran limpiamente
- Jobs o tareas en proceso que se pierden sin completarse

El **Graceful Start/Shutdown** es el mecanismo que le da a tu app la oportunidad de prepararse antes de morir y de avisar cuando ya está lista para recibir tráfico.

> 💡 **Analogía:**
> Imagina un cajero de banco. Si el jefe le dice "cierra ya" de golpe, el cajero abandona al cliente en medio de una transacción. Si en cambio le dice "termina lo que tienes entre manos y luego cierra", el cajero termina con el cliente actual, cierra su caja correctamente y se va. Eso es un Graceful Shutdown.
> Lo mismo aplica al arranque: un cajero nuevo no empieza a atender clientes hasta que ha abierto su caja, contado el dinero y confirmado que está listo. Eso es un Graceful Start.

---

## El flujo de señales de PM2

Antes de entrar en el código, es importante entender qué señales envía PM2 y en qué orden, porque todo el mecanismo se basa en esto:

```
pm2 reload / restart / stop
          │
          ▼
    PM2 envía SIGINT ──────────────────────────────────────────┐
          │                                                     │
          │  Tu app tiene tiempo para limpiar y cerrar         │
          │  (por defecto: 1600ms)                             │
          │                                                     │
          ▼                                                     ▼
  ¿La app llamó process.exit()?               Tiempo agotado (timeout)
          │                                                     │
       Sí ──▶ Proceso terminado limpiamente ✅      PM2 envía SIGKILL
                                                     │
                                          Proceso terminado a la fuerza ❌
                                          (puede dejar datos corruptos)
```

| Señal     | Quién la envía       | Qué significa                                     |
| --------- | -------------------- | ------------------------------------------------- |
| `SIGINT`  | PM2                  | "Aviso: vas a cerrarte. Prepárate."               |
| `SIGKILL` | PM2 (si hay timeout) | "Se acabó el tiempo. Muere ahora." No capturable. |

La clave es: **atrapar `SIGINT` y terminar tu limpieza antes de que llegue `SIGKILL`**.

> La señal `SIGINT` puede cambiarse a cualquier otra (como `SIGTERM`) configurando la variable de entorno `PM2_KILL_SIGNAL`.

---

## 1. Apagado Controlado (Graceful Stop)

Para implementarlo, tu app debe escuchar la señal `SIGINT` y ejecutar todas las rutinas de limpieza antes de llamar `process.exit()`.

### Ejemplo con Express

```javascript
// app.js - Express con Graceful Shutdown completo
const express = require("express");
const mongoose = require("mongoose");

const app = express();

app.get("/", (req, res) => {
  res.json({ status: "ok", message: "API funcionando" });
});

// Iniciamos el servidor y guardamos la referencia
const server = app.listen(3000, () => {
  console.log("Servidor Express escuchando en el puerto 3000");
});

// ─── Graceful Shutdown ───────────────────────────────────────────
process.on("SIGINT", async () => {
  console.log("⚠️  SIGINT recibida. Iniciando apagado controlado...");

  // Paso 1: Dejar de aceptar nuevas conexiones HTTP
  server.close(() => {
    console.log("✅ Servidor HTTP cerrado. No se aceptan nuevas peticiones.");
  });

  // Paso 2: Cerrar la conexión a la base de datos
  try {
    await mongoose.connection.close();
    console.log("✅ Conexión a MongoDB cerrada correctamente.");
    process.exit(0); // Todo salió bien
  } catch (err) {
    console.error("❌ Error al cerrar MongoDB:", err);
    process.exit(1); // Salida con error
  }
});
```

### Ejemplo con NestJS

NestJS tiene su propio ciclo de vida, pero la integración con PM2 es igualmente directa:

```typescript
// main.ts - NestJS con Graceful Shutdown
import { NestFactory } from "@nestjs/core";
import { AppModule } from "./app.module";

async function bootstrap() {
  const app = await NestFactory.create(AppModule);

  // Habilita los hooks de ciclo de vida de NestJS (OnModuleDestroy, etc.)
  app.enableShutdownHooks();

  await app.listen(3000);
  console.log("Aplicación NestJS escuchando en el puerto 3000");
}

bootstrap();
```

```typescript
// app.service.ts - Lógica de limpieza en el servicio
import { Injectable, OnModuleDestroy } from "@nestjs/common";
import { InjectConnection } from "@nestjs/mongoose";
import { Connection } from "mongoose";

@Injectable()
export class AppService implements OnModuleDestroy {
  constructor(@InjectConnection() private readonly connection: Connection) {}

  // Este método se llama automáticamente cuando NestJS recibe SIGINT/SIGTERM
  async onModuleDestroy() {
    console.log("⚠️  Apagando NestJS: cerrando conexiones...");
    await this.connection.close();
    console.log("✅ Conexión a MongoDB cerrada.");
  }
}
```

> `enableShutdownHooks()` le dice a NestJS que escuche las señales del sistema operativo (`SIGINT`, `SIGTERM`) y ejecute los métodos `onModuleDestroy` de todos los servicios antes de cerrar. Es la forma idiomática de hacer Graceful Shutdown en NestJS.

---

### Configurar el tiempo límite de apagado (Kill Timeout)

Por defecto, PM2 espera **1600ms** para que tu app se cierre limpiamente antes de enviar `SIGKILL`. Si tu app necesita más tiempo (por ejemplo, para completar transacciones largas o vaciar una cola), puedes aumentarlo:

**Vía CLI:**

```bash
pm2 start app.js --kill-timeout 5000   # 5 segundos de margen
```

**Vía ecosystem.config.js:**

```javascript
module.exports = {
  apps: [
    {
      name: "mi-api",
      script: "./app.js",
      kill_timeout: 5000, // milisegundos
    },
  ],
};
```

> ⚠️ **Elige bien este valor.** Si es muy corto, tu app puede recibir `SIGKILL` antes de terminar la limpieza. Si es muy largo, un deploy o reinicio tardará más de lo necesario. Un valor entre 3000ms y 10000ms es razonable para la mayoría de los casos.

---

## 2. Inicio Controlado (Graceful Start)

El problema del arranque sin control es el siguiente: PM2 considera tu app como `online` en el momento en que el proceso Node.js arranca, pero tu app puede tardar varios segundos más en estar realmente lista (conectarse a la base de datos, cargar caché, calentar conexiones al pool, etc.).

Durante ese lapso, si PM2 ya empezó a mandarle tráfico, los usuarios recibirán errores.

```
Sin Graceful Start:

  Proceso Node.js arranca
          │
          ▼
  PM2 marca app como "online" ✅  ← PM2 empieza a enviar tráfico
          │
          │  (MongoDB aún conectando... Redis aún cargando...)
          ▼
  App recibe petición → Error 500 ❌ (la DB no está lista)
```

```
Con Graceful Start:

  Proceso Node.js arranca
          │
          ▼
  PM2 espera señal "ready"... ⏳ (no envía tráfico todavía)
          │
          │  (MongoDB conectado ✅, Redis listo ✅, caché cargada ✅)
          ▼
  App llama process.send('ready')
          │
          ▼
  PM2 marca app como "online" ✅ ← Ahora sí empieza el tráfico
```

### Ejemplo con Express

```javascript
// app.js - Express con Graceful Start
const express = require("express");
const mongoose = require("mongoose");

const app = express();

app.get("/", (req, res) => {
  res.json({ status: "ok" });
});

async function bootstrap() {
  // Paso 1: Conectar a la base de datos ANTES de empezar a escuchar
  await mongoose.connect(process.env.DB_URL);
  console.log("✅ Conectado a MongoDB");

  // Paso 2: Levantar el servidor HTTP
  app.listen(3000, () => {
    console.log("✅ Servidor escuchando en el puerto 3000");

    // Paso 3: Avisar a PM2 que todo está listo
    // PM2 solo empezará a enviar tráfico a partir de este momento
    if (process.send) {
      process.send("ready");
    }
  });
}

bootstrap().catch((err) => {
  console.error("❌ Error en el arranque:", err);
  process.exit(1);
});
```

> El `if (process.send)` es una buena práctica: `process.send` solo existe cuando el proceso tiene un proceso padre (como PM2). Si corres la app directamente con `node app.js` en desarrollo, este `if` evita que explote.

### Activar el Graceful Start

**Vía CLI:**

```bash
pm2 start app.js --wait-ready
```

**Vía ecosystem.config.js:**

```javascript
module.exports = {
  apps: [
    {
      name: "mi-api",
      script: "./app.js",
      wait_ready: true,
      listen_timeout: 10000, // PM2 esperará hasta 10s la señal "ready"
    },
  ],
};
```

### Configurar el tiempo de espera para la señal "ready"

Por defecto, PM2 espera **3000ms** la señal `ready`. Si tu app tarda más en inicializarse (conexiones lentas, carga de datos en memoria, etc.), aumenta este valor:

**Vía CLI:**

```bash
pm2 start app.js --wait-ready --listen-timeout 15000
```

**Vía ecosystem.config.js:**

```javascript
module.exports = {
  apps: [
    {
      name: "mi-api",
      script: "./app.js",
      wait_ready: true,
      listen_timeout: 15000, // 15 segundos de espera máxima
    },
  ],
};
```

> Si PM2 no recibe la señal `ready` dentro del tiempo configurado, marcará la app como `online` de todos modos y comenzará a enviarle tráfico.

### Graceful Start automático con `http.Server.listen`

Si no quieres enviar `process.send('ready')` manualmente, PM2 también puede detectar automáticamente cuándo tu servidor HTTP comienza a aceptar conexiones gracias a que se engancha al método nativo `http.Server.listen`. En ese momento, considera la app lista.

Puedes controlar el tiempo de espera de este método con la misma opción `listen_timeout`.

---

## 3. Graceful Stop en Windows

En Windows, las señales Unix (`SIGINT`, `SIGTERM`) no están disponibles. PM2 resuelve esto enviando un **mensaje IPC** al proceso en lugar de una señal.

Para activarlo debes usar la opción `--shutdown-with-message` y en tu código escuchar el evento `message`:

**Vía CLI:**

```bash
pm2 start app.js --shutdown-with-message
```

**Vía ecosystem.config.js:**

```javascript
module.exports = {
  apps: [
    {
      name: "mi-api",
      script: "./app.js",
      shutdown_with_message: true,
    },
  ],
};
```

**En tu código:**

```javascript
// Escuchar el mensaje de apagado en Windows
process.on("message", function (msg) {
  if (msg === "shutdown") {
    console.log("⚠️  Mensaje de apagado recibido. Cerrando conexiones...");

    // Tu lógica de limpieza aquí
    setTimeout(function () {
      console.log("✅ Conexiones cerradas. Saliendo.");
      process.exit(0);
    }, 1500);
  }
});
```

---

## Configuración completa en el Ecosystem File

Aquí un ejemplo que combina todas las opciones vistas:

```javascript
module.exports = {
  apps: [
    {
      name: "mi-api-produccion",
      script: "./app.js",

      // Graceful Start
      wait_ready: true, // Esperar la señal process.send('ready')
      listen_timeout: 10000, // Máximo 10s esperando que la app esté lista

      // Graceful Stop
      kill_timeout: 5000, // Dar 5s para limpieza antes de SIGKILL

      // Windows (opcional, solo si despliegas en Windows)
      shutdown_with_message: false,

      env_production: {
        NODE_ENV: "production",
        PORT: 3000,
        DB_URL: "mongodb://prod-server:27017/miapp",
      },
    },
  ],
};
```

---

## Resumen

| Concepto             | Qué resuelve                                             | Cómo se activa                                     |
| -------------------- | -------------------------------------------------------- | -------------------------------------------------- |
| **Graceful Stop**    | Evita cortar peticiones y transacciones a la mitad       | `process.on('SIGINT', ...)` en tu código           |
| **kill_timeout**     | Da más tiempo antes de forzar el cierre con SIGKILL      | `--kill-timeout 5000` / `kill_timeout: 5000`       |
| **Graceful Start**   | Evita recibir tráfico antes de estar completamente listo | `process.send('ready')` + `--wait-ready`           |
| **listen_timeout**   | Tiempo máximo que PM2 espera la señal `ready`            | `--listen-timeout 10000` / `listen_timeout: 10000` |
| **Windows Shutdown** | Reemplaza señales Unix por mensajes IPC en Windows       | `--shutdown-with-message` / escuchar `'message'`   |

### Reglas de oro

1. **Siempre implementa Graceful Stop en producción.** Sin él, cada `pm2 reload` o `pm2 restart` puede dejar peticiones rotas y datos inconsistentes.
2. **Usa Graceful Start si tu app necesita tiempo para inicializarse** (conectarse a DB, cargar caché, etc.). Sin él, PM2 enviará tráfico a una app que aún no está lista.
3. **Ajusta los timeouts según tu app.** Una API simple puede cerrarse en 1 segundo; una app con colas de mensajes puede necesitar 10 o más.
4. **Prueba el apagado en desarrollo.** Ejecuta `pm2 stop mi-api` y verifica en los logs que el flujo de limpieza se completa correctamente antes de `process.exit`.
