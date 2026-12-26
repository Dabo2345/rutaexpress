# RutaExpress · Especificación funcional (Etapa 2)

Versión aprobada el 21-12-2026, ampliada el 23-12-2026.

## Estado del documento

Este documento está APROBADO en su conjunto desde el 21-12-2026. Recoge las decisiones que tomaste el 21-12-2026 sobre los 12 puntos abiertos y las convierte en comportamiento funcional.

Cada apartado distingue tres estados:

- **Aprobado**: lo has decidido tú, con tus palabras. Solo cuenta como aprobada la idea que dijiste, no el detalle que he redactado alrededor.
- **Propuesta**: detalle redactado por Claude. Las del 21-12-2026 están todas aprobadas. Las del 22-12-2026 y las del 23-12-2026 también están respondidas.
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
| D-27 | «Comunicaciones» en el área de manager | Aprobado | Nada |
| D-28 | Rutas por código postal, zona por ruta, antiguos primero y petición de carritos a los mozos | Aprobado | Cómo guiar el orden de los antiguos (más adelante) |
| D-29 | El vendedor genera sus claves de la API en su portal | Aprobado | Nada |

Decisiones de la revisión de funciones, todas aprobadas el 22-12-2026. No queda nada por confirmar.

| Id | Decisión | Apartado |
| --- | --- | --- |
| D-30 | El vendedor corrige o anula un envío mientras no esté marcado como enviado | 4 |
| D-31 | El vendedor tiene manager y mozos; el manager da el OK antes de enviar | 4 |
| D-32 | Peso y tamaño de cada paquete, y peso máximo y volumen de cada furgoneta | 4 y 9.1 |
| D-33 | Panel interno de RutaExpress para gestionar empresas cliente | 3 |
| D-34 | Calendario de horarios, vacaciones y ausencias | 8.6 |
| D-35 | Cancelar la ruta y pasar paquetes a otro repartidor | 8.7 |
| D-36 | Cierre de jornada con contadores que detectan paquetes perdidos | 8.8 |
| D-37 | Orden de la furgoneta para encontrar los paquetes | 8.9 |
| D-38 | Estadísticas con mapas y gráficos, por zona y tipo de repartidor | 8.10 |
| D-39 | Navegador propio sobre mapas abiertos; Google Maps como plan B | 9.2 |
| D-40 | Escanear cada paquete al entregar, desde el mapa o desde la lista | 7 |
| D-41 | «Comunicaciones» con cuatro partes, incluidas las reclamaciones | 10 |
| D-42 | Aviso al destinatario en cada intento fallido y cambio de dirección | 11 |
| D-43 | El punto de recogida tiene su propia interfaz | 14 |
| D-44 | Trabajo sin cobertura, con sonidos y bloqueo al escanear mal | 15 |
| D-45 | Primera versión solo con etiquetas RutaExpress, sin leer las de otros operadores | 5 |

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
| Vendedor (externo) | Con dos roles, manager y mozo: da de alta envíos, etiqueta, agrupa paquetes en cajas y palés y verifica el envío antes de mandarlo | Portal web o API | Aprobado |
| Destinatario (externo) | Consulta el estado del paquete y hace consultas | Página de seguimiento | Aprobado |
| Punto de recogida, PUDO (externo) | Recibe paquetes del repartidor y los entrega a los clientes (apartado 14) | App, con su propia interfaz | Aprobado |
| Equipo de RutaExpress | Crea, suspende y da de baja empresas cliente (apartado 3) | Panel interno | Aprobado |

No hay rol de jefe de tráfico por ahora: sus tareas las hace el manager de nave. **Aprobado** (21-12-2026).

El área de manager la usan todas las personas que gestionan la nave, que en una empresa pueden ser unas 20, cada una con su propio inicio de sesión. **Aprobado** (21-12-2026). En esta versión todas tienen los mismos permisos dentro de su nave; los permisos por persona quedan para más adelante.

El «dispatcher» es el mozo que ese día se encarga de recibir los paquetes que traen de vuelta los repartidores (apartado 8.8). No es un rol aparte. **Aprobado** (22-12-2026).

### Cuentas y registro de acciones

**Aprobado** (21-12-2026):

1. Dirección de nave, mozos, repartidores y vendedores entran siempre con su propio inicio de sesión.
2. Todo lo que hace cada cuenta queda registrado, para saber quién hizo cada gestión.
3. Desde su cuenta, cualquier usuario puede cambiar a otra cuenta guardada en el mismo dispositivo desde su foto o identificador de usuario: ve las cuentas abiertas en ese dispositivo y elige otra. En el dispositivo habitual de esa cuenta solo pide la contraseña; en un dispositivo nuevo pide además el código de verificación. Si el cambio se muestra como desplegable sobre la foto o como apartado propio se decide en el diseño.
4. Al cambiar de cuenta, por ejemplo de una empresa a otra, cambian la cuenta y todos sus datos, sin mezclar nada de la anterior. Desde ahí también se puede añadir otra cuenta. Se puede pulsar toda la fila de cada cuenta, y la hoja de cuentas se cierra arrastrándola hacia abajo o con el botón de volver. **Aprobado** (23-12-2026).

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
4. La sesión se cierra con «Cerrar sesión» en el apartado Yo, al cambiar a otra cuenta o tras 4 días sin actividad, también en las PDA compartidas por turnos. Además, la dirección de nave puede cerrar a distancia la sesión de un dispositivo perdido; nadie más puede hacerlo. Aprobado el 22-12-2026; cambia la regla anterior, que no cerraba nunca la sesión sola.

**Recuperar la contraseña**, para todos los roles:

1. Debajo del inicio de sesión hay un botón «Restablecer contraseña».
2. El usuario escribe el correo asociado a su cuenta y recibe un código de verificación.
3. Escribe el código en la app.
4. Si es correcto, escribe la nueva contraseña dos veces y queda restablecida.

Mozos y repartidores también entran con correo electrónico y contraseña, como todos los demás; no hay PIN. **Aprobado** (22-12-2026).

**Pantalla al entrar. Aprobado** (25-12-2026). Manager, mozo y repartidor usan la misma pantalla de inicio de sesión, y la app abre la parte de cada uno según el rol de su cuenta. Al mozo le sale una pantalla para elegir qué acción va a hacer.

**Un «Yo» para cada rol. Aprobado** (25-12-2026). Aunque se parezcan, el apartado Yo de cada uno de los tres roles es distinto y tiene sus propios permisos. Por ejemplo, el repartidor no ve las impresoras. Cada persona ve ahí su propio horario.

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

### Panel interno de RutaExpress

**Aprobado** (22-12-2026). El equipo de RutaExpress crea, suspende y da de baja a las empresas cliente, y gestiona su plan y sus naves. Al crear una empresa se crea también su primer usuario de dirección. El panel no muestra datos de los destinatarios.

## 4. Entrada de datos del vendedor

El vendedor da de alta sus envíos en un portal web, y las tiendas online pueden enviarlos por API. **Aprobado** (punto 1).

Campos mínimos de un envío:

| Campo | Obligatorio | Para qué sirve |
| --- | --- | --- |
| Referencia del pedido del vendedor | Sí | Que el vendedor y la empresa hablen del mismo envío |
| Nombre del destinatario | Sí | Entrega y seguimiento |
| Dirección completa y código postal | Sí | Geocodificación y mapa |
| Correo electrónico del destinatario | Sí | Enviar los avisos y el enlace de seguimiento |
| Tipo de entrega: domicilio o punto de recogida (PUDO) | Sí | Enrutado y modo «PUDOs antes del cierre» |
| Número de bultos | Sí | Un código por bulto |
| Peso, altura, anchura y largura | Sí | Calcular qué cabe en cada furgoneta |
| Prioridad | No | Modo «Prioridades primero» |
| Observaciones de entrega | No | Indicaciones al repartidor |
| Teléfono del destinatario | Sí | Que el repartidor pueda llamar desde el paquete |
| Requiere firma | No | Lo decide el vendedor en cada paquete; sin marcar, se entrega sin firma |

El portal solo admite altas una a una; el volumen entra por la API de la tienda del vendedor. **Aprobado** (21-12-2026).

Toda dirección se valida al darla de alta. **Aprobado**. Detalle: el sistema geocodifica la dirección; si no la encuentra o la encuentra con dudas, el vendedor tiene que corregirla o confirmarla expresamente antes de guardar. Por API, el envío se acepta pero queda marcado «Dirección sin validar» y el vendedor lo ve en su portal.

### Corregir o anular un envío

**Aprobado** (22-12-2026). El vendedor puede editar o eliminar un paquete o un envío mientras no lo haya marcado como enviado.

### Peso y tamaño

**Aprobado** (22-12-2026). Cada paquete lleva su peso y su tamaño, para saber qué cabe en cada furgoneta y dar los paquetes grandes a las furgonetas grandes y los pequeños a las pequeñas.

El vendedor da siempre la altura, la anchura y la largura, tanto en el portal como por API. Con ellas, la app clasifica el paquete sola en talla S, M, L o XL. **Aprobado** (22-12-2026).

**Baremo de tallas. Aprobado** (22-12-2026). La talla sale solo de las medidas. El paquete recibe la talla más pequeña en la que cabe, en cualquier posición. Las cifras son las iniciales y se ajustarán con paquetes reales.

| Talla | Medidas máximas |
| --- | --- |
| S | 30 × 20 × 15 cm |
| M | 40 × 30 × 30 cm |
| L | 60 × 40 × 40 cm |
| XL | Todo lo que no cabe en L |

El peso va aparte y no cambia la talla. **Aprobado** (22-12-2026):

| Peso | Etiqueta |
| --- | --- |
| Hasta 5 kg | Ligero |
| De 5 a 15 kg | Medio |
| Desde 15 kg | Pesado |
| Desde 25 kg | Pesado, con el aviso «Dos personas» |

El aviso «Dos personas» solo informa: no bloquea ni cambia nada.

**Rutas con mucho peso. Aprobado** (22-12-2026). Al planificar, si una ruta lleva más de 10 paquetes de 25 kg o más, la app recomienda al manager que la hagan dos repartidores en vez de uno, o que el repartidor lleve una carretilla o algo parecido. Es una recomendación: decide el manager.

Para saber qué cabe en una furgoneta, la app usa las medidas reales; la talla sirve para repartir y colocar los paquetes de un vistazo.

### Cuenta e interfaz del vendedor

**Aprobado** (21-12-2026):

1. La dirección de nave de la empresa de reparto invita al vendedor por correo electrónico. Al aceptar la invitación se crea su usuario de vendedor.
2. El vendedor tiene su propia interfaz y solo puede hacer lo suyo: escanear los paquetes que va a enviar, agruparlos en cajas, en palés, en jaulas o directamente en un palé, y marcar el envío como enviado a su distribuidor.
3. El distribuidor acepta la recepción, y los dos ven en todo momento cómo va cada envío. Por ejemplo, la tienda de zapatos Manolo envía X bultos a la distribuidora José Luis, José Luis los acepta y Manolo ve que se han aceptado.
4. Cualquier reclamación entre los dos se basa en lo registrado. Si se envían 1.000 paquetes y se reciben 999, queda el rastro para averiguar qué ha pasado.
5. El vendedor genera sus claves de la API en su portal. Aprobado por recomendación de Claude, porque lo dejaste a su elección.
6. Un vendedor que trabaja con varias empresas de reparto tiene una sola cuenta. Dentro de ella ve la lista de empresas con las que trabaja, y cada una tiene su espacio separado, con su información y sus herramientas para gestionar paquetes y envíos. **Aprobado** (22-12-2026).

### Equipo del vendedor: manager y mozos

**Aprobado** (22-12-2026): la parte del vendedor se divide en manager y mozos de almacén, cada uno con su propia cuenta y sus funciones. El vendedor es responsable de que todo lo escaneado esté de verdad en su caja y su palé. Si la distribuidora recibe menos paquetes, la falta es del vendedor.

Mientras los mozos escanean, la app les recuerda que tienen que meter en la caja o el palé todo lo que escanean. Antes de enviar, el manager del vendedor da el OK a que cada paquete está en el sitio que indica la aplicación.

Funciones de cada uno. **Aprobado** (22-12-2026). Un vendedor que trabaja solo hace los dos papeles.

| Rol | Qué puede hacer |
| --- | --- |
| Manager del vendedor | Dar de alta, corregir y anular envíos; invitar y desactivar a sus mozos; repartirles la preparación; ver en qué punto está cada paquete (creado, etiquetado, en caja, en palé, enviado); dar el OK y marcar como enviado; ver diferencias, incidencias y devoluciones; gestionar las claves de la API |
| Mozo del vendedor | Ver los envíos por preparar; imprimir y pegar etiquetas; escanear paquetes a cajas y cajas a palés; cerrar cajas y palés; ver lo que falta. No puede marcar un envío como enviado |

**Preparar una caja. Aprobado** (22-12-2026):

1. El mozo del vendedor pone un QR en la caja y le asigna una clasificación, por ejemplo un código postal o la que use su empresa.
2. Dentro de esa caja elige «Meter paquetes». Cada paquete que escanea y mete se añade a la caja.
3. Cuando está llena pulsa «Caja completa» y la caja se guarda con todos sus paquetes. Así se envía a la distribuidora.
4. El manager del vendedor también puede elegir qué paquetes van en una caja. El mozo los recoge, los escanea, los mete y confirma que está todo completo. La app le muestra los que faltan.
5. Antes de enviar, el manager ve un resumen con los paquetes que nadie ha escaneado y quién preparó cada caja, y da el OK. Queda registrado con su nombre y la hora.

### Envíos en camino

**Aprobado** (22-12-2026). Antes de que llegue el camión, la nave ve todo lo que va a recibir de cada vendedor: palés, cajas, bultos y paquetes.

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

1. Cada paquete tiene un código RutaExpress único dentro de su empresa, que no cambia nunca. Es lo que lleva su QR. Al escanearlo, la app muestra los datos del destinatario y todas las características del paquete. **Aprobado** (22-12-2026).
2. La etiqueta RutaExpress lleva, de arriba abajo: un QR grande; el código postal en grande con la población y la provincia al lado (por ejemplo, 08130, Santa Perpètua de Mogoda, Barcelona); el nombre y la dirección del destinatario; y abajo a la izquierda el mismo QR en pequeño, con el código del paquete escrito al lado. El QR se repite en varias posiciones y tamaños estándar, para que siempre se pueda leer alguno. No lleva teléfono, DNI ni ningún otro dato personal. Aprobado el 22-12-2026.
3. «Etiquetado» sirve solo para imprimir etiquetas: las que manda el manager o la de un paquete suelto que la tiene rota o ilegible. En ese caso, el mozo busca el paquete por la referencia del vendedor y vuelve a imprimir la misma etiqueta. Es una excepción, no un modo de trabajo. **Aprobado** (25-12-2026).

**Imprimir en la nave. Aprobado** (25-12-2026):

1. Cada apartado imprime sus propias etiquetas al momento, sin pedir permiso, para que lo haga un solo mozo. Al preparar un carrito se imprime su QR, y en las devoluciones y los traslados, el de cada caja y el del palé.
2. En Recibir no se imprime nada. En la vuelta de reparto, de momento, tampoco; se verá más adelante si hace falta.
3. En Yo, el mozo elige qué impresora usa entre las de su empresa. Todo lo que imprime sale por esa.

La primera versión solo trabaja con etiquetas y códigos de RutaExpress. Leer las etiquetas de operadores como Amazon, Inditex o AliExpress se estudiará cuando se sepa qué clientes usarán la aplicación. **Aprobado** (22-12-2026).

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
| Caducado | Fin del plazo sin respuesta del cliente (apartado 11) | Sistema |
| Devuelto al vendedor | Escaneo de entrega al vendedor | Personal de nave o repartidor |
| Retenido por dirección | Dirección incorrecta, hasta que la corrigen el vendedor o el manager (apartado 11) | Repartidor o nave |

La prioridad no es un estado: es una marca del paquete que se ve en todos ellos.

### Confirmación de la entrega

Cada forma de entrega pide unos datos para poder demostrarla si el cliente reclama. **Aprobado** (21-12-2026).

| Entregado a | Datos que registra el repartidor |
| --- | --- |
| El destinatario en mano | Nombre y DNI, NIE o pasaporte |
| Un conviviente | Nombre y DNI, NIE o pasaporte |
| Un vecino | Solo si el destinatario lo autoriza por llamada o por mensaje; nombre del vecino, piso y puerta |
| Un comercio cercano | Solo si el destinatario lo autoriza por llamada o por mensaje; nombre de la persona y nombre del comercio |
| Buzón | Foto del buzón con el paquete casi dentro, y foto de la etiqueta con el número de la casa o la fachada |

Si el vendedor ha marcado que el paquete requiere firma, se pide además de estos datos. Si no, no se firma nada.

Además: la app guarda automáticamente la hora y la ubicación GPS de cada entrega, y el destinatario recibe un aviso de dónde se ha dejado el paquete (vecino, comercio o buzón).

### Pasos de la entrega

**Aprobado** (22-12-2026). El repartidor puede empezar desde el mapa o desde la lista:

- **Mapa:** se abre sin ninguna ficha y se mueve como Google Maps. El zoom se hace con dos dedos, sin botones + y −, y un botón redondo centra el mapa en la posición del repartidor. Cada parada tiene una chincheta con la punta en la dirección exacta y su número de parada dentro: azul si está por hacer, naranja si es prioritaria, violeta si es un PUDO, verde con ✓ si está entregado y rojo si hay un fallo. Si en un domicilio se entregan dos o más paquetes, el marcador lleva encima un número pequeño de color llamativo con cuántos son. El de cada PUDO lleva siempre el número exacto de paquetes que quedan por dejar allí. Al tocarlo se abre una ficha con la información y los botones para gestionar el paquete, que se cierra con una X. Si no hay paquetes, se ve el mapa de Cataluña. **Aprobado** (23-12-2026).
- **Lista:** los paquetes de la ruta que quedan por hacer, del primero al último. Los entregados no salen de entrada. Al tocar uno se abre una pantalla con toda la información del paquete y del cliente. Salen todos con scroll vertical, y hay un buscador y tres filtros principales: por hacer, entregado y fallido. Se busca por dirección, código del paquete o nombre del cliente. **Aprobado** (23-12-2026).

**Contadores y filtros del mapa. Aprobado** (23-12-2026):

1. Arriba hay un recuadro dividido en tres: por hacer, entregados y fallidos, cada uno con su número de paquetes, no de paradas. Si ha escaneado 100, empieza con 100 por hacer.
2. Al tocar uno se abre su lista de paquetes, en el orden de la ruta y con el buscador.
3. La lista tiene filtros de primer intento, segundo intento o más y entrega en PUDO.
4. El mapa se filtra por código postal. Salen los códigos de los paquetes que lleva y puede marcar uno, varios o todos.

Con varios filtros marcados salen los paquetes que cumplen cualquiera de ellos. El filtro «2º intento o más» incluye del segundo al quinto. Al tocar un paquete de la lista, el mapa va a él con su ficha abierta. **Aprobado** (23-12-2026).

**Copiar la dirección. Aprobado** (23-12-2026). En todos los sitios donde el repartidor ve la información de un paquete hay un botón que copia la dirección completa, para pegarla en Google Maps o en cualquier otra búsqueda.

**Trabajar desde la pestaña Ruta. Aprobado** (23-12-2026). El mapa sirve para ver el recorrido; el repartidor trabaja desde Ruta:

1. Al principio pulsa «Comenzar la ruta».
2. Al pulsar «Ir», el navegador propio (apartado 9.2) muestra el camino desde donde está, que al empezar es la nave, hasta la primera parada.
3. Al llegar, gestiona el paquete con los pasos completos: si lo entrega, lo escanea e indica a quién o dónde lo deja; si falla, indica el motivo. Desde ahí puede contactar con el cliente.
4. Al gestionarlo, la app pasa sola a la siguiente parada, con su dirección y el camino en el mapa.

Mientras gestiona una parada (**Aprobado**, 23-12-2026):

- Si vuelve atrás, por ejemplo desde un fallo, sigue en esa parada dentro de Ruta, no en el mapa.
- La entrega se adapta a la parada: si hay un paquete, es una entrega simple; si hay varios, es una entrega múltiple.
- Desde la ruta puede añadir una incidencia en la calle, con todas las etiquetas del apartado 9.1.

**Estado de la ruta. Aprobado** (23-12-2026). Con la ruta empezada, la pestaña Ruta muestra cómo va: la siguiente parada, los paquetes ya gestionados y los que quedan por hacer. No vuelve a la pantalla de «Comenzar la ruta». Los filtros «entregado» y «fallido» se mantienen.

**La lista siempre al día. Aprobado** (23-12-2026). Cada vez que el repartidor gestiona un paquete, el cambio sale al momento en la lista de Ruta, en la ficha del paquete, en los contadores y en la siguiente parada: entregado, fallido o por hacer. Al tocar un paquete de la lista, esté por hacer, entregado o fallido, se abre la información de ese paquete y no la de otro, igual que en el mapa, y el botón de volver lleva otra vez a Ruta. El prototipo usa datos de ejemplo; si en algo no funciona así, vale lo que dice este documento.

En los dos sitios hay tres botones: «Entregar», «Fallo» y «Hablar con el cliente».

1. «Entregar» abre la cámara y el repartidor escanea el QR, para confirmar que es el paquete seleccionado.
2. Si el cliente tiene un solo paquete, basta con escanear ese. Si tiene dos o más, aparecen agrupados como «Bulto de 5 paquetes». Hay que escanearlos todos; al llegar a «5 de 5 escaneados» se puede confirmar.
3. Después elige a quién lo entrega (en mano, conviviente, vecino, comercio o buzón) y registra los datos de la tabla anterior.
4. «Fallo» abre la pantalla con los motivos de no entrega.
5. «Hablar con el cliente» permite escribirle un mensaje dentro de la aplicación o llamarle directamente. Desde un paquete, el mensaje abre siempre el chat con el cliente de ese paquete, no la bandeja general.

**Dejarlo a un vecino o en un comercio.** Al elegir esta opción sale un aviso de color de advertencia: «¿Seguro que has contactado con el cliente y acepta que se lo dejes a otra persona? Si no, contacta con él antes». Debajo están los botones de enviar mensaje y llamar. Sin el permiso del cliente no se puede dejar.

**Si falta un paquete del grupo. Aprobado** (22-12-2026). Si de 5 paquetes solo aparecen 4, se entregan los 4. El que falta queda con fallo «No encontrado en la furgoneta» y se avisa al manager.

**Entrega marcada por error. Aprobado** (22-12-2026). Solo el manager puede corregirla, después de aclarar por qué ha pasado. El motivo queda registrado. El repartidor no puede cambiar un paquete ya entregado.

La entrega en un PUDO tiene sus propios pasos (apartado 14).

**DNI en la entrega en mano. Aprobado** (26-12-2026). Se pide siempre, al destinatario y al conviviente, para poder identificar a quien recibió el paquete si hay un problema, por ejemplo para denunciar un robo. Hay que revisar la legislación para tratar ese dato de la forma más segura posible.

**Sin fotos del DNI. Aprobado** (26-12-2026). La app nunca hace ni guarda fotos del DNI de nadie. Solo se escribe el número, para poder identificar a la persona si hay algún fallo.

**Lo que dice la AEPD (consultado el 26-12-2026).** Multó con 100.000 euros a Orange porque el transportista fotografiaba el DNI al entregar ([finReg360](https://finreg360.com/alerta/la-aepd-sanciona-por-fotografiar-el-dni-en-la-entrega-de-paquetes/)). En un informe sobre mensajería considera excesiva, en principio, la copia del DNI, y recomienda no usarlo si hay otra forma menos invasiva de identificar ([AEPD, informe 48/2023](https://www.aepd.es/documento/2023-0048.pdf)). Antes de programar, un especialista en protección de datos tiene que confirmar si se puede pedir el número en todas las entregas en mano.

Aviso para la arquitectura: guardar números de DNI es un dato personal protegido por la normativa de protección de datos. En esa fase habrá que decidir cuánto tiempo se guarda y quién puede verlo.

## 8. Enrutado

Las rutas no se crean de forma automática: el repartidor elige cómo enrutar según el objetivo del día, con modos predefinidos o explicándoselo a un asistente IA por voz o por escrito. **Aprobado** (punto 4). La optimización de rutas y la geocodificación del proyecto antiguo se mantienen como base técnica. **Aprobado** (punto 10).

### 8.1 Mapa al escanear la carga

**Aprobado** (punto 4): al escanear sus paquetes, el repartidor ve un mapa con cada paquete en su punto de entrega. Detalle:

- Cada escaneo añade el punto al momento, con un contador de paquetes cargados. Al terminar salen todos los escaneados: si son 100, se ven 100, sin ningún fallo mientras no se haya marcado uno. Es el mismo mapa en toda la aplicación, se entre por donde se entre, con los contadores, las listas y los filtros del apartado 7. **Aprobado** (23-12-2026).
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
2. El repartidor puede mover o quitar paradas antes de empezar, y recalcular en cualquier momento del día. Con «Editar orden» ve la lista completa en su orden y mueve cada parada a la posición que quiera, por ejemplo la 1 a la posición 2: mantiene pulsada su asa y la arrastra. **Aprobado** (23-12-2026).
3. Cada empresa decide qué modos tienen disponibles sus repartidores y cuál sale por defecto.

Se pueden combinar varios modos a la vez, por ejemplo prioridades y PUDOs. **Aprobado** (21-12-2026). El repartidor elige el orden de importancia de los modos combinados: los activa y los quita al tocarlos, y la ruta se recalcula. Además de los de la tabla hay dos más, «1er intento primero» y «2º intento primero»; este último incluye del segundo al quinto. Si cambia un modo después de editar el orden a mano, la ruta se recalcula y se pierde ese orden; la app avisa antes y le deja mantenerlo. **Aprobado** (23-12-2026).

**Enrutar sin el asistente. Aprobado** (23-12-2026). Si los modos elegidos le sirven, el repartidor calcula la ruta con ellos directamente. El asistente IA (apartado 8.3) es opcional.

**Horarios de PUDO y negocios. Aprobado** (21-12-2026):

1. Se toman de Google Maps o de un servicio similar.
2. Los repartidores pueden corregir un horario erróneo desde la app.
3. La corrección se muestra a los demás repartidores para que la confirmen.
4. Cuando 5 repartidores coinciden en el mismo horario, se cambia para todos. Antes eran 10. **Aprobado** (24-12-2026).

**Ficha del PUDO. Aprobado** (24-12-2026). Al tocar un PUDO, en el mapa o en la lista de Ruta, sale el nombre del local, la dirección con el botón de copiar y el número de paquetes. Un apartado «Horario» abre el horario de lunes a domingo que tiene la app, con un botón «Ajustar horario» para proponer otro. El horario nuevo no es oficial con la primera persona: cambia para todos cuando lo confirman 5 repartidores. Si ya hay uno propuesto, se puede confirmar desde ahí. La ficha tiene también un botón pequeño, pero visible, para recoger los paquetes caducados de ese PUDO (apartado 14), porque no es algo de todos los días.

**Elegir las horas. Aprobado** (24-12-2026). Las horas no se escriben con el teclado: se eligen subiendo y bajando los números, como en la alarma del móvil, y solo salen horas válidas, de 30 en 30 minutos. Así todos los horarios se guardan igual. Cada día puede estar abierto, partido o cerrado, y el cierre siempre va después de la apertura.

Aviso para la Etapa de arquitectura: las condiciones de Google Maps Platform no permiten guardar los datos de Places, como los horarios, salvo el identificador del lugar, y exigen mostrarlos sobre un mapa de Google ([Google](https://developers.google.com/maps/documentation/places/web-service/policies)). Guardar correcciones propias encima puede chocar con eso. Habrá que elegir proveedor en la arquitectura; OpenStreetMap, por ejemplo, sí permite guardar y corregir datos.

### 8.3 Asistente IA de rutas

El apartado de enrutado incluye un chat con una IA especializada en rutas. El repartidor le explica su objetivo por voz o por escrito y la IA tiene en cuenta las zonas de carga y descarga. **Aprobado** (puntos 4 y 11).

Ejemplo tuyo: «tengo que ir al 08212 porque tengo un prioritario, y luego quiero ir a otro CP que son todo urbanizaciones y es más fácil entregar más paquetes».

Reglas:

1. La IA propone una ruta y explica en pocas frases por qué; nunca la aplica sola. El repartidor la acepta, la modifica o pide otra.
2. La IA solo usa datos de la app: los paquetes cargados, el mapa, las zonas de carga, las restricciones y los horarios de PUDO.
3. La IA puede sugerir paradas agrupadas, por ejemplo: «aparca en la zona de carga de la calle X; tienes 5 paquetes a menos de 2 minutos a pie».
4. Responde en el idioma elegido en Ajustes.
5. Si no entiende el objetivo o puede entenderse de dos maneras, pregunta en lugar de inventar una ruta.

**Para qué sirve. Aprobado** (23-12-2026). El asistente es para cuando ningún modo del apartado 8.2 cubre lo que el repartidor quiere hacer. Conoce toda la aplicación al detalle y, según lo que le explique el repartidor, aplica otros filtros a la ruta que propone.

**Decirle qué paquetes entran en la ruta. Aprobado** (22-12-2026). El repartidor puede escanear una ruta y más tarde otra. Entonces le dice al asistente qué paquetes entran y cuáles no, y la IA calcula la ruta con eso. Tiene que entender lo que un repartidor pueda decirle sobre su ruta, por ejemplo:

- «Los que he escaneado antes no los entrego; solo los de ahora».
- «De los de antes, quita los que no son prioritarios y añade los prioritarios que acabo de escanear».

Para eso la app guarda cuándo y en qué carga se escaneó cada paquete, además de su prioridad, su código postal y su tipo de entrega.

**Paquetes que quedan fuera de la ruta. Aprobado** (22-12-2026). Cuentan como «falta de tiempo» y no gastan intento, porque el cliente no ha fallado. Siguen a cargo del repartidor hasta que los entrega o los devuelve a la nave. Antes de aplicar la ruta, la app muestra cuántos paquetes entran y cuántos quedan fuera.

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
4. **QR de carritos, jaulas y estanterías.** Los crean e imprimen la dirección de nave o los mozos. El de cada carrito se genera al terminar de prepararlo.
5. **Vista de planificación.** El manager ve los paquetes de la nave agrupados por código postal, con cantidad, días en nave del más antiguo, prioritarios y volumen.
6. **Sugerencia de reparto.** El sistema propone qué rutas lleva cada repartidor, según antigüedad, prioridad, volumen y capacidad de su furgoneta. El manager la acepta o la cambia; nunca se aplica sola.
7. **Petición de carritos.** Antes de que empiecen los repartidores, el manager pide preparar los carritos de cada ruta. La petición aparece en la interfaz de los mozos con los paquetes que debe llevar cada carrito, cuántos son y cuáles son prioritarios.
8. **Preparación.** El mozo coge los paquetes de la zona, los escanea para meterlos en el carrito y, al terminar, imprime y pega su QR. Los pasos están debajo.
9. **Asignación.** El manager elige entre los carritos que existen en ese momento y asigna cada uno a un repartidor, por ejemplo el carrito X a David.
10. **Recogida.** El repartidor escanea el QR de su carrito y todos sus paquetes pasan a «En reparto» con él. El mapa del apartado 8.1 se llena igual que si los hubiera escaneado uno a uno.

**Preparar un carrito. Aprobado** (25-12-2026):

1. En la lista de carritos, el mozo solo puede tocar las rutas nuevas. Las que ya están listas o las que prepara otra persona se ven, pero no se pueden tocar. El botón de abajo dice la ruta que ha elegido, por ejemplo «Preparar ruta 08100».
2. Dentro tiene su propio botón para escanear los paquetes de esa ruta, que se van sumando hasta el total, por ejemplo 100. El botón Escanear de la barra es otro: solo sirve para consultar un paquete.
3. Puede ver en una lista todos los paquetes que faltan.
4. Otro botón termina el carrito, estén todos los paquetes o no. Si falta alguno, el manager recibe un mensaje y el carrito sigue con los que tiene, por ejemplo 99 de 100.
5. Al terminar se genera el QR del carrito y se manda a la impresora para pegarlo. El repartidor lo escanea y recoge todos los paquetes que lleva.

Si el mozo escanea un paquete de otra ruta, la app avisa y no lo añade al carrito, como con cualquier paquete que no toca (apartado 15).

**Faltas al recoger el carrito. Aprobado** (21-12-2026), con supervisión del manager:

1. El repartidor recoge el carrito de su ruta, por ejemplo con 100 paquetes, y los cuenta antes de calcular la ruta.
2. Si hay 98, marca en la app que le faltan 2 y que lleva 98. Eso abre un ticket que llega al área de manager, y el repartidor avisa al manager con un mensaje. Al enviar el ticket, la app le lleva directamente a enrutar.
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

### 8.6 Calendario y horarios

**Aprobado** (22-12-2026):

1. El manager organiza los horarios en un calendario, con dos grupos separados: mozos de almacén y repartidores.
2. Asigna a cada persona sus días y sus horas, por ejemplo de lunes a viernes, 8 horas.
3. Cada mozo y cada repartidor ve solo su calendario: días de trabajo y vacaciones.
4. El mozo y el repartidor pueden pedir días libres o similares. La petición queda registrada y necesita el visto bueno del manager. No sustituye a hablarlo con él.
5. La planificación del apartado 8.4 usa este calendario para saber qué repartidores hay cada día.

**Días laborables y uso de la app. Aprobado** (24-12-2026). El manager gestiona los calendarios desde su interfaz y puede marcar cualquier día. Si alguien viene a trabajar un día que no tiene marcado como laborable, el manager lo da de alta ese día de forma sencilla para que pueda usar la app. El trabajador ve su calendario desde Yo, en «Mi horario».

**«Mi horario» del repartidor. Aprobado** (24-12-2026):

1. Puede tocar cualquier día y ver su horario. En los días ya trabajados ve también el trabajo que hizo.
2. Puede moverse por semanas y meses, hacia delante y hacia atrás, por ejemplo para ver lo que trabajó hace dos años, el horario que tenía y los días libres que le dieron.
3. Con «Pedir días libres» elige uno o varios días en el calendario; si tenía un día tocado, ya sale elegido. Después rellena un formulario con el motivo: asuntos personales, trámites u «Otro», que pide explicarlo.
4. Tiene un historial de los días libres que ha pedido, con los que le quedan pendientes y los que ya ha gastado. Son 30 días libres al año. Un botón pequeño, arriba a la derecha, abre el historial de todos los años trabajados: cuántos días usó cada año y en qué semanas.

**Cómo se cuentan y se piden los días libres. Aprobado** (24-12-2026):

1. Los 30 días de cada año incluyen las vacaciones y cualquier otro día libre. Los festivos van aparte.
2. Solo cuentan los días de trabajo. Por ejemplo, dos semanas libres gastan 10 días, no 14.
3. Solo se pueden pedir días laborables y con 7 días de antelación, contando también los no laborables. Con menos, sale un mensaje que lo explica y ese día no se puede pedir.
4. El manager puede cambiar cuántos días al año tiene una persona, todos los repartidores o todos los mozos.
5. El manager pone los festivos de cada año de forma sencilla, porque cambian según la localidad y la empresa.

**Bajas. Aprobado** (22-12-2026). El trabajador no las pide en la app. Solo el manager marca en el calendario que una persona está de baja, para tenerlo en cuenta al planificar. La app guarda solo la palabra «Baja», sin la causa, porque es un dato de salud.

### 8.7 Avería, falta de tiempo y traspaso de paquetes

**Aprobado** (22-12-2026):

1. El repartidor puede terminar su jornada antes de acabar la ruta, con un botón en la pestaña Ruta, e indicar el motivo: avería o falta de tiempo.
2. Al acabar la jornada puede marcar de una vez todos los paquetes que le quedan como «No entregado por falta de tiempo», sean para particulares o para tiendas.
3. En una avería, el repartidor elige al compañero que recoge sus paquetes y le envía una solicitud. Al compañero le sale un aviso, por ejemplo «Marc te quiere enviar sus 23 paquetes», y puede aceptarlo o no. Si lo rechaza o lo cancela, vuelve a la pantalla en la que estaba antes del aviso. Si acepta, escanea esos paquetes aparte de los de su ruta. Cada paquete pasa a su cargo al escanearlo y se resta de los que tenía el primero en ese momento. Los que no pueda recoger los marca como «no recogidos» y puede indicar la causa; el manager lo ve. **Aprobado** (23-12-2026). Al recogerlos elige entre repartirlos, si tiene tiempo, o devolverlos a la nave.
4. Si elige repartirlos, se añaden a los que tiene por hacer y la ruta se calcula de nuevo con todos: los recibidos del compañero y los que él ya tenía escaneados y sin gestionar. Si elige devolverlos, el manager lo ve, los paquetes cuentan en su contador «Recogidos para devolver» (apartado 8.8) y la app le dice al mozo qué paquetes son y qué hacer con ellos cuando llegan a la nave. **Aprobado** (23-12-2026).
5. Queda constancia de quién tenía cada paquete, quién lo recogió y quién lo entregó o lo devolvió.

### 8.8 Vuelta a la nave y cierre de jornada

**Aprobado** (22-12-2026). Cada repartidor tiene cuatro contadores:

| Contador | Qué cuenta |
| --- | --- |
| Asignados | Lo que el manager le ha asignado ese día |
| Por entregar | Lo que ha cargado y aún no ha gestionado. Al terminar de cargar tiene que coincidir con los asignados |
| Entregados | En mano, a conviviente, a vecino, en comercio, en buzón o en PUDO |
| Con fallo | Lo que no se ha podido entregar, con su motivo |

1. Al volver, el dispatcher escanea todos los paquetes que trae el repartidor. Cada paquete escaneado deja de estar a su cargo y vuelve a constar en la nave.
2. La jornada queda cerrada cuando no le queda ninguno por entregar ni con fallo.
3. Si falta alguno, la app dice cuál. Por ejemplo, si salió con 100, le sobraron 23 y devuelve 22, hay un paquete perdido y el manager lo ve.

**Qué ve el mozo en la vuelta de reparto. Aprobado** (25-12-2026):

1. Escanea todos los paquetes que trae el repartidor y la app compara los que llevaba, los que ha entregado y los que faltan.
2. Si falta alguno, el mozo lo marca como fallo. El manager recibe el aviso y tiene un menú con este tipo de fallos.
3. La app dice qué fallo ha tenido cada paquete. Si es una dirección incorrecta o un paquete dañado, el mozo lo separa de los demás.
4. La app dice también la antigüedad del paquete, para saber si se prepara para salir mañana o se guarda.

**Recogidos para devolver. Aprobado** (23-12-2026). Es un quinto contador, solo para quien recoge los paquetes de un compañero con avería para llevarlos a la nave. Cuando el mozo los escanea al llegar, junto con los fallos, los dos contadores quedan a cero. Hasta entonces la jornada no se cierra.

**Pasos del cierre de jornada. Aprobado** (24-12-2026):

1. Se llega al cierre en tres casos: el repartidor ha acabado toda la ruta, no tiene tiempo para más o tiene una avería. En los tres sale la misma pantalla, con los paquetes que tiene que dejar en la nave.
2. El mozo escanea los paquetes. Cada uno deja de estar a cargo del repartidor y pasa a la nave.
3. El repartidor confirma que los ha dejado todos. Si lo escaneado coincide con lo que tenía que devolver, la jornada se cierra y sale un mensaje que dice que ha entregado todos los paquetes y cuándo es su próxima jornada.
4. La pantalla se queda así hasta que vuelve a la nave y le asignan otro carrito.
5. Si falta algún paquete, el manager recibe un aviso al momento. El repartidor puede trabajar al día siguiente aunque no esté resuelto, pero el aviso sigue abierto y el manager tiene que resolverlo igualmente. **Aprobado** (26-12-2026); antes no podía empezar otra jornada.

La próxima jornada es el siguiente día que el repartidor tiene marcado como laborable en su calendario (apartado 8.6). **Aprobado** (24-12-2026).

**Cómo se resuelve un paquete que falta. Aprobado** (24-12-2026). Primero se busca dónde está. En los dos casos se le quita al repartidor, para que pueda seguir trabajando:

- **Aparece en la nave.** Se escanea y queda en la nave. No cuenta como fallo del repartidor.
- **No aparece.** El manager lo marca como perdido y queda registrado a nombre del repartidor. Lo que pase después, como un posible coste, lo decide cada empresa.

**Aviso al manager. Aprobado** (26-12-2026). Si a un repartidor se le cae un paquete de camino a la furgoneta y alguien de la nave lo encuentra y lo escanea, el manager recibe un aviso al momento de que está en la nave y no perdido, con la zona donde está (apartado 15).

### 8.9 Orden de la furgoneta

**Aprobado** (22-12-2026). La app dice en qué orden se carga la furgoneta, al revés que la ruta: lo último que se entrega va al fondo. Así todos los repartidores cargan igual y nadie pierde tiempo buscando un paquete.

1. Primero se escanean todos los paquetes asignados a ese repartidor ese día, uno a uno o con el QR de su caja o carrito.
2. Después se calcula la ruta, con el modo que elija ese día (apartado 8.2). Hasta entonces no se carga la furgoneta, porque el orden cambia cada día.
3. La app muestra la lista de carga, de la última entrega a la primera. En una ruta de 80 paquetes se coloca primero el 80, luego el 79, el 78 y así hasta el 1, que queda más a mano.
4. La lista empieza por el grupo de paquetes que van al fondo y sigue hacia la puerta.
5. No hay zonas como «arriba a la derecha»: el único criterio es el orden de la ruta.

**Ayuda al cargar. Aprobado** (22-12-2026 y 23-12-2026). La lista se divide en grupos de 20, 10 o 5 paquetes, según prefiera cada repartidor. La pantalla tiene el escáner arriba y, debajo, los paquetes del grupo que quedan por escanear. Al escanear cualquier paquete, la app dice su número y si toca cargarlo ya. Por ejemplo, con 100 paquetes y grupos de 20, el primer grupo va del 100 al 81 y se coloca al fondo de la furgoneta. Al completar un grupo sale el siguiente, hasta terminar.

**Empezar la ruta. Aprobado** (23-12-2026). Al terminar de cargar, «Empezar la ruta» lleva a la pestaña Ruta, no al mapa, con la ruta ya empezada en la primera parada. Desde ahí el repartidor pulsa «Ir».

**Si la ruta cambia con la furgoneta ya cargada. Aprobado** (22-12-2026). Cada paquete conserva el número con el que se cargó, y la app lo muestra en cada parada. Así el repartidor sabe a qué altura de la furgoneta buscarlo. Ese número de carga se añade al código único del paquete (apartado 5), no lo sustituye: el número 60 se repite cada día y en cada furgoneta, y el código no se repite nunca.

### 8.10 Estadísticas

**Aprobado** (22-12-2026). El manager ve estadísticas de los repartidores de la empresa y de los autónomos, con mapas y gráficos:

1. Entregados, fallidos, devueltos y éxito al primer intento, por repartidor y periodo, con descarga a Excel.
2. Picos de pocas entregas y zonas donde se entrega más o menos.
3. Códigos postales, que se pueden agrupar, con la comparación entre autónomos y contratados en cada zona.
4. Paquetes sin ningún movimiento en varios días, con aviso, y recuento de una zona de la nave escaneándola.

**Cierre del día de cada repartidor. Aprobado** (24-12-2026). El manager tiene una pestaña con cómo ha acabado el día cada repartidor: la hora a la que ha terminado, los paquetes que se llevó, los que ha entregado y el resto de sus métricas, para analizarlo día a día. Ahí ve también si a alguien le falta un paquete.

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

1. La dirección de nave registra las furgonetas de la flota con su matrícula, altura, anchura, distintivo ambiental, peso máximo autorizado y volumen de carga. Si tiene varias iguales, puede registrarlas de una vez.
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

**Cómo se marca un aviso. Aprobado** (23-12-2026):

1. El aviso queda en el sitio donde está el móvil en el momento de pulsar el botón de incidencia.
2. «Calle no apta por medidas» guarda las medidas del vehículo de quien avisa. Solo sale a los vehículos de medidas iguales o superiores: a un coche de 1,5 m de ancho no le sale el aviso de una furgoneta de 2 m. Los demás avisos salen a cualquier vehículo.
3. «Evento recurrente» permite poner las fechas, si se saben.
4. «Otros incidentes» obliga a explicar qué pasa.
5. Hay una etiqueta nueva, «Camino de difícil acceso», para caminos por los que una furgoneta no pasa o pasa muy mal, como uno de tierra muy complicado. Es definitiva al confirmarse, como «Camino en mal estado».

**Marcar un tramo entero. Aprobado** (23-12-2026). El repartidor puede marcar todo un camino, por ejemplo una pista de montaña o un camino que acaba en un río y obliga a dar la vuelta. Lo hace en el mapa cuando está parado: toca el inicio y el final, y la app sigue la calle entre los dos. El navegador evita ese tramo para los vehículos a los que afecta.

**Mapa de los avisos. Aprobado** (23-12-2026). Los puntos y los tramos se marcan sobre el mismo mapa con el que se hace la ruta, el del navegador propio (apartado 9.2), para acertar con la calle.

**Avisos sin confirmar. Aprobado** (23-12-2026). La primera vez que alguien marca un problema, a los demás les sale solo como una posibilidad. Queda fijo cuando varios repartidores marcan el mismo, y lo ven todos o solo la empresa, según lo que hayan marcado ellos. Así no cuentan los avisos puestos por error o de mala fe. El límite es de 5 confirmaciones.

Reglas aprobadas:

1. Un repartidor que no puede pasar marca la calle; el aviso guarda las medidas de su vehículo.
2. Si a otro repartidor con un vehículo igual o mayor la ruta lo manda por esa calle, la app le avisa: «Es posible que no puedas entrar. ¿Quieres intentarlo o prefieres que cambie la ruta?».
3. Si lo intenta y tampoco pasa, lo marca también, y ya son dos confirmaciones.
4. Al llegar al límite de confirmaciones, la calle queda marcada definitivamente y el sistema nunca manda por ahí a un vehículo de esas medidas.
5. Un aviso temporal se vuelve a preguntar a quien pasa por la zona, para saber si sigue.

**Límite de confirmaciones. Aprobado** (21-12-2026): un aviso de calle queda definitivo con 5 confirmaciones. Si varios repartidores lo desmienten, por ejemplo un aviso de que no cabe una furgoneta de 2 m y 2 o 3 repartidores dicen que sí cabe, se borra definitivamente. El objetivo es que los avisos sean correctos y hagan ahorrar tiempo, sin bulos. El aviso se borra con 3 desmentidos.

### 9.2 Navegador propio

**Aprobado** (22-12-2026): la app tiene su propio navegador con indicaciones por voz, hecho a partir de mapas y sistemas de navegación ya existentes. Así las rutas respetan las medidas de la furgoneta y las marcas de los repartidores. Si resultara demasiado difícil, el plan B es guiar con Google Maps, que no conoce esas marcas.

**Estudio de viabilidad (22-12-2026): es viable**, porque las piezas existen y son abiertas. Queda por probarlas juntas en la fase de arquitectura.

| Pieza | Opción estudiada | Qué aporta |
| --- | --- | --- |
| Mapa | OpenStreetMap | Gratuito, con Cataluña descargable y actualizada casi a diario ([Geofabrik](https://download.geofabrik.de/europe/spain.html)). Se pueden guardar encima marcas propias |
| Cálculo de la ruta | Valhalla | Tiene en cuenta alto, ancho, largo y peso, permite excluir calles y da instrucciones en español, catalán e inglés ([Valhalla](https://valhalla.github.io/valhalla/api/route/api-reference/)) |
| Orden de las paradas | VROOM | Capacidad del vehículo, prioridades y horarios ([VROOM](https://raw.githubusercontent.com/VROOM-Project/vroom/HEAD/README.md)) |
| Guiado en el móvil | Ferrostar | Posición en el mapa y voz en Android e iPhone. Aún está en beta ([Ferrostar](https://stadiamaps.github.io/ferrostar)) |
| Cortes e incidencias | Servei Català de Trànsit | Incidencias de Cataluña cada 5 minutos ([DGT](https://nap.dgt.es/en/dataset/incidencias-sct)) |

Límites conocidos:

- No hay una fuente gratuita equivalente al tráfico en directo de Google. Las horas previstas serán menos exactas en hora punta, salvo que se contrate un servicio de tráfico.
- Los mapas son gratuitos, pero los servidores que calculan las rutas tienen un coste.
- Un mapa abierto también tiene errores. Los avisos de los repartidores (apartado 9.1) sirven para corregirlos.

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

Detalle: la IA responde primero con los datos del paquete; si no puede resolverlo, pasa la conversación a un agente de la empresa cliente. Tras un intento fallido, el destinatario puede cambiar la dirección (apartado 11). Para acordar otro día habla con el repartidor o con el manager. Cambiar de PUDO no entra en esta versión. Si la hora prevista cambia durante el día, se actualiza la franja y se avisa al destinatario si se mueve más de 30 minutos.

Las consultas que la IA no resuelve llegan a una sección del área de manager, «Comunicaciones», desde donde la dirección de nave las atiende y ve todo lo que está pasando. Un rol de administración aparte queda para más adelante. **Aprobado** (21-12-2026).

### Chat con el repartidor

**Aprobado** (22-12-2026):

1. La página tiene dos opciones: «¿Tienes alguna duda? Escríbenos», que va a la empresa (Comunicaciones), y «Hablar con el repartidor», un chat directo con el repartidor que lleva ese paquete, que se abre cuando sale a reparto y sigue abierto los días siguientes. Por ejemplo: «hoy no estaré, déjamelo en el supermercado de abajo».
2. El destinatario solo ve «Repartidor», sin nombre ni teléfono, para que el repartidor no tenga que dar su número.
3. La app del repartidor tiene un apartado de chats con clientes. Desde cada paquete puede escribir al cliente, por ejemplo para avisar de la hora. También consulta el historial de sus mensajes de días anteriores, con su fecha. En esos chats pueden seguir escribiendo los dos, el repartidor y el cliente. **Aprobado** (23-12-2026).
4. El repartidor recibe notificaciones de los mensajes y puede contestar con respuestas rápidas predefinidas desde la propia notificación, sin desbloquear el móvil, como en WhatsApp o Instagram.
5. Todas las conversaciones se guardan aparte. Si hay un problema, la dirección puede consultar la conversación de un cliente con un repartidor en un día concreto.

**Mensajes por fecha. Aprobado** (23-12-2026). El repartidor puede abrir cualquier chat, de hoy o de días anteriores. «Ir a una fecha» abre el calendario del mes con el día de hoy marcado, y se puede pasar a los meses anteriores. Los días con mensajes salen en azul, los que tienen mensajes sin leer en naranja y los demás sin color.

El repartidor también puede llamar al cliente desde cada paquete, con el teléfono que ha dado el vendedor. Lo que afecta a la entrega de ese día, como dejarlo en el bar de abajo, lo hablan el cliente y el repartidor sin pasar por la dirección. **Aprobado** (22-12-2026).

**Número del repartidor. Aprobado** (22-12-2026). En la primera versión el repartidor llama desde su teléfono, con su propio número. Un número intermedio que lo oculte queda para el futuro. El chat de la aplicación no enseña ningún número.

### Avisos por correo

**Aprobado** (22-12-2026). El destinatario recibe un correo cuando el paquete llega a la nave, cuando sale a reparto, en cada intento fallido con su motivo y lo que puede hacer, cuando se entrega y cuando llega a un PUDO.

### Confirmación y reclamaciones del destinatario

**Aprobado** (22-12-2026). En su página, el destinatario puede decir si todo ha llegado bien o si hay algún problema: consta como entregado y no lo tiene, ha llegado roto o en mal estado, quiere devolverlo u otra queja.

La dirección lo ve en un apartado grande, «Comunicaciones», con cuatro partes:

1. **Consultas a la empresa:** dudas, cambios de dirección o cuándo sale la ruta.
2. **Chats entre clientes y repartidores.**
3. **Confirmaciones de recepción**, con sus objeciones.
4. **Reclamaciones.**

**Tickets de clientes. Aprobado** (26-12-2026). Los clientes pueden mandar correos o mensajes, que llegan al manager en un apartado de tickets. El manager los resuelve hablando con el cliente. Más adelante se valorará un rol de administrador; de momento todo lo lleva el manager.

Los tickets van dentro de «Comunicaciones» y reúnen las consultas a la empresa, las reclamaciones y las devoluciones que pide el cliente. Cada uno está abierto o resuelto, y al cerrarlo el manager escribe cómo se ha resuelto. **Aprobado** (26-12-2026).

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

Valores por defecto con los que empieza cada empresa (aprobados el 21-12-2026 y ampliados el 22-12-2026):

| Parámetro | Valor por defecto |
| --- | --- |
| Intentos de entrega sin ninguna respuesta del cliente | 5 |
| Días sin ninguna respuesta del cliente antes del último aviso | 12 |
| Días para contestar al último aviso | 3 |
| Días máximos para aplazar una entrega acordada con el cliente | 15 |
| Días en un PUDO esperando recogida | 15 |
| Destino al caducar | Devolución al vendedor |

Menú de configuración del manager: plazos de caducidad, reglas de prioridad (apartado 4), modos de enrutado disponibles y por defecto (apartado 8.2) y minutos a pie de una parada agrupada (apartado 9). Los valores son de la empresa y se aplican a todas sus naves.

### Incidencias

Tipos de incidencia que registra el repartidor o la nave: destinatario ausente, dirección incorrecta o incompleta, rechazado por el destinatario, paquete dañado, falta en palé, PUDO cerrado o lleno, paquete demasiado grande para el PUDO, falta de tiempo, avería de la furgoneta, accidente y robo.

Reglas:

1. Toda incidencia necesita un tipo. No hay foto ni comentario opcionales: cada tipo pide solo lo que necesita, según la tabla siguiente.
2. Un paquete con incidencia vuelve a la nave y queda listo para otro intento, salvo que haya agotado los intentos.
3. Al caducar, el paquete pasa a «Pendiente de devolución» y se avisa al vendedor y al destinatario.
4. El vendedor ve el motivo de cada incidencia en su portal.

**Accidente y robo. Aprobado** (26-12-2026). Son dos incidencias aparte de la avería. En las dos, el manager recibe un aviso al momento y al repartidor le sale un botón para llamarle y resolverlo. En un accidente puede traspasar sus paquetes a un compañero, como en una avería (apartado 8.7), y en un robo marca qué paquetes le faltan. La pantalla de accidente dice «si hay heridos, llama primero al 112».

**Qué pide cada fallo al repartidor. Aprobado** (23-12-2026). Sin el dato obligatorio no se puede guardar la incidencia.

| Tipo | Qué pide |
| --- | --- |
| Destinatario ausente | Si la app no detecta una llamada o un mensaje al cliente, pregunta «¿Has llamado al cliente?» antes de guardar |
| Dirección incorrecta o incompleta | Explicación escrita, obligatoria |
| Rechazado por el destinatario | Explicación escrita, obligatoria |
| Paquete dañado | Foto, obligatoria |
| PUDO cerrado o lleno | Foto, obligatoria |

La pregunta de «ausente» solo recuerda que hay que contactar con el cliente; no obliga. Se puede guardar sin haber contactado. **Aprobado** (23-12-2026).

**Dirección incorrecta. Aprobado** (22-12-2026). El paquete se guarda en un sitio aparte de la nave y no vuelve a salir hasta que se corrige la dirección. La corrige el vendedor, que también puede dar instrucciones para entregarlo, o el manager cuando habla con el cliente. Vale igual para los que llegan del vendedor con la dirección mal.

**Corregir la dirección en la nave. Aprobado** (26-12-2026):

1. La nave tiene una zona para los paquetes con la dirección incorrecta.
2. Cuando el manager habla con el cliente, lo llame uno o el otro, escribe en la app la dirección nueva.
3. Al paquete se le pone una etiqueta nueva, con su QR y la dirección nueva.
4. Se clasifica en la ruta que le toca: la misma de antes o, si la dirección es de otra zona, la nueva.

El código del paquete no cambia con la etiqueta nueva, para no perder su historial (apartado 5). Lo que cambia es la dirección. **Aprobado** (26-12-2026).

**Si el paquete ya va en la furgoneta. Aprobado** (26-12-2026). Si el cliente cambia la dirección con el repartidor en ruta, ese día no se entrega: vuelve a la nave y sigue estos mismos pasos.

**Intentos fallidos. Aprobado** (22-12-2026):

1. En cada intento fallido, el destinatario recibe un correo con el motivo. Desde el enlace puede cambiar la dirección o hablar con el manager.
2. La app guarda los días que lleva cada paquete en la nave, sus intentos y cada contacto con el cliente.
3. Después, lo que pasa con el paquete depende de si el cliente responde:

| Situación | Qué se hace | ¿Gasta intento? |
| --- | --- | --- |
| El cliente responde y quiere el paquete, pero no está o no puede | Se acuerda un día en que pueda o se cambia la dirección, y se entrega | No |
| El cliente responde y no quiere el paquete o no puede recibirlo | Se devuelve al vendedor | No |
| El cliente no responde por ningún medio | Se vuelve a intentar, hasta 5 veces | Sí |
| 12 días sin ninguna respuesta | Último aviso: tiene que contestar o el paquete se devuelve al vendedor | No |
| Falta de tiempo o avería del vehículo | El paquete vuelve a salir | No |

«No responde» significa que no coge las llamadas, no contesta en el chat, no escribe por correo y no habla con el manager. Basta una respuesta por cualquiera de esos medios para que cuente como contacto.

**Plazos. Aprobado** (22-12-2026):

1. Los 12 días se cuentan desde el primer intento fallido sin comunicación por parte del cliente. Tras el quinto intento, el paquete espera en la nave hasta el día 12.
2. Después del último aviso, el cliente tiene 3 días para contestar. Si no contesta, el paquete se devuelve al vendedor.
3. Si el cliente contesta, los intentos y los días vuelven a cero. Si luego falta al día acordado sin avisar, ese es el primer intento de la nueva cuenta.
4. El día acordado puede ser como máximo 15 días después. Cada empresa ajusta ese máximo según lo que pueda guardar su nave.

**Devoluciones al vendedor. Aprobado** (22-12-2026). El vendedor confirma que las ha recibido. Las cajas y los palés llevan su QR.

**Cómo prepara el mozo las devoluciones. Aprobado** (25-12-2026):

1. Tiene un apartado para devolver paquetes, que puede preparar devoluciones para varios vendedores.
2. Casi todos los paquetes van sueltos, pero también puede devolver dos o más juntos.
3. Puede meter cualquier número de paquetes en una caja y poner las cajas en palés, o poner todos los paquetes en una sola caja grande encima de un palé. Qué formas se usan se acuerda con cada empresa cliente.

**Cajas sobre un palé. Aprobado** (25-12-2026). El mozo escanea los paquetes de una caja, por ejemplo 20, la cierra, imprime su QR y lo pega. Repite lo mismo con las demás, por ejemplo hasta 8 cajas. Después las apila en un palé, lo envuelve con film y le pega el QR del palé. El QR de cada caja muestra sus paquetes, y el del palé, sus cajas con los paquetes de cada una.

**Quién lleva la devolución. Aprobado** (25-12-2026). Depende del vendedor: unos la recogen en la nave y a otros se la transporta la empresa de reparto. El manager indica el modo de cada vendedor.

**Pasos de una devolución. Aprobado** (25-12-2026). El mozo lo empaqueta todo desde su pantalla, sin que intervengan otros roles:

1. El mozo elige la forma en cada devolución: sueltos, en cajas, en cajas sobre un palé o en una caja grande sobre un palé.
2. Escanea todos los paquetes y envía la devolución al manager.
3. El manager la aprueba antes de que salga, o pide que se revise.
4. El mozo la entrega al vendedor o la carga en el camión, según el modo de ese vendedor, y el vendedor confirma en su portal que la ha recibido.
5. El manager gestiona la lista de vendedores y acepta tanto las devoluciones como las entregas que llegan de ellos (apartado 4).

## 12. Idiomas

Toda la plataforma está en español, catalán e inglés, con un selector en Ajustes que cambia la app entera. **Aprobado** (17-12-2026).

El idioma lo elige cada usuario, y la página del destinatario sigue el idioma de su navegador con opción de cambiarlo.

## 13. Tema claro y oscuro

En Ajustes, cada usuario elige tema claro, oscuro o automático. En automático, la app pasa a oscuro cuando el sistema del móvil detecta poca luz, como hace Google Maps, para trabajar bien de noche. **Aprobado** (21-12-2026).

**Lectura en el tema oscuro. Aprobado** (23-12-2026). En el tema oscuro se tienen que leer bien todos los textos, fechas, filtros y botones, también cuando están seleccionados.

## 14. Punto de recogida (PUDO)

El PUDO tiene su propia interfaz para gestionar los paquetes que recibe y los que entrega. **Aprobado** (22-12-2026).

1. El PUDO tiene un QR que identifica su tienda. El repartidor lo escanea al llegar, para registrar que está dejando los paquetes en ese sitio. Hasta entonces no puede escanear paquetes.
2. El repartidor escanea los paquetes asignados a ese PUDO que deja allí. Con todos escaneados pulsa «Completar escaneo». Para él quedan como entregados.
3. La persona del PUDO pulsa «Recibir paquetes», escanea los mismos bultos y confirma que los ha recibido, por ejemplo 5 de 5.
4. Cada cliente recibe un correo que dice en qué punto está su paquete, con la dirección, desde qué hora, hasta qué día puede recogerlo y que después volverá a la nave. Lleva un código o un QR para recogerlo.
5. El cliente enseña el código o el QR y el PUDO lo valida antes de darle el paquete. Entonces el paquete pasa a «Entregado».

Hasta que el cliente lo recoge, el paquete está en estado «En PUDO», aunque para el repartidor ya cuente como entregado.

**Entrega parcial en el PUDO. Aprobado** (23-12-2026). Si el PUDO no acepta algún paquete, el repartidor entrega los demás, por ejemplo 4 de 5, y continúa con el que falta sin escanear. Ese paquete queda «Pendiente de entrega» en ese PUDO, y después el repartidor puede marcarle un fallo: demasiado grande, PUDO saturado u otro motivo. No gasta intento, porque no depende del cliente, y vuelve a la nave como cualquier incidencia (apartado 11).

**Redirigir a otro PUDO. Aprobado** (23-12-2026). Los paquetes que no se pueden dejar en un PUDO se pueden pasar a otro:

1. Vale si el PUDO no los acepta por tamaño o está saturado, si su horario no es correcto, si está cerrado por vacaciones o similar, o si se ha dado de baja como punto de recogida.
2. Los paquetes salen del primer PUDO y se suman a los que ya tenía el segundo. Por ejemplo, si había 6 en cada uno y el primero está cerrado, el primero se queda con 0 y el segundo con 12.

El cambio lo hace el repartidor en el momento en que cancela la entrega en un PUDO. Puede elegir los PUDO que estén a 1,5 km como máximo del que ha fallado, para no alejar el paquete del cliente. Un PUDO a esa distancia vale aunque tenga otro código postal. Si no hay ninguno a esa distancia, la app propone el más cercano y el repartidor decide: lo lleva allí o, si está demasiado lejos, devuelve los paquetes a la nave. **Aprobado** (23-12-2026).

El cliente recibe un correo con la dirección del nuevo PUDO y no tiene que aceptarlo antes. **Aprobado** (23-12-2026).

**Paquete que no cabe en ningún PUDO. Aprobado** (23-12-2026):

1. El repartidor avisa al manager desde la app de que ese paquete no puede ir a ningún PUDO.
2. El paquete queda restringido, no se puede volver a asignar a un PUDO, y vuelve a la nave.
3. Al día siguiente, el manager acuerda con el cliente cómo entregárselo.

**Alta del PUDO. Aprobado** (22-12-2026). La dirección de nave invita al PUDO por correo. Un PUDO que trabaja con varias empresas de reparto tiene una sola cuenta.

**Paquetes que nadie recoge. Aprobado** (22-12-2026):

1. Un paquete está en el PUDO 15 días como máximo.
2. Pasado ese plazo, el primer repartidor que vaya a ese PUDO lo recoge y lo escanea como «Devuelto del PUDO».
3. La nave lo escanea al llegar y deja de constar en el PUDO.
4. El cliente tiene que hablar con el manager para que vuelva a salir a reparto o se devuelva al vendedor. Si no dice nada, se aplica el plazo sin respuesta (apartado 11).

## 15. Trabajo sin cobertura, escaneo y navegación

**Aprobado** (22-12-2026):

1. Repartidores y mozos pueden seguir trabajando sin conexión. Todo lo que hacen se guarda en el dispositivo y se sube solo al recuperarla, con su hora real.
2. Al escanear hay un sonido y una vibración para «bien» y otros distintos para «error».
3. Si se escanea un paquete o un carrito que no toca, la app lo bloquea y no lo registra.

**Botón de volver. Aprobado** (23-12-2026). En toda la aplicación, cada vista a la que se entra desde otra lleva arriba a la izquierda un botón para volver atrás, por ejemplo al abrir los mensajes de un cliente o al enviar un paquete.

Solo sale en las pantallas donde tiene sentido volver. No lo llevan las pantallas principales de cada menú ni el inicio de sesión. Al salir de un formulario a medias, la app pregunta «¿Salir sin guardar?». **Aprobado** (23-12-2026).

**Pantalla de inicio y barra del repartidor. Aprobado** (23-12-2026):

1. La pantalla de inicio del día solo se usa para escanear el carrito o los paquetes uno a uno. Si escanea el carrito, ya no se le ofrece escanear uno a uno; los paquetes de más se añaden después con el botón Escanear. No lleva barra de abajo ni botón de escanear aparte.
2. Después, la barra de abajo ya no incluye esa pantalla y sí los mensajes.
3. La barra lleva cuatro pestañas (Mapa, Ruta, Mensajes y Yo) y, a la derecha, el botón redondo Escanear. Con la ruta ya hecha, el botón Escanear da dos opciones: buscar un paquete de la ruta, que muestra su información, o añadir paquetes nuevos. Al terminar de añadirlos, la ruta se recalcula.

**Escanear un paquete de la ruta. Aprobado** (24-12-2026). Al escanearlo sale la información de ese paquete, con los botones «Entregar» y «Fallo» para gestionarlo desde ahí. «Ver en el mapa» abre el mapa centrado en ese paquete y con su ficha abierta en la parte de abajo, igual que al tocarlo en el mapa.

En la pantalla de inicio se llega a Yo desde el avatar, porque no hay barra. **Aprobado** (23-12-2026).

**Notificaciones del repartidor. Aprobado** (24-12-2026). Recibe estas y la de cambio de ruta que se explica debajo, y ninguna más:

1. Un compañero le quiere traspasar sus paquetes (apartado 8.7).
2. El manager responde a su ticket de faltas (apartado 8.4).
3. El manager aprueba o rechaza sus días libres (apartado 8.6).
4. Hay cerca un aviso de calle que afecta a su furgoneta, como obras, una calle sin salida o una calle estrecha (apartado 9.1). Con la app abierta sale en la parte de abajo como posible peligro delante, con dos botones: el peligro sigue ahí o ya no está. Su respuesta cuenta para confirmar o desmentir el aviso. Con el móvil bloqueado sale una notificación con el nombre de la app y qué hay delante.
5. Un cliente le escribe: sale el nombre del cliente en grande y debajo el mensaje (apartado 10).

El cambio de horario de un PUDO no se notifica.

**Cambios con la ruta empezada. Aprobado** (24-12-2026). Si un cliente pide la entrega para otro día, el paquete sale de la ruta de hoy, la ruta se recalcula y el repartidor recibe una notificación. El manager no puede añadir paquetes a un repartidor que ya está en ruta, porque no se los puede dar en mano. Para más adelante, sin aprobar: que el manager pueda pedirle que vuelva a la nave a recoger otros, justo antes o poco después de salir.

**Menú y barra del mozo. Aprobado** (25-12-2026):

1. La barra de abajo lleva solo Menú, Escanear y Yo. Menú abre la pantalla de inicio, con las seis cosas que puede hacer.
2. No hay un apartado «Clasificar», porque hacía lo mismo que Escanear. Al escanear un paquete sale su información, con la ubicación donde está o donde hay que dejarlo.
3. «Buscar» pasa a llamarse «Etiquetado» (apartado 5).

«Carritos» ocupa en la pantalla de inicio el sitio que deja «Clasificar». **Aprobado** (25-12-2026).

**Traslados entre naves. Aprobado** (25-12-2026). El mozo tiene un apartado para enviar paquetes a otra nave, parecido al de devoluciones. El manager pide cada traslado. El mozo escanea al cargar y confirma la salida, y en la otra nave se escanea al descargar (apartado 3). Si falta algo, se registra como en cualquier entrega (apartado 6).

**Empaquetar un traslado. Aprobado** (25-12-2026). El mozo empaqueta en el propio apartado de Traslados, con la misma herramienta que en las devoluciones (apartado 11): mete los paquetes en cajas, las apila en un palé e imprime el QR de cada caja y el del palé. Pueden salir palés, cajas o paquetes sueltos. En la otra nave se reciben como cualquier entrega: el QR del palé confirma todos sus paquetes, y las cajas solo se escanean si ese QR no se lee (apartado 6).

**Entregas del vendedor. Aprobado** (25-12-2026). Tienen dos partes. El mozo del vendedor empaqueta el envío igual que en las devoluciones: paquetes en cajas con su QR y cajas en un palé con su QR (apartado 4). El mozo de la nave lo recibe con el QR del palé, que confirma todos sus paquetes; solo escanea las cajas si ese QR no se lee (apartado 6).

**Menú del manager. Aprobado** (25-12-2026). Las opciones van agrupadas en temas que se despliegan. El tema de la página en la que está sale abierto, y cada tema muestra cuántos pendientes tiene aunque esté cerrado.

| Tema | Opciones |
| --- | --- |
| Reparto | Planificación, Repartidores, Flota, Ubicaciones y rutas |
| Paquetes | Paquetes, Entradas y salidas, Incidencias y caducidad, Tickets de faltas |
| Personal | Equipo, Calendario |
| Clientes | Comunicaciones |
| Empresa | Estadísticas, Configuración, Naves |

**Página «Paquetes» del manager. Aprobado** (26-12-2026). Sirve para buscar un paquete concreto y ver su información, sobre todo dónde está guardado.

**Plano de la nave. Aprobado** (26-12-2026). La primera versión muestra solo la zona escrita en grande, por ejemplo «Zona A2». El plano de la nave queda para una versión posterior.

**Paquete no localizado que aparece. Aprobado** (26-12-2026). Cuando alguien escanea en la nave un paquete no localizado, el manager recibe un aviso al momento y el paquete pasa a «En la nave» con su zona.

**Qué lleva la página. Aprobado** (26-12-2026). En el prototipo se llama «Buscar un paquete».

1. **Buscador.** Uno grande, por código, referencia del pedido, destinatario, dirección o código postal. También funciona con un lector de códigos.
2. **Filtros con contador.** Todos, En la nave, En reparto, Incidencias, Dirección incorrecta, No localizados y Prioritarios.
3. **Dónde está.** Sale en grande, arriba de la ficha: la zona de la nave con su ruta, el repartidor y el carrito con su parada, la zona de incidencias o de direcciones incorrectas, el PUDO con los días que le quedan, las devoluciones o el traslado. Si no se sabe, muestra el último sitio donde se vio y su ticket.
4. **Datos e historial.** Después van los datos del paquete y su historial, que se despliega.
5. **Acciones.** Marcar o quitar la prioridad (apartado 4), corregir una entrega marcada por error (apartado 7) y corregir una dirección incorrecta (apartado 11).

**Página «Entradas y salidas» del manager. Aprobado** (26-12-2026). Junta en una sola página los envíos en camino (apartado 4), las devoluciones a vendedores (apartado 11) y los traslados entre naves. Tiene tres pestañas: Llegadas, Salidas y Entre naves. Se puede consultar el historial de todo lo recibido y lo enviado, con el número de paquetes y las horas.

**Propuesta** para esa página, pendiente de que la revises en el prototipo:

1. **Buscador y filtros.** Se busca por número, vendedor, conductor, matrícula o albarán. Los filtros son Pendientes, Historial y Con diferencias.
2. **Cada movimiento.** Muestra lo previsto y lo real, el contenido, los paquetes enviados y recibidos, y las diferencias.
3. **Acciones.** El manager aprueba las devoluciones en Salidas y pide los traslados en Entre naves.
4. **Albarán digital.** Se hace en cada llegada y cada salida. El conductor y el mozo firman en el móvil del mozo y queda un PDF con las diferencias.
5. **Datos del conductor.** Nombre, empresa y matrícula, sin DNI.
6. **DeCA.** La app no lo genera, solo guarda su número.

**Qué es el DeCA (consultado el 26-12-2026).** Es el documento de control electrónico del transporte de mercancías por carretera, obligatorio desde el 5-10-2026 ([Interempresas](https://www.interempresas.net/Camiones-transporte-carretera/665200-Entra-en-vigor-el-DeCA-para-el-transporte-por-carretera.html)). Lo acuerdan quien contrata el transporte y quien lo hace. No lo necesitan los vehículos de menos de 2 toneladas de masa máxima autorizada ni el reparto de pocos bultos que maneja una sola persona ([trans.info](https://trans.info/es/deca-transportes-aclara-que-operaciones-estan-exentas-y-quien-debe-emitirlo-519791)). **Decisión pendiente:** un especialista tiene que confirmar si le toca hacerlo a la empresa de reparto cuando ella misma lleva una devolución o un traslado.

## 16. Repositorio y decisiones pendientes

El repositorio se vació el 21-12-2026: solo queda la versión nueva, con este documento en docs/especificacion-funcional.md y un README que lo resume. Las issues antiguas están cerradas. No hay nada más que hacer con el repositorio antiguo.

### Pendiente para la arquitectura

Quedan para la Etapa de arquitectura: probar juntas las piezas del navegador propio (apartado 9.2), el proveedor de horarios (apartado 8.2), cómo se guardan los datos de DNI (apartado 7) y cuánto tiempo se guardan los mensajes con los clientes (apartado 10).

### Decisiones pendientes de la revisión del 22-12-2026

Las preguntas Q-01 a Q-23 están respondidas y sus respuestas están en cada apartado. Los cambios del 23-12-2026 al 26-12-2026 también están aprobados, salvo lo que se marca como propuesta o decisión pendiente.

**Cobro contra reembolso. Aprobado** (26-12-2026): queda fuera de la primera versión.

Queda por decidir el detalle de la página «Entradas y salidas»: el albarán con firma, los datos del conductor y el DeCA (apartado 15). Faltan por revisar las demás pantallas del manager y las del vendedor y el PUDO.

Antes de programar, un especialista tiene que confirmar el uso del número de DNI (apartado 7).
