# ERP de gestión empresarial

Programa web de gestión para una empresa que compra, almacena y reparte alimentación. Reúne en un solo sitio los pedidos, el almacén, el reparto, las facturas y los cobros.

- **Estado:** en desarrollo. Todavía no está instalado en el negocio.
- **Tecnologías:** Python, Django, PostgreSQL, HTMX, HTML/CSS y Docker Compose.
- **Mi papel:** requisitos, prioridades, coordinación del desarrollo con IA y revisión.

> Las capturas son del programa en funcionamiento, con una empresa, clientes, productos y precios ficticios. El código es privado.

## Qué se puede hacer

**Ver el trabajo del día.** Cada persona entra con su usuario y ve lo que tiene pendiente y los avisos de su puesto.

![Pantalla de inicio de Oficina con los pedidos por servir, los albaranes de hoy y los avisos de cobros y almacén](../assets/erp-inicio.png)

**Tomar un pedido con el teclado.** Se escribe parte del nombre, se pulsa Intro y el programa propone el precio de ese cliente.

![Pedido nuevo para un hotel ficticio, con tres artículos y el buscador de artículos abierto](../assets/erp-pedido.png)

**Preparar el reparto.** Al servir los pedidos se crean los albaranes, que se agrupan por ruta: qué hay que cargar y en qué orden se entrega. Cada repartidor ve solo sus rutas.

![Hoja de carga y hoja de ruta de una ruta de ejemplo, vistas por su repartidora](../assets/erp-reparto.png)

**Seguir un lote.** Si no se elige otro, sale primero el lote que caduca antes, y queda anotado a qué clientes se ha servido cada uno.

![Ficha de un lote con su entrada, sus salidas y los clientes que lo recibieron](../assets/erp-lote.png)

**Facturar y cobrar.** Los albaranes se convierten en facturas con su IVA y sus vencimientos. Se pueden apuntar cobros parciales y recibos devueltos.

![Factura emitida a un cliente ficticio, con desglose de IVA y dos vencimientos](../assets/erp-factura.png)

También incluye compras a proveedores, inventarios, tarifas por cliente, informe de ventas y márgenes y documentos en PDF.

## Cómo está hecho

```mermaid
flowchart LR
    P[Pedido] -->|servir| A[Albarán]
    A -->|facturar| F[Factura]
    F --> C[Cobros]
    A -->|descuenta lotes| S[(Stock)]
    E[Compra a proveedor] -->|recibir| S
    A --> R[Hojas de reparto]
```

Es una aplicación Django con páginas generadas en el servidor y HTMX para las partes interactivas. Estas son las decisiones que más pesan:

- **Una factura emitida no se toca.** Lo impiden el programa y también PostgreSQL, con disparadores. Los errores se corrigen con una factura rectificativa y la numeración no deja huecos.
- **El stock sale de sus movimientos.** Cada entrada o salida queda registrada, así que se puede saber de dónde viene cada cifra.
- **Dos personas a la vez.** El programa bloquea el registro mientras lo cambia, para no servir, facturar ni cobrar dos veces lo mismo.
- **Acceso limitado.** Hay cuatro grupos (Oficina, Almacén, Reparto y Dirección), verificación en dos pasos y bloqueo tras varios intentos fallidos.
- **Permisos mínimos en la base de datos.** El programa se conecta con un usuario que puede trabajar con los datos, pero no cambiar las tablas ni quitar sus protecciones.
- **Copias cifradas.** Hay guiones para hacer copias de seguridad con restic y para probar que se pueden restaurar.

## Pruebas

El proyecto tiene 485 pruebas automáticas. En la ejecución del 30/12/2026 con PostgreSQL pasaron 478 y 7 se omitieron porque son propias de SQLite o ya están cubiertas por otra prueba. No falló ninguna.

Comprueban, entre otras cosas, los importes, los permisos de cada pantalla, el stock y qué ocurre cuando dos personas actúan a la vez.

## Qué hice yo y cómo usé la IA

Definí los requisitos y las prioridades del negocio, coordiné el desarrollo asistido por IA, revisé las iteraciones y fijé las comprobaciones de aceptación.

El código se ha escrito con ayuda de herramientas de IA. No lo presento como un trabajo programado a mano por mí solo.

## Estado y límites

- No se usa todavía en el negocio.
- El programa genera un registro de cada factura pensado para VeriFactu, el sistema de la Agencia Tributaria, pero el envío está desactivado. No se ha probado con la Agencia Tributaria ni está certificado.
- Faltan, entre otras cosas, las remesas bancarias y la puesta en marcha.
