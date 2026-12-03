# Contador de dedos con MediaPipe

**Módulo 01 · Unidad 3: Interfaces Gráficas** (Interacción natural y visión por computador)  
Taller de Diseño de Interfaces · Universidad Adolfo Ibáñez · 2026 · Prof. Jorge Forero  
**Autor:** Pedro Claro

▶️ **Probar:** https://pclarow.github.io/mediapipe-manos/  
🎬 **Video demostrativo:** _en preparación (se publica en el portafolio y aquí)_  
📁 **Portafolio:** https://pclarow.github.io/Portafolio-Pedro-Claro/

## Descripción

La cámara detecta la mano con **MediaPipe Hand Landmarker**, dibuja sus 21 puntos y cuenta cuántos dedos están levantados (puño, uno, paz, tres, cuatro, mano abierta).

- **Experiencia abordada:** usar el cuerpo como control, sin mouse ni teclado (interfaz natural).
- **Público / contexto:** ejercicio de aprendizaje del taller; es la base técnica de *Atrapa la Camanchaca* y de la realidad aumentada con la mano.

## Objetivos

- Conectar la cámara del navegador con un modelo de visión por computador.
- Entender los 21 puntos de la mano y usarlos para tomar decisiones (dedo arriba o abajo).
- Mostrar la detección en pantalla con un esqueleto dibujado.

## Tecnologías

- `@mediapipe/tasks-vision` (Hand Landmarker, modo VIDEO).
- Canvas 2D para el video en espejo y el esqueleto.
- HTML, CSS y JavaScript; GitHub Pages.

## Uso

1. Abrir en Chrome, presionar **Activar cámara** y aceptar el permiso.
2. Mostrar una mano frente a la cámara.

No necesita instalación. Para correrlo en local hay que servir la carpeta con un servidor (por ejemplo `npx serve`), porque la cámara no funciona abriendo el archivo directo.

## Cómo funciona

```mermaid
flowchart LR
  C["Cámara"] --> M["MediaPipe: 21 puntos de la mano"]
  M --> D{"¿Punta del dedo más arriba que su articulación media?"}
  D -->|"sí"| U["Dedo levantado"]
  D -->|"no"| B["Dedo abajo"]
  U --> N["Cuenta de dedos en pantalla"]
  B --> N
```

## Proceso

1. **Prueba de cámara:** video en espejo en un canvas.
2. **Detección:** carga del modelo Hand Landmarker y dibujo de los 21 puntos y sus uniones.
3. **Regla de conteo:** comparar la punta de cada dedo con su articulación; el pulgar se compara de lado.
4. **Uso posterior:** la misma detección se reutilizó en la realidad aumentada (la mano como marcador) y en el proyecto final.

Historial de cambios: https://github.com/Pclarow/mediapipe-manos/commits/main

## Archivos

```
mediapipe-manos/
├── README.md
└── index.html   cámara, detección y conteo
```
