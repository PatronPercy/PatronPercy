# Otros proyectos en equipo

Tres trabajos hechos en pareja. Los describo sin publicar su código.

## Predicción de depósitos bancarios

Un modelo que predice si un cliente contratará un depósito. Comparamos cinco tipos de modelo con validación cruzada: vecinos más cercanos, árboles de decisión, modelos lineales, máquinas de vectores de soporte y bosques aleatorios.

- **Resultado:** el elegido, un bosque aleatorio, alcanzó un F1 en torno a 0,85 con datos reservados para la prueba final.
- **Límite:** usa la duración de la llamada, que solo se conoce al colgar. Por eso no sirve para decidir de antemano a quién llamar.
- **Mi parte:** los modelos lineales, las máquinas de vectores de soporte y el bosque aleatorio.

Python · scikit-learn

## Agrupar estrellas sin etiquetas

Agrupamos 240 estrellas según sus características, sin decirle al programa de qué tipo es cada una.

- **Resultado:** K-Means con seis grupos separó algo mejor que el agrupamiento jerárquico (coeficiente de silueta de 0,65 frente a 0,61). Trabajamos con dos componentes principales, que conservan el 85,3 % de la varianza. También probamos DBSCAN.
- **Límite:** los grupos solo coinciden en parte con los tipos de estrella conocidos.
- **Mi parte:** las pruebas de agrupamiento y las conclusiones.

Python · scikit-learn

## Operaciones bancarias en Python

Una biblioteca que valida cuentas IBAN y gestiona transferencias, depósitos y saldos. Pasó por tres versiones; la última tiene 29 pruebas automáticas, que pasan, y análisis del código con Pylint.

- **Mi parte en la última versión:** trabajé en aplicar el patrón Singleton al gestor de cuentas y al almacenamiento, y en sus pruebas.

Python · unittest · Pylint

## Uso de IA

En los dos trabajos de aprendizaje automático usamos herramientas de IA para entender conceptos, resolver errores y organizar el trabajo.
