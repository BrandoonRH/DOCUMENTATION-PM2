# PM2 - Gestor Avanzado de Procesos para Producción en Node.js

![PM2 logo](https://pm2.keymetrics.io/assets/header-graphic.png)

## ¿Qué es PM2?

PM2 es un **gestor de procesos daemon** (servicio en segundo plano) diseñado para aplicaciones Node.js en entornos de producción. Su función principal es ayudarte a **administrar y mantener tu aplicación en línea las 24 horas del día, los 7 días de la semana**.

### ¿Para qué sirve PM2?

PM2 resuelve varios problemas críticos que enfrentan las aplicaciones Node.js en producción:

1. **Disponibilidad continua**: Mantiene tu aplicación ejecutándose constantemente, reiniciándola automáticamente si falla
2. **Gestión de procesos**: Permite iniciar, detener, reiniciar y eliminar aplicaciones con comandos simples
3. **Monitoreo en tiempo real**: Proporciona información sobre el uso de CPU, memoria y otros recursos
4. **Escalabilidad**: Facilita ejecutar múltiples instancias de tu aplicación (modo cluster)
5. **Gestión de logs**: Centraliza y administra los registros de tus aplicaciones
6. **Despliegues sin tiempo de inactividad**: Permite actualizar tu aplicación sin interrumpir el servicio

## Instalación

```bash
npm install pm2 -g
```

El flag `-g` instala PM2 globalmente en tu sistema, permitiéndote usar el comando `pm2` desde cualquier ubicación.

## Características Principales

PM2 ofrece un conjunto completo de funcionalidades para entornos de producción, desarrollado con una comunidad mundial de desarrolladores y empresas.

### Gestión de Aplicaciones

- **Configuración de Comportamiento**: Define cómo debe ejecutarse tu aplicación mediante archivos de configuración
- **Soporte para Source Maps**: Compatible con BabelJS y TypeScript para debugging más efectivo
- **Integración con Contenedores**: Funciona perfectamente dentro de contenedores Docker
- **Watch & Reload**: Observa cambios en archivos y reinicia automáticamente la aplicación
- **Gestión de Logs**: Manejo centralizado de registros con rotación automática
- **Monitoreo**: Visualización en tiempo real del rendimiento de Node.js y PM2
- **Sistema de Módulos**: Extiende las funcionalidades de PM2 con módulos personalizados
- **Recarga por Memoria Máxima**: Reinicia automáticamente la aplicación si supera un límite de memoria

### Características Avanzadas

- **Modo Cluster**: Distribuye la carga entre múltiples núcleos de CPU
- **Hot Reload**: Recarga la aplicación sin tiempo de inactividad
- **Flujo de Desarrollo**: Herramientas específicas para entornos de desarrollo
- **Scripts de Inicio**: Genera scripts para que PM2 inicie automáticamente con el sistema
- **Flujo de Despliegue**: Sistema integrado para desplegar aplicaciones
- **Compatibilidad con PaaS**: Funciona en Heroku, Azure, Google App Engine y otras plataformas
- **Monitoreo con Keymetrics**: Integración con herramientas de monitoreo avanzadas
- **API Programática**: Controla PM2 desde código JavaScript

## Uso Básico

### Iniciar una aplicación

```bash
pm2 start app.js
```

Este simple comando inicia tu aplicación y la registra en PM2 para gestión continua.

## Monitoreo

PM2 incluye una interfaz de monitoreo en tiempo real que muestra:

- Uso de CPU por proceso
- Consumo de memoria
- Número de reinicios
- Tiempo de actividad (uptime)
- ID del proceso

![PM2 monit example](https://pm2.keymetrics.io/assets/pm2-monit.png)

```bash
pm2 monit
```

Este comando abre una interfaz interactiva en la terminal donde puedes observar todas tus aplicaciones en tiempo real.

## Gestión de Microservicios

### Listar todos los procesos

```bash
pm2 list
```

![PM2 list example](https://pm2.keymetrics.io/assets/pm2-list.png)

Este comando muestra una tabla con:

- ID del proceso
- Nombre de la aplicación
- Modo (fork/cluster)
- Estado (online/stopped/errored)
- Número de reinicios
- Tiempo de actividad
- Uso de CPU
- Uso de memoria

### Controlar procesos

```bash
# Detener una aplicación
pm2 stop <app_name|id>

# Reiniciar una aplicación
pm2 restart <app_name|id>

# Eliminar una aplicación de PM2
pm2 delete <app_name|id>
```

Estos comandos te permiten gestionar el ciclo de vida de tus aplicaciones de manera individual o en grupo.

## Ventajas de Usar PM2

1. **Resiliencia**: Si tu aplicación falla, PM2 la reinicia automáticamente
2. **Productividad**: Comandos simples para tareas complejas de gestión
3. **Rendimiento**: Aprovecha todos los núcleos del CPU con el modo cluster
4. **Visibilidad**: Monitoreo integrado sin necesidad de herramientas externas
5. **Despliegues seguros**: Actualiza aplicaciones sin afectar a los usuarios
6. **Multiplataforma**: Funciona en Linux, macOS y Windows
7. **Gratuito y Open Source**: Comunidad activa y desarrollo continuo

## Casos de Uso Comunes

- **Servidores web**: APIs REST, aplicaciones Express, servidores GraphQL
- **Microservicios**: Gestión de múltiples servicios independientes
- **Trabajos en segundo plano**: Procesamiento de colas, tareas programadas
- **Aplicaciones de tiempo real**: WebSockets, chats, notificaciones push
- **Aplicaciones empresariales**: Sistemas que requieren alta disponibilidad

## Próximos Pasos

Para comenzar a usar PM2 en tus proyectos:

1. Instala PM2 globalmente
2. Inicia tu aplicación con `pm2 start`
3. Explora los comandos de gestión
4. Configura archivos de ecosistema para proyectos complejos
5. Implementa monitoreo y alertas

PM2 es una herramienta esencial para cualquier desarrollador Node.js que quiera llevar sus aplicaciones a producción con confianza y facilidad de gestión.

---

**Enlaces útiles:**

- [Documentación completa](https://pm2.keymetrics.io/docs/usage/quick-start/)
- [Repositorio GitHub](https://github.com/Unitech/pm2)
- [Guía de inicio rápido](https://pm2.keymetrics.io/docs/usage/quick-start/)
