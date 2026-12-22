# RutaExpress · Especificación funcional (Etapa 2)

Versión aprobada el 21-12-2026.

## Estado del documento

Este documento está APROBADO en su conjunto desde el 21-12-2026. Recoge las decisiones que tomaste el 21-12-2026 sobre los 12 puntos abiertos y las convierte en comportamiento funcional.

Cada apartado distingue tres estados:

- **Aprobado**: lo has decidido tú, con tus palabras. Solo cuenta como aprobada la idea que dijiste, no el detalle que he redactado alrededor.
- **Propuesta**: detalle redactado por Claude. Todas las propuestas quedaron aprobadas el 21-12-2026, así que ya no queda ninguna marcada en el documento.
- **Decisión pendiente**: falta información o hay varias opciones. Se indican las alternativas y una recomendación.

| Id | Decisión | Estado | Qué falta |
| --- | --- | --- | --- |
| D-01 | Datos del vendedor por portal web (altas una a una) y API, con validación de dirección | Aprobado | Nada |
| D-02 | RutaExpress da a la empresa su propio sistema de identificación | Aprobado | Nada |
| D-03 | Etiqueta RutaExpress impresa y pegada por el vendedor (modo A) | Aprobado | Nada |
| D-04 | Rutas no automáticas: mapa al escanear, modos combinables y asistente IA | Aprobado | Nada |
| D-05 | Zonas de carga y restricciones de fuentes oficiales; primero Cataluña, luego España, después Europa | Aprobado | Nada |
| D-06 | Palé y cajas con QR; escanear el palé confirma todo | Aprobado | Nada |
| D-07 | Caducidad configurable por empresa desde el área de manager | Aprobado | Nada |
| D-08 | Varias naves por empresa, configurable | Aprobado | Nada |
| D-09 | Una cuenta por repartidor y por empresa | Aprobado | Nada |
| D-10 | Destinatario como invitado por enlace de correo: seguimiento, franja de una hora, consultas a la empresa y chat anónimo con el repartidor | Aprobado | Nada |
| D-11 | Se mantienen la optimización de rutas y la geocodificación | Aprobado | Nada |
| D-12 | Restricciones de calles y mapa del repartidor en el MVP | Aprobado | Nada |
| D-13 | Repositorio vaciado | Aprobado | Hecho el 21-12-2026 |
| D-14 | App en español, catalán e inglés, con selector en Ajustes | Aprobado | Nada |
| D-15 | El manager reparte, con sugerencias, ubicaciones con QR y tickets de faltas | Aprobado | Nada |
| D-16 | Marcadores universales y de empresa y etiquetas de aviso; 5 confirmaciones | Aprobado | Nada |
| D-17 | Horarios de PUDO de un servicio externo, corregidos por los repartidores | Aprobado | Proveedor de datos, en la arquitectura |
| D-18 | Menú de reglas de prioridad en el área de manager | Aprobado | Nada |
| D-19 | Tres roles en la misma app (dirección de nave, mozo, repartidor), cada uno ve solo lo suyo | Aprobado | Nada |
| D-20 | Datos para confirmar cada forma de entrega | Aprobado | Nada |
| D-21 | Furgonetas con matrícula, asignadas por la dirección, con cambio diario y registro | Aprobado | Nada |
| D-22 | La dirección no ve GPS en directo: estadísticas, fallos y horas de cada gestión | Aprobado | Nada |
| D-23 | Tema claro, oscuro o automático en Ajustes | Aprobado | Nada |
| D-24 | Inicio de sesión para todos, registro de acciones y cambio entre cuentas guardadas | Aprobado | Nada |
| D-25 | Vendedor invitado por correo, con su interfaz de envíos y recepción aceptada por el distribuidor | Aprobado | Nada: una sola cuenta con sus empresas separadas |
| D-26 | Códigos anidados: escanear la caja o el palé registra todo su contenido | Aprobado | Nada |
| D-27 | «Comunicación con clientes» en el área de manager | Aprobado | Nada |
| D-28 | Rutas por código postal, zona por ruta, antiguos primero y petición de carritos a los mozos | Aprobado | Cómo guiar el orden de los antiguos (más adelante) |
| D-29 | El vendedor genera sus claves de la API en su portal | Aprobado | Nada |

## 1. Visión y alcance

RutaExpress es una plataforma que se vende o alquila a empresas de reparto de última milla, con backend propio. Sigue cada paquete por escaneo desde que el vendedor lo prepara hasta que se entrega o se devuelve. **Aprobado** (17-12-2026).

El valor diferencial es el día del repartidor: un mapa con sus paquetes, las zonas de carga y descarga y las restricciones de calles, más varias formas de enrutar según el objetivo del día, incluido un asistente IA por voz o texto. **Aprobado** (21-12-2026, puntos 4, 10 y 11).

Tres módulos, como en la visión original:

- **Control de paquetes**: alta de envíos, etiquetado, palés, recepción en nave, estados, incidencias y caducidad.
- **Inteligencia de rutas**: mapa, modos de enrutado, asistente IA, geocodificación, optimización, zonas de carga y restricciones.
- **Gestión de flota**: repartidores, vehículos, asignación de rutas y seguimiento.

Queda fuera: la importación de listados por copiar y pegar o archivo (eliminada el 17-12-2026), y cualquier función que no aparezca en este documento.

## 2. Actores, roles y cuentas

Cada persona tiene una cuenta por empresa cliente: un repartidor que trabaje para dos empresas tiene dos cuentas, para que la vida de cada paquete quede ligada a una sola empresa. **Aprobado** (punto 8).

Dentro de la empresa hay solo tres roles: dirección de nave, mozo de almacén y repartidor. Todos usan la misma aplicación, pero cada uno ve y gestiona solo lo que le corresponde; por ejemplo, un mozo no tiene la opción de entregar un paquete. Manager y administrador son el mismo rol, y un manager puede supervisar a otro. **Aprobado** (21-12-2026). En este documento, «personal de nave» equivale a mozo de almacén.

| Actor | Qué hace en RutaExpress | Acceso | Estado |
| --- | --- | --- | --- |
| Dirección de nave (manager o administrador) | Configura naves, usuarios y furgonetas; reparte paquetes entre repartidores, marca prioridades, configura plazos y reglas, supervisa | App, en ordenador, tablet o móvil | Aprobado |
| Mozo de almacén | Recibe palés y paquetes, los coloca en su ubicación, gestiona incidencias | App en móvil Android o iPhone, o en PDA (Zebra, Honeywell u otras) | Aprobado |
| Repartidor (asalariado o autónomo) | Recoge su carga, ve el mapa, enruta, entrega, registra incidencias y avisos de calle | App en móvil propio o de empresa, Android o iPhone | Aprobado |
| Vendedor (externo) | Da de alta envíos, etiqueta y agrupa paquetes en palés | Portal web o API | Aprobado |
| Destinatario (externo) | Consulta el estado del paquete y hace consultas | Página de seguimiento | Aprobado |

No hay rol de jefe de tráfico por ahora: sus tareas las hace el manager de nave. **Aprobado** (21-12-2026).

El área de manager la usan todas las personas que gestionan la nave, que en una empresa pueden ser unas 20, cada una con su propio inicio de sesión. **Aprobado** (21-12-2026). En esta versión todas tienen los mismos permisos dentro de su nave; los permisos por persona quedan para más adelante.

### Cuentas y registro de acciones

**Aprobado** (21-12-2026):

1. Dirección de nave, mozos, repartidores y vendedores entran siempre con su propio inicio de sesión.
2. Todo lo que hace cada cuenta queda registrado, para saber quién hizo cada gestión.
3. Desde su cuenta, cualquier usuario puede cambiar a otra cuenta guardada en el mismo dispositivo desde su foto o identificador de usuario: ve las cuentas abiertas en ese dispositivo y elige otra. En el dispositivo habitual de esa cuenta solo pide la contraseña; en un dispositivo nuevo pide además el código de verificación. Si el cambio se muestra como desplegable sobre la foto o como apartado propio se decide en el diseño.

### Alta y gestión de usuarios

**Aprobado** (22-12-2026):

1. Al contratar RutaExpress, la empresa da de alta a su primer usuario de dirección. Ese usuario invita al resto: otros usuarios de dirección, mozos y repartidores.
2. La dirección crea cada cuenta con el correo electrónico del trabajador. Le llega un correo para poner su contraseña, y desde entonces su correo es su identificador de inicio de sesión.
3. La dirección controla los usuarios: crea cuentas para trabajadores nuevos y desactiva las de quien deja la empresa.
4. Una cuenta desactivada no puede entrar, pero su historial se conserva. Cuánto tiempo se guardan los registros (1 a 5 años, por ejemplo) se definirá más adelante.
5. La dirección ve todos los registros de la nave y de todos sus trabajadores, incluido quién hizo qué con cada paquete.

### Inicio de sesión

**Aprobado** (22-12-2026):

1. Todos los usuarios (dirección, mozos, repartidores y vendedores) entran con correo electrónico y contraseña.
2. La contraseña tiene de 8 a 20 caracteres, con al menos una mayúscula, una minúscula, un número y un carácter especial.
3. Al entrar desde un dispositivo donde esa cuenta nunca ha iniciado sesión, se envía un código de 6 cifras al correo de la cuenta y hay que escribirlo en la app. En el dispositivo habitual solo se pide la primera vez.
4. La sesión no se cierra sola, tampoco en las PDA compartidas por turnos. Solo se cierra con «Cerrar sesión» en el apartado Yo o al cambiar a otra cuenta.

**Recuperar la contraseña**, para todos los roles:

1. Debajo del inicio de sesión hay un botón «Restablecer contraseña».
2. El usuario escribe el correo asociado a su cuenta y recibe un código de verificación.
3. Escribe el código en la app.
4. Si es correcto, escribe la nueva contraseña dos veces y queda restablecida.

Mozos y repartidores también entran con correo electrónico y contraseña, como todos los demás; no hay PIN. **Aprobado** (22-12-2026).

Los autónomos trabajan desde la nave de la empresa que los contrata y usan la misma app que un repartidor asalariado. **Aprobado** (17-12-2026).

## 3. Organización: empresas cliente y naves

Una empresa cliente puede tener una o varias naves, y la plataforma se configura para cada caso. **Aprobado** (punto 7).

Reglas:

1. Cada empresa cliente está aislada: no ve paquetes, usuarios ni rutas de otra empresa.
2. Cada nave pertenece a una sola empresa y tiene nombre, dirección y horario.
3. Cada usuario de nave y cada repartidor está asignado a una o varias naves de su empresa.
4. Un paquete está siempre en una nave concreta o en tránsito entre dos naves.
5. El traslado entre naves se registra con dos escaneos: salida en la nave de origen y llegada en la de destino. Mientras tanto el paquete está en estado «En tránsito entre naves».
6. Una empresa con una sola nave no ve las opciones de traslado.

## 4. Entrada de datos del vendedor

El vendedor da de alta sus envíos en un portal web, y las tiendas online pueden enviarlos por API. **Aprobado** (punto 1).

Campos mínimos de un envío:

| Campo | Obligatorio | Para qué sirve |
| --- | --- | --- |
| Referencia del pedido del vendedor | Sí | Que el vendedor y la empresa hablen del mismo envío |
| Nombre del destinatario | Sí | Entrega y seguimiento |
| Dirección completa y código postal | Sí | Geocodificación y mapa |
| Correo electrónico del destinatario | Sí | Enviar el enlace de seguimiento |
| Tipo de entrega: domicilio o punto de recogida (PUDO) | Sí | Enrutado y modo «PUDOs antes del cierre» |
| Número de bultos | Sí | Un código por bulto |
| Peso y medidas | No | Carga de la furgoneta |
| Prioridad | No | Modo «Prioridades primero» |
| Observaciones de entrega | No | Indicaciones al repartidor |

El portal solo admite altas una a una; el volumen entra por la API de la tienda del vendedor. **Aprobado** (21-12-2026).

Toda dirección se valida al darla de alta. **Aprobado**. Detalle: el sistema geocodifica la dirección; si no la encuentra o la encuentra con dudas, el vendedor tiene que corregirla o confirmarla expresamente antes de guardar. Por API, el envío se acepta pero queda marcado «Dirección sin validar» y el vendedor lo ve en su portal.

### Cuenta e interfaz del vendedor

**Aprobado** (21-12-2026):

1. La dirección de nave de la empresa de reparto invita al vendedor por correo electrónico. Al aceptar la invitación se crea su usuario de vendedor.
2. El vendedor tiene su propia interfaz y solo puede hacer lo suyo: escanear los paquetes que va a enviar, agruparlos en cajas, en palés, en jaulas o directamente en un palé, y marcar el envío como enviado a su distribuidor.
3. El distribuidor acepta la recepción, y los dos ven en todo momento cómo va cada envío. Por ejemplo, la tienda de zapatos Manolo envía X bultos a la distribuidora José Luis, José Luis los acepta y Manolo ve que se han aceptado.
4. Cualquier reclamación entre los dos se basa en lo registrado. Si se envían 1.000 paquetes y se reciben 999, queda el rastro para averiguar qué ha pasado.
5. El vendedor genera sus claves de la API en su portal. Aprobado por recomendación de Claude, porque lo dejaste a su elección.
6. Un vendedor que trabaja con varias empresas de reparto tiene una sola cuenta. Dentro de ella ve la lista de empresas con las que trabaja, y cada una tiene su espacio separado, con su información y sus herramientas para gestionar paquetes y envíos. **Aprobado** (22-12-2026).

### Prioridad

La prioridad la marca el manager de nave, a mano o con reglas automáticas. **Aprobado** (21-12-2026).

El área de manager tiene un menú con muchas reglas de prioridad automática, y cada empresa activa las que quiera con sus valores. Un paquete que no se ha podido entregar un día no pasa a prioritario solo por eso. **Aprobado** (21-12-2026). Primeras reglas del menú:

| Regla | Ejemplo |
| --- | --- |
| Por días en nave | Un paquete con 5 días en la nave pasa a prioritario |
| Por vendedor o tipo de cliente | Todo lo de empresas externas que pagan el transporte (por ejemplo, Amazon o Inditex) es prioritario |
| Por código postal | Todos los paquetes de un código postal concreto son prioritarios |

El paquete prioritario se ve con un distintivo en todas las pantallas. El distintivo indica el motivo, por ejemplo «5 días en nave» o «Cliente externo». Amazon y otros grandes operadores no publican sus reglas internas de prioridad, así que el menú se basa en tu experiencia en nave.

## 5. Identificación y etiquetado de paquetes

RutaExpress da a cada empresa cliente su propio sistema de identificación (QR, ID o código de barras) para que todo funcione con la app, sea cual sea la etiqueta con la que llegue el paquete. **Aprobado** (punto 2).

El vendedor imprime la etiqueta RutaExpress desde el portal y la pega en cada paquete antes de agruparlo en el palé. No se usa el código que trae el paquete de otro operador ni se reetiqueta en la nave como método normal. **Aprobado** (21-12-2026, modo A).

Reglas comunes:

1. Cada bulto tiene un identificador RutaExpress único dentro de su empresa.
2. La etiqueta RutaExpress muestra el QR, el identificador en texto, el código postal y la nave de destino.
3. Si una etiqueta llega dañada o ilegible, el personal de nave reimprime la misma etiqueta buscando el paquete por la referencia del vendedor. Es una excepción, no un modo de trabajo.

## 6. Agrupación en palés y recepción en nave

El vendedor agrupa sus paquetes en un palé con un QR exterior, y al escanear ese QR en la nave se registran todos los paquetes del palé como llegados. La «recogida» se registra en ese momento, al llegar a la empresa transportista, no en casa del vendedor. **Aprobado** (punto 5).

Tu idea coincide con el estándar del sector: el código de palé GS1 SSCC, unido a un aviso de expedición que lista su contenido, permite recibir escaneando solo el palé ([GS1](https://www.gs1.org/standards/gs1-logistic-label-guideline), [ecosio](https://ecosio.com/en/blog/what-is-a-desadv-with-sscc/)). Que RutaExpress pueda leer también códigos SSCC es una **mejora prevista** para más adelante.

Flujo:

1. En el portal, el vendedor crea un palé para una nave de destino.
2. Escanea cada paquete con el móvil o los marca en la lista. El portal muestra el contador.
3. Cierra el palé. El sistema genera el QR del palé y el vendedor lo imprime y lo pega fuera del film.
4. Un palé cerrado no se puede modificar. Para cambiarlo hay que reabrirlo, lo que anula el QR anterior y genera uno nuevo.
5. En la nave, el personal escanea el QR del palé y todos sus paquetes pasan a «Recibido en nave».
6. Los paquetes que llegan sueltos se escanean uno a uno.

Dentro del palé los paquetes van en cajas apiladas, y el palé se cierra. Escanear el QR del palé confirma todos sus paquetes. Un paquete escaneado que no esté en su caja y su palé es un error de quien empaqueta: el vendedor tiene que encontrarlo. **Aprobado** (21-12-2026).

Detalle: si en la nave falta un paquete de un palé recibido, el personal registra la incidencia «Falta en palé». El vendedor la ve en su portal con la referencia del paquete y el palé, para buscarlo en su almacén.

Cada caja lleva también su propio QR con la lista de paquetes que contiene, por seguridad. Si el QR del palé se lee, no hace falta leer las cajas; si el del palé se rompe o no se lee, se escanean las cajas. **Aprobado** (21-12-2026).

Cada paquete, cada caja y cada palé tienen un código único, unos dentro de otros. Escanear una caja registra todos los paquetes que contiene, y escanear un palé registra todos los paquetes de todas sus cajas. Sirve tanto para enviar como para recibir. **Aprobado** (21-12-2026).

## 7. Ciclo de vida y estados del paquete

El paquete avanza de estado con cada escaneo, desde el alta del vendedor hasta la entrega o la devolución. La idea es **Aprobada** (17-12-2026); los nombres y las transiciones son **Aprobados**.

```mermaid
flowchart LR
  A[Alta del envío] --> B[Agrupado en palé] --> C[Recibido en nave] --> D[Clasificado por ruta] --> E[En reparto] --> F[Entregado]
  A -- paquete suelto --> C
  E -- no entregado --> G[Incidencia]
  G -- otro intento --> C
  G -- plazo agotado --> H[Caducado] --> I[Devuelto al vendedor]
```

Alta del envío\
Agrupado en palé\
Recibido en nave\
Clasificado por ruta\
En reparto\
Incidencia\
Caducado\
Devuelto al vendedor\
Entregado\
paquete suelto\
no entregado\
otro intento\
plazo agotado\
devolución\
Propuesta pendiente de aprobación

Un paquete que no se entrega vuelve a la nave para otro intento; cuando agota el plazo, caduca y vuelve al vendedor.

| Estado | Qué lo provoca | Quién |
| --- | --- | --- |
| Alta del envío | Alta en el portal o por API | Vendedor |
| Agrupado en palé | Escaneo del paquete al meterlo en su caja y palé | Vendedor |
| Recibido en nave | Escaneo del palé, de la caja o del paquete suelto; también al volver de reparto sin entregar | Personal de nave o repartidor |
| En tránsito entre naves | Escaneo de salida hacia otra nave | Personal de nave |
| Clasificado por ruta | Escaneo del paquete y de la ubicación (carrito o estantería) donde se coloca | Personal de nave |
| Asignado a repartidor | El manager asigna la ubicación o el paquete a un repartidor | Manager |
| En reparto | Escaneo del carrito o de cada paquete al cargar la furgoneta | Repartidor |
| No localizado | Ticket de falta aprobado por el manager | Manager |
| En PUDO | Escaneo al dejarlo en el punto de recogida | Repartidor |
| Entregado | Confirmación de entrega con sus datos, o recogida en el PUDO | Repartidor o PUDO |
| Incidencia | Registro del motivo de no entrega | Repartidor o nave |
| Caducado | Fin de intentos o de días (apartado 11) | Sistema |
| Devuelto al vendedor | Escaneo de entrega al vendedor | Personal de nave o repartidor |

La prioridad no es un estado: es una marca del paquete que se ve en todos ellos.

### Confirmación de la entrega

Cada forma de entrega pide unos datos para poder demostrarla si el cliente reclama. **Aprobado** (21-12-2026).

| Entregado a | Datos que registra el repartidor |
| --- | --- |
| El destinatario en mano | Nombre y DNI, NIE o pasaporte |
| Un conviviente | Nombre y DNI, NIE o pasaporte |
| Un vecino | Solo tras llamar al destinatario ausente y que lo autorice; nombre del vecino, piso y puerta |
| Un comercio cercano | Nombre de la persona y nombre del comercio |
| Buzón | Foto del buzón con el paquete casi dentro, y foto de la etiqueta con el número de la casa o la fachada |

Si un envío exige firma, se pide además de estos datos.

Además: la app guarda automáticamente la hora y la ubicación GPS de cada entrega, y el destinatario recibe un aviso de dónde se ha dejado el paquete (vecino, comercio o buzón).

Aviso para la arquitectura: guardar números de DNI es un dato personal protegido por la normativa de protección de datos. En esa fase habrá que decidir cuánto tiempo se guarda y quién puede verlo.

## 8. Enrutado

Las rutas no se crean de forma automática: el repartidor elige cómo enrutar según el objetivo del día, con modos predefinidos o explicándoselo a un asistente IA por voz o por escrito. **Aprobado** (punto 4). La optimización de rutas y la geocodificación del proyecto antiguo se mantienen como base técnica. **Aprobado** (punto 10).

### 8.1 Mapa al escanear la carga

**Aprobado** (punto 4): al escanear sus paquetes, el repartidor ve un mapa con cada paquete en su punto de entrega. Detalle:

- Cada escaneo añade el punto al momento, con un contador de paquetes cargados.
- Los prioritarios y los PUDO se distinguen con un icono propio.
- Si una dirección no se ha podido geocodificar, el paquete aparece en una lista aparte «Sin ubicación» para que el repartidor la corrija.

### 8.2 Modos de enrutado

El apartado de enrutado está separado del mapa de carga. **Aprobado** (punto 4).

| Modo | Qué busca | Estado |
| --- | --- | --- |
| Prioridades primero | Entregar todos los prioritarios posibles y añadir los no prioritarios que quepan | Aprobado |
| PUDOs antes del cierre | Dejar los paquetes de punto de recogida antes de su hora de cierre | Aprobado |
| Orden por códigos postales | El repartidor ordena los CP (por ejemplo, primero 08212 y después otro) y la ruta se optimiza dentro de cada uno | Aprobado |
| Ruta más corta | Menor tiempo total, sin objetivo especial | Aprobado |

Reglas:

1. El sistema calcula la ruta con el modo elegido y la muestra en el mapa, con el orden de paradas y la hora estimada de cada una.
2. El repartidor puede mover o quitar paradas antes de empezar, y recalcular en cualquier momento del día.
3. Cada empresa decide qué modos tienen disponibles sus repartidores y cuál sale por defecto.

Se pueden combinar varios modos a la vez, por ejemplo prioridades y PUDOs. **Aprobado** (21-12-2026). El repartidor elige el orden de importancia de los modos combinados.

**Horarios de PUDO y negocios. Aprobado** (21-12-2026):

1. Se toman de Google Maps o de un servicio similar.
2. Los repartidores pueden corregir un horario erróneo desde la app.
3. La corrección se muestra a los demás repartidores para que la confirmen.
4. Cuando 10 repartidores coinciden en el mismo horario, se cambia para todos.

Aviso para la Etapa de arquitectura: las condiciones de Google Maps Platform no permiten guardar los datos de Places, como los horarios, salvo el identificador del lugar, y exigen mostrarlos sobre un mapa de Google ([Google](https://developers.google.com/maps/documentation/places/web-service/policies)). Guardar correcciones propias encima puede chocar con eso. Habrá que elegir proveedor en la arquitectura; OpenStreetMap, por ejemplo, sí permite guardar y corregir datos.

### 8.3 Asistente IA de rutas

El apartado de enrutado incluye un chat con una IA especializada en rutas. El repartidor le explica su objetivo por voz o por escrito y la IA tiene en cuenta las zonas de carga y descarga. **Aprobado** (puntos 4 y 11).

Ejemplo tuyo: «tengo que ir al 08212 porque tengo un prioritario, y luego quiero ir a otro CP que son todo urbanizaciones y es más fácil entregar más paquetes».

Reglas:

1. La IA propone una ruta y explica en pocas frases por qué; nunca la aplica sola. El repartidor la acepta, la modifica o pide otra.
2. La IA solo usa datos de la app: los paquetes cargados, el mapa, las zonas de carga, las restricciones y los horarios de PUDO.
3. La IA puede sugerir paradas agrupadas, por ejemplo: «aparca en la zona de carga de la calle X; tienes 5 paquetes a menos de 2 minutos a pie».
4. Responde en el idioma elegido en Ajustes.
5. Si no entiende el objetivo, pregunta en lugar de inventar una ruta.

### 8.4 Planificación del manager de nave

El manager de nave reparte los paquetes entre los repartidores, ayudado por un sistema inteligente. **Aprobado** (21-12-2026). Lo que pediste:

- Un estudio de los paquetes que hay en la nave y de los repartidores disponibles.
- Que salgan primero los paquetes más antiguos o los de más volumen.
- Ordenar los paquetes por código postal, juntar los iguales en sus zonas y ver cuántos hay.
- Que el manager asigne directamente los paquetes, sin que el repartidor tenga que escanear los 100 uno a uno.
- Que los paquetes de cada zona estén juntos y localizados, para que el repartidor solo coja su carrito.

Esto coincide con la clasificación por ruta habitual en el sector, donde cada paquete va directamente al carril o ubicación de su ruta ([Racklify](https://racklify.com/encyclopedia/query/route-based-sortation/)).

Funcionamiento:

1. **Rutas por código postal.** Cada ruta es un código postal o un grupo de códigos postales cercanos, por ejemplo 08530 y 08520. Es la base para empezar.
2. **Zonas de nave por ruta.** Cada ruta tiene su zona de almacenaje en la nave. Al escanear un paquete en la entrada, la app le dice al mozo en qué zona dejarlo.
3. **Los antiguos primero.** Los paquetes que llevan días en la nave tienen que salir antes que los recién llegados de la misma ruta, y estar en un sitio más accesible. La app guiará ese orden; el detalle se definirá más adelante.
4. **QR de carritos, jaulas y estanterías.** Los crean e imprimen la dirección de nave o los mozos.
5. **Vista de planificación.** El manager ve los paquetes de la nave agrupados por código postal, con cantidad, días en nave del más antiguo, prioritarios y volumen.
6. **Sugerencia de reparto.** El sistema propone qué rutas lleva cada repartidor, según antigüedad, prioridad, volumen y capacidad de su furgoneta. El manager la acepta o la cambia; nunca se aplica sola.
7. **Petición de carritos.** Antes de que empiecen los repartidores, el manager pide preparar los carritos de cada ruta. La petición aparece en la interfaz de los mozos con los paquetes que debe llevar cada carrito, cuántos son y cuáles son prioritarios.
8. **Preparación.** El mozo coge los paquetes de la zona, los escanea y los asigna a un carrito con su QR.
9. **Asignación.** El manager elige entre los carritos que existen en ese momento y asigna cada uno a un repartidor, por ejemplo el carrito X a David.
10. **Recogida.** El repartidor escanea el QR de su carrito y todos sus paquetes pasan a «En reparto» con él. El mapa del apartado 8.1 se llena igual que si los hubiera escaneado uno a uno.

**Faltas al recoger el carrito. Aprobado** (21-12-2026), con supervisión del manager:

1. El repartidor recoge el carrito de su ruta, por ejemplo con 100 paquetes, y al ordenarlos en la furgoneta los cuenta.
2. Si hay 98, marca en la app que le faltan 2 y que lleva 98. Eso abre un ticket que llega al área de manager, y el repartidor avisa al manager con un mensaje.
3. El manager da el visto bueno en su app: queda registrado que salió con 2 paquetes menos.
4. Al volver, por ejemplo tras entregar 70, el repartidor trae 28. Esos 28 se escanean y vuelven a quedar dados de alta en la nave.
5. Los 2 del ticket se le quitan al repartidor y vuelven a la nave como «No localizado», porque nunca los cogió.
6. Desde el área de manager se resuelve después si estaban en la nave o si el vendedor nunca los envió.

Detalle del paso 6: el ticket tiene tres cierres posibles, «Encontrado en nave» (el paquete vuelve a estar disponible), «No enviado por el vendedor» (incidencia al vendedor) y «Perdido». Mientras el ticket no tiene visto bueno, el repartidor sigue siendo responsable de los 100.

### 8.5 Supervisión de los repartidores

La dirección de nave no ve la posición GPS de los repartidores en directo. **Aprobado** (21-12-2026). Lo que sí ve:

- Estadísticas de paquetes recogidos, entregados y restantes de cada repartidor.
- Todos los fallos, paquete a paquete, con su motivo. Por ejemplo, un paquete marcado como «dirección incorrecta» junto a la dirección registrada, para comprobarlo.
- La hora de recogida, de entrega y de cada gestión de cada paquete, para detectar casos improbables, como un «no se pudo entregar» nada más salir de la nave.

Esta parte se podrá ampliar más adelante.

## 9. Mapa del repartidor y restricciones urbanas

El mapa del repartidor es el plato fuerte del producto y entra en el MVP con las restricciones de calles. **Aprobado** (punto 11). Las zonas de carga y descarga se ven en el mapa y la IA de rutas las usa. **Aprobado** (punto 4).

Capas del mapa:

| Capa | Qué muestra |
| --- | --- |
| Paquetes | Puntos de entrega, con prioritarios y PUDO destacados |
| Ruta | Orden de paradas y recorrido |
| Zonas de carga y descarga | Ubicación, horario y tiempo máximo de estacionamiento |
| Restricciones | Zonas peatonales, horarios de acceso, límites de tonelaje y altura, zonas de bajas emisiones |
| Paradas a pie | Grupos de paquetes que se pueden entregar andando desde una zona de carga |

Reglas:

1. La ruta evita las calles que el vehículo del repartidor no puede usar, según su perfil (apartado 9.1).
2. Una parada a pie agrupa los paquetes que están a menos de X minutos andando de una zona de carga. X = 2 minutos por defecto, configurable por la empresa.
3. La ruta respeta el tiempo máximo de la zona de carga. Por ejemplo, en Barcelona el máximo es de 30 minutos, de 8:00 a 20:00 en días laborables, y hay que validar el estacionamiento en la app municipal SPRO ([Ajuntament de Barcelona](https://barcelona.cat/mobilitat/ca/serveis/distribucio-urbana-de-mercaderies-dum/informacio-practica-de-la-dum)).

**Fuentes de datos. Aprobado** (21-12-2026): las zonas de carga y descarga, sus horarios y las restricciones se toman de fuentes oficiales y fiables (ayuntamientos, comunidades autónomas…), y se completan con los avisos de los repartidores. Barcelona, por ejemplo, publica datos de sus zonas DUM con licencia CC BY 4.0 ([datos.gob.es](https://datos.gob.es/es/catalogo/l01080193-estacionamientos-del-area-de-distribucion-urbana-de-mercancias-dum-de-la-ciudad-de-barcelona1)).

**Zona de lanzamiento. Aprobado** (21-12-2026): primero toda Cataluña como prueba; si resulta fácil, toda España. Al principio el producto es solo para España, y más adelante se abrirá a Europa.

### 9.1 Avisos de los repartidores

Los repartidores marcan en el mapa lo que encuentran en la calle, de forma rápida y segura, al estilo de Waze. Hay dos tipos de marcadores. **Aprobado** (21-12-2026).

| Marcador | Quién lo ve | Ejemplo tuyo |
| --- | --- | --- |
| Universal | Todos los repartidores de todas las empresas | En una calle de Sant Feliu de Codines no pasa una furgoneta de 2,5 m de ancho |
| De empresa | Solo los repartidores de esa empresa | En esta casa nunca hay nadie |

**Furgonetas. Aprobado** (21-12-2026):

1. La dirección de nave registra las furgonetas de la flota con su matrícula, altura, anchura y distintivo ambiental. Si tiene varias iguales, puede registrarlas de una vez.
2. La dirección asigna una furgoneta a cada repartidor.
3. Si un día el repartidor lleva otra furgoneta, él o un mozo cambian la del día en la app.
4. Queda un registro diario de qué persona llevó cada furgoneta, por ejemplo para identificar al conductor de una multa.
5. La ruta y los avisos de calle usan las medidas y el distintivo de la furgoneta del día.

| Etiqueta de aviso universal | Ejemplo | Cómo dura |
| --- | --- | --- |
| Calle no apta por medidas | No pasa una furgoneta de 2,5 m de ancho | Definitiva al llegar al límite de confirmaciones |
| Camino en mal estado | Carretera de tierra por la que manda el navegador, cuando hay una convencional más rápida | Definitiva al confirmarse |
| Carretera sin salida | Carretera que acaba en un río | Definitiva al confirmarse |
| Firme peligroso para el vehículo | Carretera con muchísimas piedras | Definitiva al confirmarse |
| Obras | Obras durante un tiempo | Temporal; se revisa cuando otro repartidor pasa |
| Evento recurrente | Mercadillo en la calle principal de La Llagosta los jueves de 7:00 a 14:00 | Solo en su día y horario |
| Otros incidentes de la vía | Lo que pueda pasar en la carretera | Temporal |

La lista de etiquetas se podrá ampliar.

Reglas aprobadas:

1. Un repartidor que no puede pasar marca la calle; el aviso guarda las medidas de su vehículo.
2. Si a otro repartidor con un vehículo igual o mayor la ruta lo manda por esa calle, la app le avisa: «Es posible que no puedas entrar. ¿Quieres intentarlo o prefieres que cambie la ruta?».
3. Si lo intenta y tampoco pasa, lo marca también, y ya son dos confirmaciones.
4. Al llegar al límite de confirmaciones, la calle queda marcada definitivamente y el sistema nunca manda por ahí a un vehículo de esas medidas.
5. Un aviso temporal se vuelve a preguntar a quien pasa por la zona, para saber si sigue.

**Límite de confirmaciones. Aprobado** (21-12-2026): un aviso de calle queda definitivo con 5 confirmaciones. Si varios repartidores lo desmienten, por ejemplo un aviso de que no cabe una furgoneta de 2 m y 2 o 3 repartidores dicen que sí cabe, se borra definitivamente. El objetivo es que los avisos sean correctos y hagan ahorrar tiempo, sin bulos. El aviso se borra con 3 desmentidos.

## 10. Portal del destinatario

El destinatario tiene una vista informativa con la vida del paquete, tiempos y entregas, y un canal para hacer consultas y saber dónde está el paquete en cada momento. **Aprobado** (punto 9).

Detalle:

1. El destinatario entra como invitado desde un enlace que le llega a su correo electrónico. No crea cuenta ni inicia sesión. **Aprobado** (22-12-2026). Una cuenta de cliente con consentimiento para correos comerciales es una idea para más adelante, no aprobada.
2. Cuando el repartidor escanea el paquete y se calcula su ruta, el destinatario recibe un correo de que su paquete sale a reparto, con el enlace. **Aprobado** (22-12-2026).
3. La página muestra el historial de estados (enviado por la tienda, recibido en nave, clasificado, en reparto), la franja de una hora cuando el paquete está en reparto, la dirección de entrega y, si va a un PUDO, su dirección y horario.
4. La página no muestra la posición de la furgoneta ni el nombre o el teléfono del repartidor: solo aparece como «Repartidor».

**Canal de consultas. Aprobado** (21-12-2026): su objetivo es quitar la incertidumbre al destinatario.

1. Cuando el paquete está en la ruta de un repartidor, el destinatario ve una franja de una hora centrada en la hora prevista. Por ejemplo, si la ruta pasa a las 12:00, ve «entre 11:30 y 12:30».
2. Puede comunicar problemas o dudas del paquete hablando con la IA o con un agente de la empresa.

Detalle: la IA responde primero con los datos del paquete; si no puede resolverlo, pasa la conversación a un agente de la empresa cliente. Cambiar fecha, dirección o PUDO no entra en esta versión. Si la hora prevista cambia durante el día, se actualiza la franja y se avisa al destinatario si se mueve más de 30 minutos.

Las consultas que la IA no resuelve llegan a una sección del área de manager, «Comunicación con clientes», desde donde la dirección de nave las atiende y ve todo lo que está pasando. Un rol de administración aparte queda para más adelante. **Aprobado** (21-12-2026).

### Chat con el repartidor

**Aprobado** (22-12-2026):

1. La página tiene dos opciones: «¿Tienes alguna duda? Escríbenos», que va a la empresa (Comunicación con clientes), y «Hablar con el repartidor», un chat directo con el repartidor que lleva ese paquete mientras está en reparto. Por ejemplo: «hoy no estaré, déjamelo en el supermercado de abajo».
2. El destinatario solo ve «Repartidor», sin nombre ni teléfono, para que el repartidor no tenga que dar su número.
3. La app del repartidor tiene un apartado de chats con clientes. Desde cada paquete puede escribir al cliente, por ejemplo para avisar de la hora.
4. El repartidor recibe notificaciones de los mensajes y puede contestar con respuestas rápidas predefinidas desde la propia notificación, sin desbloquear el móvil, como en WhatsApp o Instagram.
5. Todas las conversaciones se guardan aparte. Si hay un problema, la dirección puede consultar la conversación de un cliente con un repartidor en un día concreto.

Vendedor: en su portal ve el estado de todos sus envíos y las incidencias, con el mismo historial que el destinatario.

## 11. Caducidad, incidencias y devoluciones

Cada empresa configura sus plazos de caducidad desde el panel del manager de nave, dentro de un menú de configuración donde también ajusta otras reglas que cada empresa hace a su manera. **Aprobado** (21-12-2026).

### Cómo lo hacen otros operadores en España

| Operador | Plazo publicado | Después |
| --- | --- | --- |
| Correos, entrega en oficina | 15 días para recoger, con avisos a falta de 10 y 5 días | Devolución al remitente ([Correos](https://www.correos.es/es/es/particulares/recibir)) |
| Correos, taquilla Citypaq | 5 días (120 horas) | Pasa a la oficina de referencia, con 15 días más ([Sendcloud](https://www.sendcloud.com/es/citypaq-correos/)) |
| InPost, taquilla en España | 5 días | Se considera no recogido y vuelve al remitente ([InPost](https://www.inpost.es/realiza-un-envio/condiciones-generales-de-venta-a-clientes-profesionales/)) |
| Correos, envíos con dos intentos | Segundo intento en 24 horas | Aviso para recoger en oficina ([Correos](https://www.correos.es/es/es/particulares/recibir)) |

Valores por defecto con los que empieza cada empresa (propuesta aprobada el 21-12-2026):

| Parámetro | Valor por defecto |
| --- | --- |
| Intentos de entrega a domicilio | 2 |
| Días en la nave tras el último intento | 7 |
| Días en un PUDO esperando recogida | 5 |
| Destino al caducar | Devolución al vendedor |

Menú de configuración del manager: plazos de caducidad, reglas de prioridad (apartado 4), modos de enrutado disponibles y por defecto (apartado 8.2), minutos a pie de una parada agrupada (apartado 9) y si se exige firma en la entrega (apartado 7). Los valores son de la empresa y se aplican a todas sus naves.

### Incidencias

Tipos de incidencia que registra el repartidor o la nave: destinatario ausente, dirección incorrecta o incompleta, rechazado por el destinatario, paquete dañado, falta en palé y PUDO cerrado o lleno.

Reglas:

1. Toda incidencia necesita un tipo; la foto y el comentario son opcionales.
2. Un paquete con incidencia vuelve a la nave y queda listo para otro intento, salvo que haya agotado los intentos.
3. Al caducar, el paquete pasa a «Pendiente de devolución» y se avisa al vendedor y al destinatario.
4. El vendedor ve el motivo de cada incidencia en su portal.

## 12. Idiomas

Toda la plataforma está en español, catalán e inglés, con un selector en Ajustes que cambia la app entera. **Aprobado** (17-12-2026).

El idioma lo elige cada usuario, y la página del destinatario sigue el idioma de su navegador con opción de cambiarlo.

## 13. Tema claro y oscuro

En Ajustes, cada usuario elige tema claro, oscuro o automático. En automático, la app pasa a oscuro cuando detecta poca luz, como hace Google Maps, para trabajar bien de noche. **Aprobado** (21-12-2026).

## 14. Repositorio y decisiones pendientes

El repositorio se vació el 21-12-2026: solo queda la versión nueva, con este documento en docs/especificacion-funcional.md y un README que lo resume. Las issues antiguas están cerradas. No hay nada más que hacer con el repositorio antiguo.

### Pendiente para la arquitectura

No queda ninguna decisión de producto abierta en esta etapa. Quedan para la Etapa de arquitectura: el proveedor de mapas y horarios (apartado 8.2) y cómo se guardan los datos de DNI (apartado 7).
