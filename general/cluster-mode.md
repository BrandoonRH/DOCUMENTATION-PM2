# Modo Clúster en PM2 (Cluster Mode)

El modo clúster permite que las aplicaciones Node.js conectadas en red (servidores `http(s)`, `tcp` o `udp`) se escalen automáticamente a través de todos los núcleos (CPUs) disponibles en tu servidor, **sin necesidad de modificar tu código**.

Esto aumenta enormemente el rendimiento y la confiabilidad de tus aplicaciones, dependiendo de la cantidad de CPUs que tengas disponibles.

> 💡 **Analogía para entender el Modo Clúster:**
> Imagina que tu servidor Node.js es la cocina de un restaurante. Por defecto, Node.js es _single-thread_ (un solo hilo), lo que equivale a tener **un solo chef** trabajando en la cocina. No importa si la cocina tiene 8 estufas (8 núcleos de CPU); el chef solo puede cocinar un plato a la vez.
> Al activar el **Modo Clúster**, PM2 "clona" a ese chef. Si tienes 8 estufas, PM2 pone a 8 chefs a trabajar al mismo tiempo. Todos atienden la misma ventanilla de pedidos (el mismo Puerto HTTP) y se reparten el trabajo, multiplicando la capacidad de respuesta de tu servidor.

---

## ¿Por qué necesitamos el Modo Clúster?

Node.js, por diseño, es **single-threaded**: corre en un único hilo de ejecución usando un event loop. Esto es excelente para operaciones I/O asíncronas (leer archivos, consultar bases de datos, llamadas a APIs), pero tiene una limitación importante: **un proceso Node.js solo puede usar un núcleo de CPU a la vez**.

En un servidor moderno con 4, 8 o 16 núcleos, ejecutar tu app como proceso único significa que estás desaprovechando entre el 75% y el 93% de la capacidad de cómputo disponible.

El Modo Clúster resuelve exactamente esto.

---

## ¿Cómo funciona internamente?

Bajo el capó, PM2 utiliza el módulo nativo [`cluster`](https://nodejs.org/api/cluster.html) de Node.js. El mecanismo funciona así:

1. **Proceso maestro (master):** PM2 actúa como proceso maestro. No ejecuta tu aplicación directamente; su trabajo es _orquestar_ y _balancear la carga_.
2. **Procesos hijo (workers):** PM2 hace `fork` (clona) tu aplicación tantas veces como núcleos hayas configurado. Cada clon es un proceso independiente con su propia memoria, pero todos corren el mismo código de tu `app.js`.
3. **Puerto compartido sin conflictos:** Normalmente, si intentas levantar dos procesos en el mismo puerto obtienes el error `EADDRINUSE`. El módulo `cluster` de Node.js soluciona esto: el proceso maestro es quien realmente "escucha" en el puerto, y luego distribuye las conexiones entrantes a los workers. Por eso todos los workers pueden "compartir" el puerto sin pisarse.
4. **Balanceo de carga round-robin:** Por defecto (en Linux y macOS), el proceso maestro usa una política **round-robin**: distribuye cada nueva conexión al siguiente worker disponible, de forma rotativa y equitativa.

```
                  ┌─────────────────────────────┐
  Petición ──────▶│     PM2 Master Process      │
                  │    (Balanceador de Carga)    │
                  └────────────┬────────────────┘
                               │
             ┌─────────────────┼─────────────────┐
             ▼                 ▼                 ▼
        ┌─────────┐       ┌─────────┐       ┌─────────┐
        │Worker 1 │       │Worker 2 │       │Worker N │
        │(app.js) │       │(app.js) │       │(app.js) │
        └─────────┘       └─────────┘       └─────────┘
          CPU Core 1        CPU Core 2        CPU Core N
```

> Para más detalles sobre el funcionamiento interno, consulta la [documentación oficial del módulo `cluster` de Node.js](https://nodejs.org/api/cluster.html#cluster_how_it_works).

---

![Diagrama Cluster Mode PM2](https://i.imgur.com/kTAowsL.png)

---

## Uso (Usage)

Para habilitar el modo clúster desde la línea de comandos, simplemente pasa la opción `-i` (instancias):

```bash
pm2 start app.js -i max
```

El valor `max` significa que PM2 detectará automáticamente el número de CPUs disponibles en tu servidor y ejecutará la mayor cantidad de procesos posibles.

### A través de un archivo de configuración (Ecosystem File)

También puedes configurarlo mediante un archivo `.js`, `.yaml` o `.json`. Esta es la forma recomendada para entornos de producción, ya que centraliza toda la configuración de tu app:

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

> ⚠️ **NOTA IMPORTANTE:** Necesitas establecer `exec_mode` en `"cluster"` para que PM2 sepa que deseas balancear la carga entre cada instancia. Por defecto, PM2 usa el modo **"fork"**, que simplemente lanza múltiples procesos independientes _sin_ balanceo de carga ni puerto compartido entre ellos. Son dos modos distintos:
>
> | Característica            | `fork` (default) | `cluster`           |
> | ------------------------- | ---------------- | ------------------- |
> | Puerto compartido         | ❌ No            | ✅ Sí               |
> | Balanceo de carga         | ❌ No            | ✅ Sí (round-robin) |
> | Múltiples instancias      | ✅ Sí            | ✅ Sí               |
> | Requiere modificar código | ❌ No            | ❌ No               |

Luego, para iniciar tu archivo de procesos:

```bash
pm2 start ecosystem.config.js
```

### Opciones de instancias (`-i` o `instances`)

Puedes ajustar cuántos "chefs" quieres en tu cocina usando diferentes valores:

- **`0` o `max`**: Distribuye la aplicación a través de **todas** las CPUs disponibles.
- **`-1`**: Distribuye la aplicación a través de **todas las CPUs menos 1**. Útil para reservar un núcleo para otros procesos del sistema: la base de datos local, el sistema operativo, un agente de monitoreo, etc. Evita que tu app sature el servidor al 100%.
- **`número` (ej. `4`)**: Ejecuta exactamente ese número de procesos, independientemente de cuántos núcleos tenga el servidor. Útil cuando quieres un control explícito, por ejemplo en servidores compartidos.

---

## Recargar (Reload)

A diferencia del comando `restart`, el cual "mata" y reinicia todos los procesos de golpe (causando que el servidor se caiga temporalmente), el comando `reload` logra una recarga con **0 segundos de tiempo de inactividad (Zero-Downtime)**.

### ¿Cómo funciona el Reload internamente?

El proceso de recarga es secuencial e inteligente:

1. PM2 le envía la señal `SIGINT` al **Worker 1**, indicándole que se prepare para cerrar.
2. El Worker 1 termina de procesar sus peticiones activas y se apaga limpiamente.
3. PM2 lanza un **nuevo Worker 1** con el código actualizado y espera a que esté listo (en estado `online`).
4. Recién cuando el nuevo worker está operativo, PM2 repite el proceso con el **Worker 2**, luego el 3, y así sucesivamente.

En ningún momento el servicio queda sin workers activos para responder peticiones. Esto es lo que garantiza el cero tiempo de inactividad.

> 💡 **Analogía de Reload vs Restart:**
>
> - **Restart:** Es como cerrar el restaurante, actualizar el menú y volver a abrir. Los clientes que llegan en ese lapso encuentran cerrado.
> - **Reload:** Es como una carrera de relevos. PM2 reemplaza a un chef por uno nuevo, espera a que esté listo para cocinar, y luego reemplaza al siguiente. La cocina nunca deja de sacar platos.

Para recargar una aplicación:

```bash
pm2 reload <nombre_de_la_app>
```

O apuntando al archivo de procesos:

```bash
pm2 reload ecosystem.config.js
pm2 reload ecosystem.config.js --only api
```

> _Nota: Si el sistema no logra recargar tu aplicación de forma segura por algún bloqueo, PM2 esperará un tiempo límite (timeout) y, como plan de contingencia, hará un `restart` clásico._

---

## Apagado Elegante (Graceful Shutdown)

En un entorno de producción, es posible que necesites esperar a que se procesen las consultas (queries) pendientes en la base de datos o cerrar todas las conexiones TCP abiertas antes de que la aplicación se apague por completo.

En el contexto de un `pm2 reload`, si tu app no sabe cómo cerrarse bien, puede provocar una recarga larguísima o fallida.

### El flujo de señales de PM2

Cuando PM2 necesita apagar un proceso (durante un `reload`, `stop` o `delete`), envía las señales en este orden:

1. **`SIGINT`** → PM2 le avisa al proceso: _"es hora de cerrar, termina lo que estés haciendo"_. Aquí es donde tu código debe ejecutar la limpieza.
2. Si el proceso no termina antes del **timeout** (1600ms por defecto), PM2 envía **`SIGKILL`** → cierre forzado e inmediato, sin posibilidad de limpieza.

Por eso es crítico atrapar `SIGINT` y completar tu limpieza dentro del tiempo límite.

Para lograr un "Apagado Elegante", debes atrapar la señal `SIGINT` y ejecutar allí tus rutinas de limpieza:

```javascript
// Atrapamos la señal de apagado de PM2
process.on("SIGINT", function () {
  console.log("Señal SIGINT recibida. Preparando para cerrar...");

  // Aquí va tu lógica de limpieza, por ejemplo:
  // - Cerrar conexiones a la base de datos
  // - Dejar de aceptar nuevas peticiones HTTP
  // - Vaciar colas de mensajes pendientes
  // - Cerrar conexiones WebSocket activas

  db.stop(function (err) {
    // Si hay error salimos con código 1 (falla), si todo está bien con 0 (éxito)
    process.exit(err ? 1 : 0);
  });
});
```

Con Express, un patrón común es combinar esto con `server.close()` para dejar de aceptar nuevas conexiones antes de cerrar:

```javascript
const server = app.listen(3000);

process.on("SIGINT", () => {
  // 1. Deja de aceptar nuevas conexiones
  server.close(() => {
    // 2. Cierra la base de datos
    db.stop(() => {
      // 3. Ahora sí, cierra el proceso
      process.exit(0);
    });
  });
});
```

> 💡 **Analogía del Apagado Elegante:**
> Es como el cierre de un supermercado. Cuando da la hora de cerrar (`SIGINT`), no apagas las luces y echas a los clientes que están en la caja pagando (eso corrompería datos). En su lugar, cierras la puerta principal para que no entren clientes nuevos, dejas que los que ya están adentro terminen de pagar, y solo entonces, apagas el sistema (`process.exit`).

---

## Haz que tu aplicación sea Stateless (Statelessify your application)

Asegúrate de que tu aplicación no tenga estado (_stateless_). Esto significa que **no debes almacenar datos locales en la memoria del proceso**.

Si guardas cosas como sesiones de usuario, conexiones WebSocket o cachés en la memoria RAM del proceso (usando variables globales de Node.js), tendrás problemas severos en modo clúster.

> 💡 **El problema del estado en el Clúster:**
> Imagina que el Usuario A hace login y la petición cae en el **Proceso 1**. El Proceso 1 guarda en su memoria: _"El Usuario A está logueado"_.
> Cuando el Usuario A hace clic en otra página, el balanceador de carga de PM2 podría mandar esa petición al **Proceso 3**. Como el Proceso 3 tiene su propia memoria aislada, no sabe quién es el Usuario A, obligándolo a iniciar sesión de nuevo.

### Tipos de estado que debes externalizar

| Tipo de estado      | ❌ Evitar                             | ✅ Usar en su lugar               |
| ------------------- | ------------------------------------- | --------------------------------- |
| Sesiones de usuario | `express-session` en memoria          | Redis + `connect-redis`           |
| Caché de datos      | Variables globales (`let cache = {}`) | Redis, Memcached                  |
| Sockets/WebSockets  | Estado local por proceso              | Redis Pub/Sub + `socket.io-redis` |
| Colas de trabajo    | Arrays en memoria                     | Bull, BullMQ (basados en Redis)   |

**La solución:** utiliza servicios externos como **Redis**, **Memcached** o bases de datos como **MongoDB/PostgreSQL** para compartir los estados y las sesiones entre todos tus procesos. De esta forma, sin importar qué proceso atienda al usuario, todos consultan la misma "memoria compartida" (Redis).

```
  Worker 1 ──┐
  Worker 2 ──┼──▶  Redis / Base de datos  ◀── "Fuente de verdad compartida"
  Worker 3 ──┘
```

Para aprender más sobre cómo escribir aplicaciones eficientes, sin estado y listas para producción, se recomienda leer el manifiesto **"The Twelve-Factor App"**:

[Ir a The Twelve Factor Application manifesto](https://12factor.net/)
