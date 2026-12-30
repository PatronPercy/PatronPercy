# RehaBlade: rehabilitación del brazo como juego en dos pantallas

Proyecto en equipo · 2026 · prototipo evaluado con usuarios

El jugador sujeta el móvil como si fuera una espada y corta esferas en una pantalla más grande. El movimiento del móvil y el seguimiento de la postura con la webcam controlan el juego; la voz y la vibración completan la interacción.

**[Código fuente, jugable con el ratón](https://github.com/PatronPercy/rehablade)**

## Mi contribución

Es un proyecto en equipo. Contribuí a la primera versión del mando móvil y de la pantalla de juego, y participé en la evaluación con usuarios. La integración final del seguimiento con webcam fue un trabajo del equipo.

## Cómo funciona

```mermaid
flowchart LR
  P["Móvil: movimiento, voz, vibración"] <--> S[Servidor Node.js]
  S <--> G["Pantalla: escena 3D, colisiones, postura con webcam"]
```

- Tres niveles de dificultad y cuatro tipos de esfera, con distinta fuerza de golpe.
- Calibración y órdenes de voz en español.
- El servidor valida y reenvía los eventos; la pantalla de juego contiene las reglas.

## Evaluación con usuarios

Seis adultos sanos hicieron el papel de usuarios en rehabilitación.

- Todos valoraron de forma positiva la usabilidad y la dificultad de los niveles.
- 5 de 6 notaron que trabajaban las articulaciones previstas.
- La calibración confundió a la mayoría.
- Las salas muy luminosas o con reflejos podían interrumpir el seguimiento de la postura.

Una muestra tan pequeña sirve para detectar problemas de usabilidad. No dice nada sobre el efecto terapéutico.

## Uso de IA

Las herramientas de IA ayudaron con partes del código, como la escena 3D, con la depuración y con la preparación de la versión publicada.

## Tecnologías

Node.js · Express · Socket.IO · Three.js · MediaPipe Pose · API del navegador para movimiento, voz y vibración
