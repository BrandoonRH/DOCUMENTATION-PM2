# Sistema de Despliegue de PM2 (Deployment System)

PM2 incluye un sistema de despliegue simple pero poderoso que te permite **aprovisionar y actualizar aplicaciones en servidores de producción** con un solo comando, ya sea en uno o en varios servidores al mismo tiempo.

> 💡 **¿Para qué sirve esto?**
> Imagina que tienes tu código en GitHub y tu aplicación corriendo en un servidor remoto. Sin este sistema, cada vez que quieras actualizar tu app tendrías que: conectarte al servidor por SSH, ir a la carpeta del proyecto, hacer `git pull`, instalar dependencias y reiniciar PM2 — todo a mano.
> El sistema de despliegue de PM2 automatiza todo ese proceso. Desde tu máquina local, con un solo comando (`pm2 deploy production`), PM2 se conecta al servidor, descarga el código nuevo desde tu repositorio Git y ejecuta los comandos de actualización que tú definas. Es como tener un asistente que hace el deploy por ti.

---

## ¿Cómo funciona el flujo completo?

```
  Tu máquina local                  GitHub / GitLab               Servidor de producción
  ─────────────────                 ──────────────────            ──────────────────────
  ecosystem.config.js  ──push──▶   origin/master

  pm2 deploy production ──SSH──────────────────────────────▶   git clone / git pull
                                                                  npm install
                                                                  pm2 restart
```

1. Tú subes tu código a GitHub/GitLab normalmente (`git push`).
2. Ejecutas `pm2 deploy production` desde tu máquina local.
3. PM2 se conecta por **SSH** a tu servidor remoto.
4. El servidor descarga el código actualizado directamente desde tu repositorio Git.
5. PM2 ejecuta los comandos post-deploy que tú configuraste (instalar dependencias, reiniciar la app, etc.).

> ⚠️ **Requisito clave:** Tu servidor de producción debe tener **acceso SSH a tu repositorio** (GitHub, GitLab, Bitbucket, etc.) para poder hacer el `git clone` o `git pull`. Más adelante se explica cómo configurar esto.

---

## Comandos disponibles

```bash
pm2 deploy <archivo_config> <entorno> <comando>
```

| Comando             | Descripción                                                                                |
| ------------------- | ------------------------------------------------------------------------------------------ |
| `setup`             | Prepara el servidor remoto por primera vez (clona el repo, crea la estructura de carpetas) |
| `update`            | Actualiza el servidor al último commit del repositorio                                     |
| `revert [n]`        | Revierte al deploy número `n` hacia atrás (por defecto, 1 paso atrás)                      |
| `curr` o `current`  | Muestra el commit del deploy actualmente activo                                            |
| `prev` o `previous` | Muestra el commit del deploy anterior                                                      |
| `exec <cmd>`        | Ejecuta un comando puntual en todos los servidores remotos                                 |
| `list`              | Lista el historial de deploys anteriores                                                   |
| `[ref]`             | Despliega una rama, tag o commit específico de Git                                         |

---

## 1. Configuración del despliegue (Deployment Configuration)

Para usar el sistema de despliegue, debes agregar un bloque `deploy` a tu archivo `ecosystem.config.js`. Este bloque convive con la configuración de tus `apps`:

```javascript
module.exports = {
  // Tus aplicaciones de siempre
  apps: [
    {
      script: "api.js",
    },
    {
      script: "worker.js",
    },
  ],

  // Configuración de despliegue
  deploy: {
    production: {
      user: "ubuntu", // Usuario SSH del servidor remoto
      host: ["192.168.0.13", "192.168.0.14"], // IP(s) del servidor (puede ser un array para múltiples servidores)
      ref: "origin/master", // Rama de Git a desplegar
      repo: "git@github.com:TuUsuario/tu-repo.git", // URL SSH de tu repositorio
      path: "/var/www/mi-proyecto", // Ruta en el servidor donde se alojará el código
      "post-deploy":
        "npm install && pm2 reload ecosystem.config.js --env production", // Comandos que se ejecutan después de cada deploy
    },
  },
};
```

### Desglose de cada propiedad

| Propiedad     | Descripción                                                                                                          |
| ------------- | -------------------------------------------------------------------------------------------------------------------- |
| `user`        | Usuario con el que PM2 se conectará al servidor por SSH                                                              |
| `host`        | IP o dominio del servidor. Acepta un string o un array para múltiples servidores                                     |
| `ref`         | Rama, tag o commit de Git que se desplegará                                                                          |
| `repo`        | URL SSH del repositorio (debe ser la URL SSH, no HTTPS)                                                              |
| `path`        | Carpeta del servidor donde se clonará y mantendrá el código                                                          |
| `post-deploy` | Comandos que se ejecutan **después** de descargar el código nuevo (ideal para `npm install`, migraciones, reinicios) |

> **Tip:** Nombra tu archivo `ecosystem.config.js` o `pm2.config.js`. PM2 lo detecta automáticamente y no necesitarás escribir el nombre del archivo en cada comando.

---

## 2. Preparar el servidor remoto (Setup)

Antes de hacer el primer deploy, verifica que:

- ✅ El servidor remoto tenga **PM2 instalado** (`npm install -g pm2`)
- ✅ El servidor remoto tenga **acceso SSH al repositorio Git** (clave SSH configurada en GitHub/GitLab)

Una vez verificado, ejecuta el setup desde tu máquina local:

```bash
pm2 deploy production setup
```

Este comando se conectará al servidor por SSH y clonará tu repositorio en la carpeta definida en `path`. Solo necesitas ejecutarlo **una vez** por servidor.

---

## 3. Desplegar la aplicación (Deploy)

Con el servidor ya preparado, para desplegar la última versión de tu rama configurada:

```bash
pm2 deploy production
```

PM2 se conectará al servidor, hará `git pull` y ejecutará los comandos de `post-deploy` que definiste.

> **Nota:** Si Git reporta un error porque hay cambios locales en el servidor pero aun así quieres forzar el deploy desde el repositorio remoto, usa la opción `--force`:
>
> ```bash
> pm2 deploy production --force
> ```

---

## 4. Revertir a un deploy anterior (Rollback)

Si el nuevo deploy tiene un error y necesitas volver rápidamente a la versión anterior:

```bash
# Revertir 1 paso hacia atrás
pm2 deploy production revert 1

# Revertir 2 pasos hacia atrás
pm2 deploy production revert 2
```

> 💡 **¿Cómo funciona el rollback?**
> PM2 guarda un historial de los deploys anteriores en el servidor. Al hacer `revert`, simplemente apunta el código activo a una versión anterior del repositorio sin necesidad de tocar nada manualmente.

---

## 5. Ejecutar un comando en todos los servidores (Exec)

Para correr un comando puntual en todos tus servidores sin tener que conectarte uno por uno:

```bash
pm2 deploy production exec "pm2 reload all"
```

Esto es útil para tareas de mantenimiento como recargar todas las aplicaciones, limpiar logs, o verificar el estado del servidor.

---

## Configuraciones avanzadas (Specifics)

### Ciclo de vida del despliegue (Deployment Lifecycle)

Puedes ejecutar comandos en momentos específicos del proceso de deploy. Esto te da control total sobre cada etapa:

```javascript
deploy: {
  production: {
    // ...configuración base...

    "pre-setup": "echo 'Se ejecuta en el servidor ANTES de iniciar el setup'",
    "post-setup": "echo 'Se ejecuta en el servidor DESPUÉS de clonar el repo por primera vez'",
    "pre-deploy": "pm2 startOrRestart ecosystem.config.js --env production",
    "post-deploy": "npm install && pm2 startOrRestart ecosystem.config.js --env production",
    "pre-deploy-local": "echo 'Este comando se ejecuta en TU MÁQUINA LOCAL antes del deploy'",
  },
},
```

El orden de ejecución en cada deploy es:

```
  pre-deploy-local (tu máquina)
          │
          ▼
    pre-deploy (servidor)
          │
          ▼
    git pull (PM2 descarga el código nuevo)
          │
          ▼
    post-deploy (servidor)
```

### Despliegue en múltiples servidores (Multi-host Deployment)

Para desplegar en varios servidores simultáneamente, pasa un array en la propiedad `host`:

```javascript
deploy: {
  production: {
    user: "ubuntu",
    host: ["212.83.163.1", "212.83.163.2", "212.83.163.3"], // PM2 despliega en los 3 a la vez
    ref: "origin/master",
    repo: "git@github.com:TuUsuario/tu-repo.git",
    path: "/var/www/mi-proyecto",
    "post-deploy": "npm install && pm2 reload ecosystem.config.js",
  },
},
```

### Especificar claves SSH personalizadas

Si usas un archivo `.pem` o una clave SSH que no es la predeterminada, puedes indicarle la ruta a PM2 con la propiedad `key`:

```javascript
deploy: {
  production: {
    key: "/ruta/a/mi-clave.pem",  // Ruta a la clave privada SSH
    user: "node",
    host: "212.83.163.1",
    ref: "origin/master",
    repo: "git@github.com:TuUsuario/tu-repo.git",
    path: "/var/www/production",
    "post-deploy": "npm install && pm2 startOrRestart ecosystem.config.js --env production",
  },
},
```

---

## Resolución de problemas (Troubleshooting)

### Errores de clonación SSH

La causa más común de errores en el deploy es que PM2 no puede clonar el repositorio desde el servidor porque **las claves SSH no están bien configuradas**.

#### Paso 1 — Verificar que el servidor puede clonar el repo

Conéctate al servidor manualmente y prueba:

```bash
git clone git@github.com:TuUsuario/tu-repo.git
```

- ✅ Si funciona: las claves están bien, revisa otro paso.
- ❌ Si falla: necesitas agregar tu clave SSH pública a tu cuenta de GitHub/GitLab.

#### Paso 2 — Copiar la clave SSH correcta al servidor

Por defecto, `ssh-copy-id` copia la clave `id_rsa`. Si usas una clave diferente:

```bash
ssh-copy-id -i /ruta/a/mi-clave.pub tu_usuario@servidor.com
```

Esto agrega tu clave pública al archivo `~/.ssh/authorized_keys` del servidor.

#### Paso 3 — Crear un archivo de configuración SSH

Si ves este error al hacer deploy:

```
--> Deploying to production environment
--> on host mysite.com
  ○ cloning git@github.com:user/repo.git
Permission denied (publickey).
fatal: Could not read from remote repository.
**Failed to clone**
Deploy failed
```

La solución más robusta es crear un archivo `~/.ssh/config` en el servidor. Este archivo le dice a SSH qué clave usar para cada host:

```
# ~/.ssh/config en el SERVIDOR REMOTO

# Conexión a GitHub usando una clave específica
Host github-deploy
    HostName github.com
    User git
    IdentityFile ~/.ssh/github_rsa

# Uso: git clone git@github-deploy:TuUsuario/tu-repo.git
```

#### Alternativa — Usar SSH Agent Forwarding

En lugar de copiar claves al servidor, puedes reenviar tu clave local usando **SSH Agent Forwarding**. Esto le permite al servidor usar las claves de tu máquina local para autenticarse con GitHub:

**1. Configura tu `~/.ssh/config` local:**

```
# ~/.ssh/config en TU MÁQUINA LOCAL
Host ip_o_dominio_del_servidor
  ForwardAgent yes
```

**2. Agrega tu clave al agente SSH local:**

```bash
ssh-add ~/.ssh/id_rsa
```

A partir de ahora, cuando PM2 se conecte al servidor por SSH, el servidor podrá usar tu clave local para clonar el repositorio sin necesidad de tener una copia de la clave almacenada en él.
