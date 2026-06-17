# Métricas Personalizadas en PM2 (Custom Metrics)

Al igual que las acciones RPC te permiten **hacer cosas** en tu app desde afuera, las métricas personalizadas te permiten **ver cosas** de tu app desde afuera, en tiempo real.

Sin métricas, la única forma de saber qué está pasando dentro de tu app en producción es revisar los logs. Pero los logs son texto plano y reactivo — te dicen qué pasó, no qué está pasando ahora mismo.

Las métricas son **valores numéricos en tiempo real** que tu app reporta continuamente a PM2. Desde la terminal puedes ver en cualquier momento: cuántas peticiones por segundo está recibiendo, cuántos usuarios hay conectados, cuánto tarda una query a la base de datos, cuántos jobs hay pendientes en la cola — sin tocar el código ni reiniciar nada.

> 💡 **Analogía:**
> Imagina el tablero de un coche. El motor (tu app) está funcionando, pero sin instrumentos no sabes si va a sobrecalentarse, si le queda gasolina o a qué velocidad vas. Las métricas de PM2 son ese tablero: valores continuos del estado interno de tu app, visibles en tiempo real desde `pm2 monit` o `pm2 show`.

---

## ¿Dónde se ven las métricas?

Una vez que defines métricas en tu app, aparecen en dos lugares:

**1. `pm2 show <app>`** — Vista detallada del proceso con una sección "Custom Metrics":

```bash
pm2 show mi-api
```

**2. `pm2 monit`** — Dashboard interactivo en la terminal con actualización en tiempo real:

```bash
pm2 monit
```

```
┌─────────────────────────────────────────────────────┐
│  mi-api  ● online  │  Custom Metrics                 │
│  cpu: 12%          │  req/seg        →  47.3         │
│  mem: 89mb         │  usuarios activos →  234        │
│                    │  latencia DB (ms) →  12.4       │
│                    │  jobs en cola     →  8          │
└─────────────────────────────────────────────────────┘
```

---

## Instalación

```bash
npm install tx2
```

`tx2` es la librería oficial del equipo de PM2. Es el puente entre tu código y el daemon de PM2 para exponer tanto métricas como acciones RPC.

---

## Los 4 tipos de métricas

TX2 ofrece cuatro instrumentos distintos, cada uno diseñado para un tipo de dato diferente:

```
┌─────────────────────────────────────────────────────────────────────┐
│                     Los 4 tipos de métricas                         │
├──────────────┬──────────────────────────────────┬───────────────────┤
│ Tipo         │ ¿Para qué sirve?                  │ Ejemplo           │
├──────────────┼──────────────────────────────────┼───────────────────┤
│ metric       │ Valor puntual que se lee ahora    │ Usuarios activos  │
│ counter      │ Valor que sube o baja             │ Peticiones activas│
│ meter        │ Tasa de eventos por intervalo     │ Req/segundo       │
│ histogram    │ Distribución estadística de vals  │ Latencia de DB    │
└──────────────┴──────────────────────────────────┴───────────────────┘
```

---

## 1. `metric` — Valor en tiempo real (Simple Metric)

Expone un valor que PM2 lee en cada actualización. Ideal para valores de estado que cambian frecuentemente y quieres consultar en cualquier momento.

**Dos formas de usarlo:**

```javascript
const tx2 = require("tx2");

// Forma A: función que PM2 llama cada segundo automáticamente
// Perfecto para valores que ya existen en memoria
const usuariosActivos = new Map(); // Tu estructura de datos

tx2.metric("Usuarios activos", () => usuariosActivos.size);

// Forma B: objeto con método .set() para actualizar manualmente
const memoriaMetric = tx2.metric({ name: "Heap usado (MB)" });

setInterval(() => {
  const heapMB = (process.memoryUsage().heapUsed / 1024 / 1024).toFixed(2);
  memoriaMetric.set(heapMB);
}, 5000);
```

### Ejemplo práctico con Express

```javascript
const express = require("express");
const tx2 = require("tx2");

const app = express();

// Estructuras de estado interno
const sesionesActivas = new Map();
let ultimoErrorMsg = "ninguno";

// ── Métricas tipo metric ─────────────────────────────────────────
tx2.metric("Sesiones activas", () => sesionesActivas.size);
tx2.metric("Último error", () => ultimoErrorMsg);
tx2.metric("Uptime (min)", () => (process.uptime() / 60).toFixed(1));

// ── Rutas ────────────────────────────────────────────────────────
app.post("/login", (req, res) => {
  const sessionId = Math.random().toString(36).slice(2);
  sesionesActivas.set(sessionId, Date.now());
  res.json({ sessionId });
});

app.delete("/logout/:id", (req, res) => {
  sesionesActivas.delete(req.params.id);
  res.json({ ok: true });
});

app.listen(3000);
```

---

## 2. `counter` — Contador incremental / decremental

Para valores que suben con `.inc()` y bajan con `.dec()`. El caso de uso más clásico es contar peticiones HTTP activas (las que entraron pero aún no terminaron).

```javascript
const tx2 = require("tx2");
const express = require("express");
const mongoose = require("mongoose");

const app = express();

// ── Contadores ───────────────────────────────────────────────────
const peticionesActivas = tx2.counter("Peticiones activas");
const conexionesDB = tx2.counter("Conexiones DB abiertas");
const errores500 = tx2.counter("Errores 500 totales");

// ── Middleware que cuenta cada petición ─────────────────────────
app.use((req, res, next) => {
  peticionesActivas.inc(); // Entra una petición → sube

  res.on("finish", () => {
    peticionesActivas.dec(); // Termina la petición → baja

    if (res.statusCode >= 500) {
      errores500.inc(); // Los errores 500 solo suben, nunca bajan
    }
  });

  next();
});

// ── Simulación de pool de conexiones a DB ────────────────────────
async function queryDB(sql) {
  conexionesDB.inc();
  try {
    // const result = await db.query(sql);
    return { rows: [] };
  } finally {
    conexionesDB.dec(); // Siempre libera, incluso si hay error
  }
}

app.get("/usuarios", async (req, res) => {
  const data = await queryDB("SELECT * FROM usuarios");
  res.json(data);
});

app.listen(3000);
```

> ⚠️ **Importante con `counter`:** El valor de `errores500` solo sube y nunca baja — es un acumulador total. Si quieres un contador que refleje el estado actual (cosas en proceso), usa `.inc()` al entrar y `.dec()` al salir, como con `peticionesActivas`.

---

## 3. `meter` — Tasa de eventos por segundo (Meter)

Mide la **frecuencia** con la que ocurre algo: cuántas veces por segundo, por minuto, etc. Internamente calcula un promedio móvil. Solo necesitas llamar `.mark()` cada vez que ocurre el evento.

### Opciones disponibles

| Opción      | Descripción                                           | Valor por defecto |
| ----------- | ----------------------------------------------------- | ----------------- |
| `name`      | Nombre de la métrica                                  | —                 |
| `samples`   | Unidad de tiempo en segundos (granularidad del rate)  | `1` (por segundo) |
| `timeframe` | Ventana de tiempo sobre la que se calcula el promedio | `60` segundos     |

```javascript
const tx2 = require("tx2");
const express = require("express");

const app = express();

// ── Meters ───────────────────────────────────────────────────────
const reqPorSegundo = tx2.meter({
  name: "req/seg",
  samples: 1, // Calcula la tasa cada 1 segundo
  timeframe: 60, // Sobre una ventana de 60 segundos
});

const erroresPorMinuto = tx2.meter({
  name: "errores/min",
  samples: 60, // Calcula la tasa cada 60 segundos
  timeframe: 300, // Sobre una ventana de 5 minutos
});

const loginsPorSegundo = tx2.meter({
  name: "logins/seg",
  samples: 1,
  timeframe: 60,
});

// ── Middleware global ────────────────────────────────────────────
app.use((req, res, next) => {
  reqPorSegundo.mark(); // Marca un evento en cada petición

  res.on("finish", () => {
    if (res.statusCode >= 400) {
      erroresPorMinuto.mark();
    }
  });

  next();
});

app.post("/login", (req, res) => {
  loginsPorSegundo.mark();
  res.json({ ok: true });
});

app.listen(3000);
```

> 💡 **¿Cuándo usar `meter` vs `counter`?**
>
> - `counter` responde a: _"¿Cuántos hay en este momento?"_ → número absoluto
> - `meter` responde a: _"¿A qué velocidad está ocurriendo?"_ → eventos por unidad de tiempo

---

## 4. `histogram` — Distribución estadística (Histogram)

Es el tipo más avanzado. En lugar de un solo valor, el histograma **guarda un historial de valores recientes** y calcula estadísticas sobre ellos: media, percentiles, desviación estándar.

Es perfecto para medir tiempos (latencias), donde no solo te importa el promedio sino también los casos extremos (el 99% de las queries tardó menos de X ms).

### Opciones de `measurement`

| Valor      | Descripción                                 |
| ---------- | ------------------------------------------- |
| `mean`     | Promedio de todos los valores en la ventana |
| `min`      | Valor mínimo registrado                     |
| `max`      | Valor máximo registrado                     |
| `sum`      | Suma total                                  |
| `count`    | Cantidad de valores registrados             |
| `variance` | Varianza estadística                        |
| `stddev`   | Desviación estándar                         |
| `median`   | Mediana (percentil 50)                      |
| `p75`      | Percentil 75                                |
| `p95`      | Percentil 95                                |
| `p99`      | Percentil 99 (el "peor caso" relevante)     |
| `p999`     | Percentil 99.9                              |

```javascript
const tx2 = require("tx2");
const express = require("express");

const app = express();

// ── Histogramas ──────────────────────────────────────────────────
const latenciaDB = tx2.histogram({
  name: "Latencia DB (ms) - media",
  measurement: "mean",
});

const latenciaDBp95 = tx2.histogram({
  name: "Latencia DB (ms) - p95",
  measurement: "p95", // El 95% de las queries tardó menos que este valor
});

const latenciaHTTP = tx2.histogram({
  name: "Latencia HTTP (ms) - media",
  measurement: "mean",
});

// ── Middleware que mide latencia HTTP ────────────────────────────
app.use((req, res, next) => {
  const inicio = Date.now();

  res.on("finish", () => {
    latenciaHTTP.update(Date.now() - inicio);
  });

  next();
});

// ── Wrapper para queries con medición de latencia ────────────────
async function queryConMetrica(fn) {
  const inicio = Date.now();
  try {
    return await fn();
  } finally {
    const duracion = Date.now() - inicio;
    latenciaDB.update(duracion);
    latenciaDBp95.update(duracion);
  }
}

app.get("/usuarios", async (req, res) => {
  const data = await queryConMetrica(async () => {
    // await db.query("SELECT * FROM usuarios")
    return [{ id: 1, nombre: "Ana" }];
  });
  res.json(data);
});

app.listen(3000);
```

---

## API de tx2: métodos adicionales importantes

Además de las métricas, `tx2` expone dos métodos muy útiles que no están en la documentación principal de PM2:

### `tx2.event(nombre, datos)` — Emitir un evento

Envía un evento con datos al dashboard de PM2 (pm2.io). Útil para notificar momentos importantes del ciclo de vida de tu app: un deploy completado, un usuario VIP que inició sesión, un umbral crítico alcanzado.

```javascript
const tx2 = require("tx2");

// Notificar que la app terminó de inicializarse
tx2.event("app:ready", {
  version: process.env.npm_package_version,
  entorno: process.env.NODE_ENV,
  instancia: process.env.NODE_APP_INSTANCE,
});

// Notificar un evento de negocio importante
function procesarPago(monto, userId) {
  // ... lógica de pago ...
  tx2.event("pago:completado", { monto, userId, timestamp: new Date() });
}
```

### `tx2.issue(error)` — Reportar un error / issue

Envía un error al dashboard de pm2.io para su seguimiento. A diferencia de un `console.error`, `tx2.issue` lo registra como un **issue rastreable** con contexto.

```javascript
const tx2 = require("tx2");
const express = require("express");

const app = express();

// Middleware global de errores
app.use((err, req, res, next) => {
  // Reportar a PM2 como issue rastreable
  tx2.issue(err);

  // También loguear localmente
  console.error(`[ERROR] ${req.method} ${req.path}:`, err.message);

  res.status(500).json({ error: "Error interno del servidor" });
});

// Capturar errores no controlados
process.on("uncaughtException", (err) => {
  tx2.issue(err);
  console.error("Error no controlado:", err);
});

process.on("unhandledRejection", (reason) => {
  tx2.issue(new Error(`Promesa rechazada: ${reason}`));
});
```

---

## Ejemplo completo: API con todas las métricas integradas

```javascript
// app.js - API Express con sistema de métricas completo
const express = require("express");
const tx2 = require("tx2");

const app = express();
app.use(express.json());

// ── Estado interno ───────────────────────────────────────────────
const sesiones = new Map();
const cache = new Map();

// ── 1. Metrics (valores instantáneos) ───────────────────────────
tx2.metric("Sesiones activas", () => sesiones.size);
tx2.metric("Entradas en caché", () => cache.size);
tx2.metric("Uptime (min)", () => (process.uptime() / 60).toFixed(1));
tx2.metric("Heap (MB)", () =>
  (process.memoryUsage().heapUsed / 1024 / 1024).toFixed(1),
);

// ── 2. Counters (suben y bajan) ──────────────────────────────────
const peticionesActivas = tx2.counter("Peticiones activas");
const errores4xx = tx2.counter("Errores 4xx totales");
const errores5xx = tx2.counter("Errores 5xx totales");

// ── 3. Meters (tasa de eventos) ──────────────────────────────────
const reqPorSeg = tx2.meter({ name: "req/seg", samples: 1, timeframe: 60 });
const errPorMin = tx2.meter({
  name: "errores/min",
  samples: 60,
  timeframe: 300,
});

// ── 4. Histograms (distribución estadística) ─────────────────────
const latenciaMedia = tx2.histogram({
  name: "Latencia HTTP media (ms)",
  measurement: "mean",
});
const latenciaP99 = tx2.histogram({
  name: "Latencia HTTP p99 (ms)",
  measurement: "p99",
});

// ── Middleware de observabilidad ─────────────────────────────────
app.use((req, res, next) => {
  const inicio = Date.now();
  peticionesActivas.inc();
  reqPorSeg.mark();

  res.on("finish", () => {
    const duracion = Date.now() - inicio;
    peticionesActivas.dec();
    latenciaMedia.update(duracion);
    latenciaP99.update(duracion);

    if (res.statusCode >= 400 && res.statusCode < 500) errores4xx.inc();
    if (res.statusCode >= 500) {
      errores5xx.inc();
      errPorMin.mark();
    }
  });

  next();
});

// ── Rutas ────────────────────────────────────────────────────────
app.get("/health", (req, res) => res.json({ status: "ok" }));

app.post("/login", (req, res) => {
  const id = Math.random().toString(36).slice(2);
  sesiones.set(id, { inicio: Date.now() });
  tx2.event("usuario:login", { sessionId: id });
  res.json({ sessionId: id });
});

// ── Inicio ───────────────────────────────────────────────────────
app.listen(3000, () => {
  console.log("API lista en el puerto 3000");
  tx2.event("app:start", { env: process.env.NODE_ENV });
  if (process.send) process.send("ready");
});
```

---

## Resumen de la API de tx2

| Método                                                | Uso                                      | Cuándo usarlo                            |
| ----------------------------------------------------- | ---------------------------------------- | ---------------------------------------- |
| `tx2.metric(nombre, fn)`                              | Valor leído automáticamente cada segundo | Estado interno ya en memoria             |
| `tx2.metric({name}).set(val)`                         | Valor actualizado manualmente            | Valores calculados en intervalos propios |
| `tx2.counter(nombre)` → `.inc()` / `.dec()`           | Contador que sube y baja                 | Cosas en proceso ahora mismo             |
| `tx2.meter({name, samples, timeframe})` → `.mark()`   | Tasa de eventos por tiempo               | Velocidad de ocurrencia de algo          |
| `tx2.histogram({name, measurement})` → `.update(val)` | Distribución estadística                 | Tiempos, latencias, duraciones           |
| `tx2.action(nombre, fn)`                              | Acción RPC ejecutable con `pm2 trigger`  | Operaciones remotas sobre la app         |
| `tx2.event(nombre, datos)`                            | Notificación puntual al dashboard        | Hitos del ciclo de vida o negocio        |
| `tx2.issue(error)`                                    | Reporte de error rastreable              | Errores no controlados, excepciones      |

### Reglas de oro

1. **No abuses de los histogramas.** Cada `histogram.update()` es una operación con cierto costo. Úsalos para las métricas que realmente importan (latencia de DB, tiempo de respuesta HTTP).
2. **Pon las métricas desde el principio**, no como algo que añades cuando hay problemas. Las métricas tienen valor precisamente porque muestran la línea base normal — sin ella, no sabes si algo es un problema.
3. **Combina métricas con acciones RPC.** Las métricas te dicen _qué está pasando_; las acciones RPC te permiten _hacer algo al respecto_, todo sin reiniciar.
4. **`tx2.issue` no reemplaza un sistema de logs.** Es para errores críticos rastreables en el dashboard. Para logging general sigue usando `console.error` o una librería como `winston` o `pino`.
