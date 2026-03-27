# Gestión de Logs en PM2 (Log Management)

Una vez que una aplicación se inicia mediante PM2, puedes consultar y administrar todos sus registros (logs) de manera sumamente sencilla.

Por defecto, los archivos de log que genera PM2 se almacenan en el directorio: `$HOME/.pm2/logs`.

## Vistas de Logs (Log Views)

Para visualizar en la terminal los logs de tu aplicación en tiempo real, puedes utilizar el comando `pm2 logs`.

**Opciones principales del comando:**

- `-l --log [ruta]`: Especifica la ruta de un archivo unificado para enviar allí tanto la salida estándar (`out`) como los errores (`err`).
- `-o --output <ruta>`: Especifica la ruta del archivo exclusivamente para la salida estándar (`stdout`).
- `-e --error <ruta>`: Especifica la ruta del archivo exclusivamente para los errores (`stderr`).
- `--time`: Añade a las líneas del log un prefijo con una marca de tiempo (timestamp) utilizando un formato estándar.
- `--log-date-format <formato>`: Añade un prefijo con una marca de tiempo utilizando un formato personalizado.
- `--merge-logs`: Cuando se ejecutan múltiples procesos bajo el mismo nombre de aplicación (por ejemplo en modo clúster), esta opción evita que los archivos de log se dividan por el ID de cada proceso, unificándolos.

### Uso General de la CLI para Logs

El comando base es:
`pm2 logs [opciones] [id | nombre_app | namespace]`
_(Si no se especifica nada, transmitirá por defecto los logs de todas las aplicaciones activas)._

**Opciones adicionales de formato y filtrado:**

- `--json`: Muestra la salida de los logs en formato JSON (muy útil para recolectar datos estructurados).
- `--format`: Muestra la salida de logs con un formato embellecido y estructurado.
- `--raw`: Salida en bruto, sin los metadatos o prefijos visuales propios de PM2.
- `--err`: Muestra únicamente la salida de errores.
- `--out`: Muestra únicamente la salida estándar.
- `--lines <n>`: Muestra las últimas `N` líneas de los logs, en lugar del valor por defecto que son las últimas 15 líneas.
- `--timestamp [formato]`: Agrega marcas de tiempo. El formato por defecto es `YYYY-MM-DD-HH:mm:ss`.
- `--nostream`: Imprime los logs actuales y termina el comando (no se queda en modo escucha continua).
- `--highlight [valor]`: Resalta un valor específico o palabra dentro del flujo de logs.
- `-h, --help`: Muestra información de ayuda sobre el uso del comando.

**Comandos importantes y ejemplos:**

```bash
# Mostrar los logs de todas las apps en tiempo real
pm2 logs

# Mostrar únicamente los logs de la aplicación llamada `api`
pm2 logs api

# Mostrar los nuevos logs entrantes en formato JSON
pm2 logs --json

# Mostrar las últimas 1000 líneas del archivo de log de la app `big-api`
pm2 logs big-api --lines 1000
```

También puedes inspeccionar los logs a través del panel interactivo (dashboard) de PM2 ejecutando:

```bash
pm2 monit
```

### Metadatos de Logs en formato JSON

Si utilizas el modo JSON, por cada línea que se registre en la aplicación, PM2 imprimirá los siguientes metadatos:

```json
{
  "message": "echo\n", // El mensaje real que se imprimió a través de `console.log`
  "timestamp": "2017-02-06T14:51:38.896Z", // La marca de tiempo del mensaje (se puede formatear)
  "type": "out", // El tipo de log. Puede ser `err` (error), `out` (salida normal) o `PM2` (logs internos de PM2)
  "process_id": 0, // El ID de proceso asignado y gestionado por PM2
  "app_name": "one-echo" // El nombre de la aplicación
}
```

---

## Rotación de Logs

El módulo oficial `pm2-logrotate` se encarga de rotar automáticamente los archivos de log y de mantener un histórico utilizando un espacio limitado en tu disco duro. Esto es crucial en producción para evitar que un log masivo llene todo el almacenamiento del servidor.

Para instalarlo en tu entorno global de PM2, ejecuta:

```bash
pm2 install pm2-logrotate
```

_(Nota: Una vez instalado, PM2 lo gestionará de forma automática)._

---

## Vaciado de logs (Flushing logs)

Si necesitas limpiar el historial para empezar a leer desde cero, puedes vaciar el contenido de los logs actuales que PM2 está gestionando. Esto no borra el archivo físico, solo vacía su contenido:

```bash
# Vaciar los logs de todas las aplicaciones activas
pm2 flush

# Vaciar los logs exclusivamente de una aplicación en particular usando su nombre o ID
pm2 flush <api>
```

---

## Opciones de log para la Aplicación (Application log options)

Cuando inicias una aplicación, puedes indicarle a PM2 exactamente cómo quieres gestionar los archivos de registro. Puedes hacerlo tanto en línea de comandos como a través de un archivo de configuración.

### Por CLI (Línea de Comandos)

Al ejecutar `pm2 start app.js [OPCIONES]`, puedes pasarle cualquiera de estos parámetros:

- `-l --log [ruta]`: Especificar archivo combinado.
- `-o --output <ruta>`: Especificar archivo de salida.
- `-e --error <ruta>`: Especificar archivo de error.
- `--time`: Agregar prefijo de tiempo estándar.
- `--log-date-format <formato>`: Agregar prefijo de tiempo con formato personalizado.
- `--merge-logs`: Evitar dividir los logs por ID de proceso si tienen el mismo nombre.

**Añadir prefijo automático de Fecha a través de CLI:**
Para facilitar la depuración, puedes indicarle a PM2 que agregue un prefijo temporal a cada línea de log utilizando la bandera `--time`:

```bash
# Al arrancar una aplicación
$ pm2 start app.js --time

# O al reiniciar una aplicación existente
$ pm2 restart app --time
```

### Mediante Archivo de Configuración (Ecosystem)

La forma más mantenible y común para entornos profesionales es pasar estas opciones a través de un archivo de configuración (usualmente `ecosystem.config.js`).

| Campo             |  Tipo   | Ejemplo                | Descripción                                                                                                                     |
| :---------------- | :-----: | :--------------------- | :------------------------------------------------------------------------------------------------------------------------------ |
| `error_file`      | string  | `/ruta/al/archivo.log` | Ruta del archivo de errores (por defecto: `$HOME/.pm2/logs/<app name>-error-<pid>.log`)                                         |
| `out_file`        | string  | `/ruta/al/archivo.log` | Ruta del archivo de salida normal (por defecto: `$HOME/.pm2/logs/<app name>-out-<pid>.log`)                                     |
| `log_file`        | string  | `/ruta/al/archivo.log` | Ruta de un archivo combinado para salida y errores (deshabilitado por defecto)                                                  |
| `pid_file`        | string  | `/ruta/al/archivo.pid` | Ruta del archivo PID (por defecto: `$HOME/.pm2/pids/<app name>-<pid>.pid`)                                                      |
| `merge_logs`      | boolean | `true`                 | Si es `true`, evita añadir como sufijo el ID del proceso al nombre del archivo de log.                                          |
| `log_date_format` | string  | `"YYYY-MM-DD HH:mm Z"` | Formato de fecha a usar en los logs (ver opciones de prefijo temporal).                                                         |
| `log_type`        | string  | `"json"`               | Especifica el estilo de salida. El valor `'json'` arrojará una estructura JSON. Por defecto, arroja texto sin procesar (`raw`). |

#### Deshabilitar el sufijo de logs (Modo Clúster)

_Esta característica aplica exclusivamente para aplicaciones Node.js ejecutadas en modo clúster._
Si deseas que todas las instancias clústerizadas de una misma aplicación escriban sus registros en un **único archivo de log compartido**, debes utilizar la opción `--merge-logs` en la CLI o establecer `merge_logs: true` dentro del archivo de configuración.

#### Desactivar la escritura de logs a disco (Uso de `/dev/null`)

Para apagar la escritura de logs en disco por completo, puedes configurar la ruta `out_file` y `error_file` dirigidas a `/dev/null`. (Acepta `/dev/null` o el string `NULL` de manera independiente al sistema operativo, ya que internamente están programados de forma rígida en PM2).

```javascript
module.exports = {
  apps: [
    {
      name: "Business News Watcher",
      script: "app.js",
      instances: 1,
      out_file: "/dev/null", // Apaga la escritura en disco de la salida estándar
      error_file: "/dev/null", // Apaga la escritura en disco de los errores
      cron_restart: "0 0 * * *",
      // [...]
    },
  ],
};
```

---

## Configurar el Logrotate nativo del sistema

Si en lugar del módulo de PM2 prefieres delegar esta tarea a la utilidad estándar de rotación de logs del sistema operativo (`logrotate` en Linux), PM2 te permite auto-generar una configuración básica para ello.

Ejecuta el siguiente comando (necesitas privilegios sudo):

```bash
sudo pm2 logrotate -u <nombre_de_usuario>
```

Esto generará automáticamente un archivo de configuración en la ruta `/etc/logrotate.d/pm2-<nombre_de_usuario>` con un contenido similar a este:

```text
/home/usuario/.pm2/pm2.log /home/usuario/.pm2/logs/*.log {
        rotate 12
        weekly
        missingok
        notifempty
        compress
        delaycompress
        create 0640 usuario usuario
}
```

**Explicación de esta configuración nativa:**

- `rotate 12`: Mantendrá en el servidor las últimas 12 rotaciones de logs antes de empezar a borrar las más viejas.
- `weekly`: La rotación de archivos ocurrirá una vez por semana.
- `missingok`: Si en el momento de la rotación no existe el archivo de log, omitirá el proceso sin generar errores en el sistema.
- `notifempty`: Evitará rotar o crear copias de archivos de log que estén completamente vacíos.
- `compress` y `delaycompress`: Comprime los archivos viejos para ahorrar espacio en el servidor (normalmente en formato `.gz`), pero retrasa la compresión un ciclo para evitar interrumpir a PM2 en caso de que aún haya procesos cerrando sus punteros de escritura sobre el archivo.
