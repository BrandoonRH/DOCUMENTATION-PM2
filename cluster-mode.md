# Modo Clúster (Cluster Mode)

El Modo Clúster de PM2 permite que las aplicaciones Node.js en red (servidores `http(s)`, `tcp` o `udp`) se escalen horizontalmente para utilizar **todas las CPUs disponibles** en tu servidor o máquina local, y lo más importante: **sin tener que modificar ni una sola línea de tu código**.

Normalmente, Node.js se ejecuta en un solo hilo (single-thread), lo que significa que de forma predeterminada solo puede aprovechar un núcleo (core) del procesador a la vez, sin importar cuántos tenga tu servidor. El modo clúster resuelve esto multiplicando tu aplicación. Esto incrementa drásticamente el rendimiento, la concurrencia y la confiabilidad de tus aplicaciones dependiendo del número de CPUs disponibles.

**¿Cómo funciona internamente?**
Bajo el capó, PM2 utiliza el módulo nativo `cluster` de Node.js. PM2 actúa como el proceso "Maestro" (Master) y lanza tu aplicación como múltiples procesos "Hijo" (Workers). El maestro balancea la carga de red entrante distribuyéndola entre todos los hijos disponibles. Estos procesos hijos comparten automáticamente los mismos puertos del servidor de manera transparente (no dará el temido error `EADDRINUSE`).

<img src="https://i.imgur.com/kTAowsL.png" alt="Diagrama del Modo Clúster de PM2" />

---

## Uso (Usage)

Para habilitar el modo clúster desde la línea de comandos, simplemente pasa la opción `-i` (de _instances_ o instancias):

```bash
pm2 start app.js -i max
```

En este comando, la palabra `max` le indica a PM2 que detecte automáticamente el número de núcleos (CPUs) disponibles en la máquina y ejecute tantos procesos como sea posible.

### A través de un archivo de configuración (Ecosystem File)

Si usas un archivo `js`, `yaml` o `json` (muy recomendado para producción):

```javascript
module.exports = {
  apps: [
    {
      script: "api.js",
      instances: "max",
      exec_mode: "cluster",
    },
  ],
};
```

> **NOTA IMPORTANTE:** Es obligatorio establecer la propiedad `exec_mode` con el valor `"cluster"`. Si no lo haces, PM2 no sabrá que deseas balancear la carga entre las diferentes instancias y, por defecto, intentará lanzarlas en modo `"fork"` (lo que causaría errores si intentan escuchar en el mismo puerto).

Luego, para iniciar el proceso usando el archivo:

```bash
pm2 start ecosystem.config.js
```

### Opciones para la bandera `-i` (instances)

El valor de `-i` o la propiedad `instances` puede ser:

- **`0` o `max`**: Distribuye la aplicación a través de **todas** las CPUs disponibles.
- **`-1`**: Distribuye la aplicación a través de **todas las CPUs disponibles menos 1** (útil para dejar un núcleo libre para el sistema operativo u otros servicios como la base de datos).
- **`numero` (ej. `4`)**: Inicia exactamente el número de instancias indicadas (ej. 4 instancias), independientemente de la cantidad de núcleos que tenga la máquina.

---

## Recargar (Reload)

A diferencia del comando `restart`, el cual "mata" (kills) el proceso de golpe y lo vuelve a iniciar dejando la aplicación inactiva por unos segundos, la recarga o `reload` logra un **tiempo de inactividad de cero segundos (0-second-downtime)**.

**¿Qué hace exactamente Reload en modo Clúster?**
PM2 reinicia las instancias una por una de manera progresiva. Espera a que la nueva instancia esté lista y respondiendo antes de matar a la instancia antigua. Así, siempre hay procesos activos listos para seguir sirviendo las peticiones HTTP de los usuarios, sin perder conexiones.

Para recargar una aplicación:

```bash
pm2 reload <nombre_de_app>
```

O usando el archivo de configuración:

```bash
# Recargar todas las apps del archivo
pm2 reload ecosystem.config.js

# Recargar solo una app en específico del archivo
pm2 reload ecosystem.config.js --only api
```

Si el sistema de recarga no logra recargar tu aplicación de forma segura, PM2 esperará un tiempo de espera (timeout) y, si expira, utilizará un reinicio clásico (`restart`) como medida de emergencia.

---

## Apagado Elegante (Graceful Shutdown)

En un entorno de producción, simplemente terminar el proceso bruscamente no es ideal. Es posible que necesites esperar a que se procesen las consultas (queries) a la base de datos que ya estaban en curso, o cerrar ordenadamente todas las conexiones TCP antes de salir de la aplicación.

En el contexto del comando `pm2 reload`, si tu app no cierra bien, puede traducirse en una recarga muy larga o en una recarga que simplemente falla (cayendo en el reinicio de emergencia mencionado antes), lo que significa que tu aplicación dejará conexiones colgando.

Para implementar un "Apagado Elegante" (Graceful Shutdown) en tu aplicación, puedes interceptar la señal `SIGINT` (la cual es la primera señal que envía PM2 cuando intenta cerrar tu app) y ejecutar código para limpiar y terminar los procesos pendientes:

```javascript
// Interceptar la señal de apagado enviada por PM2
process.on("SIGINT", function () {
  console.log("Señal de apagado recibida. Cerrando conexiones...");

  // Ejemplo: Detener conexiones a base de datos u otras tareas asíncronas
  db.stop(function (err) {
    // process.exit(0) indica que la app se cerró exitosamente sin errores
    // process.exit(1) indica que hubo un error al cerrar
    process.exit(err ? 1 : 0);
  });
});
```

---

## Haz que tu aplicación sea Stateless (Statelessify your application)

**Este es el concepto más importante al usar el modo Clúster.**
Debes asegurarte de que tu aplicación sea _Stateless_ (Sin estado). Esto significa que **ningún dato local debe guardarse en la memoria del proceso (RAM) de Node.js.** **¿Por qué?**
Porque en el modo clúster tendrás, por ejemplo, 4 procesos separados corriendo. Si un usuario hace login en el Proceso 1 y guardas su sesión en la memoria de ese proceso, en su siguiente petición (click), el balanceador de carga de PM2 podría enviarlo al Proceso 3. Como el Proceso 3 no tiene esa sesión en memoria, la aplicación tratará al usuario como si estuviera desconectado.

**Ejemplos de datos con estado (Stateful) que no debes guardar en el proceso:**

- Sesiones de usuario (express-session en memoria).
- Conexiones de Websockets / Socket.io alojadas en la memoria local.
- Variables globales que guarden cachés dinámicos o datos temporales de los usuarios.

**La Solución:**
Utiliza un servicio externo como **Redis**, **Memcached**, o bases de datos como **MongoDB/PostgreSQL** para compartir y centralizar el "estado" y las sesiones entre todos tus procesos clústerizados.

Para escribir aplicaciones sin estado, eficientes y listas para producción, la documentación recomienda fuertemente estudiar el manifiesto de la aplicación de Doce Factores (_The Twelve-Factor App manifesto_).
