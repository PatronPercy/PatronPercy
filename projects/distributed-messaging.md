# Servicio de mensajería distribuida

Proyecto de un equipo de dos personas · 2026

Un sistema de chat sencillo que combina tres formas de comunicación: sockets TCP, ONC-RPC y un servicio web SOAP.

**[Código fuente y demo con Docker](https://github.com/PatronPercy/distributed-messaging)**

## Mi contribución

Mi trabajo incluyó el envío de adjuntos, el registro de operaciones y la integración con SOAP.

## Qué hace

Los usuarios se registran, se conectan, envían mensajes y archivos adjuntos, y consultan quién está conectado. Los mensajes para usuarios desconectados se guardan y se entregan cuando vuelven. Un servicio aparte registra cada operación.

## Arquitectura

```mermaid
flowchart LR
  A[Cliente en Python] -- TCP --> S[Servidor concurrente en C]
  S -- ONC-RPC --> L[Servidor de registro en C]
  A -- SOAP --> N[Normalizador de texto en Python]
  A -- "TCP, entre clientes" --> B[Otro cliente]
```

## Decisiones de diseño

- Un hilo por conexión; un mutex y una variable de condición entregan cada socket a su hilo de forma segura.
- Un segundo mutex impide que dos hilos entreguen los mismos mensajes pendientes.
- Si el normalizador no responde, el cliente normaliza el texto por su cuenta.
- El código RPC se genera con `rpcgen` a partir de un único archivo de interfaz.

## Pruebas

La versión publicada tiene 36 pruebas automáticas. Cubren la entrega, los mensajes pendientes, los clientes simultáneos, la transferencia de archivos, el registro RPC, el servicio SOAP y los datos malintencionados. Es un prototipo local, no un servicio de mensajería para producción.

## Próximos pasos

Añadir autenticación y cifrado. En la versión publicada, las descargas entre clientes ya están limitadas a una carpeta compartida.

## Uso de IA

Usé herramientas de IA como ayuda en mi parte del código. En la versión publicada, el cliente de Python, las funciones de red y las pruebas se escribieron de nuevo, también con ayuda de IA.

## Tecnologías

C (sockets, pthreads) · Python · ONC-RPC · SOAP (spyne, zeep) · Make
