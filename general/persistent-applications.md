# Script de Inicio en PM2 (Startup Script)

## Aplicaciones Persistentes: Generador del Script de Inicio

PM2 tiene la capacidad de generar de forma automática scripts de inicio y configurarlos en el sistema operativo. El objetivo de esto es mantener tu lista de procesos y aplicaciones intacta, garantizando que vuelvan a arrancar automáticamente después de que el servidor o la máquina sufra un reinicio (ya sea esperado o inesperado).

**Sistemas de inicio (init systems) soportados:**

- **systemd:** Ubuntu >= 16, CentOS >= 7, Arch, Debian >= 7
- **upstart:** Ubuntu <= 14
- **launchd:** Darwin, MacOSx
- **openrc:** Gentoo Linux, Arch Linux
- **rcd:** FreeBSD
- **systemv:** Centos 6, Amazon Linux

PM2 detecta automáticamente el sistema de inicio de tu servidor al ejecutar el comando `pm2 startup`.

---

## Generando el Script de Inicio

Para generar y configurar automáticamente el script de inicio, simplemente escribe el siguiente comando en la terminal (**sin usar sudo**):

```bash
$ pm2 startup
```

PM2 detectará que se requieren privilegios administrativos y te mostrará un mensaje indicándote el comando exacto que debes ejecutar como root. Se verá algo similar a esto:

```text
[PM2] You have to run this command as root. Execute the following command:
sudo su -c "env PATH=$PATH:/home/usuario/.nvm/versions/node/v14.3/bin pm2 startup <distribucion> -u <usuario> --hp <ruta-home>"
```

El siguiente paso es **copiar y pegar** el comando completo que te arrojó la terminal y ejecutarlo:

```bash
sudo su -c "env PATH=$PATH:/home/usuario/.nvm/versions/node/v14.3/bin pm2 startup <distribucion> -u <usuario> --hp <ruta-home>"
```

¡Listo! Ahora PM2 se reiniciará automáticamente cada vez que la máquina arranque.

> **Nota:** Puedes personalizar el nombre del servicio generado por PM2 utilizando la opción `--service-name <nombre>`.

---

## Guardar la lista de aplicaciones (Para restaurar tras el reinicio)

Configurar PM2 para que inicie con el sistema operativo es solo la mitad del trabajo. PM2 necesita saber **qué aplicaciones** debe levantar cuando arranque.

Una vez que hayas iniciado en PM2 todas las aplicaciones que deseas mantener, debes guardar la lista actual de procesos para que vuelvan a aparecer (respawn) tras un reinicio:

```bash
pm2 save
```

_(Recuerda ejecutar `pm2 save` cada vez que agregues, elimines o actualices una nueva aplicación en PM2 para que los cambios persistan en el arranque)._

---

## Resucitar procesos manualmente

Si por alguna razón necesitas restaurar manualmente los procesos que guardaste previamente (a través de `pm2 save`), puedes usar el comando:

```bash
pm2 resurrect
```

---

## Deshabilitar el inicio automático (Unstartup)

Si ya no deseas que PM2 inicie automáticamente con tu sistema operativo, puedes deshabilitar y eliminar la configuración actual del script de inicio ejecutando:

```bash
pm2 unstartup
```

---

## Actualizar el script de inicio tras actualizar la versión de Node.js

Cuando actualizas la versión local de Node.js en tu servidor (por ejemplo usando nvm), **es fundamental que también actualices el script de inicio de PM2**. Esto asegura que PM2 utilice el ejecutable binario de Node.js más reciente que acabas de instalar.

1.  Primero, deshabilita y elimina la configuración actual del script de inicio (recuerda copiar y pegar el comando con `sudo` que te pedirá la terminal):

    ```bash
    $ pm2 unstartup
    ```

2.  Luego, vuelve a generar un script de inicio fresco y actualizado:
    ```bash
    $ pm2 startup
    ```

---

## Opciones Avanzadas

### Permisos de usuario

Supongamos que deseas que el script de inicio sea ejecutado bajo los privilegios de un usuario diferente en tu sistema.

Para lograrlo, solo necesitas cambiar las opciones `-u <nombre_de_usuario>` y `--hp <directorio_home_del_usuario>` al generar el script.

Por ejemplo, para ejecutar bajo el usuario `www`:

```bash
pm2 startup ubuntu -u www --hp /home/ubuntu
```

### Especificar manualmente el sistema de inicio (init system)

El comando `pm2 startup` suele detectar tu plataforma automáticamente (la línea de código que PM2 genera en consola detecta tu entorno). Sin embargo, si deseas o necesitas especificar manualmente otro sistema de inicio, puedes forzarlo indicando la plataforma deseada:

```bash
pm2 startup [ubuntu | ubuntu14 | ubuntu16 | ubuntu18 | ubuntu20 | ubuntu12 | centos | centos6 | arch | oracle | amazon | macos | darwin | freebsd | systemd | systemv | upstart | launchd | rcd | openrc]
```

---

## Comprobación de la instalación en SystemD

Si tu servidor utiliza `systemd` (la mayoría de las distribuciones Linux modernas), puedes verificar que el servicio se instaló correctamente utilizando comandos nativos del sistema:

```bash
# Comprobar si el servicio pm2-<USUARIO> ha sido añadido a systemd
$ systemctl list-units

# Ver los logs del servicio directamente desde el sistema
$ journalctl -u pm2-<USUARIO>

# Mostrar (imprimir) el contenido del archivo de configuración de systemd para PM2
$ systemctl cat pm2-<USUARIO>

# Analizar la secuencia de inicio del sistema (y generar un gráfico SVG)
$ systemd-analyze plot > output.svg
```

**Esperar a que la red esté activa:**
Si necesitas que el servicio de PM2 espere estrictamente a que la máquina tenga conexión a red antes de ejecutarse, la configuración en SystemD se vería así:

```ini
[Unit]
Wants=network-online.target
After=network.target network-online.target

[....]

[Install]
WantedBy=multi-user.target network-online.target
```

---

## Script de inicio en Windows

Los scripts de inicio nativos generados por `pm2 startup` están enfocados principalmente en entornos Unix/Linux. Si necesitas generar un script de inicio compatible con Windows de forma robusta, la documentación oficial recomienda echar un vistazo al excelente paquete de terceros: **pm2-installer**.
 [🌐🔗](https://github.com/jessety/pm2-installer)
