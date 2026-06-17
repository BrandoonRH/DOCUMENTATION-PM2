# Actualizar PM2 (Update PM2)

Actualizar PM2 es un proceso extremadamente rápido (menos de unos pocos segundos) y no interrumpe tus aplicaciones en ejecución.

> 💡 **¿Por qué actualizar PM2?**
> PM2 recibe actualizaciones frecuentes con correcciones de bugs, mejoras de rendimiento y nuevas funcionalidades. Mantenerlo actualizado en producción es una buena práctica, igual que mantendrías actualizado cualquier otro componente crítico de tu servidor.

---

## ¿Qué ocurre internamente al actualizar?

PM2 tiene dos partes que necesitan actualizarse de forma independiente:

```
┌─────────────────────────────────────────────┐
│              Tu servidor                     │
│                                             │
│  ┌──────────────────┐   ┌────────────────┐  │
│  │  Binario de PM2  │   │  Daemon de PM2 │  │
│  │  (npm global)    │   │  (en memoria)  │  │
│  └──────────────────┘   └────────────────┘  │
│   npm install pm2 -g      pm2 update         │
└─────────────────────────────────────────────┘
```

- **Binario de PM2:** Es el ejecutable que instalas globalmente con npm. Al hacer `npm install pm2 -g` descargas la versión más reciente del paquete.
- **Daemon de PM2:** Es el proceso que corre en segundo plano y gestiona todas tus apps. Puede quedarse corriendo con la versión anterior aunque ya hayas actualizado el binario. El comando `pm2 update` sincroniza el daemon con el binario recién instalado **sin matar tus aplicaciones**.

---

## 1. Proceso de actualización de PM2

Son solo dos comandos ejecutados en orden:

```bash
# Paso 1: Instalar la última versión del binario desde npm
npm install pm2 -g

# Paso 2: Actualizar el daemon en memoria para que use la nueva versión
pm2 update
```

### ¿Qué hace `pm2 update` exactamente?

1. Guarda el estado actual de todos tus procesos (nombres, configuraciones, entornos).
2. Detiene el daemon antiguo.
3. Levanta un nuevo daemon con la versión recién instalada.
4. Restaura todos tus procesos exactamente como estaban.

Tus aplicaciones experimentan una interrupción mínima y controlada. **No necesitas volver a lanzar nada manualmente.**

> ✅ **Verificar la versión instalada** antes y después para confirmar que la actualización fue exitosa:
>
> ```bash
> pm2 --version
> ```

---

## 2. Actualizar el script de arranque al actualizar Node.js

Cuando actualizas la versión de Node.js en tu servidor, el script de arranque automático de PM2 (`pm2 startup`) queda apuntando a la versión **anterior** de Node.js. Esto significa que si el servidor se reinicia, PM2 intentará iniciar tus apps con un Node.js que ya no existe en esa ruta, causando que todo falle silenciosamente.

Para evitar este problema, debes regenerar el script de startup cada vez que actualices Node.js:

```bash
# Paso 1: Eliminar el script de startup actual (el que apunta al Node.js viejo)
pm2 unstartup

# Paso 2: Generar un nuevo script de startup con la versión actual de Node.js
pm2 startup
```

### ¿Por qué es importante este paso?

El script de startup que genera PM2 contiene la ruta absoluta al binario de Node.js en el momento en que se ejecutó. Por ejemplo:

```bash
# Script generado con Node.js 18
/usr/local/bin/node18/node /usr/local/bin/pm2 resurrect

# Después de actualizar a Node.js 20, esa ruta ya no existe
# El servidor arranca, busca Node.js 18, no lo encuentra → falla
```

Al hacer `pm2 unstartup` + `pm2 startup`, el nuevo script apunta correctamente al binario de Node.js 20 (o la versión que hayas instalado).

---

## Flujo completo recomendado

### Solo actualizar PM2 (Node.js no cambia)

```bash
npm install pm2 -g   # Actualiza el binario
pm2 update           # Sincroniza el daemon
pm2 --version        # Verifica la nueva versión
```

### Actualizar Node.js y PM2 juntos

```bash
# 1. Actualiza Node.js (con nvm, n, o el gestor que uses)
nvm install --lts
nvm use --lts

# 2. Actualiza PM2
npm install pm2 -g

# 3. Regenera el script de arranque
pm2 unstartup
pm2 startup

# 4. Sincroniza el daemon
pm2 update

# 5. Guarda el estado actual de los procesos
pm2 save
```

---

## Resumen

| Situación                                  | Comandos necesarios                 |
| ------------------------------------------ | ----------------------------------- |
| Actualizar solo PM2                        | `npm install pm2 -g` → `pm2 update` |
| Actualizar Node.js                         | `pm2 unstartup` → `pm2 startup`     |
| Verificar versión actual                   | `pm2 --version`                     |
| Guardar estado de procesos tras actualizar | `pm2 save`                          |

> ⚠️ **Regla de oro:** Cada vez que actualices Node.js en un servidor con PM2, ejecuta siempre `pm2 unstartup` + `pm2 startup` + `pm2 save`. Saltarse este paso es la causa más común de que las apps no levanten automáticamente tras un reinicio del servidor.
