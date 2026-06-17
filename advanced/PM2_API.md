# PM2 API JavaScript - Control Programático

## ¿Qué es la PM2 API?

La **PM2 API** es una interfaz de programación que te permite **controlar PM2 directamente desde tu código JavaScript**. En lugar de usar solo comandos CLI desde la terminal, puedes importar PM2 como una librería y gestionar procesos, iniciar aplicaciones, obtener información de estado, enviar mensajes entre procesos, y mucho más, todo desde dentro de tu aplicación Node.js.

## ¿Para Qué Sirve?

La PM2 API te permite automatizar tareas de gestión de procesos dentro de tu código. Algunos casos de uso prácticos:

- **Iniciar/detener aplicaciones dinámicamente**: Una app de control que inicia otras apps según demanda
- **Monitoreo personalizado**: Obtener información de procesos y tomar acciones basadas en su estado
- **Comunicación entre procesos**: Enviar mensajes entre aplicaciones gestionadas por PM2
- **Panel de control interno**: Crear un dashboard web que controle procesos
- **Automatización**: Ejecutar scripts que inicien/reinicien aplicaciones según ciertas condiciones
- **Escalado dinámico**: Aumentar/disminuir instancias de una app basándose en métricas

## Ventajas de Usar la PM2 API

1. **Automatización completa**: No necesitas ejecutar comandos CLI desde scripts bash
2. **Control en tiempo real**: Gestiona procesos directamente desde tu aplicación
3. **Comunicación entre procesos**: Envía datos entre aplicaciones gestionadas
4. **Sin dependencias externas**: Todo integrado en PM2
5. **Manejo de errores programático**: Captura errores en callbacks de Node.js
6. **Información detallada**: Accede a metadata completa de procesos

## Instalación

Primero, instala PM2 como una dependencia en tu proyecto:

```bash
npm install pm2 --save
```

Una vez instalado, puedes requerirlo en tu código:

```javascript
const pm2 = require("pm2");
```

## Conexión a PM2

Antes de usar cualquier método de PM2, necesitas conectarte al daemon de PM2:

```javascript
const pm2 = require("pm2");

pm2.connect(function (err) {
  if (err) {
    console.error("Error al conectar a PM2:", err);
    process.exit(2);
  }
  console.log("Conectado a PM2 exitosamente");
  // Aquí puedes usar los demás métodos de PM2
});
```

**Importante**: Siempre desconéctate al terminar para liberar recursos:

```javascript
pm2.disconnect();
```

## Métodos Principales

### 1. pm2.connect([no_daemon_mode], callback)

Conecta a PM2 o inicia una nueva instancia.

**Parámetros:**

- `no_daemon_mode` (boolean, opcional): Si es `true`, PM2 se ejecutará de manera independiente y se cerrará cuando tu script termine
- `callback` (function): Función que se ejecuta cuando la conexión se establece

```javascript
const pm2 = require("pm2");

// Modo daemon (por defecto)
pm2.connect(function (err) {
  if (err) throw err;
  console.log("Conectado");
  pm2.disconnect();
});

// Modo no-daemon (PM2 se cierra con el script)
pm2.connect(true, function (err) {
  if (err) throw err;
  console.log("Conectado en modo no-daemon");
  pm2.disconnect();
});
```

### 2. pm2.start(script, options, callback)

Inicia una nueva aplicación.

**Parámetros:**

- `script` (string): Ruta al archivo a ejecutar o configuración en objeto
- `options` (object): Opciones adicionales (nombre, modo cluster, memoria máxima, etc.)
- `callback` (function): Se ejecuta cuando la app se inicia

```javascript
const pm2 = require("pm2");

pm2.connect(function (err) {
  // Forma simple - ruta como string
  pm2.start("app.js", function (err, apps) {
    if (err) throw err;
    console.log("Aplicación iniciada:", apps[0].name);
  });

  // Forma completa - con opciones
  pm2.start(
    {
      script: "server.js",
      name: "mi-api",
      instances: 2,
      exec_mode: "cluster",
      max_memory_restart: "500M",
      args: "--port 3000",
    },
    function (err, apps) {
      if (err) throw err;
      console.log("API iniciada con 2 instancias");
    },
  );
});
```

**Opciones disponibles:**
| Opción | Tipo | Descripción |
|--------|------|-------------|
| `name` | string | Nombre identificador de la app |
| `script` | string | Ruta al archivo ejecutable |
| `args` | string/array | Argumentos a pasar al script |
| `instances` | number | Número de instancias (cluster mode) |
| `exec_mode` | string | 'fork' o 'cluster' |
| `max_memory_restart` | string | Límite de memoria (ej: '500M', '1G') |
| `watch` | boolean | Reiniciar cuando cambien archivos |
| `cwd` | string | Directorio de trabajo |
| `output` | string | Ruta del archivo de logs stdout |
| `error` | string | Ruta del archivo de logs stderr |

### 3. pm2.list(callback)

Obtiene lista de todos los procesos gestionados.

```javascript
const pm2 = require("pm2");

pm2.connect(function (err) {
  pm2.list(function (err, processes) {
    if (err) throw err;

    console.log("Procesos activos:");
    processes.forEach((proc) => {
      console.log(
        `- ${proc.name} (PID: ${proc.pid}, Status: ${proc.pm2_env.status})`,
      );
    });

    pm2.disconnect();
  });
});
```

**Estructura de datos:**

```javascript
{
  name: 'api',
  pid: 1234,
  pm2_env: {
    status: 'online',        // online, stopped, errored, etc
    pm_uptime: 3600000,       // Tiempo activo en ms
    restart_time: 5,          // Número de reinicios
    pm_cwd: '/home/user/app'  // Directorio de trabajo
  },
  monit: {
    memory: 52428800,  // Bytes
    cpu: 15             // Porcentaje
  }
}
```

### 4. pm2.restart(process, [options], callback)

Reinicia una aplicación existente.

```javascript
const pm2 = require("pm2");

pm2.connect(function (err) {
  // Reiniciar por nombre
  pm2.restart("mi-api", function (err, proc) {
    if (err) throw err;
    console.log("API reiniciada");
  });

  // Reiniciar y actualizar variables de entorno
  pm2.restart("mi-api", { updateEnv: true }, function (err, proc) {
    if (err) throw err;
    console.log("API reiniciada con nuevo environment");
  });

  // Reiniciar por ID de proceso
  pm2.restart(0, function (err, proc) {
    if (err) throw err;
    console.log("Proceso 0 reiniciado");
  });

  pm2.disconnect();
});
```

### 5. pm2.reload(process, callback)

Recarga una aplicación sin downtime (solo en modo cluster).

```javascript
const pm2 = require("pm2");

pm2.connect(function (err) {
  pm2.reload("mi-api-cluster", function (err, proc) {
    if (err) throw err;
    console.log("API recargada sin downtime");
  });

  pm2.disconnect();
});
```

### 6. pm2.stop(process, callback)

Detiene un proceso sin eliminarlo.

```javascript
const pm2 = require("pm2");

pm2.connect(function (err) {
  pm2.stop("mi-api", function (err, proc) {
    if (err) throw err;
    console.log("API detenida");
  });

  pm2.disconnect();
});
```

### 7. pm2.delete(process, callback)

Detiene y elimina un proceso.

```javascript
const pm2 = require("pm2");

pm2.connect(function (err) {
  pm2.delete("mi-api", function (err, proc) {
    if (err) throw err;
    console.log("API eliminada de PM2");
  });

  pm2.disconnect();
});
```

### 8. pm2.describe(process, callback)

Obtiene información detallada de un proceso.

```javascript
const pm2 = require("pm2");

pm2.connect(function (err) {
  pm2.describe("mi-api", function (err, processes) {
    if (err) throw err;

    const proc = processes[0];
    console.log("Información del proceso:");
    console.log(`Nombre: ${proc.name}`);
    console.log(`PID: ${proc.pid}`);
    console.log(`Status: ${proc.pm2_env.status}`);
    console.log(`Memoria: ${Math.round(proc.monit.memory / 1024 / 1024)}MB`);
    console.log(`CPU: ${proc.monit.cpu}%`);
    console.log(`Uptime: ${proc.pm2_env.pm_uptime}ms`);
    console.log(`Reinicios: ${proc.pm2_env.restart_time}`);
  });

  pm2.disconnect();
});
```

## Métodos Avanzados - Comunicación entre Procesos

### pm2.sendDataToProcessId(packet)

Envía un mensaje a otro proceso gestionado por PM2.

```javascript
// control.js - Script que envía mensajes
const pm2 = require("pm2");

pm2.connect(function (err) {
  pm2.sendDataToProcessId(
    {
      id: 0, // ID del proceso destino
      type: "process:msg", // Tipo de mensaje
      topic: "datos", // Tema (opcional)
      data: {
        command: "refresh-cache",
        timestamp: new Date(),
      },
    },
    function (err, res) {
      if (err) throw err;
      console.log("Mensaje enviado");
      pm2.disconnect();
    },
  );
});
```

El proceso destino recibe el mensaje así:

```javascript
// app.js - Aplicación que recibe mensajes
process.on("message", function (packet) {
  console.log("Mensaje recibido:", packet.data);

  if (packet.data.command === "refresh-cache") {
    console.log("Refrescando cache...");
    // Aquí hace lo que necesite
  }
});
```

### pm2.launchBus(callback)

Permite escuchar mensajes de procesos gestionados.

```javascript
// monitor.js - Script que escucha mensajes
const pm2 = require("pm2");

pm2.connect(function (err) {
  pm2.launchBus(function (err, pm2_bus) {
    pm2_bus.on("process:msg", function (packet) {
      console.log("Mensaje recibido de proceso:", packet.process.name);
      console.log("Datos:", packet.data);
    });
  });
});
```

Desde la aplicación puedes enviar:

```javascript
// app.js - Aplicación que envía mensajes
process.send({
  type: "process:msg",
  data: {
    event: "cache-updated",
    count: 150,
  },
});
```

### pm2.sendSignalToProcessName(signal, process, callback)

Envía una señal del sistema a un proceso por nombre.

```javascript
const pm2 = require("pm2");

pm2.connect(function (err) {
  // Enviar SIGUSR2 a un proceso
  pm2.sendSignalToProcessName("SIGUSR2", "mi-api", function (err, proc) {
    if (err) throw err;
    console.log("Señal enviada");
  });

  pm2.disconnect();
});
```

## Ejemplos Prácticos con Express

### Ejemplo 1: Panel de Control Web

```javascript
// panel.js - Express app que controla otros procesos
const express = require("express");
const pm2 = require("pm2");
const app = express();

pm2.connect(function (err) {
  if (err) {
    console.error(err);
    process.exit(2);
  }

  // Endpoint para listar procesos
  app.get("/api/procesos", function (req, res) {
    pm2.list(function (err, processes) {
      if (err) {
        return res.status(500).json({ error: err.message });
      }

      const data = processes.map((proc) => ({
        id: proc.pm_id,
        name: proc.name,
        status: proc.pm2_env.status,
        memory: Math.round(proc.monit.memory / 1024 / 1024), // MB
        cpu: proc.monit.cpu,
        uptime: proc.pm2_env.pm_uptime,
        restarts: proc.pm2_env.restart_time,
      }));

      res.json(data);
    });
  });

  // Endpoint para reiniciar un proceso
  app.post("/api/procesos/:name/reiniciar", function (req, res) {
    pm2.restart(req.params.name, function (err, proc) {
      if (err) {
        return res.status(500).json({ error: err.message });
      }
      res.json({ message: `${req.params.name} reiniciado` });
    });
  });

  // Endpoint para detener un proceso
  app.post("/api/procesos/:name/detener", function (req, res) {
    pm2.stop(req.params.name, function (err, proc) {
      if (err) {
        return res.status(500).json({ error: err.message });
      }
      res.json({ message: `${req.params.name} detenido` });
    });
  });

  app.listen(3000, function () {
    console.log("Panel de control en http://localhost:3000");
  });
});
```

### Ejemplo 2: Iniciar Múltiples Aplicaciones

```javascript
// startup.js - Script que inicia varias aplicaciones
const pm2 = require("pm2");

const apps = [
  {
    name: "api-rest",
    script: "server/api.js",
    instances: 2,
    exec_mode: "cluster",
    max_memory_restart: "500M",
  },
  {
    name: "worker-queue",
    script: "workers/queue.js",
    instances: 1,
    exec_mode: "fork",
  },
  {
    name: "cron-jobs",
    script: "tasks/cron.js",
    instances: 1,
    exec_mode: "fork",
  },
];

pm2.connect(function (err) {
  if (err) {
    console.error(err);
    process.exit(2);
  }

  console.log("Iniciando aplicaciones...");

  // Inicia cada app
  apps.forEach(function (app) {
    pm2.start(app, function (err, proc) {
      if (err) {
        console.error(`Error al iniciar ${app.name}:`, err);
      } else {
        console.log(`✓ ${app.name} iniciado`);
      }
    });
  });

  // Después de 2 segundos, lista todas las apps
  setTimeout(function () {
    pm2.list(function (err, processes) {
      if (err) throw err;
      console.log("\n--- Estado de Procesos ---");
      processes.forEach((proc) => {
        console.log(`${proc.name}: ${proc.pm2_env.status}`);
      });
      pm2.disconnect();
    });
  }, 2000);
});
```

### Ejemplo 3: Monitoreo Personalizado

```javascript
// monitor.js - Monitorea procesos y toma acciones
const pm2 = require("pm2");

pm2.connect(function (err) {
  if (err) throw err;

  // Monitorea cada 5 segundos
  setInterval(function () {
    pm2.list(function (err, processes) {
      if (err) return;

      processes.forEach((proc) => {
        // Si memoria > 1GB, reinicia
        const memoryMB = proc.monit.memory / 1024 / 1024;
        if (memoryMB > 1000) {
          console.log(
            `⚠ ${proc.name} usando ${memoryMB.toFixed(2)}MB - reiniciando...`,
          );
          pm2.restart(proc.name);
        }

        // Si CPU > 90%, log alerta
        if (proc.monit.cpu > 90) {
          console.log(`⚠ ${proc.name} CPU al ${proc.monit.cpu}%`);
        }

        // Si tiene muchos reinicios, notifica
        if (proc.pm2_env.restart_time > 10) {
          console.log(
            `⚠ ${proc.name} ha sido reiniciado ${proc.pm2_env.restart_time} veces`,
          );
        }
      });
    });
  }, 5000);
});
```

### Ejemplo 4: Comunicación entre Procesos

```javascript
// api.js - Servidor que envía datos
const express = require("express");
const app = express();

app.get("/data", (req, res) => {
  // Notifica a otros procesos cuando hay una solicitud importante
  if (req.query.notify) {
    process.send({
      type: "process:msg",
      data: {
        event: "important-request",
        query: req.query.notify,
        timestamp: new Date(),
      },
    });
  }

  res.json({ success: true });
});

app.listen(3000, () => console.log("API en puerto 3000"));
```

```javascript
// worker.js - Worker que recibe notificaciones
process.on("message", function (packet) {
  if (packet.data.event === "important-request") {
    console.log("Notificación importante recibida:", packet.data.query);
    console.log("Timestamp:", packet.data.timestamp);

    // Ejecuta acciones especiales
    doSpecialTask(packet.data.query);
  }
});

function doSpecialTask(query) {
  console.log("Procesando:", query);
  // ... lógica aquí
}

console.log("Worker escuchando mensajes...");
```

## Desconexión Importante

**Siempre desconéctate al terminar:**

```javascript
pm2.disconnect();
```

Si no lo haces, tu aplicación podría quedar "colgada" esperando la conexión a PM2. El disconnect es especialmente importante si ejecutas scripts de una sola vez que deben terminar.

## Resumen de Métodos

| Método                          | Descripción                      |
| ------------------------------- | -------------------------------- |
| `pm2.connect()`                 | Conecta a PM2 daemon             |
| `pm2.start()`                   | Inicia una aplicación            |
| `pm2.restart()`                 | Reinicia una aplicación          |
| `pm2.reload()`                  | Recarga sin downtime (cluster)   |
| `pm2.stop()`                    | Detiene una aplicación           |
| `pm2.delete()`                  | Detiene y elimina una aplicación |
| `pm2.list()`                    | Lista todos los procesos         |
| `pm2.describe()`                | Obtiene detalles de un proceso   |
| `pm2.sendDataToProcessId()`     | Envía mensaje a un proceso       |
| `pm2.launchBus()`               | Escucha mensajes de procesos     |
| `pm2.sendSignalToProcessName()` | Envía señal del sistema          |
| `pm2.killDaemon()`              | Mata el daemon de PM2            |
| `pm2.disconnect()`              | Desconecta la sesión             |

## Mejores Prácticas

1. **Siempre maneja errores**: Todos los callbacks reciben un error como primer parámetro
2. **Desconéctate siempre**: Usa `pm2.disconnect()` al terminar
3. **Usa promesas o async/await**: Envuelve la API callback-based en promesas para código más limpio
4. **Valida antes de actuar**: Verifica el estado del proceso antes de reiniciarlo
5. **Registra cambios**: Mantén logs de cuándo y por qué modificas procesos

---

**Siguiente lectura recomendada:**

- [Envío de Señales y Reinicio Limpio](/docs/usage/signals-clean-restart/)
- [Acciones RPC](/docs/usage/process-actions/)
- [Métricas Personalizadas](/docs/usage/process-metrics/)
