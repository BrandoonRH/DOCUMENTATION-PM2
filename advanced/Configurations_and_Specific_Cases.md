# PM2 - Configuraciones y Casos Específicos

## ¿De Qué Trata Esta Sección?

La sección **"Specifics"** cubre configuraciones y técnicas especializadas para casos de uso particulares en PM2. No son características que uses a diario, pero son **cruciales cuando las necesitas**. Aquí encontrarás soluciones para problemas comunes en producción que requieren configuración fuera de lo ordinario.

**Situaciones típicas:**

- Tu aplicación necesita usar puerto 80 sin ejecutarse como root
- Necesitas múltiples instancias independientes de PM2 en el mismo servidor
- Quieres correr PM2 sin daemonizarlo
- Necesitas usar lenguajes que no son JavaScript puro
- Quieres configuraciones avanzadas y automatizadas

---

## 1. Escuchar en Puerto 80 sin Ser Root

### El Problema

En Unix/Linux, solo el usuario `root` puede usar puertos por debajo de 1024. Pero **ejecutar Node.js como root es una mala práctica de seguridad**. ¿Cómo escuchas en puerto 80 (HTTP estándar) sin ser root?

### La Solución: Authbind

`authbind` permite que usuarios no-root se vinculen a puertos bajos. Es como darle "permiso específico" a un usuario para un puerto particular.

#### **Instalación:**

```bash
# Instalar authbind
sudo apt-get install authbind

# Crear archivo de permiso para puerto 80
sudo touch /etc/authbind/byport/80

# Cambiar propietario del archivo (reemplaza %user% con tu usuario)
sudo chown %user% /etc/authbind/byport/80

# Dar permisos
sudo chmod 755 /etc/authbind/byport/80
```

#### **Crear Alias para PM2:**

Edita tu perfil (~/.bashrc, ~/.zshrc o ~/.profile):

```bash
# Agregar esta línea
alias pm2='authbind --deep pm2'
```

Luego recarga el perfil:

```bash
source ~/.bashrc
```

#### **Actualizar PM2:**

```bash
authbind --deep pm2 update
```

O simplemente:

```bash
pm2 update  # Si agregaste el alias
```

#### **Ahora Puedes:**

```bash
# Ejecutar en puerto 80 sin ser root
pm2 start app.js --listen 80

# O con Express
pm2 start server.js  # Dentro: app.listen(80)
```

#### **Casos de Uso:**

| Caso              | Problema                | Solución con Authbind                   |
| ----------------- | ----------------------- | --------------------------------------- |
| Blog en puerto 80 | Solo root puede usar 80 | authbind permite que usuario web use 80 |
| API pública       | Requiere puerto 80/443  | Autentica específicamente ese puerto    |
| Múltiples sitios  | ¿Quién escucha en 80?   | Cada app non-root con su usuario/puerto |

**Seguridad:** Authbind es más seguro que ejecutar como root porque:

- El usuario no necesita permisos elevados
- Solo se otorga permiso para puerto específico
- Auditable y controlable

---

## 2. Múltiples Instancias de PM2 en el Mismo Servidor

### El Problema

Normalmente, solo tienes **una instancia de PM2 daemon** por servidor. Pero a veces necesitas:

- Múltiples demones PM2 independientes (para aislamiento)
- Entornos separados (desarrollo, testing, producción)
- Usuarios diferentes ejecutando su propio PM2

### La Solución: Variable PM2_HOME

PM2 usa sockets en `$HOME/.pm2/` para comunicarse. Cambiar `PM2_HOME` crea una nueva instancia completamente independiente.

#### **Crear Primera Instancia:**

```bash
# Instancia 1 (por defecto, usa ~/.pm2)
PM2_HOME='.pm2' pm2 start echo.js --name="echo-1"
```

#### **Crear Segunda Instancia:**

```bash
# Instancia 2 (usa ~/.pm3, completamente separada)
PM2_HOME='.pm3' pm2 start echo.js --name="echo-2"
```

#### **Ver Procesos de Cada Instancia:**

```bash
# Ver procesos de instancia 1
PM2_HOME='.pm2' pm2 list

# Ver procesos de instancia 2
PM2_HOME='.pm3' pm2 list

# Ver procesos de instancia 3
PM2_HOME='.pm4' pm2 list
```

**Resultado:**

```
# Instancia 1 (.pm2)
┌─────┬────────┬──────┬──────┐
│ ID  │ Name   │ Mode │ PID  │
├─────┼────────┼──────┼──────┤
│ 0   │ echo-1 │ fork │ 1234 │
└─────┴────────┴──────┴──────┘

# Instancia 2 (.pm3)
┌─────┬────────┬──────┬──────┐
│ ID  │ Name   │ Mode │ PID  │
├─────┼────────┼──────┼──────┤
│ 0   │ echo-2 │ fork │ 5678 │
└─────┴────────┴──────┴──────┘
```

#### **Estructura de Directorio:**

```bash
~/.pm2/          # Instancia 1
  ├── dump.pm2
  ├── pub.sock
  └── rpc.sock

~/.pm3/          # Instancia 2
  ├── dump.pm2
  ├── pub.sock
  └── rpc.sock
```

#### **Casos de Uso:**

| Caso                                    | Beneficio                                                  |
| --------------------------------------- | ---------------------------------------------------------- |
| **Aislamiento de entornos**             | Dev, Test, Prod en mismo servidor sin interferencia        |
| **Usuarios diferentes**                 | Cada usuario tiene su propio PM2 daemon                    |
| **Limpieza sin afectar otros procesos** | `PM2_HOME='.pm2' pm2 delete all` solo afecta esa instancia |
| **Testing de configuraciones**          | Prueba nuevas configs en `.pm3` antes de cambiar `.pm2`    |
| **Microservicios independientes**       | Cada equipo/servicio con su propio PM2                     |

#### **Crear Script Automático:**

```bash
#!/bin/bash
# setup-multi-pm2.sh

# Instancia 1: API
PM2_HOME='.pm2' pm2 start api.js --name="api"

# Instancia 2: Workers
PM2_HOME='.pm3' pm2 start worker.js --name="worker"

# Instancia 3: Cron jobs
PM2_HOME='.pm4' pm2 start cron.js --name="cron"

echo "✓ 3 instancias de PM2 iniciadas"
```

---

## 3. PM2 en Modo No-Daemon

### El Concepto

Normalmente, `pm2` se daemoniza (se ejecuta en segundo plano) cuando haces:

```bash
pm2 start app.js
# PM2 daemon se ejecuta silenciosamente
# Tu terminal vuelve al prompt
```

En modo **no-daemon**, PM2 se mantiene en primer plano:

```bash
pm2 start app.js --no-daemon
# PM2 se ejecuta en primer plano
# Ves todos los logs en tiempo real
# Se cierra cuando cierras el proceso
```

### Cuándo Usar Modo No-Daemon

#### **1. Contenedores Docker:**

```dockerfile
FROM node:16
WORKDIR /app
COPY . .
RUN npm install

# No-daemon porque Docker espera proceso en foreground
CMD ["pm2-runtime", "ecosystem.config.js"]
```

**Por qué:** Docker necesita que el proceso principal nunca se daemonice, o el contenedor se cierra.

#### **2. Development/Debugging:**

```bash
# Ves logs en tiempo real sin usar 'pm2 logs'
pm2 start app.js --no-daemon
```

#### **3. CI/CD Pipeline:**

```bash
# En GitHub Actions, GitLab CI, etc.
pm2 start app.js --no-daemon  # Espera a que terminen pruebas
```

#### **4. Dentro de Scripts Automatizados:**

```bash
#!/bin/bash
# Si el script debe esperar a que PM2 termina
pm2 start app.js --no-daemon --instances 1
```

### Importante: Mata instancias previas

```bash
# Antes de iniciar en no-daemon
pm2 kill

# Luego
pm2 start app.js --no-daemon
```

**Por qué:** Si ya hay un daemon de PM2 corriendo, habrá conflictos de sockets.

### Herramienta Especial: pm2-runtime

PM2 incluye `pm2-runtime`, que es una alternativa optimizada para contenedores:

```bash
pm2-runtime app.js
# Equivalente a pm2 start app.js --no-daemon
# Pero optimizado para contenedores
```

---

## 4. Aplicaciones Stateless - Requisito Fundamental

### ¿Qué es Stateless?

Una aplicación **stateless** no almacena datos locales que dependa para funcionar. Cualquier instancia puede responder cualquier request.

**Stateful (MALO en producción):**

```javascript
// ❌ MALO: Datos guardados en memoria
let sessions = {};
let userCache = {};

app.get("/login", (req, res) => {
  sessions[req.user.id] = req.session; // Guardado localmente
  res.json({ success: true });
});

app.get("/profile", (req, res) => {
  const session = sessions[req.user.id]; // ¿Pero si escalas a 2 instancias?
  // La instancia 2 no tiene esta sesión!
  res.json(session);
});
```

**Stateless (BUENO en producción):**

```javascript
// ✅ BUENO: Datos externos
const redis = require("redis").createClient();

app.get("/login", (req, res) => {
  redis.set(`session:${req.user.id}`, JSON.stringify(req.session));
  res.json({ success: true });
});

app.get("/profile", (req, res) => {
  redis.get(`session:${req.user.id}`, (err, session) => {
    // Cualquier instancia puede acceder
    res.json(JSON.parse(session));
  });
});
```

### Por Qué Importa con PM2

Cuando usas PM2 con múltiples instancias (modo cluster):

```bash
pm2 start app.js -i 4  # 4 instancias
```

Cada request puede ir a cualquier de las 4 instancias:

```
Request 1 → Instancia 1 (guarda sesión en memoria)
Request 2 → Instancia 2 (no sabe nada sobre esa sesión)
Request 3 → Instancia 3 (error: sesión no encontrada)
Request 4 → Instancia 4 (error)
```

**Solución:** Usa un almacén compartido:

| Almacén              | Cuándo Usar                       |
| -------------------- | --------------------------------- |
| **Redis**            | Sesiones, caché, datos temporales |
| **PostgreSQL/MySQL** | Datos persistentes, transacciones |
| **MongoDB**          | Datos no-estructurados            |
| **Memcached**        | Caché puro y simple               |

### Solución con Redis para Sesiones:

```bash
npm install connect-redis express-session redis
```

```javascript
const express = require("express");
const session = require("express-session");
const RedisStore = require("connect-redis").default;
const { createClient } = require("redis");

const redisClient = createClient();
redisClient.connect();

const app = express();

app.use(
  session({
    store: new RedisStore({ client: redisClient }),
    secret: "your-secret",
    resave: false,
    saveUninitialized: true,
  }),
);

// Ahora cualquier instancia puede acceder a sesiones
app.get("/login", (req, res) => {
  req.session.user = { id: 1, name: "Juan" };
  res.json({ logged: true });
});
```

### 12-Factor App Methodology

PM2 recomienda seguir [12factor.net](http://12factor.net/), que enfatiza:

1. **Codebase** única, desplegada en múltiples environments
2. **Dependencies** explícitas
3. **Config** en variables de entorno
4. **Backing Services** como recursos adjuntos
5. **Build/Run/Release** estricta separación
6. **Statelessness** - sin dependencia de datos locales
7. **Port Binding** - auto-contenida
8. **Concurrency** - escalable horizontalmente
9. **Disposability** - arranques rápidos
10. **Dev/Prod Parity** - mismo código, mismo comportamiento
11. **Logs** como streams
12. **Admin Processes** como tareas únicas

**Para PM2:** Lo más importante es #3 (config), #4 (servicios), #6 (statelessness) y #8 (concurrency).

---

## 5. Archivos de Log y PID

PM2 organiza todos sus archivos en `~/.pm2/`:

```
~/.pm2/
├── dump.pm2           # Estado guardado de procesos
├── custom_options.sh  # Opciones personalizadas
├── pm2.log           # Log del daemon PM2
├── pm2.pid           # PID del proceso PM2
├── logs/             # Logs de aplicaciones
│   ├── api-out.log
│   ├── api-error.log
│   ├── worker-out.log
│   └── worker-error.log
└── pids/             # Archivos PID de apps
    ├── api-0.pid
    ├── api-1.pid
    └── worker-0.pid
```

### Acceder a Archivos:

```bash
# Ver dónde está PM2
echo $HOME/.pm2

# Ver logs del daemon
cat ~/.pm2/pm2.log

# Ver logs de una app
cat ~/.pm2/logs/api-out.log
cat ~/.pm2/logs/api-error.log

# Ver PID de una app
cat ~/.pm2/pids/api-0.pid
```

### Configurar Rutas Custom:

```javascript
// ecosystem.config.js
module.exports = {
  apps: [
    {
      name: "api",
      script: "server.js",
      output: "/var/log/api/out.log",
      error: "/var/log/api/error.log",
      log_date_format: "YYYY-MM-DD HH:mm:ss Z",
    },
  ],
};
```

---

## 6. Habilitar ES6 (Harmony)

Node.js antiguo requería `--harmony` para características ES6.

### Método CLI:

```bash
pm2 start app.js --node-args="--harmony"
```

### En ecosystem.config.js:

```javascript
[
  {
    name: "ES6-App",
    script: "app.js",
    node_args: "--harmony",
  },
];
```

**Nota:** Node.js moderno (v12+) incluye ES6 por defecto, así que rara vez lo necesitas.

---

## 7. Lenguajes Alternativos

### CoffeeScript v1:

```bash
pm2 install coffee-script
pm2 start app.coffee
```

### CoffeeScript v2:

```bash
pm2 install coffeescript
pm2 start app.coffee
```

### Otros Lenguajes:

```bash
# Python
pm2 start app.py

# Ruby
pm2 start app.rb

# Bash
pm2 start script.sh
```

PM2 detecta automáticamente la extensión y ejecuta con el intérprete apropiado.

---

## 8. Piping JSON para Automatización

Puedes usar JSON directamente desde bash, útil para IaC (Infrastructure as Code) y automación:

```bash
#!/bin/bash

# Generar configuración en JSON
read -d '' my_json <<'EOF'
[{
    "name": "app1",
    "script": "/home/projects/app.js",
    "instances": "4",
    "error_file": "./logs/error.log",
    "out_file": "./logs/out.log",
    "exec_mode": "cluster",
    "port": 4200
}]
EOF

# Pasar a PM2 via pipe
echo $my_json | pm2 start -
```

**Casos de Uso:**

- Terraform/Ansible scripts
- CI/CD pipelines
- Provisioning automático de servidores
- Configuración dinámica desde APIs

---

## 9. Títulos de Proceso Personalizados

Establece el nombre del proceso visible en `ps`:

```bash
PROCESS_TITLE=my-api-v2 pm2 start app.js
```

Luego puedes verlo:

```bash
ps aux | grep my-api-v2
# my-api-v2  1234  ...
```

Útil para:

- Monitoreo con comandos de sistema
- Scripts de bash que buscan procesos
- Identificación rápida en `top`

---

## Recurso Externo Recomendado

📚 **[How To Use pm2 to Setup a Node.js Production Environment On An Ubuntu VPS](https://www.digitalocean.com/community/articles/how-to-use-pm2-to-setup-a-node-js-production-environment-on-an-ubuntu-vps)**

Este tutorial de DigitalOcean es una **guía práctica completa** que cubre:

- Instalación de PM2 en Ubuntu
- Configuración de aplicación Node.js
- Auto-reinicio con `pm2 startup`
- Integración con Nginx
- Certificados SSL
- Setup completo listo para producción

**Perfecta lectura complementaria** a esta documentación.

---

## Tabla Resumen: Cuándo Usar Cada Configuración

| Característica             | Cuándo Usar                         | Beneficio                          |
| -------------------------- | ----------------------------------- | ---------------------------------- |
| **Authbind**               | Necesitas puerto 80 sin ser root    | Seguridad + funcionalidad          |
| **Multiple PM2 instances** | Ambientes separados en mismo server | Aislamiento e independencia        |
| **No-daemon**              | Docker, CI/CD, debugging            | Logs en tiempo real, mejor control |
| **Stateless**              | Escalado horizontal                 | Escalabilidad ilimitada            |
| **Custom logs**            | Aplicación en producción            | Logs centralizados y organizados   |
| **Node args**              | Necesitas banderas especiales       | Flexibilidad                       |
| **JSON piping**            | Automatización IaC                  | Reproducibilidad                   |

---

## Mejores Prácticas

1. **Siempre usa stateless en producción** - No confíes en datos locales
2. **Centraliza tus logs** - Usa rutas custom y herramientas de agregación
3. **Automatiza todo** - Usa JSON piping para configuración reproducible
4. **Aísla entornos** - Múltiples PM2 instances para máxima separación
5. **Sigue 12-Factor** - Construye apps portables y escalables

---

**Siguiente lectura recomendada:**

- [Graceful Start/Shutdown](/docs/usage/signals-clean-restart/)
- [Deployment System](/docs/usage/deployment/)
- [Integración con Nginx](/docs/tutorials/pm2-nginx-production-setup)
