# Guía de Inicio Rápido - PM2

PM2 es un gestor de procesos daemon que te ayudará a administrar y mantener tu aplicación en línea. Comenzar con PM2 es sencillo, se ofrece como una CLI simple e intuitiva, instalable vía NPM.

## Instalación

La versión más reciente de PM2 se puede instalar con NPM o Yarn:

```bash
npm install pm2@latest -g
# o
yarn global add pm2
```

> **Nota**: Para instalar Node.js y NPM puedes usar [NVM](https://yoember.com/nodejs/the-best-way-to-install-node-js/)

El flag `-g` (global) permite que PM2 esté disponible desde cualquier ubicación en tu sistema.

## Iniciar una Aplicación

### Comando Básico

La forma más simple de iniciar, daemonizar y monitorear tu aplicación es usando esta línea de comando:

```bash
pm2 start app.js
```

### Iniciar Otros Tipos de Aplicaciones

PM2 no solo funciona con aplicaciones Node.js, también puedes ejecutar fácilmente:

```bash
# Scripts de Bash
pm2 start bashscript.sh

# Aplicaciones Python (con observación de cambios)
pm2 start python-app.py --watch

# Archivos binarios (pasando argumentos)
pm2 start binary-file -- --port 1520
```

### Opciones de la CLI

Aquí están las opciones que puedes pasar al comando `pm2 start`:

```bash
# Especificar un nombre para la aplicación
--name <app_name>

# Observar y reiniciar la app cuando cambien los archivos
--watch

# Establecer umbral de memoria para recarga de la app
--max-memory-restart <200MB>

# Especificar archivo de registro
--log <log_path>

# Pasar argumentos extra al script
-- arg1 arg2 arg3

# Retardo entre reinicios automáticos
--restart-delay <delay in ms>

# Prefijo de logs con marca de tiempo
--time

# No reiniciar automáticamente la app
--no-autorestart

# Especificar cron para reinicio forzado
--cron <cron_pattern>

# Adjuntar al log de la aplicación (sin daemon)
--no-daemon
```

**Explicación de opciones clave:**

- `--name`: Dale un nombre descriptivo a tu aplicación en lugar de usar el nombre del archivo
- `--watch`: Útil en desarrollo, PM2 reiniciará la app cada vez que detecte cambios en los archivos
- `--max-memory-restart`: Previene fugas de memoria reiniciando la app si excede el límite especificado
- `--log`: Redirige todos los logs a un archivo específico
- `--restart-delay`: Evita reinicios rápidos sucesivos, útil cuando hay errores de conexión temporal
- `--cron`: Programa reinicios regulares (ej: `"0 0 * * *"` para reiniciar a medianoche)
- `--no-daemon`: Ejecuta en modo foreground, útil para debugging

## Gestión de Procesos

Gestionar el estado de las aplicaciones es simple. Aquí están los comandos principales:

```bash
# Reiniciar una aplicación
pm2 restart app_name

# Recargar una aplicación (0 segundos de downtime)
pm2 reload app_name

# Detener una aplicación
pm2 stop app_name

# Eliminar una aplicación de PM2
pm2 delete app_name
```

**Diferencia entre `restart` y `reload`:**

- `restart`: Detiene el proceso y lo inicia de nuevo (puede haber un breve downtime)
- `reload`: Reinicia la aplicación sin downtime, especialmente útil en modo cluster

**En lugar de `app_name` puedes usar:**

- `all` - para actuar en todos los procesos
- `id` - para actuar en un ID de proceso específico (ej: `pm2 restart 0`)

**Ejemplos:**

```bash
pm2 restart all        # Reinicia todas las aplicaciones
pm2 stop 0             # Detiene la aplicación con ID 0
pm2 delete worker      # Elimina la aplicación llamada "worker"
```

## Verificar Estado, Logs y Métricas

Una vez que hayas iniciado tu aplicación, puedes verificar su estado, logs, métricas e incluso obtener un dashboard en línea con [pm2.io](https://pm2.io).

### Listar Aplicaciones Gestionadas

Lista el estado de todas las aplicaciones gestionadas por PM2:

```bash
pm2 list
# o también
pm2 ls
pm2 status
```

![Lista de procesos PM2](https://i.imgur.com/LmRD3FN.png)

**La tabla muestra:**

- **ID**: Identificador único del proceso
- **Name**: Nombre de la aplicación
- **Mode**: Modo de ejecución (fork/cluster)
- **Status**: Estado actual (online/stopped/errored/stopping)
- **Restart**: Número de veces que se ha reiniciado
- **Uptime**: Tiempo que lleva ejecutándose
- **CPU**: Porcentaje de uso de CPU
- **Memory**: Memoria RAM utilizada

### Visualizar Logs

Para mostrar logs en tiempo real:

```bash
pm2 logs
```

Para ver logs antiguos (últimas 200 líneas):

```bash
pm2 logs --lines 200
```

**Opciones útiles de logs:**

```bash
pm2 logs app_name           # Logs de una aplicación específica
pm2 logs --err              # Solo errores
pm2 logs --out              # Solo salida estándar
pm2 logs --raw              # Logs sin formato
pm2 flush                   # Vaciar todos los archivos de log
pm2 reloadLogs              # Recargar todos los logs
```

### Dashboard Basado en Terminal

Aquí está un dashboard en tiempo real que se integra directamente en tu terminal:

```bash
pm2 monit
```

![Dashboard de monitoreo PM2](https://i.imgur.com/xo0LDb7.png)

Este comando abre una interfaz interactiva que muestra:

- Lista de procesos con su estado
- Gráficos de CPU y memoria en tiempo real
- Logs en streaming
- Información detallada del sistema

### pm2.io: Interfaz Web de Monitoreo y Diagnóstico

Dashboard web multiplataforma con sistema de diagnóstico:

```bash
pm2 plus
```

![Dashboard web PM2.io](https://i.imgur.com/sigMHli.png)

**Características de PM2 Plus:**

- Monitoreo de múltiples servidores desde un solo panel
- Alertas y notificaciones
- Análisis de rendimiento
- Registro de excepciones
- Métricas personalizadas

## Modo Cluster

Para aplicaciones Node.js, PM2 incluye un **balanceador de carga automático** que distribuirá todas las conexiones HTTP[s]/Websocket/TCP/UDP entre cada proceso generado.

Para iniciar una aplicación en modo Cluster:

```bash
pm2 start app.js -i max
```

**Opciones del modo cluster:**

```bash
pm2 start app.js -i 0          # Inicia el máximo de procesos según CPUs disponibles
pm2 start app.js -i max        # Igual que arriba (deprecado)
pm2 start app.js -i 4          # Inicia exactamente 4 instancias
pm2 scale app +3               # Agrega 3 workers a 'app'
pm2 scale app 2                # Ajusta 'app' a 2 workers totales
```

**¿Qué hace el modo cluster?**

- Aprovecha todos los núcleos de CPU disponibles
- Distribuye la carga automáticamente
- Aumenta el rendimiento y la capacidad de procesamiento
- Proporciona alta disponibilidad (si un proceso falla, los otros continúan)

Lee más sobre el modo cluster [aquí](/docs/usage/cluster-mode/).

## Archivo Ecosystem (Configuración)

También puedes crear un archivo de configuración, llamado **Ecosystem File**, para gestionar múltiples aplicaciones.

### Generar un Ecosystem File

```bash
pm2 ecosystem
```

Esto generará un archivo `ecosystem.config.js`:

```javascript
module.exports = {
  apps : [{
    name: "app",
    script: "./app.js",
    env: {
      NODE_ENV: "development",
    },
    env_production: {
      NODE_ENV: "production",
    }
  }, {
     name: 'worker',
     script: 'worker.js'
  }]
}
```

### Iniciar con el Ecosystem File

```bash
pm2 start ecosystem.config.js
```

**Ventajas del Ecosystem File:**

- Configuración centralizada de múltiples aplicaciones
- Diferentes entornos (desarrollo, producción, staging)
- Variables de entorno organizadas
- Opciones avanzadas en un solo lugar
- Versionable con git
- Reproducible en diferentes servidores

Lee más sobre declaración de aplicaciones [aquí](/docs/usage/application-declaration/).

## Configurar Script de Inicio

Reiniciar PM2 con los procesos que gestionas al arranque/reinicio del servidor es **crítico**. Para resolver esto, simplemente ejecuta este comando para generar un script de inicio activo:

```bash
pm2 startup
```

**¿Qué hace este comando?**

- Detecta tu sistema operativo y gestor de servicios (systemd, launchd, etc.)
- Genera un script de inicio apropiado
- Te muestra el comando que debes ejecutar con sudo
- Configura PM2 para iniciarse automáticamente con el sistema

### Guardar la Lista de Procesos

Para congelar una lista de procesos para respawn automático:

```bash
pm2 save
```

Este comando guarda el estado actual de todos tus procesos PM2 para que se restauren automáticamente después de un reinicio del sistema.

**Flujo completo:**

```bash
pm2 start app.js
pm2 startup          # Genera el script de inicio
sudo env PATH=$PATH:/usr/bin pm2 startup systemd -u user --hp /home/user
pm2 save             # Guarda la lista de procesos
```

Lee más sobre el generador de scripts de inicio [aquí](/docs/usage/startup/).

## Reiniciar Aplicación al Detectar Cambios

Es muy fácil con la opción `--watch`:

```bash
cd /path/to/my/app
pm2 start env.js --watch --ignore-watch="node_modules"
```

**¿Qué hace esto?**

- Observa cambios en archivos del directorio actual y todas las subcarpetas
- Reinicia automáticamente la app cuando detecta cambios
- Ignora cambios en la carpeta `node_modules`

**Opciones adicionales de watch:**

```bash
--watch                              # Activar observación
--ignore-watch="folder1 folder2"     # Ignorar carpetas específicas
--watch-delay <ms>                   # Retardo antes de reiniciar
```

Luego puedes usar `pm2 logs` para verificar los logs de la aplicación reiniciada.

## Actualizar PM2

Lo hemos hecho simple, no hay cambios incompatibles entre versiones y el procedimiento es directo:

```bash
npm install pm2@latest -g
```

Luego actualiza el PM2 en memoria:

```bash
pm2 update
```

**Importante**: Siempre usa `pm2 update` después de actualizar el paquete npm. Esto asegura que el daemon de PM2 y todas las aplicaciones gestionadas se actualicen correctamente.

## Hoja de Referencia Rápida (CheatSheet)

Aquí hay algunos comandos que vale la pena conocer:

### Iniciar Aplicaciones

```bash
# Modo Fork (una sola instancia)
pm2 start app.js --name my-api

# Modo Cluster
pm2 start app.js -i 0        # Máximo de procesos según CPUs disponibles
pm2 start app.js -i max      # Igual que arriba (deprecado)
pm2 scale app +3             # Escala 'app' aumentando 3 workers
pm2 scale app 2              # Escala 'app' a 2 workers totales
```

### Listar y Describir

```bash
pm2 list               # Muestra estado de todos los procesos
pm2 jlist              # Lista de procesos en JSON raw
pm2 prettylist         # Lista de procesos en JSON embellecido

pm2 describe 0         # Muestra toda la información de un proceso específico

pm2 monit              # Monitorea todos los procesos
```

### Gestión de Logs

```bash
pm2 logs [--raw]       # Muestra logs de todos los procesos en streaming
pm2 flush              # Vacía todos los archivos de log
pm2 reloadLogs         # Recarga todos los logs
```

### Acciones sobre Procesos

```bash
pm2 stop all           # Detiene todos los procesos
pm2 restart all        # Reinicia todos los procesos

pm2 reload all         # Recarga con 0 segundos de downtime (para apps de red)

pm2 stop 0             # Detiene proceso con ID específico
pm2 restart 0          # Reinicia proceso con ID específico

pm2 delete 0           # Elimina proceso de la lista de PM2
pm2 delete all         # Elimina todos los procesos de la lista de PM2
```

### Misceláneos

```bash
pm2 reset <process>    # Reinicia meta datos (tiempo de reinicio...)
pm2 updatePM2          # Actualiza PM2 en memoria
pm2 ping               # Asegura que el daemon PM2 se ha iniciado
pm2 sendSignal SIGUSR2 my-app # Envía señal del sistema al script
pm2 start app.js --no-daemon
pm2 start app.js --no-vizion
pm2 start app.js --no-autorestart
```

## ¿Qué Sigue?

Ahora que conoces los conceptos básicos, aquí están los siguientes pasos recomendados:

1. **Aprende a declarar el comportamiento de tus aplicaciones**: Usa [archivos de configuración JSON](http://pm2.keymetrics.io/docs/usage/application-declaration/) para opciones avanzadas

2. **Implementa paradas y reinicios limpios**: Aprende cómo hacer [stop y restart limpios](http://pm2.keymetrics.io/docs/usage/signals-clean-restart/) para aumentar la confiabilidad

3. **Despliega aplicaciones en producción**: Descubre cómo [desplegar y actualizar aplicaciones de producción fácilmente](http://pm2.keymetrics.io/docs/usage/deployment/)

4. **Monitorea tus aplicaciones**: Monitorea tus aplicaciones de producción con [PM2.io](https://app.pm2.io/)

---

**Recursos Adicionales:**

- [Documentación completa](https://pm2.keymetrics.io/docs/usage/pm2-doc-single-page/)
- [Repositorio en GitHub](https://github.com/Unitech/pm2)
- [Integraciones con Cloud Providers](https://pm2.keymetrics.io/docs/usage/use-pm2-with-cloud-providers/)
