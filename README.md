# Cronómetro con Vue y Nuxt

Cronómetro web sencillo desarrollado con Nuxt 3 y Vue 3, con componentes para mostrar el tiempo, controlar el temporizador y visualizar los tiempos guardados.

## Funcionalidades

- Iniciar y pausar el cronómetro.
- Mostrar minutos, segundos y centésimas.
- Guardar y eliminar tiempos mientras el cronómetro está en uso.
- Reiniciar el tiempo y vaciar los registros.

Los tiempos se mantienen en memoria durante la sesión. El temporizador se basa en intervalos del navegador; es una demostración y no un instrumento de medición de precisión.

## Estructura

- `pages/index.vue`: estado y lógica del temporizador.
- `componentes/mostrartiempo.vue`: visualización del tiempo.
- `componentes/botones.vue`: controles.
- `componentes/mejorestiempos.vue`: listado de registros.

## Ejecutar localmente

Requisitos: Node.js compatible con la versión de Nuxt del proyecto y npm.

Desde el directorio del repositorio:

```bash
npm ci
npm run dev
```

Abrir [http://localhost:3000](http://localhost:3000).

Para compilar y previsualizar localmente:

```bash
npm run build
npm run preview
```

Consulta la [documentación de Nuxt](https://nuxt.com/docs/getting-started/introduction) para conocer más sobre el framework y su [guía de despliegue](https://nuxt.com/docs/getting-started/deployment).

