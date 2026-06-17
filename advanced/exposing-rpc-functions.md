# Exponer Métodos RPC: Acciones de Proceso (Process Actions)

## ¿Qué es RPC y por qué existe esto?

**RPC** significa _Remote Procedure Call_ (Llamada a Procedimiento Remoto). En términos simples: es la capacidad de **ejecutar una función dentro de un proceso que ya está corriendo**, desde afuera, sin reiniciarlo ni detenerlo.

Normalmente, cuando quieres cambiar algo en tu app en producción (por ejemplo, activar logs de debug, limpiar una caché, o consultar el estado interno), tienes dos opciones malas:

- **Reiniciar la app** con nuevas variables de entorno → genera downtime o interrupciones
- **Crear un endpoint HTTP secreto** en tu API → expones superficie de ataque y mezclas responsabilidades

Las acciones RPC de PM2 son una **tercera vía**: defines funciones especiales dentro de tu app que PM2 puede invocar en tiempo real desde la terminal, sin tocar el servidor HTTP ni reiniciar nada.

> 💡 **Analogía:**
> Imagina que tu app es un avión en pleno vuelo. Normalmente, para cambiar la configuración del avión tendrías que aterrizarlo (reiniciarlo). Las acciones RPC son como la radio del avión: el control en tierra (tú en la terminal) puede enviar instrucciones al piloto (tu app) y el piloto ejecuta acciones en tiempo real, sin aterrizar.

---

## ¿Cómo funciona internamente?

PM2 mantiene un canal de comunicación IPC (_Inter-Process Communication_) con cada proceso que gestiona. La librería `tx2` aprovecha ese canal para registrar funciones con nombre dentro de tu app. Cuando ejecutas `pm2 trigger`, PM2 envía un mensaje por ese canal y tu app lo recibe y ejecuta la función correspondiente.

```
  Tu terminal                   PM2 Daemon                   Tu app (proceso)
  ──────────                   ──────────                   ────────────────
pm2 trigger                        │
  mi-api                           │
  limpiar-cache  ──── IPC ────────▶│──── IPC ──────────────▶ tx2.action('limpiar-cache')
                                   │                                   │
                                   │◀─── IPC ──── reply({ok: true}) ──┘
  { ok: true }  ◀─────────────────┘
```

No hay HTTP, no hay puertos extra, no hay reinicio. Todo pasa por el canal interno de PM2.

---

## Instalación

Primero instala la librería `tx2`, que es la que conecta tus funciones con el sistema de PM2:

```bash
npm install tx2
```

> `tx2` es una librería oficial del equipo de PM2. Su único propósito es exponer métricas y acciones al daemon de PM2.

---

## 1. Acción simple sin parámetros

El caso más básico: una acción que se ejecuta y devuelve una respuesta.

```javascript
// rpc.js
const tx2 = require("tx2");

tx2.action("hello", (reply) => {
  reply({ answer: "world" });
});

// Necesario para mantener el proceso vivo (sin servidor HTTP)
setInterval(() => {}, 100);
```

Iniciar con PM2:

```bash
pm2 start rpc.js
```

Ejecutar la acción desde la terminal:

```bash
pm2 trigger rpc hello
# → { answer: 'world' }
```

---

## 2. Acciones con parámetros

Puedes pasar datos a la acción agregando el argumento `param` antes de `reply`:

```javascript
const tx2 = require("tx2");

tx2.action("saludar", (param, reply) => {
  reply({ mensaje: `Hola, ${param}!` });
});

setInterval(() => {}, 100);
```

```bash
pm2 trigger rpc saludar "Mundo"
# → { mensaje: 'Hola, Mundo!' }
```

---

## 3. Ejemplo práctico real con Express

Aquí es donde esto cobra verdadero sentido. Imagina una API REST en producción donde necesitas:

- Activar/desactivar logs de debug sin reiniciar
- Vaciar la caché en memoria sin tocar el servidor
- Consultar el estado interno de la app en tiempo real

```javascript
// app.js
const express = require("express");
const tx2 = require("tx2");

const app = express();

// ── Estado interno de la app ─────────────────────────────────────
let debugMode = false;
const cache = new Map();

// Simulamos llenado de caché
cache.set("usuarios", [
  { id: 1, nombre: "Ana" },
  { id: 2, nombre: "Luis" },
]);
cache.set("config", { version: "1.0.0", region: "mx" });

// ── Rutas normales de la API ─────────────────────────────────────
app.get("/usuarios", (req, res) => {
  if (debugMode) console.log("[DEBUG] GET /usuarios solicitado");
  res.json(cache.get("usuarios") || []);
});

// ── Acciones RPC expuestas a PM2 ─────────────────────────────────

// Acción 1: Activar o desactivar el modo debug en caliente
tx2.action("toggle-debug", (reply) => {
  debugMode = !debugMode;
  const estado = debugMode ? "ACTIVADO" : "DESACTIVADO";
  console.log(`[RPC] Modo debug: ${estado}`);
  reply({ debug: debugMode, mensaje: `Modo debug ${estado}` });
});

// Acción 2: Limpiar la caché sin reiniciar la app
tx2.action("limpiar-cache", (reply) => {
  const tamanioAntes = cache.size;
  cache.clear();
  console.log(`[RPC] Caché limpiada. Entradas eliminadas: ${tamanioAntes}`);
  reply({ ok: true, entradasEliminadas: tamanioAntes });
});

// Acción 3: Consultar el estado actual de la app
tx2.action("estado", (reply) => {
  reply({
    debugMode,
    entradasEnCache: cache.size,
    memoriaMB: (process.memoryUsage().heapUsed / 1024 / 1024).toFixed(2),
    uptimeSegundos: Math.floor(process.uptime()),
  });
});

// Acción 4: Recibir un parámetro — invalida una clave específica del caché
tx2.action("invalidar-cache", (clave, reply) => {
  if (cache.has(clave)) {
    cache.delete(clave);
    reply({ ok: true, mensaje: `Clave '${clave}' eliminada del caché` });
  } else {
    reply({ ok: false, mensaje: `La clave '${clave}' no existe en el caché` });
  }
});

// ── Inicio del servidor ──────────────────────────────────────────
app.listen(3000, () => {
  console.log("API escuchando en el puerto 3000");
  if (process.send) process.send("ready");
});
```

### Cómo usar estas acciones desde la terminal

```bash
# Ver todas las acciones RPC disponibles en tu app
pm2 show mi-api

# Consultar el estado interno sin reiniciar nada
pm2 trigger mi-api estado
# → { debugMode: false, entradasEnCache: 2, memoriaMB: '23.41', uptimeSegundos: 3842 }

# Activar modo debug en caliente (sin restart)
pm2 trigger mi-api toggle-debug
# → { debug: true, mensaje: 'Modo debug ACTIVADO' }

# Limpiar toda la caché en memoria
pm2 trigger mi-api limpiar-cache
# → { ok: true, entradasEliminadas: 2 }

# Invalidar solo la clave "usuarios" del caché
pm2 trigger mi-api invalidar-cache usuarios
# → { ok: true, mensaje: "Clave 'usuarios' eliminada del caché" }
```

---

## 4. Listar las acciones disponibles

Para ver qué acciones RPC tiene registradas una app en cualquier momento:

```bash
pm2 show <nombre-de-la-app>
# pm2 show mi-api
```

En la salida verás una sección llamada **Custom Actions** con todas las funciones registradas con `tx2.action`.

---

## 5. Disparar acciones desde el Dashboard Web

Si conectas tu app a [pm2.io](https://app.pm2.io), todas las acciones RPC aparecen como botones en la interfaz web. Puedes ejecutarlas sin necesidad de acceso SSH al servidor, lo cual es muy útil en equipos donde no todos tienen acceso directo al servidor de producción.

```
  Dashboard pm2.io
  ┌──────────────────────────────────────┐
  │  mi-api  ● online                    │
  │                                      │
  │  Custom Actions:                     │
  │  [ toggle-debug ]  [ limpiar-cache ] │
  │  [ estado ]  [ invalidar-cache ]     │
  └──────────────────────────────────────┘
         ↑ Botones clicables desde el navegador
```

---

## ¿Cuándo usar acciones RPC?

| Caso de uso                      | Sin RPC                                     | Con RPC                                 |
| -------------------------------- | ------------------------------------------- | --------------------------------------- |
| Activar logs de debug            | Reiniciar con nueva variable de entorno     | `pm2 trigger app toggle-debug`          |
| Limpiar caché en memoria         | Reiniciar la app (se pierde todo el estado) | `pm2 trigger app limpiar-cache`         |
| Consultar estado interno         | Agregar endpoint HTTP (riesgo de seguridad) | `pm2 trigger app estado`                |
| Invalidar una entrada específica | Reiniciar o endpoint HTTP expuesto          | `pm2 trigger app invalidar-cache clave` |
| Forzar reconexión a un servicio  | Solo reiniciando                            | `pm2 trigger app reconectar-redis`      |

---

## Resumen

| Concepto                                     | Descripción                                         |
| -------------------------------------------- | --------------------------------------------------- |
| `tx2.action('nombre', (reply) => {})`        | Registra una acción RPC sin parámetros              |
| `tx2.action('nombre', (param, reply) => {})` | Registra una acción RPC que recibe un parámetro     |
| `reply({...})`                               | Función que devuelve el resultado a la terminal     |
| `pm2 trigger <app> <acción>`                 | Ejecuta una acción RPC desde la terminal            |
| `pm2 trigger <app> <acción> <param>`         | Ejecuta una acción RPC pasando un parámetro         |
| `pm2 show <app>`                             | Lista todas las acciones RPC disponibles de una app |

### Reglas de oro

1. **No uses acciones RPC para lógica de negocio crítica.** Son herramientas de operación y administración, no un reemplazo de tu API.
2. **Úsalas para operaciones que antes requerían reiniciar** la app o exponer endpoints HTTP internos.
3. **Mantén las acciones simples y rápidas.** Si una acción tarda mucho, puede bloquear el canal IPC de PM2.
4. **Documenta qué acciones existen** en tu `README` o en el `ecosystem.config.js` como comentarios, especialmente en equipos con varios desarrolladores.
