# RutaExpress

Plataforma de logística de última milla que se vende o alquila a empresas de reparto. Sigue cada paquete por escaneo, desde que el vendedor lo prepara hasta que se entrega o se devuelve, y da al repartidor un mapa con sus paquetes, las zonas de carga y descarga, las restricciones de calles y varias formas de enrutar, incluido un asistente IA.

El proyecto está en fase de diseño. Todavía no hay código.

## Módulos

- **Control de paquetes**: alta de envíos, etiquetado, palés y cajas con QR, recepción en nave, estados, incidencias y caducidad.
- **Inteligencia de rutas**: mapa, modos de enrutado combinables, asistente IA, geocodificación, optimización, zonas de carga y avisos colaborativos de calle.
- **Gestión de flota y nave**: área de manager, reparto de paquetes entre repartidores, ubicaciones con QR y tickets de faltas.

## Usuarios

Administrador de la empresa cliente, managers de nave, personal de nave, repartidores (asalariados o autónomos), vendedores (portal web o API) y destinatarios (página de seguimiento).

## Documentación

| Documento | Estado |
| --- | --- |
| [Especificación funcional](docs/especificacion-funcional.md) | Aprobada el 21-12-2026 |

Idiomas de la aplicación: español, catalán e inglés. Lanzamiento previsto: Cataluña, después España y más adelante Europa.

## Metodología

El proyecto avanza por fases que se aprueban una a una: definición del producto, especificación funcional, diseño UX/UI, arquitectura técnica, planificación mediante issues y desarrollo controlado. Solo se programa lo que tiene un issue aprobado.
