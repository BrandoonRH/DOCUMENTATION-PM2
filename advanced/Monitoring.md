# Monitoreo en Producción con PM2

## Introducción: ¿Por Qué Monitorear Aplicaciones?

Imagina que tu aplicación web está sirviendo a miles de usuarios y, de repente, comienza a ralentizarse. ¿Qué pasó? ¿Es un problema de CPU? ¿Memoria? ¿Un error en el código? Sin monitoreo, estarías navegando en la oscuridad.

**El monitoreo es tu brújula en producción.** No es un lujo, es una **necesidad fundamental** para mantener aplicaciones confiables. En producción, los problemas ocurren:

- **Sin previo aviso**: Un memory leak que crece silenciosamente
- **En momentos críticos**: Peak de usuarios cuando menos lo esperas
- **Con consecuencias reales**: Dinero perdido, usuarios insatisfechos, reputación dañada

PM2 proporciona herramientas nativas para que no tengas que depender de soluciones externas costosas desde el primer día.

---

## Conceptos Fundamentales de Monitoreo

### 1. ¿Qué es el Monitoreo?

El monitoreo es la **recolección continua de datos** sobre el estado, rendimiento y comportamiento de tus aplicaciones. No es simplemente "ver que está arriba", es entender cómo está funcionando, como se esta comportando en cada momento.

**Componentes del monitoreo:**

- **Recolección**: Obtener datos en tiempo real
- **Almacenamiento**: Guardar información histórica
- **Análisis**: Encontrar patrones y anomalías
- **Alertas**: Notificar cuando algo sale mal
- **Visualización**: Mostrar información de forma inteligible

### 2. Métricas Clave en Producción

Hay métricas que **siempre debes monitorear** en una aplicación Node.js/Express:

#### **CPU (Procesador)**

- **Qué es**: Porcentaje de poder computacional que tu aplicación está usando
- **Por qué monitorear**: CPU alta = aplicación lenta, requests tardíos
- **Acción**: Si está constantemente arriba del 80%, necesitas optimizar código o escalar horizontalmente
- **Rango normal**: 10-50% en operación normal

#### **Memoria (RAM)**

- **Qué es**: Cantidad de RAM que tu aplicación está consumiendo
- **Por qué monitorear**: Memory leaks crecen silenciosamente hasta crashear la app
- **Acción**: Si crece sin parar, tienes un leak. Usa PM2's `max-memory-restart`
- **Rango normal**: Estable y predecible según la carga

#### **Uptime (Tiempo de Actividad)**

- **Qué es**: Cuánto tiempo lleva tu aplicación funcionando sin reiniciarse
- **Por qué monitorear**: Uptime bajo = aplicación inestable
- **Acción**: Si se reinicia frecuentemente, investiga logs para encontrar la causa raíz
- **Objetivo**: 99.99% uptime en producción (máximo ~4 reinicios/mes)

#### **Tiempo de Respuesta (Latencia)**

- **Qué es**: Cuánto tarda una request en ser procesada
- **Por qué monitorear**: Es lo que el usuario siente directamente
- **Acción**: Si latencia sube, puede ser CPU alta, I/O lento, o queries lentas
- **Objetivo**: < 200ms para la mayoría de endpoints

#### **Número de Reinicios**

- **Qué es**: Cuántas veces se ha reiniciado la aplicación
- **Por qué monitorear**: Reinicios frecuentes = problemas subyacentes
- **Acción**: 0 reinicios no planificados en 30 días es lo ideal
- **Rango normal**: 0-2 reinicios por mes (solo actualizaciones planeadas)

#### **Errores y Excepciones**

- **Qué es**: Número de errores que ocurren en tu aplicación
- **Por qué monitorear**: Los errores crecen silenciosamente hasta que explotan
- **Acción**: Cualquier aumento inusual requiere investigación inmediata
- **Objetivo**: Trending down o cero en producción

---

## Herramientas de Monitoreo con PM2

### 1. pm2 monit - Dashboard en Terminal

La herramienta más simple e inmediata para monitorear.

```bash
pm2 monit
```

![PM2 Monit Dashboard](pm2-monit.png)

#### **¿Qué ves en `pm2 monit`?**

```
┌─ Process │ CPU │ Memory ──────────────────────────┐
│                                                   │
│ api            │ 15% │ ▄▄▄▄▄▄▄▄░░░░░░░░ 250MB  │
│ worker         │ 45% │ ▂▂▂▂▄▄▆▆▆▆▆░░░░░░ 180MB  │
│ cron-job       │  2% │ ░░░░░░░░░░░░░░░░ 50MB   │
│                                                   │
└───────────────────────────────────────────────────┘
```

**Información mostrada:**

- **Nombre del proceso**: Identificador de tu aplicación
- **CPU**: Porcentaje de procesador en tiempo real
- **Memory**: Gráfico visual + cantidad en MB
- **Actualización en vivo**: Cambia cada segundo

#### **Cómo interpretar lo que ves:**

| Situación                 | Significado                  | Acción                                       |
| ------------------------- | ---------------------------- | -------------------------------------------- |
| CPU sube constantemente   | La app está procesando mucho | Optimizar código o escalar                   |
| Memoria crece sin parar   | Memory leak                  | Buscar la causa, usar `--max-memory-restart` |
| CPU baja, memoria estable | Funcionamiento normal        | Continuar monitoreando                       |
| Proceso desaparece        | Se ha crasheado              | Revisar logs con `pm2 logs`                  |

#### **Casos de Uso:**

```bash
# Monitoreo simple durante desarrollo
pm2 monit

# Monitoreo de un proceso específico
pm2 monit api

# En otra terminal, genera carga para ver comportamiento
ab -n 1000 -c 50 http://localhost:3000/
```

**Ventaja**: Cero configuración, información instantánea
**Desventaja**: Solo muestra tiempo real, no histórico

---

### 2. Monitoreo de Memoria con Límites

PM2 puede **reiniciar automáticamente tu aplicación** si excede un límite de memoria, previniendo crashes.

#### **Vía CLI:**

```bash
pm2 start app.js --max-memory-restart 500M
```

#### **Vía Archivo de Configuración:**

```javascript
module.exports = {
  apps: [
    {
      name: "api",
      script: "server.js",
      max_memory_restart: "500M", // Reinicia si excede 500MB
      max_memory_restart: "1G", // O 1 Gigabyte
    },
  ],
};
```

#### **¿Cómo funciona internamente?**

```
Segundo 1: Memoria = 250MB ✓ OK
Segundo 5: Memoria = 350MB ✓ OK
Segundo 10: Memoria = 450MB ✓ OK
Segundo 15: Memoria = 520MB ✗ EXCEDE LÍMITE
           → PM2 reinicia la aplicación
Segundo 20: Memoria = 150MB ✓ Vuelve a normal
```

**Importante**: PM2 verifica memoria **cada 30 segundos**, así que puede haber un retardo.

#### **Interpretación Clínica:**

```javascript
// Escenario: Tu app normalmente usa 100MB

// Opción conservadora (frecuentes reinicios)
max_memory_restart: "150M"; // Muy agresivo

// Opción balanceada (recomendado)
max_memory_restart: "300M"; // Permite crecimiento normal
// pero evita memory leaks severos

// Opción permisiva (pocos reinicios)
max_memory_restart: "1G"; // Solo para emergencias
```

#### **Detección de Memory Leaks:**

Si ves reinicios frecuentes:

```bash
# Ver histórico de reinicios
pm2 show api

# Ver logs alrededor del reinicio
pm2 logs api --lines 100

# Sabrás que hay un leak si la memoria crece así:
# Inicio: 100MB → 150MB → 200MB → 250MB → RESTART → 100MB → REPEAT
```

---

### 3. PM2.io - Monitoreo en Producción Enterprise

Para aplicaciones en producción real, **PM2.io** es la solución completa.

```bash
pm2 plus
```

O accede a: https://app.pm2.io

#### **¿Qué es PM2.io?**

PM2.io es una **plataforma SaaS de monitoreo** que conecta con tu PM2 local. Es como tener un vigilante 24/7 que:

- Monitorea múltiples servidores desde un panel central
- Envía alertas cuando algo sale mal
- Guarda histórico de performance
- Detecta anomalías automáticamente

#### **Características Principales:**

| Feature                    | Beneficio                                      |
| -------------------------- | ---------------------------------------------- |
| **Dashboard Centralizado** | Ve 10, 100 o 1000 servidores en un solo lugar  |
| **Alertas Inteligentes**   | Notificaciones por email, Slack, PagerDuty     |
| **Histórico de Métricas**  | Gráficos de CPU/memoria de los últimos 30 días |
| **Detección de Anomalías** | Identifica patrones anormales automáticamente  |
| **Gestión Remota**         | Reinicia procesos desde el dashboard           |
| **Análisis de Errores**    | Agrupa y analiza excepciones                   |
| **Integración de Logs**    | Todos los logs centralizados                   |

#### **Cómo Conectar:**

```bash
# Paso 1: Crear cuenta en pm2.io
# Paso 2: Ejecutar este comando
pm2 plus

# Te dará un link para autorizar
# Paso 3: Confirmar en el navegador
# ¡Listo! Todos tus procesos se sincronizan
```

Después, tus aplicaciones aparecen en el dashboard sin hacer nada más.

#### **Panel PM2.io Te Muestra:**

```
┌─────────────────────────────────────────────────┐
│  Servidor: prod-1.example.com                  │
│  ─────────────────────────────────────────────  │
│  CPU Promedio:        25%                       │
│  Memoria Promedio:    320MB (de 512MB)         │
│  Uptime:             45 días 3 horas           │
│  Reinicios este mes:  0                         │
│  Errores últimas 24h: 3 (en descenso)          │
│                                                 │
│  [Gráfico de CPU últimas 24h]                  │
│  [Gráfico de Memoria últimas 24h]              │
└─────────────────────────────────────────────────┘
```

---

## Estrategia Integral de Monitoreo

Aquí te muestro cómo implementar un monitoreo **profesional y eficiente**:

### Fase 1: Monitoreo Básico (Día 1)

```bash
# Terminal 1: Monitorea constantemente
pm2 monit

# Terminal 2: Revisa logs
pm2 logs

# Terminal 3: Genera carga para probar
ab -n 10000 -c 100 http://localhost:3000/
```

**Objetivo**: Entender cómo se comporta tu app bajo carga

### Fase 2: Protección Automática (Semana 1)

```javascript
// ecosystem.config.js
module.exports = {
  apps: [
    {
      name: "api-production",
      script: "server.js",
      instances: "max",
      exec_mode: "cluster",

      // Protecciones automáticas
      max_memory_restart: "500M", // Reinicia si supera memoria
      exp_backoff_restart_delay: 100, // Espera más entre reinicios

      // Logs
      output: "logs/out.log",
      error: "logs/error.log",
      log_date_format: "YYYY-MM-DD HH:mm:ss",
    },
  ],
};
```

**Objetivo**: Que tu app sobreviva a problemas inesperados

### Fase 3: Visibilidad en Producción (Mes 1)

```bash
# Conectar a PM2.io
pm2 plus

# Esperar 24 horas para acumular datos
# Analizar dashboard y crear alertas
```

**Objetivo**: Detectar problemas antes de que afecten usuarios

---

## Monitoreo Avanzado: Métricas Personalizadas

PM2 permite exponer métricas personalizadas desde tu aplicación.

### Ejemplo: Monitorear Colas de Trabajo

```javascript
// En tu app principal
const pm2 = require("pm2");

pm2.launchBus((err, bus) => {
  // Cada 5 segundos, envía métrica personalizada
  setInterval(() => {
    const queueLength = getQueueLength(); // Tu función
    const processingRate = getProcessingRate(); // Tu función

    process.send({
      type: "process:msg",
      data: {
        queue_length: queueLength,
        processing_rate: processingRate,
        timestamp: new Date(),
      },
    });
  }, 5000);
});
```

En PM2.io aparecerá como métrica visible:

```
Queue Length: 125 items
Processing Rate: 45 items/sec
```

---

## Detección de Problemas Comunes

### Problema 1: Memory Leak (La Clásica)

**Síntomas:**

```
Inicio:  Memoria = 100MB
+5min:   Memoria = 150MB
+10min:  Memoria = 200MB
+15min:  Memoria = 250MB
CRASH!
```

**Solución Inmediata:**

```bash
pm2 start app.js --max-memory-restart 300M
```

**Solución a Largo Plazo:**

```javascript
// Busca en tu código:

// ❌ MALO: Acumulas datos sin limpiar
let cache = {};
app.get("/api", (req, res) => {
  cache[Date.now()] = data; // Crece infinitamente
  res.json(data);
});

// ✅ BUENO: Limpias datos viejos
let cache = new Map();
app.get("/api", (req, res) => {
  cache.set(Date.now(), data);

  // Elimina datos de más de 1 hora
  for (let [key, val] of cache) {
    if (Date.now() - key > 3600000) {
      cache.delete(key);
    }
  }

  res.json(data);
});
```

### Problema 2: CPU Constantemente Alta

**Síntomas:**

```
CPU: 85-95% todo el tiempo
Usuarios reportan: "La app está lenta"
```

**Investigación:**

```bash
# Usa PM2 con profiling
pm2 profiler start api
sleep 30
pm2 profiler stop api
pm2 profiler save api

# Abre el archivo .cpuprofile con Chrome DevTools
# chrome://inspect -> Load profile
```

**Causa Común:** Loop infinito o queries de base de datos lentas

**Solución:**

```javascript
// ❌ MALO: Loop infinito sin yield
while (true) {
  processItem(); // Bloquea todo
}

// ✅ BUENO: Procesa en lotes con delays
async function processQueue() {
  while (true) {
    const items = await getNextBatch(10); // 10 items a la vez
    for (let item of items) {
      await processItem(item);
    }
    await new Promise((r) => setTimeout(r, 100)); // Respira
  }
}
```

### Problema 3: Crashes Frecuentes

**Síntomas:**

```
Reinicios: 15 en las últimas 24 horas
Logs muestran: "Cannot read property X of undefined"
```

**Solución:**

```bash
# Revisa exactamente dónde falla
pm2 logs api --lines 500 | grep -i error

# Busca el patrón (probablemente siempre en el mismo lugar)
```

```javascript
// ✅ BUENO: Maneja errores no capturados
process.on("uncaughtException", (err) => {
  console.error("ERROR NO CAPTURADO:", err);
  // Log a servicio externo (Sentry, LogRocket, etc)
  // Reinicia limpiamente
  process.exit(1);
});

process.on("unhandledRejection", (reason, promise) => {
  console.error("PROMISE RECHAZADA:", reason);
  process.exit(1);
});
```

---

## Dashboard de Monitoreo Ideal

Si usas PM2 en serio, aquí está el setup que deberías tener:

```bash
# Terminal 1: PM2.io Dashboard (web)
# Abierto en tu navegador -> https://app.pm2.io
# Verificas estado general cada día

# Terminal 2: PM2 Monit en server
ssh user@production.server.com
pm2 monit
# Monitoreo en tiempo real cuando necesitas debugging

# Terminal 3: Logs Stream
pm2 logs --lines 100 --format [YYYY-MM-DD HH:mm:ss]
# Para investigar problemas rápidamente

# Alertas automáticas
# Email/Slack cuando: CPU > 80%, Memory > 90%, Error rate > 5%
# Configuradas en PM2.io dashboard
```

---

## Mejores Prácticas de Monitoreo

### 1. **Establece Baselines**

Antes de ir a producción, entiende:

- ¿Cuánta memoria usa tu app en operación normal?
- ¿Cuánta CPU consume con 1000 usuarios?
- ¿Cuál es el tiempo de respuesta normal?

### 2. **Monitorea Activamente la Primera Semana**

```bash
# Usa monit continuamente durante 7 días
# Aprenderás patrones normales
pm2 monit
```

### 3. **Configura Alertas Inteligentes**

```javascript
// NO HAGAS ESTO (alerta por cada cosa)
// alertIfCPU > 50%  ← Alertas constantes, inútiles

// HAZ ESTO (alerta por anomalías)
// alertIfCPU > 80% for 5 consecutive minutes
// alertIfMemory increasing 10% per minute
// alertIfRestarts > 2 per day
```

### 4. **Mantén Histórico**

PM2.io guarda datos, pero también:

```bash
# Haz backup de tus logs importantes
pm2 logs api > logs-backup-$(date +%Y%m%d).txt
```

### 5. **Correlaciona Eventos**

Cuando CPU sube, pregunta:

- ¿Qué requests se estaban procesando?
- ¿Qué cambios se desplegaron recientemente?
- ¿Hubo picos de tráfico?

---

## Comparación: PM2 Monit vs PM2.io

| Aspecto                  | PM2 Monit             | PM2.io                          |
| ------------------------ | --------------------- | ------------------------------- |
| **Costo**                | Gratis                | Gratis (inicio), Pago escalable |
| **Instalación**          | 0 - ya incluido       | 1 comando: `pm2 plus`           |
| **Datos Históricos**     | Solo tiempo real      | Últimos 30 días                 |
| **Múltiples Servidores** | No, local             | Sí, dashboard centralizado      |
| **Alertas**              | No                    | Sí, inteligentes                |
| **Mejor Para**           | Desarrollo, debugging | Producción, múltiples servers   |

---

## Ejemplo Completo: Setup de Monitoreo Profesional

```javascript
// ecosystem.config.js - Configuración de monitoreo
module.exports = {
  apps: [
    {
      name: "api-production",
      script: "server.js",

      // Ejecución
      instances: "max",
      exec_mode: "cluster",

      // Monitoreo
      max_memory_restart: "500M",
      exp_backoff_restart_delay: 100,

      // Logs (crucial para monitoreo)
      output: "logs/api.out.log",
      error: "logs/api.error.log",
      log_date_format: "YYYY-MM-DD HH:mm:ss Z",

      // Señales limpias
      kill_timeout: 5000,
      wait_ready: true,
      listen_timeout: 3000,

      // Environment
      env: {
        NODE_ENV: "production",
        LOG_LEVEL: "warn",
      },
    },
  ],
};
```

```bash
# Despliegue
pm2 start ecosystem.config.js
pm2 save
pm2 startup
pm2 plus  # Conectar a PM2.io
```

```bash
# Monitoreo diario
pm2 list          # Estado rápido
pm2 monit         # Monitoreo en tiempo real
pm2 logs --lines 50  # Últimas 50 líneas de logs
```

---

## Resumen: Tu Ruta al Monitoreo Profesional

```
Día 1: Instala PM2, usa 'pm2 monit'
├─ Aprende cómo se comporta tu app
└─ Identifica las métricas clave

Semana 1: Configura límites automáticos
├─ max_memory_restart
├─ exp_backoff_restart_delay
└─ Rutas de logs

Mes 1: Conecta PM2.io
├─ Ver histórico
├─ Configurar alertas
└─ Integrar con Slack/Email

Mes 2+: Optimización continua
├─ Actúa sobre alertas
├─ Reduce memory leaks
└─ Mejora rendimiento
```

---

## Recursos y Siguiente Lectura

**Conceptos relacionados:**

- [Archivos de Configuración](/docs/usage/application-declaration/)
- [Gestión de Logs](/docs/usage/log-management/)
- [Estrategias de Reinicio](/docs/usage/restart-strategies/)

**Herramientas complementarias:**

- **Sentry**: Para capturar y reportar excepciones
- **New Relic**: Para APM (Application Performance Monitoring)
- **DataDog**: Para monitoreo integral de infraestructura
- **Grafana + Prometheus**: Para monitoreo open source

**Principio Fundamental:**

> "No puedes mejorar lo que no puedes medir. Y no puedes confiar en lo que no puedes ver."

El monitoreo no es un detalle, es el **corazón de la operación** en producción. Invierte tiempo en configurarlo bien, y tu aplicación te lo agradecerá con años de servicio confiable.
