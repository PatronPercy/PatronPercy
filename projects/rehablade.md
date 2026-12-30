# RehaBlade: rehabilitación del brazo como juego en dos pantallas

Proyecto de un equipo de tres personas · 2026 · prototipo

El jugador sujeta el móvil como si fuera una espada y corta esferas en una pantalla más grande. El movimiento del móvil controla el juego y, de forma opcional, la webcam sigue la postura. La voz y la vibración completan la interacción.

**[Código fuente, jugable con el ratón](https://github.com/PatronPercy/rehablade)**

## Mi contribución

Escribí la primera versión del mando móvil y de la pantalla de juego. El servidor, la interfaz, la mayor parte del desarrollo posterior y el seguimiento con webcam los hizo el resto del equipo.

## Cómo funciona

```mermaid
flowchart LR
  P["Móvil: movimiento, voz, vibración"] <--> S[Servidor Node.js]
  S <--> G["Pantalla: escena 3D, colisiones, postura con webcam (opcional)"]
```

- Tres niveles de dificultad y cuatro tipos de esfera, con distinta fuerza de golpe.
- Calibración y órdenes de voz en español.
- El servidor valida y reenvía los eventos; la pantalla de juego contiene las reglas.

## Estado

Es un prototipo, no un producto sanitario. La versión publicada se puede jugar con el ratón y tiene 12 pruebas automáticas. En ella la webcam está apagada salvo que se pida, y no se ha vuelto a probar con un móvil real, la voz ni la webcam.

## Uso de IA

Las herramientas de IA ayudaron con partes del código, como la escena 3D, con la depuración y con la preparación de la versión publicada.

## Tecnologías

Node.js · Express · Socket.IO · Three.js · MediaPipe Pose · API del navegador para movimiento, voz y vibración
