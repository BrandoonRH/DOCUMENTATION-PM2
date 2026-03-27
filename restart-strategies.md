# Estrategias de Reinicio

Cuando inicias una aplicación con PM2, las aplicaciones se reinician automáticamente al salir, cuando el event loop está vacío (Node.js) o cuando la aplicación falla. Pero también puedes configurar estrategias de reinicio adicionales como:

- Reiniciar la aplicación en un tiempo CRON especificado
- Reiniciar la aplicación cuando los archivos han cambiado
- Reiniciar cuando la aplicación alcanza un umbral de memoria
- Retrasar un inicio y reinicio automático
- Deshabilitar el reinicio automático (las apps siempre se reinician con PM2 al fallar o salir por defecto)
- Reiniciar la aplicación automáticamente en un tiempo de aumento exponencial específico

## Comportamiento de Reinicio por Defecto

**PM2 reinicia automáticamente tu aplicación en estos casos:**

- La aplicación se cierra o termina inesperadamente
- La aplicación crashea por un error no capturado
- El proceso se cierra por cualquier motivo (excepto cuando lo detienes manualmente)

Esta es una característica fundamental de PM2 que garantiza la alta disponibilidad de tu aplicación.

## Reinicio en Tiempo Cron

Puedes programar reinicios automáticos de tu aplicación en horarios específicos usando expresiones CRON.

### Vía CLI:

```bash
pm2 start app.js --cron-restart="0 0 * * *"

# O al reiniciar una aplicación
pm2 restart app --cron-restart="0 0 * * *"
```

### Vía Archivo de Configuración:

Usa el atributo `cron_restart`:

```javascript
module.exports = {
  apps: [
    {
      name: "Business News Watcher",
      script: "app.js",
      instances: 1,
      cron_restart: "0 0 * * *",
      env: {
        NODE_ENV: "development",
      },
      env_production: {
        NODE_ENV: "production",
      },
    },
  ],
};
```

### Deshabilitar Reinicio Cron:

```bash
pm2 restart app --cron-restart 0
```

### Ejemplos de Expresiones Cron:

```bash
# Reiniciar todos los días a medianoche
--cron-restart="0 0 * * *"

# Reiniciar cada hora
--cron-restart="0 * * * *"

# Reiniciar cada domingo a las 3 AM
--cron-restart="0 3 * * 0"

# Reiniciar cada 6 horas
--cron-restart="0 */6 * * *"

# Reiniciar de lunes a viernes a las 2 AM
--cron-restart="0 2 * * 1-5"
```

**Casos de uso:**

- Limpiar memoria fragmentada diariamente
- Reiniciar después de backups programados
- Refrescar conexiones de base de datos
- Aplicar cambios de configuración en horarios de bajo tráfico
- Prevenir memory leaks acumulativos

## Reinicio al Cambiar Archivos

PM2 puede reiniciar automáticamente tu aplicación cuando un archivo es modificado en el directorio actual o sus subdirectorios.

### Vía CLI:

```bash
pm2 start app.js --watch
```

**Nota importante:** Si una aplicación se inicia con la opción `--watch`, detener la aplicación NO evitará que se reinicie al cambiar archivos. Para deshabilitar totalmente la función watch, ejecuta:

```bash
pm2 stop app --watch
```

O alterna la opción watch al reiniciar la aplicación:

```bash
pm2 restart app --watch
```

### Vía Archivo de Configuración:

Usa el atributo `watch: true`:

```javascript
module.exports = {
  script: "app.js",
  watch: true,
};
```

### Configuración Avanzada de Watch:

Puedes especificar qué carpetas observar, ignorar carpetas y definir el intervalo de observación:

```javascript
module.exports = {
  script: "app.js",
  // Especificar qué carpetas observar
  watch: ["server", "client"],
  // Especificar retardo entre intervalos de observación
  watch_delay: 1000,
  // Especificar qué carpetas ignorar
  ignore_watch: ["node_modules", "client/img"],
};
```

**Explicación de opciones:**

- `watch: ["server", "client"]`: Solo observa las carpetas especificadas en lugar del directorio completo
- `watch_delay: 1000`: Espera 1000ms (1 segundo) antes de reiniciar después de detectar cambios. Útil para evitar múltiples reinicios cuando se guardan varios archivos
- `ignore_watch`: Array de carpetas o archivos a ignorar. Siempre deberías ignorar `node_modules`

**Casos de uso:**

- Desarrollo local (recarga automática al guardar código)
- Aplicaciones que cargan configuración desde archivos
- Ambientes de staging con hot-reload

**Advertencia:** NO uses `--watch` en producción. Puede causar reinicios inesperados y afectar el rendimiento.

## Estrategia de Reinicio Basada en Memoria

PM2 permite recargar (con auto fallback a restart si no está en modo cluster) una aplicación basándose en un límite de memoria. Ten en cuenta que el worker interno de PM2 (que verifica la memoria) se ejecuta cada 30 segundos, por lo que puede que tengas que esperar un poco antes de que tu proceso se reinicie automáticamente después de alcanzar el umbral de memoria.

### CLI:

```bash
pm2 start api.js --max-memory-restart 300M
```

### Vía Archivo de Configuración:

Usa el atributo `max_memory_restart`:

```javascript
module.exports = {
  script: "api.js",
  max_memory_restart: "300M",
};
```

**Nota:** Las unidades pueden ser K(ilobyte) (ej. `512K`), M(egabyte) (ej. `128M`), G(igabyte) (ej. `1G`).

### Ejemplos de Uso:

```bash
# 500 Megabytes
pm2 start app.js --max-memory-restart 500M

# 1 Gigabyte
pm2 start app.js --max-memory-restart 1G

# 100 Megabytes
pm2 start app.js --max-memory-restart 100M
```

**¿Por qué es útil?**

- **Previene memory leaks**: Si tu aplicación tiene fugas de memoria, se reiniciará antes de causar problemas
- **Mantiene rendimiento óptimo**: Evita que la aplicación consuma excesiva memoria
- **Protege el servidor**: Previene que una aplicación monopolice los recursos del sistema

**Mejores prácticas:**

- Establece el límite ligeramente por encima del uso normal de memoria de tu aplicación
- Monitorea con `pm2 monit` para determinar el umbral apropiado
- Si ves reinicios frecuentes, investiga memory leaks en tu código

## Retardo de Reinicio

Establece un retardo entre reinicios automáticos con la estrategia Restart Delay:

### CLI:

```bash
pm2 start app.js --restart-delay=3000
```

### Vía Archivo de Configuración:

Usa el atributo `restart_delay`:

```javascript
module.exports = {
  script: "app.js",
  restart_delay: 3000,
};
```

**El valor está en milisegundos**: `3000` = 3 segundos

**¿Cuándo usar restart delay?**

- Cuando la aplicación depende de servicios externos que pueden estar temporalmente no disponibles
- Para evitar el "restart loop" cuando hay problemas de conexión a base de datos
- Dar tiempo a servicios dependientes para inicializarse
- Reducir carga en el sistema durante reinicios múltiples

**Ejemplo práctico:**

```javascript
module.exports = {
  script: "api.js",
  restart_delay: 5000, // Espera 5 segundos entre reinicios
  max_restarts: 10, // Máximo 10 reinicios
  min_uptime: 10000, // La app debe estar arriba 10s para contar como inicio exitoso
};
```

## Sin Reinicio Automático

Esto es útil cuando deseamos ejecutar scripts de una sola vez y no queremos que el gestor de procesos reinicie nuestro script en caso de que haya completado su ejecución.

### CLI:

```bash
pm2 start app.js --no-autorestart
```

### Vía Archivo de Configuración:

Usa el atributo `autorestart`:

```javascript
module.exports = {
  script: "app.js",
  autorestart: false,
};
```

**Casos de uso:**

- Scripts de migración de base de datos
- Tareas de procesamiento batch que deben ejecutarse una sola vez
- Cronjobs que PM2 debe iniciar pero no reiniciar
- Scripts de importación/exportación de datos
- Procesos de backup

**Ejemplo:**

```javascript
module.exports = {
  apps: [
    {
      name: "data-migration",
      script: "./migrate.js",
      autorestart: false, // No reiniciar cuando termine
      cron_restart: "0 2 * * *", // Pero ejecutar cada día a las 2 AM
    },
  ],
};
```

## Omitir Reinicio Automático Para Códigos de Salida Específicos

A veces podrías querer que la aplicación se reinicie automáticamente en caso de falla (es decir, código de salida diferente de cero), mientras no quieres que el gestor de procesos la reinicie cuando se apaga correctamente (es decir, código de salida igual a 0).

En este caso, puedes usar PM2 con una opción `stop_exit_codes` configurada con los códigos de salida que deben omitir el reinicio automático:

### CLI:

```bash
pm2 start app.js --stop-exit-codes 0
```

### Vía Archivo de Configuración:

Usa el atributo `stop_exit_codes`:

```javascript
module.exports = [
  {
    script: "app.js",
    stop_exit_codes: [0],
  },
];
```

**Explicación de códigos de salida:**

- **0**: Salida exitosa (sin errores)
- **1**: Error general
- **2**: Uso incorrecto del shell
- **Otros**: Códigos personalizados definidos en tu aplicación

**Ejemplo avanzado:**

```javascript
module.exports = [
  {
    script: "worker.js",
    stop_exit_codes: [0, 130], // No reiniciar si sale con 0 (éxito) o 130 (Ctrl+C)
    autorestart: true, // Pero sí reiniciar para otros códigos
  },
];
```

**Caso de uso práctico:**

```javascript
// En tu aplicación worker.js
if (queueIsEmpty) {
  console.log("No hay más trabajos, saliendo limpiamente");
  process.exit(0); // PM2 NO reiniciará
}

if (criticalError) {
  console.error("Error crítico!");
  process.exit(1); // PM2 SÍ reiniciará
}
```

## Retardo de Reinicio con Backoff Exponencial

Un nuevo modo de reinicio ha sido implementado en PM2 Runtime, haciendo que tus aplicaciones se reinicien de manera más inteligente. En lugar de reiniciar tu aplicación como loco cuando ocurren excepciones (ej. la base de datos está caída), el _exponential backoff restart_ incrementará de manera incremental el tiempo entre reinicios, reduciendo la presión en tu BD o tu proveedor externo.

### CLI:

```bash
pm2 start app.js --exp-backoff-restart-delay=100
```

### Vía Archivo de Configuración:

Usa el atributo `exp_backoff_restart_delay`:

```javascript
module.exports = {
  script: "app.js",
  exp_backoff_restart_delay: 100,
};
```

**El valor inicial está en milisegundos**: `100` = 100ms de retardo inicial

### Cómo Funciona el Backoff Exponencial

Cuando una aplicación crashea inesperadamente y la opción `--exp-backoff-restart-delay` está activada, podrás ver un nuevo estado de aplicación **waiting restart** (esperando reinicio).

Al ejecutar `pm2 logs` también verás el retardo de reinicio siendo incrementado:

```
PM2      | App [throw:0] will restart in 100ms
PM2      | App [throw:0] exited with code [1] via signal [SIGINT]
PM2      | App [throw:0] will restart in 150ms
PM2      | App [throw:0] exited with code [1] via signal [SIGINT]
PM2      | App [throw:0] will restart in 225ms
```

Como puedes ver, el retardo de reinicio entre reinicios aumentará en una media móvil exponencial, hasta alcanzar el máximo de 15000ms (15 segundos) entre reinicios.

### Reseteo Automático del Retardo

Cuando la aplicación vuelva a un modo estable (uptime sin reinicios de más de 30 segundos), el retardo de reinicio se restablecerá automáticamente a 0ms.

**Cálculo del backoff:**

1. Primer reinicio: 100ms
2. Segundo reinicio: 150ms (100 × 1.5)
3. Tercer reinicio: 225ms (150 × 1.5)
4. Continúa hasta máximo 15000ms
5. Si la app está estable 30+ segundos → resetea a 100ms

**¿Por qué usar backoff exponencial?**

- **Reduce carga en servicios externos**: Si tu DB está caída, no la bombardeas con reconexiones
- **Previene "restart storms"**: Evita ciclos infinitos de reinicios rápidos
- **Da tiempo a recuperarse**: Permite que servicios externos se recuperen
- **Ahorra recursos**: Reduce uso de CPU y logs durante problemas

**Casos de uso ideales:**

- Aplicaciones que dependen de servicios externos (APIs, DBs)
- Microservicios con dependencias entre ellos
- Aplicaciones con conexiones a servicios que pueden tener downtime temporal
- Workers que procesan colas que pueden estar temporalmente no disponibles

## Resumen de Estrategias de Reinicio

| Estrategia              | Opción CLI                    | Archivo Config              | Caso de Uso             |
| ----------------------- | ----------------------------- | --------------------------- | ----------------------- |
| **Cron**                | `--cron-restart`              | `cron_restart`              | Reinicios programados   |
| **Watch**               | `--watch`                     | `watch`                     | Desarrollo/hot-reload   |
| **Memoria**             | `--max-memory-restart`        | `max_memory_restart`        | Prevenir memory leaks   |
| **Retardo**             | `--restart-delay`             | `restart_delay`             | Evitar restart loops    |
| **Sin auto-restart**    | `--no-autorestart`            | `autorestart: false`        | Scripts de una sola vez |
| **Exit codes**          | `--stop-exit-codes`           | `stop_exit_codes`           | Control granular        |
| **Backoff exponencial** | `--exp-backoff-restart-delay` | `exp_backoff_restart_delay` | Dependencias externas   |

## Mejores Prácticas

1. **Combina estrategias**: Puedes usar múltiples estrategias simultáneamente

   ```javascript
   module.exports = {
     script: "api.js",
     max_memory_restart: "500M",
     restart_delay: 3000,
     exp_backoff_restart_delay: 100,
   };
   ```

2. **Monitorea reinicios**: Usa `pm2 show <app>` para ver cuántas veces se ha reiniciado

3. **Ajusta según el ambiente**:
   - Desarrollo: usa `--watch`
   - Producción: usa `max_memory_restart` y `exp_backoff_restart_delay`

4. **Documenta tus estrategias**: Agrega comentarios en el ecosystem file explicando por qué elegiste cada estrategia

5. **Prueba antes de producción**: Verifica que las estrategias funcionan como esperas en staging

---

**Siguiente lectura recomendada:**

- [Gestión de Logs](/docs/usage/log-management/)
- [Archivos de Configuración](/docs/usage/application-declaration/)
- [Modo Cluster](/docs/usage/cluster-mode/)
