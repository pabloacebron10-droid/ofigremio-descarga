# OfiGremio · acceso a la aplicación

## Qué es OfiGremio

Sistema de gestión para autónomos y profesionales técnicos: fontanería, electricidad, climatización, cerrajería y reformas.

- Presupuestos y partes de trabajo desde el móvil, con catálogo de materiales por gremio.
- Firma manuscrita del cliente en pantalla y fotos de la intervención, incluidas en el PDF.
- Vista de escritorio para la oficina y vista de tarjetas para trabajar en obra.
- Numeración de documentos y resumen de IVA pensados para la fiscalidad española.

Tecnología: Python en el servidor; HTML, CSS y JavaScript en el cliente; Docker para el despliegue.

El código es privado porque OfiGremio es un producto comercial. Autor: [Pablo Acebrón](https://github.com/pabloacebron10-droid).

**[Abrir OfiGremio en la nube](https://ofigremio-production.up.railway.app)**

La aplicación actual se utiliza desde el navegador del ordenador, móvil o tablet.
No necesitas descargar los ZIP antiguos, instalar Python ni arrancar un servidor
en tu ordenador para acceder a la versión cloud.

## Añadir un acceso a tu dispositivo

1. Abre el enlace de OfiGremio y utiliza tu cuenta de empresa.
2. Si tu navegador ofrece «Instalar aplicación» o «Añadir a pantalla de inicio»,
   puedes crear un acceso directo desde ese menú.
3. En iPhone/iPad, abre la app en Safari y utiliza Compartir → Añadir a pantalla
   de inicio. En Android, utiliza el menú del navegador compatible.

Ese acceso abre la versión web; no instala la antigua edición local. La capacidad
sin conexión depende de las funciones implementadas y validadas en cada versión.
No se promete funcionamiento completo sin red ni sincronización automática de
instalaciones antiguas.

## Datos y descargas anteriores

La edición cloud usa servicios de servidor y almacenamiento configurados para la
plataforma. Ya no corresponde describirla como «0 % de datos en servidores ajenos».
La conexión de almacenamiento no sustituye una política de backups y recuperación.

Los ZIP 4.2.1 de este repositorio se conservan como **archivo de la edición local**,
publicada antes de la arquitectura cloud. No representan la versión actual, no se
recomiendan para dar de alta nuevos usuarios SaaS y no se conectan automáticamente
a tu cuenta cloud. Consulta [el archivo de la edición local](LEGACY_LOCAL.md) si
necesitas identificar una instalación existente.

No publiques bases de datos, documentos de clientes, licencias ni credenciales en
issues o archivos de este repositorio. La migración de una instalación local debe
planificarse preservando sus datos y relaciones; copiar un ZIP no la realiza.

## Estado del producto

Este repositorio es un punto público de acceso y documentación. Las versiones
locales antiguas no certifican el estado de la aplicación cloud. La validación
fiscal remota, los pagos, las funciones offline y cualquier nueva distribución
requieren sus comprobaciones específicas; no se anuncia homologación fiscal ni
activación de pagos garantizada desde esta página.
