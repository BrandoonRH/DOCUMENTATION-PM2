# Archivo de Ecosistema en PM2 (Ecosystem File)

## Archivo de Configuración (Configuration File)

Cuando necesitas gestionar múltiples aplicaciones con PM2, o cuando tu aplicación requiere configuraciones avanzadas, la mejor práctica es utilizar un archivo de configuración en JavaScript (conocido como _Ecosystem File_) para organizarlas.

### Generar configuración

Para generar un archivo de configuración de muestra en tu directorio actual, puedes ejecutar este comando:

```bash
$ pm2 init simple
```

Esto generará un archivo de ejemplo llamado `ecosystem.config.js` con el siguiente contenido:

```javascript
module.exports = {
  apps: [
    {
      name: "app1",
      script: "./app.js",
    },
  ],
};
```

> **Nota:** Si estás creando tu propio archivo de configuración desde cero, asegúrate de que termine con la extensión `.config.js` para que PM2 sea capaz de reconocerlo automáticamente como un archivo de configuración.

---

## Actuar sobre el Archivo de Configuración

De manera tan fluida como si actuaras sobre una sola aplicación, puedes iniciar, detener, reiniciar o eliminar **todas** las aplicaciones declaradas dentro del archivo de configuración utilizando los comandos estándar de PM2 apuntando al archivo:

```bash
# Iniciar todas las aplicaciones
pm2 start ecosystem.config.js

# Detener todas las aplicaciones
pm2 stop ecosystem.config.js

# Reiniciar todas las aplicaciones (Hard restart)
pm2 restart ecosystem.config.js

# Recargar todas las aplicaciones (Graceful reload con zero-downtime)
pm2 reload ecosystem.config.js

# Eliminar todas las aplicaciones de la gestión de PM2
pm2 delete ecosystem.config.js
```

### Actuar sobre un proceso específico

También puedes actuar sobre una aplicación en particular declarada en tu archivo utilizando su atributo `name` y pasando la opción `--only <nombre_app>`:

```bash
pm2 start ecosystem.config.js --only api-app
```

_(Nota: La opción `--only` también funciona de la misma manera para `restart`, `stop` y `delete`)._

Incluso puedes especificar múltiples aplicaciones sobre las que actuar separando cada nombre con una coma:

```bash
pm2 start ecosystem.config.js --only "api-app,worker-app"
```

---

## Cambio de entornos (Switching environments)

El archivo de configuración te permite especificar diferentes conjuntos de variables de entorno utilizando la convención `env_*`.

**Ejemplo de configuración:**

```javascript
module.exports = {
  apps: [
    {
      name: "app1",
      script: "./app.js",
      env_production: {
        NODE_ENV: "production",
      },
      env_development: {
        NODE_ENV: "development",
      },
    },
  ],
};
```

Ahora, para alternar entre las variables de tus diferentes entornos al arrancar, solo debes especificar la opción `--env [nombre del entorno]`:

```bash
# Inicia inyectando las variables de env_production
pm2 start ecosystem.config.js --env production

# Reinicia inyectando las variables de env_development
pm2 restart ecosystem.config.js --env development
```

---

## Atributos disponibles (Attributes available)

El comportamiento y la configuración de cada aplicación pueden ajustarse detalladamente usando los siguientes atributos dentro del array `apps` de tu archivo `.config.js`.

### General

| Campo              |     Tipo     | Ejemplo             | Descripción                                                                                |
| :----------------- | :----------: | :------------------ | :----------------------------------------------------------------------------------------- |
| `name`             |    string    | `"my-api"`          | Nombre de la aplicación (por defecto es el nombre del archivo del script sin extensión).   |
| `script`           |    string    | `"./api/app.js"`    | Ruta del script a ejecutar, relativa a la ubicación donde se ejecuta `pm2 start`.          |
| `cwd`              |    string    | `"/var/www/"`       | El directorio absoluto desde el cual se lanzará tu aplicación (Current Working Directory). |
| `args`             | string/array | `"-a 13 -b 12"`     | Argumentos pasados a través de CLI hacia el script de tu aplicación.                       |
| `interpreter`      |    string    | `"/usr/bin/python"` | Ruta absoluta del intérprete (por defecto es `node`).                                      |
| `interpreter_args` | string/array | `"--harmony"`       | Opciones a pasar directamente al intérprete (ej. flags de Node).                           |
| `node_args`        | string/array | `"--harmony"`       | Alias para `interpreter_args`.                                                             |

### Funciones Avanzadas (Advanced features)

| Campo                |     Tipo      | Ejemplo                | Descripción                                                                                                       |
| :------------------- | :-----------: | :--------------------- | :---------------------------------------------------------------------------------------------------------------- |
| `instances`          | number/string | `max` o `-1`           | Número de instancias de la app a lanzar. `0` o `max` usa todos los núcleos del CPU disponibles.                   |
| `exec_mode`          |    string     | `"cluster"`            | Modo para iniciar tu app. Puede ser `"cluster"` o `"fork"` (por defecto es `fork`).                               |
| `watch`              | boolean/array | `true`                 | Habilita la recarga al detectar cambios en archivos. Si se pasa un array, especifica qué carpetas vigilar.        |
| `ignore_watch`       |     array     | `["node_modules"]`     | Lista de expresiones regulares o strings para ignorar archivos o carpetas del modo `watch`.                       |
| `max_memory_restart` |    string     | `"150M"`               | Tu app se reiniciará si excede la memoria especificada. Acepta formato amigable: `"10M"`, `"100K"`, `"2G"`, etc.  |
| `env`                |    object     | `{"NODE_ENV": "dev"}`  | Variables de entorno predeterminadas que se inyectarán en la app.                                                 |
| `env_<name>`         |    object     | `{"NODE_ENV": "prod"}` | Variables específicas inyectadas al usar `--env <name>` por CLI.                                                  |
| `appendEnvToName`    |    boolean    | `true`                 | (Por defecto `false`). Añade el nombre del entorno al nombre de la app (Ej: `my-api-production`).                 |
| `source_map_support` |    boolean    | `false`                | (Por defecto `true`). Habilita o deshabilita el soporte para archivos source map.                                 |
| `instance_var`       |    string     | `"NODE_APP_INSTANCE"`  | Nombre de la variable de entorno que guarda el ID de instancia en modo clúster.                                   |
| `filter_env`         |     array     | `["REACT_"]`           | Excluye variables globales del sistema (que empiecen con el string dado) impidiendo su penetración en el clúster. |

### Archivos de Log (Log files)

| Campo             |  Tipo   | Ejemplo                 | Descripción                                                                                    |
| :---------------- | :-----: | :---------------------- | :--------------------------------------------------------------------------------------------- |
| `log_date_format` | string  | `"YYYY-MM-DD HH:mm Z"`  | Formato de fecha para los logs.                                                                |
| `error_file`      | string  | `"/ruta/err.log"`       | Archivo exclusivo para la salida de errores (stderr).                                          |
| `out_file`        | string  | `"/ruta/out.log"`       | Archivo exclusivo para la salida estándar (stdout).                                            |
| `log_file`        | string  | `"/ruta/combinado.log"` | Archivo único para ambos logs (errores y salidas estándar).                                    |
| `merge_logs`      | boolean | `true`                  | Si es `true`, evita añadir el ID del proceso como sufijo al nombre del archivo de log.         |
| `combine_logs`    | boolean | `true`                  | Alias para `merge_logs`.                                                                       |
| `time`            | boolean | `true`                  | (Por defecto `false`). Si es `true`, añade prefijos automáticos con la fecha/hora en cada log. |
| `pid_file`        | string  | `"/ruta/app.pid"`       | Ruta donde PM2 guardará el archivo con el Process ID.                                          |

### Control de Flujo (Control flow)

| Campo                   |     Tipo      | Ejemplo       | Descripción                                                                                                                    |
| :---------------------- | :-----------: | :------------ | :----------------------------------------------------------------------------------------------------------------------------- |
| `min_uptime`            | number/string | `3000`        | Tiempo mínimo en ms (o formato "1h", "5m") que debe estar arriba la app para considerarse "iniciada exitosamente".             |
| `listen_timeout`        |    number     | `8000`        | Tiempo en ms antes de forzar una recarga si la aplicación no emite el evento _listening_.                                      |
| `kill_timeout`          |    number     | `1600`        | Tiempo en ms que PM2 esperará tras un SIGINT antes de enviar un SIGKILL final para matar el proceso.                           |
| `shutdown_with_message` |    boolean    | `true`        | (Por defecto `false`). Apaga la app enviando un `process.send('shutdown')` en lugar de la señal `SIGINT`.                      |
| `wait_ready`            |    boolean    | `true`        | (Por defecto `false`). Al recargar, en lugar de esperar al evento _listen_, espera a que la app emita `process.send('ready')`. |
| `max_restarts`          |    number     | `10`          | Número de reinicios inestables consecutivos antes de que tu app se considere en "error" y PM2 deje de intentar reiniciarla.    |
| `restart_delay`         |    number     | `4000`        | Tiempo a esperar (en ms) antes de reiniciar una aplicación que se ha caído (por defecto `0`).                                  |
| `autorestart`           |    boolean    | `false`       | (Por defecto `true`). Si es `false`, PM2 no reiniciará la app si falla o termina de forma natural.                             |
| `cron_restart`          |    string     | `"1 0 * * *"` | Un patrón cron para reiniciar programadamente tu aplicación (la app debe estar ejecutándose para que el cron funcione).        |
| `force`                 |    boolean    | `true`        | (Por defecto `false`). Permite iniciar el mismo script varias veces ignorando las comprobaciones de duplicidad de PM2.         |

### Despliegue (Deployment)

PM2 incluye un sistema de despliegue bare-metal muy sencillo basado en Git. Estos son los atributos del objeto `deploy`:

| Campo              |     Tipo     | Descripción                                                                                                                  |
| :----------------- | :----------: | :--------------------------------------------------------------------------------------------------------------------------- |
| `key`              |    string    | Ruta hacia tu llave SSH pública/privada (ej. `$HOME/.ssh`).                                                                  |
| `user`             |    string    | Usuario SSH para conectarse al servidor.                                                                                     |
| `host`             | string/array | Dirección IP o Host(s) destino por SSH.                                                                                      |
| `ssh_options`      | string/array | Opciones SSH puras de la línea de comandos (ver 'man ssh').                                                                  |
| `ref`              |    string    | Rama remota de GIT (ej. `origin/main`).                                                                                      |
| `repo`             |    string    | URL del repositorio GIT remoto.                                                                                              |
| `path`             |    string    | Ruta destino en el servidor donde se clonará el código.                                                                      |
| `pre-setup`        |    string    | Comando a ejecutar en tu máquina local _antes_ del setup en el servidor.                                                     |
| `post-setup`       |    string    | Comando a ejecutar en el servidor anfitrión _después_ de clonar el código inicial.                                           |
| `pre-deploy-local` |    string    | Comando a ejecutar localmente _antes_ del despliegue rutinario.                                                              |
| `post-deploy`      |    string    | Comando a ejecutar en el servidor _después_ de hacer el _pull_ (Usualmente `npm install && pm2 reload ecosystem.config.js`). |

---

## Consideraciones (Considerations)

Todas las opciones de línea de comandos que se pasen al mismo tiempo que se utiliza la declaración de aplicación mediante JSON/JS serán ignoradas (se descartarán).

### CWD (Directorio de Trabajo Actual)

Tu declaración JSON no necesita residir junto al script de tu aplicación. Si deseas mantener el o los archivos JSON en una ubicación distinta a la de tu script (por ejemplo, en `/etc/pm2/conf.d/node-app.json`), necesitarás usar la propiedad `cwd`.

_(Nota: esto puede ser realmente útil para estructuras de directorios estilo Capistrano que utilizan enlaces simbólicos)._ Los archivos declarados dentro de la configuración pueden tener rutas relativas al directorio `cwd` especificado, o rutas absolutas.

### Opciones CLI/JSON (CLI/JSON options)

Todas las claves (keys) que se pueden usar en un archivo de configuración JSON tienen su equivalente en la línea de comandos, manteniéndose casi iguales. Por ejemplo:

- `exec_mode` -> `--execute-command`
- `max_restarts` -> `--max-restarts`
- `force` -> `--force`

### Uso de comillas para escapar (Using quotes to make an ESC)

Si pasas argumentos a través de la línea de comandos de esta manera:

```bash
$ pm2 start test.js --node-args "port=3001 sitename='first pm2 app'"
```

El argumento `nodeArgs` será analizado (parseado) correctamente como:

```javascript
["port=3001", "sitename=first pm2 app"];
```

Y **no** de forma incorrecta como:

```javascript
["port=3001", "sitename='first", "pm2", "app'"];
```

### Desactivar logs (Disabling logs)

Puedes pasar `/dev/null` a las propiedades `error_file` o `out_file` para deshabilitar el guardado de los logs.
_Nota: a partir de la versión PM2 2.4.0, utilizar `/dev/null` o la palabra `NULL` desactiva los logs de manera independiente a la plataforma (funciona en cualquier sistema operativo)._

### Sufijo de logs (Logs suffix)

Puedes deshabilitar los sufijos automáticos de ID que se añaden a los archivos de log (por ejemplo, `app-name-ID.log`) habilitando la opción `merge_logs: true`.

### Definición de entorno (Environment definition)

Necesitarás usar el flag `--env <nombre_del_entorno>` en la terminal para indicarle a PM2 que utilice un entorno específico definido dentro de tu archivo de procesos:

```json
{
  "apps": [
    {
      "name": "worker-app",
      "script": "./worker.js",
      "watch": true,
      "env": {
        "NODE_ENV": "development"
      },
      "env_production": {
        "NODE_ENV": "production"
      }
    },
    {
      "name": "api-app",
      "script": "./api.js",
      "instances": 4,
      "exec_mode": "cluster"
    }
  ]
}
```

En este ejemplo, si ejecutas `pm2 start ecosystem.json`, iniciará tu aplicación usando el entorno por defecto (en este caso, _development_).

Si posteriormente usas `pm2 start ecosystem.json --env production`, PM2 buscará el atributo `env_<nombre>` (donde el nombre aquí es _production_), por lo que iniciará tu aplicación inyectando la variable `NODE_ENV=production`.

---

## Valores especiales (Special ext_type)

### min_uptime

El valor de la propiedad `min_uptime` puede ser:

- **Número:** ej. `"min_uptime": 3000` significa 3000 milisegundos.
- **String:** Para hacerlo más corto y fácil de configurar, puedes usar las letras `h` (horas), `m` (minutos) y `s` (segundos).
  - Ej: `"min_uptime": "1h"` significa una hora.
  - `"min_uptime": "5m"` significa cinco minutos.
  - `"min_uptime": "10s"` significa diez segundos.
    _(PM2 transformará automáticamente estos valores en milisegundos)._

### max_memory_restart

El valor de la propiedad `max_memory_restart` puede ser:

- **Número:** ej. `"max_memory_restart": 1024` significa 1024 **bytes** (NO BITS).
- **String:** Para configurarlo fácilmente, puedes usar las letras `G` (Gigabytes), `M` (Megabytes) y `K` (Kilobytes).
  - Ej: `"max_memory_restart": "1G"` significa un gigabyte.
  - `"max_memory_restart": "5M"` significa cinco megabytes.
  - `"max_memory_restart": "10K"` significa diez kilobytes.
    _(PM2 transformará automáticamente estos valores a bytes)._

### Valores Opcionales

Para atributos como `exec_mode`, este puede tomar como valores posibles tanto `cluster` (o `cluster_mode`) como `fork` (o `fork_mode`).

---

## Cosas que debes saber (Things to know)

- Establecer `"instances": 0` significa que PM2 lanzará la cantidad máxima de procesos posibles basándose en el número de núcleos de CPU disponibles (en modo clúster).
- Las propiedades de tipo array como `args`, `node_args` y `ignore_watch` pueden pasarse estrictamente como un **Array** (ej: `"args": ["--toto=heya coco", "-d", "1"]`) o también como un simple **String** (ej: `"args": "--to='heya coco' -d 1"`).
