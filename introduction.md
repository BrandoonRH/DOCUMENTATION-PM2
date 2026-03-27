# Gestión de Procesos

Con PM2 puedes fácilmente iniciar/reiniciar/recargar/detener/listar aplicaciones en segundo plano.

## Gestión de Estados de Aplicaciones

PM2 proporciona un conjunto completo de comandos para controlar el ciclo de vida de tus aplicaciones.

### Start (Iniciar)

Para iniciar una aplicación:

```bash
pm2 start api.js
```

![Inicio de aplicación con PM2](https://user-images.githubusercontent.com/757747/123512784-b0341900-d689-11eb-93d4-69510ee2be27.png)

**¿Qué sucede al ejecutar este comando?**

- PM2 inicia la aplicación en segundo plano
- Se le asigna un ID de proceso único
- PM2 monitoreará la aplicación y la reiniciará automáticamente si falla
- La aplicación seguirá ejecutándose incluso si cierras la terminal

#### Iniciar Diferentes Tipos de Aplicaciones

También puedes iniciar cualquier tipo de aplicación como comandos bash, scripts o binarios:

```bash
# Iniciar un comando npm
pm2 start "npm run start"

# Ejecutar comandos bash
pm2 start "ls -la"

# Ejecutar scripts Python
pm2 start app.py
```

**Casos de uso:**

- `pm2 start "npm run start"`: Útil cuando tu aplicación se inicia con un script npm
- `pm2 start "ls -la"`: Ejecutar comandos del sistema (aunque poco común en producción)
- `pm2 start app.py`: Gestionar aplicaciones Python, Ruby, u otros lenguajes

#### Iniciar y Mostrar el Stream de Logs

Para iniciar una aplicación y revisar el stream de logs, usa la opción `--attach`:

```bash
pm2 start api.js --attach
```

**Características de --attach:**

- Muestra los logs en tiempo real inmediatamente
- Útil para debugging durante el inicio
- Al salir con Ctrl-C, la aplicación seguirá ejecutándose en segundo plano
- Equivalente a ejecutar `pm2 start api.js` seguido de `pm2 logs api`

#### Pasar Argumentos

Todas las opciones pasadas después de `--` serán pasadas como argumentos a la aplicación:

```bash
pm2 start api.js -- arg1 arg2
```

**Ejemplo práctico:**

```bash
# Pasar puerto y modo como argumentos
pm2 start server.js -- --port 3000 --mode production

# Dentro de server.js estos argumentos estarán disponibles en process.argv
```

#### Archivo de Configuración

Cuando gestionas múltiples aplicaciones al mismo tiempo o necesitas especificar múltiples opciones, puedes usar un archivo de configuración.

Ejemplo con este archivo `ecosystem.config.js`:

```javascript
module.exports = {
  apps : [{
    name   : "limit worker",
    script : "./worker.js",
    args   : "limit"
  },{
    name   : "rotate worker",
    script : "./worker.js",
    args   : "rotate"
  }]
}
```

Luego para iniciar ambas aplicaciones:

```bash
pm2 start ecosystem.config.js
```

**Ventajas del archivo de configuración:**

- Gestiona múltiples aplicaciones desde un solo archivo
- Configuración versionable y replicable
- Opciones avanzadas centralizadas
- Diferentes configuraciones para diferentes entornos
- Fácil compartir configuración entre equipos

Lee más sobre [archivos de configuración](/docs/usage/application-declaration/).

### Restart (Reiniciar)

Para reiniciar una aplicación:

```bash
pm2 restart api
```

Para reiniciar todas las aplicaciones:

```bash
pm2 restart all
```

Para reiniciar múltiples aplicaciones a la vez:

```bash
pm2 restart app1 app3 app4
```

**¿Cuándo usar restart?**

- Después de cambios en el código
- Cuando la aplicación necesita recargar configuración
- Para limpiar el estado de la aplicación
- Cuando necesitas aplicar nuevas variables de entorno

**Nota importante:** `restart` detiene el proceso y lo inicia de nuevo. Esto puede causar un breve tiempo de inactividad. Para reinicios sin downtime, usa `reload` en modo cluster.

#### Actualizar Variables de Entorno y Opciones

Para actualizar variables de entorno u opciones de PM2, especifica la opción CLI `--update-env`:

```bash
NODE_ENV=production pm2 restart web-interface --update-env
```

**¿Por qué usar --update-env?**

Sin `--update-env`, PM2 mantiene las variables de entorno originales:

```bash
# Inicio inicial
NODE_ENV=development pm2 start app.js

# Esto NO cambiará NODE_ENV a production
NODE_ENV=production pm2 restart app.js

# Esto SÍ cambiará NODE_ENV a production
NODE_ENV=production pm2 restart app.js --update-env
```

**Ejemplos de uso:**

```bash
# Cambiar puerto y modo
PORT=8080 NODE_ENV=production pm2 restart api --update-env

# Actualizar múltiples variables
API_KEY=new_key DB_HOST=localhost pm2 restart backend --update-env
```

### Stop (Detener)

Para detener una aplicación especificada:

```bash
pm2 stop api
pm2 stop [process_id]
```

Para detenerlas todas:

```bash
pm2 stop all
```

Para detener múltiples aplicaciones a la vez:

```bash
pm2 stop app1 app3 app4
```

**Importante:** Esto NO eliminará la aplicación de la lista de aplicaciones de PM2. Ver la siguiente sección para eliminar una aplicación.

**Diferencia entre stop y delete:**

- `stop`: La aplicación se detiene pero permanece en la lista de PM2, puedes reiniciarla con `pm2 restart`
- `delete`: La aplicación se detiene y se elimina completamente de PM2

**Casos de uso de stop:**

- Mantenimiento temporal
- Debugging sin eliminar la configuración
- Liberar recursos temporalmente
- Preparación antes de actualizar código

### Delete (Eliminar)

Para detener y eliminar una aplicación:

```bash
pm2 delete api
```

Para eliminarlas todas:

```bash
pm2 delete all
```

**¿Qué hace delete?**

- Detiene el proceso si está ejecutándose
- Elimina la aplicación de la lista de PM2
- Libera el ID del proceso para reutilización
- Elimina toda la configuración asociada de la memoria de PM2

**Cuándo usar delete:**

- Cuando ya no necesitas la aplicación
- Antes de reconfigurar completamente una aplicación
- Para limpiar procesos obsoletos
- Cuando necesitas liberar el nombre de la aplicación

## Listar Aplicaciones

Para listar todas las aplicaciones en ejecución:

```bash
pm2 list
# O también
pm2 ls
pm2 l
pm2 status
```

![Lista de aplicaciones PM2](https://user-images.githubusercontent.com/757747/123511260-a3f78e00-d680-11eb-8907-3f1017ef7dc8.png)

**Información mostrada en la lista:**

- **ID**: Identificador único del proceso
- **Name**: Nombre de la aplicación
- **Namespace**: Espacio de nombres (si se usa)
- **Version**: Versión de la aplicación (si está disponible)
- **Mode**: fork o cluster
- **PID**: Process ID del sistema operativo
- **Uptime**: Tiempo que lleva ejecutándose
- **↺ (Restarts)**: Número de veces que se ha reiniciado
- **Status**: online, stopped, errored, stopping
- **CPU**: Porcentaje de uso de CPU
- **Mem**: Memoria RAM utilizada

### Ordenar la Lista

Para especificar en qué orden quieres que se listen las aplicaciones:

```bash
# Ordenar por nombre descendente
pm2 list --sort name:desc

# Ordenar por diferentes criterios
pm2 list --sort [name|id|pid|memory|cpu|status|uptime][:asc|desc]
```

**Ejemplos de ordenamiento:**

```bash
pm2 list --sort memory:desc    # Las que más memoria consumen primero
pm2 list --sort cpu:desc        # Las que más CPU usan primero
pm2 list --sort uptime:asc      # Las más recientemente iniciadas primero
pm2 list --sort name:asc        # Orden alfabético
```

**Uso práctico:**

- Identificar aplicaciones con alto consumo de recursos
- Encontrar aplicaciones que se reinician frecuentemente
- Organizar la visualización por prioridad

### Dashboard de Terminal

PM2 te ofrece una forma simple de monitorear el uso de recursos de tu aplicación. Puedes monitorear memoria y CPU fácilmente y directamente desde tu terminal con:

```bash
pm2 monit
```

![Dashboard de monitoreo PM2](pm2-monit.png)

**Características del dashboard:**

- **Actualización en tiempo real**: Gráficos de CPU y memoria que se actualizan constantemente
- **Vista por proceso**: Información separada para cada aplicación
- **Logs en vivo**: Stream de logs integrado
- **Navegación con teclado**: Usa las flechas para navegar entre procesos
- **Sin dependencias externas**: Todo dentro de la terminal

**Controles del dashboard:**

- Flechas ↑↓: Navegar entre procesos
- Flechas ←→: Cambiar entre vistas
- Ctrl+C: Salir del dashboard

### Mostrar Metadata de la Aplicación

Para mostrar metadata detallada sobre una aplicación:

```bash
pm2 show api
```

![Detalles de aplicación PM2](https://user-images.githubusercontent.com/757747/123510635-fafb6400-d67c-11eb-8534-0ce6106979b2.png)

**Información mostrada por `pm2 show`:**

- **Información del proceso**: PID, estado, uptime, reinicios
- **Rutas**: Script ejecutado, directorio de trabajo, logs
- **Configuración**: Variables de entorno, argumentos, modo
- **Recursos**: Memoria usada, CPU
- **Código de salida**: Si la aplicación ha fallado
- **Versión del proceso**: Si está versionado

**Cuándo usar `pm2 show`:**

- Debugging de problemas
- Verificar configuración de una aplicación
- Encontrar rutas de archivos de log
- Revisar variables de entorno activas
- Entender por qué una aplicación está fallando

### Reiniciar Contador de Reinicios

Para reiniciar el contador de reinicios:

```bash
pm2 reset all
```

**¿Para qué sirve esto?**

- Limpia el contador de reinicios a 0
- Útil después de solucionar problemas que causaban reinicios frecuentes
- Ayuda a tener métricas limpias después de mantenimiento
- Permite empezar a contar desde cero en un nuevo período de monitoreo

**Opciones de reset:**

```bash
pm2 reset all          # Reinicia contador de todas las apps
pm2 reset api          # Reinicia contador de una app específica
pm2 reset 0            # Reinicia contador por ID de proceso
```

## Resumen de Comandos de Gestión

| Comando | Descripción | Uso Común |
|---------|-------------|-----------|
| `pm2 start` | Inicia una aplicación | Primera ejecución o después de delete |
| `pm2 restart` | Reinicia una aplicación | Aplicar cambios de código |
| `pm2 reload` | Recarga sin downtime | Actualización en producción (cluster) |
| `pm2 stop` | Detiene sin eliminar | Mantenimiento temporal |
| `pm2 delete` | Detiene y elimina | Limpiar aplicaciones obsoletas |
| `pm2 list` | Lista todas las apps | Revisar estado general |
| `pm2 show` | Muestra detalles | Debugging detallado |
| `pm2 monit` | Dashboard en tiempo real | Monitoreo de recursos |
| `pm2 reset` | Reinicia contadores | Limpiar métricas |

## Mejores Prácticas

1. **Usa nombres descriptivos**: `pm2 start app.js --name "api-production"` en lugar de solo el nombre del archivo
2. **Aprovecha archivos de configuración**: Para proyectos con múltiples aplicaciones
3. **Monitorea regularmente**: Usa `pm2 list` o `pm2 monit` para identificar problemas temprano
4. **Usa --update-env**: Siempre que cambies variables de entorno
5. **Limpia aplicaciones obsoletas**: Usa `pm2 delete` para mantener la lista organizada

---

**Siguiente lectura recomendada:**

- [Estrategias de Reinicio](/docs/usage/restart-strategies/)
- [Gestión de Logs](/docs/usage/log-management/)
- [Archivos de Configuración](/docs/usage/application-declaration/)
