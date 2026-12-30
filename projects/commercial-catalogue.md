# Catálogo comercial interactivo

- **Estado:** en desarrollo, con una versión de prueba publicada.
- **Tecnologías:** Astro, TypeScript, Tailwind CSS, Three.js, GSAP, Node.js.

### [Abrir la versión de prueba →](https://distribucionesrogue.distribucionesrogue.workers.dev)

## Qué es

Una web de catálogo para una pequeña distribuidora de alimentación que sirve a la hostelería. Está pensada para quien compra en un bar, un restaurante, un hotel o un colegio: ver si tienen un producto y preguntar el precio, muchas veces desde el móvil.

La web no muestra precios y no tiene pagos ni cuentas de usuario.

## Qué se puede hacer

- Recorrer el catálogo, organizado en 17 familias.
- Buscar productos sin preocuparse por los acentos ni las mayúsculas.
- Apartar varios productos y preparar un solo mensaje de WhatsApp para pedir precio.
- Descargar el catálogo en PDF.
- Pedir el alta como cliente con un formulario que redacta el mensaje.

Además, al bajar por el catálogo se abre una caja en 3D y salen productos que llevan a su familia. En ordenador, la portada tiene una animación de una botella de aceite que avanza con el desplazamiento.

![Página del catálogo en ordenador: título «Catálogo» y una caja de cartón en 3D, cerrada y precintada, con el logotipo de la distribuidora](../assets/web-caja-3d.png)

*La entrada del catálogo: esta caja en 3D se abre al bajar.*

| Buscar y apartar productos | Alta de clientes |
| :---: | :---: |
| <img src="../assets/web-movil-consulta.png" width="300" alt="Catálogo en el móvil: lista de chorizos con dos productos marcados, barra «Tu consulta» con el botón «Pedir precios» y una caja en 3D con los dos productos"> | <img src="../assets/web-movil-alta.png" width="300" alt="Formulario «Hazte cliente» en el móvil, con los primeros campos y el aviso de que la web no guarda lo que se escribe"> |
| *Los productos apartados se juntan en una sola consulta.* | *La web no guarda los datos: el mensaje lo envía el propio visitante.* |

## Cómo está hecho

Es una web estática hecha con Astro y publicada en Cloudflare. Usa Tailwind CSS para los estilos, GSAP para las animaciones y Three.js para el 3D. Partió de la plantilla abierta [ScrewFast](https://github.com/mearashadowfax/ScrewFast) (licencia MIT), recortada y adaptada.

## Decisiones técnicas

- **Sin precios, y comprobado.** La compilación se detiene si aparece un precio en el código o en la web generada.
- **Datos validados.** Cada producto es un archivo. Si tiene un campo no previsto o una familia mal escrita, la compilación falla.
- **Una sola fuente.** El PDF se genera en cada compilación con los mismos datos que la web.
- **3D solo cuando conviene.** Hay una imagen fija como alternativa sin JavaScript o WebGL, con ahorro de datos, en equipos con poca memoria o en pantallas muy pequeñas.
- **Menos movimiento.** Si el visitante lo pide en su sistema, la caja aparece ya abierta y las animaciones se detienen.
- **Sin servidor propio para las consultas.** La lista apartada se guarda en el navegador y los mensajes se abren en WhatsApp o en el correo.

## Resultados medidos

- En la web de prueba, el 30/12/2026, la portada descargó unos **2 MB** antes de empezar a bajar (Microsoft Edge sin ventana, 1440×900, sin caché). Recorriéndola entera, unos 7 MB.

Los registros del proyecto recogen además estas mediciones de desarrollo, que no se han repetido:

- La carga inicial de la portada en ordenador bajó de unos 11,8 MB a 2 MB.
- La puntuación de rendimiento móvil de Lighthouse subió de 89 a 98 al aligerar la lista del catálogo. Esta medición es anterior a la caja en 3D.

## Mi contribución y uso de IA

Definí los requisitos y coordiné el diseño, el desarrollo y la revisión. Varias decisiones de diseño las tomó el negocio. La programación y la revisión se han hecho con ayuda de herramientas de IA.

## Qué falta

- Probarla en móviles y tabletas reales, sobre todo la fluidez del 3D.
- Revisar la lista de productos con el negocio.
- Poner las fotografías definitivas: algunas son provisionales y varias familias aún no tienen.
- Completar el horario y las zonas de reparto.
- Conectar el dominio definitivo.

El código es privado.
