# EBD Consultores — Monotributo e IIBB

Sistema de gestión para liquidar monotributo (ARCA), ingresos brutos de Provincia
(ARBA) y de Capital (AGIP), y tasas municipales, con control automático de la
recategorización semestral.

**En línea:** <https://speranzaemiliano-rk.github.io/ebd/>

## Cómo se ve: tinta, resaltador y papel continuo

El aspecto sale de la mesa de un estudio contable, y cada material tiene un solo
trabajo:

- **Tinta** (azul de lapicera): el texto, la barra de arriba y el botón principal
  de cada pantalla.
- **Resaltador** (amarillo): quiere decir **«acá estás»**. La solapa abierta, la
  fila bajo el mouse, el campo que se está escribiendo. No se usa para avisar.
- **Papel continuo** (franjas verdes): las tablas van a renglón por medio, para
  seguir una fila ancha sin saltar a la de al lado. Los totales llevan la raya
  simple arriba y la doble abajo.

Cada organismo tiene su color fijo —ARCA azul, ARBA violeta, AGIP naranja,
municipal gris— en la franja de la carga y en el encabezado de la grilla.

Las filas son más bajas y las pantallas usan el ancho completo, para no tener que
achicar la página en el navegador. En el teléfono, el cuadro de honorarios
muestra los doce meses de a cuatro por renglón.

La letra es **Archivo**, de Omnibus-Type (Buenos Aires). Vive en `fuentes/`, con
sus licencias, junto con las de los íconos y las flechas: no se le pide nada a
ningún sitio de afuera. Los colores y las medidas están todos juntos al principio
del CSS de `index.html`, en `:root`. **Los emojis nuevos** tienen que estar en
`fuentes/iconos.woff2`; si no están, salen a color, como los dibuja cada
teléfono.

## La lista del mes, en Inicio

El trabajo del estudio es un mes y una lista de clientes: quién está liquidado y
quién no. Eso vivía repartido entre un recuadro que decía un número y la grilla
de **Liquidación**, a dos clics.

Ahora **Inicio** abre con la lista entera de los clientes activos del mes en
curso, y **lo liquidado se tacha solo**. Un cliente cuenta como liquidado por
tres motivos, en este orden:

1. **el mail del mes ya salió** —lleva la pastilla «Enviado»—;
2. **está tildado a mano**, acá o en «Mes completado» del cuadro de liquidación
   —es la misma marca: dos casilleros que dicen lo mismo guardan lo mismo—;
3. **no falta ningún importe**. Éste es el que más vale, porque nadie va a ir a
   marcar a mano lo que el sistema ya sabe. Es el mismo «falta» de la grilla, así
   que un **exento**, un **Monotributo Unificado** o un mes marcado **«sin
   boleta»** no lo trancan; y un cliente al que este mes no se le pide nada
   también sale tachado.

Cuando se tacha solo, el casillero queda **trabado**: destildarlo no cambiaría
nada —el sistema lo volvería a tachar— y el título dice por qué está tachado.
El que todavía falta dice **qué** falta («falta ARBA, Municipal») y, tocándole el
nombre, se abre su liquidación.

Arriba hay **‹ • ›** para mirar otro mes (el **•** vuelve al mes en curso), el
contador «3 de 12 liquidados» y un casillero para **esconder los liquidados**
cuando sólo interesa lo que queda.

> El recuadro **«Sin liquidar este mes»** contaba por una marca que **nadie
> escribía**: daba siempre el total de clientes, mes tras mes. Ahora cuenta lo
> mismo que la lista.

## Buscador general

La lupa de la barra —o **Ctrl+K** (⌘K en Mac)— abre un buscador que mira en
todo el sistema a la vez: **clientes** (por nombre, CUIT, mail o código de
actividad), **papeles** (por su nombre, con el cliente y el mes al lado) y las
**pantallas**. Se elige con las flechas y se entra con Enter; un papel abre al
cliente directo en sus papeles.

## Filtros en las columnas

En el listado de clientes cada columna tiene su filtro, pegado a la columna que
filtra: nombre, CUIT, actividad, categoría, impuesto, honorario y situación. Se
suman entre sí y con el buscador de arriba, y la ✕ del final los limpia todos.
Abajo dice cuántos clientes quedaron de cuántos.

## El socio a cargo, desde la ficha

Al cargar o editar un cliente se elige **qué socio se encarga**. Es el mismo
tilde del cuadro de **Socios**, puesto desde el otro lado: ese socio se lleva el
100% de lo que paga el cliente, y cambiarlo también cambia el reparto de lo ya
cobrado.

- Si el cliente está **repartido entre varios** o tiene un porcentaje propio, la
  ficha lo muestra pero no lo toca: eso se cambia en Socios.
- Sólo lo elige un **admin**, igual que en Socios. Un editor carga el cliente y
  queda «sin socio» hasta que un admin lo asigne.

## Entrar a un cliente

Tocar un cliente en el listado ya no abre una ventana: **se entra al cliente**.
La pantalla entera pasa a ser él, con su propia barra de secciones y un camino
de vuelta arriba a la izquierda.

| Sección | Qué trae |
|---|---|
| **Resumen** | Los dos cortes de recategorización, todos sus datos y la alícuota de IIBB que se le aplica, con su procedencia |
| **Comprobantes** | Lo facturado mes a mes, y el detalle de cada mes |
| **Recategorización** | Todos los cortes cumplidos de este cliente —no uno— y, abajo, el mes a mes de los doce que entran en el último: el número de arriba sale de esa suma y un mes sin cargar lo cambia entero |
| **Liquidaciones** | Qué paga por impuesto cada mes, cuántos VEP tiene y en qué estado está, con el botón para cargar |
| **Papeles** | Las carpetas por mes (ver abajo) |
| **Mails** | Qué mes se le mandó y cuál no, con el mismo ver y abrir en Gmail que usa la tanda |
| **Honorarios** | Lo que le corresponde al estudio mes a mes: monto, pagado, saldo y vencimiento |

Es la misma información de siempre, pero ordenada alrededor de la persona en
vez de alrededor de la tarea: antes estaba repartida en cinco solapas, cada una
con su propio filtro «elegí el cliente».

## Todo lo del cliente cuelga de Clientes

**Comprobantes**, **Liquidación** y **Honorarios** dejaron de ser solapas
sueltas de la barra de arriba. Ahora son las vistas «de todos los clientes» y
cuelgan de **Clientes**, en una sub-barra:

> Clientes · Comprobantes · Liquidación · Honorarios

No se perdió ninguna pantalla: la grilla mensual de liquidación y el cuadro de
honorarios del año siguen enteros, porque ver a todos los clientes juntos es
justamente lo que la pantalla de uno no reemplaza. Lo que cambió es que ahora
hay **una sola puerta**, y desde cualquiera de esas vistas el nombre del
cliente entra a su pantalla, en la sección que corresponde: desde la grilla de
liquidación cae en sus Liquidaciones, desde el cuadro de honorarios en sus
Honorarios.

Al revés también: adentro del cliente, **📥 Importar comprobantes** lleva a la
pantalla de importar con ese cliente ya elegido, para no tener que buscarlo de
nuevo en el desplegable.

La barra de arriba quedó en diez solapas en vez de trece, que en el teléfono es
la diferencia entre arrastrarla y no.

Los enlaces viejos siguen andando: los accesos directos del ícono de la app
(`?tab=tabLiquidacion`) y el buscador general abren esas pantallas igual, sólo
que ahora encienden **Clientes** arriba.

## El cliente elegido filtra TODO

Elegir un cliente —entrando a su ficha, o desde el desplegable de Comprobantes
o de Archivos— ahora filtra **las seis pantallas** del grupo Clientes: el
listado, Comprobantes, Recategorización, Liquidación, Mails y Archivos. Antes el
chip 👤 decía el nombre arriba y abajo seguían apareciendo los cien clientes:
sólo dos pantallas lo respetaban, y cada una a su manera.

Todas preguntan ahora lo mismo y **por id exacto** (`esElClienteElegido`).
Importa: Liquidación filtraba por **texto**, con match de prefijo, así que
«LA ESPIGA SA» traía también a «LA ESPIGA SRL». El campo de texto sigue estando
para buscar a mano; el chip ya no escribe ahí.

Soltarlo con la **✕** del chip devuelve todo a «todos» sin limpiar nada: con
nadie elegido la condición no corre. Dos arreglos que hacían falta para eso:

- el desplegable de **Comprobantes** no tenía opción «Todos los clientes», así
  que al soltar el chip la tabla se quedaba en el cliente viejo;
- en el **listado de clientes** —que es justamente donde uno va a elegir otro—
  el contador dice «Mostrando sólo a **Fulano** de 42 clientes · **ver todos**».

Y lo que se exporta es lo que se ve: los CSV de Clientes y de Recategorización
mandaban **todos** los clientes aunque la pantalla mostrara tres.

## Todos los años, no sólo el actual

El filtro de años de Comprobantes arrancaba en el año en curso y no tenía
«todos»: si el mes que se venía a mirar —o a corregir— era de otro año, la
pantalla decía «no hay comprobantes» y no había forma de llegar a él. Un cliente
al que recién se le importó la facturación vieja se veía **vacío**. Ahora la
primera opción es **Todos los años** y es la que viene puesta.

## El cliente elegido no se pierde al cambiar de vista

Las cuatro vistas que cuelgan de Clientes hablan del mismo cliente, pero cada
una tenía su forma de elegirlo: un desplegable en Comprobantes, un filtro de
texto en Liquidación, nada en Honorarios. Pasar de una a otra obligaba a volver
a buscarlo — y en un estudio con cien clientes, eso es la mitad del trabajo.

Ahora hay **un cliente elegido para todas**, y se ve en la sub-barra:

> Clientes · Comprobantes · Liquidación · Honorarios &nbsp;&nbsp; 👤 Estudio Jurídico Prueba ✕

- Elegirlo en el desplegable de **Comprobantes** lo deja elegido para las otras.
- **Entrar a un cliente** también lo elige: al salir a Liquidación sigue siendo
  el mismo.
- **Liquidación** abre con la grilla ya filtrada por él, y **Honorarios** con su
  sola fila.
- La **✕** del chip los vuelve a mostrar a todos. Limpiar los filtros de
  Liquidación hace lo mismo — es el mismo gesto.
- Se guarda en el navegador, así que tampoco se pierde al recargar.

Un detalle: el filtro de Liquidación es de texto, así que el cliente elegido
entra por ahí y se ve escrito. Si uno escribe otra cosa encima, soltar el
cliente **no** se lleva puesto lo que escribió.

## Los tres papeles de ARBA

Los papeles que ARBA pide todos los meses tienen su propio botón adentro del
bloque del impuesto:

> 📎 Subir VEP de pago &nbsp;&nbsp; 📎 Subir declaración jurada &nbsp;&nbsp; 📎 Subir acuse de presentación

Abren el selector de archivos con el tipo ya puesto, así no hay que ir a
elegirlo en una lista —que es donde se elige mal—. La declaración jurada que
carga es la de **Ingresos Brutos**, que es la suya.

El **VEP de pago** tenía que entrar por la lista de «otro papel», y terminaba
subido como **acuse**, que era el tipo que estaba al lado. Ahora tiene su botón,
y además es el papel del que salen el importe, el número y el vencimiento.

El **acuse de presentación** es un tipo de papel más, disponible también en la
lista de los cuatro impuestos. Es el que prueba que la declaración se presentó,
y es lo primero que piden en una fiscalización.

Un detalle que importa: el número que trae un acuse o una declaración jurada es
el de **transacción**, no el de un VEP, así que **no se copia al casillero del
Nº de VEP**. Si se copiara, la liquidación diría «2/2» con el volante todavía
sin emitir. El importe sí se aprovecha.

Para todo lo demás sigue estando la lista, que arranca en **VEP**: es lo que se
sube sin pensar, y lo que el bloque es.

## Un cliente con varias actividades

Un contribuyente puede tener más de una actividad, y en ingresos brutos **cada
una tiene su alícuota**. En la ficha se cargan todas las que haga falta, con
**+ Agregar actividad**.

La **primera es la principal**, y es la que el sistema usa para calcular. No es
una simplificación caprichosa: el sistema tiene un total facturado por mes, no
una venta por actividad, así que no puede repartirlo solo — y repartirlo mal
sería peor que no repartirlo. Las demás quedan anotadas y se muestran en el
Resumen del cliente **con la alícuota que les correspondería**, para que se vea
que existen y cuánto tributaría cada una.

Quitar la principal asciende a la siguiente: siempre hay una primera.

Los clientes cargados antes, que tienen una sola actividad en los campos
viejos, siguen funcionando igual — no hay que migrar nada. `codigoNAES` y
`actividadIIBB` siguen existiendo y valen siempre lo mismo que la principal.

## Leer la constancia sin salir de la ficha

El lector de constancias estaba sólo en el encabezado de Clientes: si ya se
estaba con la ficha abierta, había que cerrarla —perdiendo lo escrito— para
usarlo. Ahora la ficha tiene arriba su propio **📄 Leer una constancia**.

Como en toda la app hay **un solo cuadro**, el lector no puede abrirse encima de
la ficha. Así que se guarda lo que haya escrito, se abre el lector, y al
terminar la ficha vuelve con lo suyo **más** lo que trajo la constancia.

**Lo escrito a mano gana**: la constancia rellena huecos, no pisa. Y si ya había
actividades cargadas, la de la constancia **se suma** en vez de reemplazarlas
—puede ser otra de las que desarrolla, y borrar lo cargado sería peor que tener
una de más—.

## El sitio de cada municipio

ARCA, ARBA y AGIP se pagan siempre en la misma web y el sistema ya las sabe.
**La tasa municipal es la excepción**: cada municipio tiene la suya, y era el
único impuesto donde había que acordarse de a dónde entrar.

Ahora el link se carga **una vez por municipio** —el nombre que está en la
ficha del cliente— y lo usan todos los clientes de ese municipio:

- en la **liquidación**, el bloque de la tasa municipal muestra el enlace al
  sitio, listo para abrir;
- en la **bóveda de claves**, «🔑 Entrar» del municipio ya abre la página, igual
  que los otros tres organismos;
- si el cliente todavía no tiene municipio, se cargan el nombre y el link
  juntos **desde la propia liquidación**, sin salir a editar la ficha.

Se administran en **Configuración → Municipios** (agregar, editar, borrar). El
campo *Municipio* de la ficha sugiere los ya cargados, para que escribir
«Avellaneda» de dos formas distintas no termine en dos municipios de los cuales
uno se queda sin link.

Un link pegado sin `https://` se completa solo; uno que no sea `http`/`https`
se rechaza, porque termina adentro de un enlace de verdad.

## Corregir el mes de una liquidación

Una liquidación cargada en el mes equivocado —septiembre cuando era agosto— no
tenía arreglo: había que cargarla entera de nuevo en el mes bueno y borrar la
vieja, con los adjuntos incluidos.

Adentro de la liquidación, arriba de todo, ahora dice **Período liquidado:
septiembre de 2026 · cambiar**. Mover lleva **todo lo del mes de ese cliente**:
los importes, los VEP y los papeles que estaban archivados en ese período. Si
los papeles no se mudaran, quedarían en un mes donde ya no hay nada.

Dos frenos: **no pisa** un mes que ya tiene una liquidación cargada, y pide
guardar antes si hay algo escrito sin guardar (mover rearma el cuadro desde la
base y se perdería sin decir nada).

## Borrar una liquidación

Una liquidación cargada al cliente equivocado, o duplicada, no tenía forma de
irse: se podían vaciar los importes a mano, pero el mes seguía figurando.

Adentro de la liquidación, en la misma línea del período:

> Período liquidado: **septiembre de 2026** · cambiar · **borrar**

Antes de borrar dice exactamente qué se lleva —qué importes, cuántos VEP— y qué
**no**: los papeles subidos (DDJJ, acuses, boletas) **no se tocan**. Viven en
los papeles del cliente y son suyos; la liquidación es sólo el mes donde se los
cargó. Los VEP sí se van, porque viven adentro de ella.

## Ver y descargar no necesita permiso de escritura

El botón para entrar a la liquidación existía **sólo con permiso de edición**,
así que un rol *lector* no podía ni abrirla para descargar lo que ya estaba
cargado. Ahora entra igual: el botón dice **Ver** en vez de *Cargar*, los
campos van bloqueados, no aparece *Guardar* —que le rebotaría— y los papeles se
abren y se bajan normalmente.

## Lo facturado y la puerta del organismo, en cada bloque

Liquidar un mes es mirar cuánto facturó el cliente y entrar al sitio del
organismo a sacar el volante. Las dos cosas estaban en otro lado: la
facturación en Comprobantes, y el acceso en la bóveda —que además abre su
propio cuadro, y adentro de la liquidación no puede, porque hay un solo—.

Ahora cada bloque de impuesto arranca con las dos:

> 🧾 Facturado en agosto de 2026: **$ 800.000** · lo facturado en 2025: **$ 8.400.000** · categoría **D** &nbsp;&nbsp; `🔑 Entrar a ARCA ↗`

El enlace **copia el CUIT del cliente en el mismo clic**. Los organismos abren
con el último CUIT usado en esa computadora y no hay forma de decirles cuál
queremos, así que al llegar ya está en el portapapeles y alcanza con pegar. La
contraseña sigue en la bóveda: acá no se muestra ninguna.

Lo que se copia son los **once dígitos pelados** —`20123456780`, sin guiones—:
así lo piden los formularios de ARCA, ARBA y los municipios, y si se pega con
guiones lo rechazan, muchas veces sin decir por qué. El bloque lo muestra igual
que como lo copia, para que no haya sorpresa al pegar. Lo mismo en la bóveda:
si el usuario guardado es un CUIT, se copia pelado; si es un usuario de verdad
—o una clave— se copia tal cual, letra por letra.

El municipio manda al sitio que se cargó para él, con su nombre. Si no tiene
sitio cargado no aparece el botón: no hay a dónde ir.

## El botón «Entrar a …» vuelve a copiar el CUIT

El botón abre el sitio del organismo **y** deja el CUIT copiado, las dos cosas
en el mismo clic. Había dejado de copiar — y sin decir nada.

La forma moderna de copiar (`navigator.clipboard.writeText`) devuelve una
promesa, y el navegador la rechaza si **el documento no tiene el foco**. Abrir
la pestaña nueva es justamente lo que le saca el foco al documento: para cuando
la promesa iba a correr, ya era tarde. El error se descartaba en silencio, así
que el botón prometía copiar, no copiaba, y no avisaba — lo peor de los tres
mundos, porque uno pega lo que tenía de antes sin mirar.

Ahora se copia con la forma vieja (un `textarea` y `execCommand`), que es
**sincrónica**: termina adentro del clic, antes de que el navegador se lleve el
foco. Está obsoleta y es la única que sirve para este caso. Si por lo que sea no
anduviera, se prueba igual la moderna; y si ninguna pudo, **lo dice** y muestra
el CUIT para copiarlo a mano.

El mismo arreglo va en la bóveda de claves, que tiene el mismo botón de «copiar
el CUIT y abrir el sitio» con el mismo problema.

## Copiar un importe para pegarlo en el ente

En pantalla un importe se lee **$ 5.763.310,35**, que es como tiene que leerse.
Pero eso pegado en el formulario de ARCA o de ARBA **no entra**: los formularios
quieren el número pelado. Sacarle el signo y los puntos a mano, mirando la
pantalla de al lado, es justo el paso donde se cambia un dígito.

Al lado de cada importe hay ahora un **📋** que lo deja copiado así:

> 5763310,35

Sin signo, sin puntos de miles y con coma decimal. Está en lo emitido y lo
recibido de cada mes —en la solapa **Comprobantes** del cliente y en la grilla
general—, en los totales del año, y en la liquidación al lado del botón para
entrar al organismo, que es donde están **lo facturado del mes** y **la base de
los doce meses**: los dos números que se copian para liquidar.

Un importe en cero no lleva botón: no hay nada que pegar.

## «Enviar al cliente» ya no se queda colgado

Pasaba esto: se tocaba **Enviar al cliente**, se abría la pestaña «Preparando el
correo…», aparecía **«Adjuntando los papeles…»** y ahí quedaba. Para siempre.
Sin error, sin aviso, sin bajar nada.

Lo raro era que el respaldo ya existía: si algo **falla**, el sistema baja los
papeles y abre el correo igual, diciendo por qué. El problema es que no estaba
fallando: estaba **esperando**. Una promesa que queda pendiente no rechaza, así
que ningún `catch` corre, el respaldo no se dispara, y la pestaña reservada se
queda abierta con ese texto — nadie la cierra, porque lo único que la cierra es
justamente el `catch` que nunca llega.

Había **tres pasos sin reloj**, y ninguno tenía forma de darse por vencido:

- **El permiso de Google.** Es el peor: su promesa sólo la cierran los callbacks
  de la librería de Google. Si ésta no llama a ninguno de los dos —el popup
  quedó detrás de la pestaña esperando un login, las cookies de terceros están
  bloqueadas, la red se cayó— no hay nada en el programa que la despierte.
- **La lectura de los papeles.** `once("value")` de Firebase no falla cuando no
  hay conexión: espera.
- **La subida a Gmail.** Un `fetch` sin `AbortController` ni límite de tiempo.

Ahora cada paso tiene su reloj (`conLimite`), y al vencerse **rechaza** — que es
exactamente lo que hace entrar al camino de respaldo que ya existía. Los plazos
son generosos a propósito (30 s el permiso, 25 s cada papel, 2 min la subida):
el objetivo no es cortar rápido sino que **exista un final**. La subida además
se **corta de verdad** con `AbortController`: un `fetch` abandonado sigue
ocupando la conexión.

Dos cosas más: un papel que no vuelve **se saltea** y el resto se manda igual,
en vez de frenar el envío entero; y a los quince segundos la pestaña deja de
mostrar una palabra quieta y cuenta qué está pasando («está tardando. Si no
responde, bajo los papeles y abro el correo igual»), porque una palabra
congelada no distingue «está trabajando» de «se colgó».

## La boleta que subís deja el importe guardado

Pasó de verdad: se subió la boleta de la tasa municipal de un cliente, el papel
quedó archivado, y el mes siguió diciendo **«falta»** durante semanas.

La causa eran **dos mitades de una misma acción que se guardaban distinto**. El
papel se guarda apenas se sube. El importe que la IA saca de ese papel, hasta
ahora, no: se escribía en la pantalla y se perdía al cerrar el cuadro sin
apretar **Guardar**. Nada lo decía.

Ahora lo que el papel completa **se guarda solo**, por ruta puntual (el importe,
el número y el vencimiento), sin pisar el archivo del VEP ni el link que viven
al lado. El cartel lo dice: «Completé del papel **y lo guardé**».

Y cuando la IA **no puede leer el papel** —está saturada, o falla—, el papel se
archiva igual (perderlo sería peor) pero el aviso ahora dice con todas las
letras: **«El papel quedó guardado, pero el importe sigue vacío»**, y qué hacer.
Ése era el agujero exacto: el cartel hablaba del papel y uno entendía que estaba
todo cargado.

## «Este mes no hay boleta»

Un mes sin boleta no es un olvido, pero la única forma de que dejara de decir
«falta» era inventar un importe. Cada impuesto tiene ahora su casillero **«Este
mes no hay boleta — nada que pagar»**: la columna muestra **—** en gris, el mes
deja de estar esperando ese importe y no pide su VEP. Si igual hay un importe
cargado, manda el importe.

## Una sola regla para las dos tablas

La grilla mensual y la solapa **Liquidaciones** de la ficha muestran lo mismo y
lo decidían por su cuenta, así que se habían separado: la ficha no sabía del
**régimen simplificado** de AGIP ni del **Monotributo Unificado** de ARBA y decía
«falta» donde la grilla decía «—» o «unificado», y recalculaba el contador de VEP
y el estado a mano.

Ahora las dos pasan por `celdaImpuestoLiq` y por `_estadoLiqDe`. Dos pantallas
que dicen cosas distintas del mismo mes es peor que cualquiera de las dos
equivocada: no se sabe a cuál creerle.

## La casilla del estudio, a un toque

En la barra de arriba hay un botón **✉️** que abre la casilla de
**ebdconsultores@gmail.com** en una pestaña nueva. Está al lado del buscador,
así que se llega desde cualquier pantalla.

Es lo otro que faltaba del correo: el resto del sistema abre Gmail para
**escribir** uno (el mail del mes, la liquidación); esto abre la **bandeja de
entrada**, para leer lo que llegó.

Dos detalles que importan:

- Va a la casilla **configurada**, no a una escrita a mano en el programa: si
  mañana el estudio cambia de dirección en **Configuración → Casilla de Gmail
  del estudio**, el botón la sigue sola, y el título del botón también.
- Lleva `authuser`, igual que el resto del sistema: si en el navegador hay
  varias cuentas de Google abiertas, sin eso Gmail abre la que quedó logueada
  de última — en una computadora compartida, cualquiera.

## La hoja del teléfono se agarra

En el celular el modal no es una ventana: es una hoja que sube desde abajo.
Hasta ahora sólo se podía cerrar con la ✕ de la esquina de arriba — el camino
largo para el pulgar, veinte veces por día. Ahora **se agarra y se baja**, con
una barrita arriba que lo dice sin una palabra.

Cuatro cosas hacen que se sienta un objeto y no una animación:

- **Va pegada al dedo, 1 a 1**, desde donde se la agarró.
- **Hacia arriba se resiste cada vez más** en vez de frenar en seco: lo que se
  resiste de a poco se lee como «hay algo, pero no hay más».
- **Al soltar decide por a dónde iba, no por dónde quedó.** Se proyecta la
  velocidad —la misma cuenta que usa el scroll para frenar— así que un envión
  corto y rápido la cierra aunque haya recorrido tres centímetros, y bajarla
  despacio y poco no.
- **Se puede volver a agarrar en pleno regreso.** El movimiento arranca siempre
  del valor que está *en pantalla*, no del final, así que agarrarla en el medio
  del camino no la hace saltar.

La velocidad se mide sobre los **últimos 100 ms**, no sobre todo el recorrido: si
alguien baja la hoja, se arrepiente y la sube justo antes de soltar, el promedio
del gesto seguiría diciendo «iba para abajo» y la cerraría en contra de lo que
pidió.

El velo del fondo se aclara a medida que la hoja baja, así el gesto se entiende
sin haberlo terminado; y al agarrarla, las esquinas de arriba se redondean y
aparece una sombra: la hoja se despega del marco.

Para que se pueda agarrar de cualquier lado, el gesto también arranca desde el
cuerpo del formulario — pero **sólo si ya está arriba de todo y el dedo va hacia
abajo**; si no, está scrolleando, y sobre un campo o un botón nunca.

⚠️ **Si hay cambios sin guardar, el gesto no cierra nada.** La hoja vuelve sola
a su lugar y aparece la misma pregunta que con la ✕. Un gesto rápido no puede
perder lo que uno cargó.

En la computadora nada de esto aparece: ahí sigue siendo una ventana centrada.

## El total de honorarios de cada mes

El cuadro de Honorarios tenía los cuatro indicadores del **año** arriba y la
deuda de cada cliente a la derecha, pero no el total de **cada mes**: la
pregunta de todos los meses —«cuánto factura el estudio en agosto»— había que
sacarla sumando la columna a mano.

Ahora el cuadro cierra con una fila **Total del mes**:

- El número grande es **lo que corresponde cobrar** ese mes, sumando todos los
  clientes de la columna. Abajo, en chico, **lo que falta cobrar** —o
  «cobrado» si entró todo, o «sin cobrar» si no entró nada—. Se muestra lo que
  falta y no lo cobrado porque es la misma información y la que sirve para
  actuar es la que falta (y entra en el ancho de la columna).
- Un mes en el que ningún cliente tenía honorario queda en guion, no en cero.
- La última columna trae la **deuda de todos sumada**.
- Con un cliente elegido, la fila suma sólo a él y lo aclara («1 cliente»).

El CSV exportado cierra con las mismas dos filas, **TOTAL DEL MES** y **COBRADO
DEL MES**, para no tener que rearmarlas con una fórmula.

## La Caja por período

La Caja mostraba **un mes por vez** y no había forma de ver dos seguidos, ni el
año, ni todo. Ahora el filtro es un **rango**: *Desde* y *Hasta*, más tres
atajos — **Este mes**, **Este año** y **Todo**.

- Arranca en el mes en curso, igual que antes: es lo que se mira casi siempre.
- Dejar **Desde** vacío significa «desde el principio»; **Hasta** vacío, «hasta
  hoy»; los dos vacíos, todo. Eso es lo que hace **Todo**.
- Si se escriben al revés, el rango **se da vuelta solo**: es más probable que
  sea un error de tipeo que querer ver la nada.
- Los totales dicen de cuándo a cuándo y cuántos movimientos son («Totales de
  enero de 2026 a diciembre de 2026 · 4 movimientos»), y la última columna pasa
  de **Saldo del mes** a **Saldo acumulado** cuando el rango es más de un mes.
- **Exportar CSV baja lo que se está viendo**, no el mes en curso, y el archivo
  se llama por el rango (`caja-202601-a-202612.csv`, `caja-todo.csv`).
- Una vez que tocaste el rango, cambiar de cuenta o de tipo **no te devuelve al
  mes en curso**.

## La Caja, unificada o por socio

Arriba de la Caja se elige entre **Caja unificada**, la de siempre, y **Cajas por
socio**. Usa los socios que ya están en la pestaña **Socios** y no guarda nada
nuevo: es otra forma de mirar los mismos movimientos. Cada uno cae en una caja así:

1. Si la **cuenta es de un socio** —su nombre está como titular—, va a su caja.
2. Si la cuenta es **compartida**, lo que paga un cliente va al **socio que lo
   atiende**; si son varios, a cada uno su parte.
3. El resto queda en la **caja común**: los gastos pagados desde cuentas
   compartidas y los clientes sin socio, o con un reparto que no suma 100%.

La suma de las cajas da siempre la unificada. Cambiar el socio de un cliente o el
titular de una cuenta **también mueve lo ya cargado**, igual que en Socios. El CSV
baja lo que se está viendo, con la columna «Caja» adelante.

La opción la ven **sólo los administradores**; el resto ve la caja de siempre.

## Editar un cobro desde la Caja

Los movimientos que se generan al cobrar un mes en Honorarios aparecían en la
Caja con la leyenda «desde Honorarios» y **sin botones**: para corregir una
fecha o un medio de pago había que ir a Honorarios a buscar el mes.

Ahora se editan y se borran desde la Caja, y **Honorarios se actualiza solo**:

- Si cambiás el **importe**, cambia lo cobrado de ese mes. Si queda por debajo
  del honorario, el mes pasa a cobro **parcial** con su saldo; si lo cubre,
  queda **pago**. Los dos nodos se escriben en **una sola operación**, así no
  puede pasar que la caja diga un número y el cuadro de deuda otro porque se
  cortó la conexión en el medio.
- Si lo **borrás**, el mes **vuelve a quedar impago**. El cuadro lo avisa antes,
  nombrando el mes.
- El **tipo** y el **cliente** quedan trabados: el mes cobrado es de ese cliente
  y un cobro no puede volverse egreso. Para eso, se anula el cobro en Honorarios
  y se carga de nuevo.

Los movimientos cargados a mano siguen editándose enteros, sin trabas.

## Marcar el Unificado desde la liquidación

El régimen unificado se tildaba sólo en la ficha del cliente. Pero uno se entera
de que un cliente es unificado **justo en la liquidación**: cuando va a cargar la
boleta de ARBA y no hay boleta. Salir a editar la ficha, volver y reabrir el mes
era el camino, y eso es lo que hace que nadie lo marque.

Ahora el casillero **🔗 Monotributo Unificado** está en el bloque de ARBA de la
liquidación. Escribe en la **misma marca de la ficha** —es del cliente, no del
mes, y el texto lo aclara— y el cálculo de arriba cambia en el acto.

Dos cosas que se arreglaron de paso:

- un **ARBA unificado ya no suma al total del mes** aunque tenga un importe
  cargado: esa plata está adentro de la cuota de ARCA y contarla de nuevo la
  cobraba dos veces. La celda de la grilla ya decía «unificado» en vez del
  importe, así que las dos pantallas decían números distintos. El **aviso de pago**
  sigue la misma regla desde la v99: no lo suma, no lo detalla ni nombra su VEP;
- si el mes **ya tenía** un importe cargado en ARBA, el aviso lo dice con el
  número a la vista, en vez de hacerlo desaparecer del total sin explicación.

## Monotributo Unificado (ARBA)

En la ficha del cliente, dentro del bloque de ARBA, hay un casillero:
**Monotributo Unificado**. En ese régimen los ingresos brutos de Provincia van
adentro de la cuota del monotributo —un solo pago a ARCA—, así que no hay
boleta de ARBA aparte.

Marcarlo cambia tres cosas:

- **Deja de pedir la alícuota**: el importe no sale de lo facturado, es el de la
  cuota. El valor que hubiera quedaba guardado, por si mañana sale del régimen.
- **ARBA sale de lo que falta cargar** y no cuenta como VEP pendiente: el pago
  es el del monotributo. Sin esto el contador quedaba en 2/3 para siempre y el
  mes nunca se daba por listo.
- En la grilla mensual la columna de ARBA dice **unificado** en vez de «falta»,
  y al abrir la liquidación lo explica en lugar de pedir un cálculo.

No se confunde con el **Régimen simplificado** de AGIP, que es otra cosa: ahí sí
hay una boleta propia, fija por categoría, aunque algunos meses no salga
ninguna.

## Leer la constancia: el domicilio

Leer una constancia **con IA** nunca traía el domicilio. La consigna que se le
manda pedía CUIT, razón social, actividad, categoría y Nº de IIBB — **el
domicilio no estaba en la lista**, así que la IA no lo devolvía. El resto del
programa sí lo esperaba: por eso el campo quedaba vacío sin ningún error a la
vista.

Ahora se lo pide de dos formas a la vez: **partido** en calle, piso, localidad,
provincia y código postal, y además **el renglón entero tal como está escrito**.
Se usa lo que la IA partió, y cada campo que haya dejado vacío se completa
partiendo el renglón crudo con las mismas reglas de la lectura sin IA. Así un
modelo que mete todo junto en «calle» —o que se olvida el código postal— igual
termina completando la ficha.

Buscándolo aparecieron dos errores más, que también rompían la lectura **sin**
IA:

- **El código postal `(B1870)` no se reconocía.** El patrón del CPA exigía las
  tres letras del final (`B1870ABC`) y el otro exigía cuatro dígitos pelados
  dentro del paréntesis, así que la forma que ARCA imprime todo el tiempo —la
  letra de la provincia y los cuatro dígitos— no la tomaba ninguno de los dos.
  El código quedaba vacío y encima se lo llevaba la localidad:
  «B1870) AVELLANEDA».
- **El domicilio no terminaba nunca.** Para saber dónde termina un valor, el
  lector busca dónde empieza la etiqueta siguiente, y en esa lista estaba
  escrito `Actividades?`. El `?` se lleva la letra de antes, no la sílaba: eso
  pide «Actividade», y las constancias dicen «Actividad». Como nunca cortaba,
  el domicilio seguía hasta el final del texto y esa cola se guardaba como
  localidad.

## Cada pantalla en su lugar

La barra de arriba tenía doce solapas y seis hablaban de lo mismo: clientes. En
una pantalla chica no entraban, y para ir de la grilla de liquidación a los
mails del mismo mes había que cruzar media barra.

Ahora son **dos niveles**:

| Arriba | Abajo, cuando se está en Clientes |
|---|---|
| Inicio · **Clientes** · Socios · Caja · Honorarios · Escalas ARCA · Alícuotas IIBB · Configuración | Clientes · Comprobantes · Recategorización · Liquidación · Mails · Archivos |

Las seis de abajo son las vistas **de todos los clientes**: la grilla de un mes,
la tabla de recategorización al corte, los mails del período, los papeles del
estudio. Estando en cualquiera de ellas, arriba queda encendida **Clientes**.

**Honorarios y Caja no entraron** al grupo a propósito: honorarios es el cuadro
del año entero y Caja es la plata del estudio. No son vistas de clientes.

Y **adentro de un cliente están las mismas, filtradas a él**: su ficha tiene
Recategorización, Liquidaciones, Papeles y Mails junto a Resumen, Comprobantes y
Honorarios. Son dos puertas al mismo lado — la de arriba para trabajar un mes
entero, la de adentro para mirar un cliente.

A la derecha de la sub-barra sigue **la tira del cliente elegido** —👤 con su ✕
para soltarlo—, que hace falta porque filtra Liquidación.

## Documentos del cliente

Además de los papeles de cada mes, un cliente tiene papeles que **no son de
ningún mes**: el contrato de alquiler, el título profesional que AGIP pide para
la exención, el estatuto de la sociedad, una habilitación municipal.

Esos van a un bloque propio —**📁 Documentos del cliente**— arriba de todo, en
la solapa **Papeles** de su ficha. Se cargan con **+ Agregar documento**: el
archivo, qué es, y un detalle (el detalle importa: sin él quedan tres «Contrato
de alquiler» iguales y hay que abrirlos de a uno para saber cuál es cuál).

No se mezclan con los meses y **no salen en el correo mensual**: el bloque ni
siquiera ofrece «Enviar al cliente», porque no hay mes que mandar. Se ven, se
bajan y se borran igual que cualquier otro papel.

## Bienes Personales

En la ficha del cliente hay un casillero: **«Se le hace la declaración jurada de
Bienes Personales»**. Es anual y se presenta en ARCA, así que va aparte de
«Impuestos que liquida»: marcarlo no agrega ninguna fila a la liquidación del
mes. Lo que hace es dejar al cliente identificado —se ve en el listado y en la
ficha— y el instructivo a mano.

Al tildarlo aparece **📘 Cómo se presenta**, que abre ahí mismo el texto de la
guía oficial de ARCA: quiénes están alcanzados, la declaración **determinativa**
(la que determina el saldo a pagar, con su tope) y la **informativa** (la que no
arroja saldo, con el suyo y la lista de actividades), y la opción de **Régimen
Simplificado**. Abajo, el link a la guía de ARCA.

Se abre en el mismo lugar y no en otra ventana a propósito: la app tiene un solo
modal, y desde un formulario a medio llenar abrir otro se lo llevaría puesto.

⚠️ **Los topes cambian todos los años.** El texto sale de la guía de ARCA al
17/09/2026 y el cartel lo dice. Cuando cambien, se corrigen desde
**Configuración → Guía de Bienes Personales** y quedan corregidos para todos,
sin esperar una versión nueva del sistema. Un renglón que empieza con `# ` es un
título y uno con `- ` una viñeta; vaciar el cuadro vuelve al texto original.

## El sistema en el teléfono

La app ya se adaptaba al celular —las tablas se leen como tarjetas, los
modales ocupan la pantalla entera y el pie con Cancelar/Guardar queda siempre
a la vista—. Ahora además:

- **No hace zoom solo al tocar un campo.** Safari en iPhone agranda la página
  apenas tocás un campo de menos de 16px, y no la vuelve a achicar: el
  formulario queda corrido, el botón de guardar fuera de la pantalla, y hay que
  pellizcar para volver. Todos los campos del teléfono pasaron a 16px, que es
  el umbral exacto de iOS. En la computadora siguen como estaban.
- **Blancos de 44px.** Los campos y los botones del encabezado medían 40: es lo
  que hace falta para pegarle con el dedo sin apuntar.
- **El encabezado ya no se come la pantalla.** Los botones secundarios
  comparten renglón y el principal queda solo, a lo ancho y abajo de todo, que
  es donde llega el pulgar. En Clientes eso son tres renglones menos antes de
  ver el primer cliente.
- **El buscador ocupa el renglón entero**, en vez de dejar media fila vacía al
  lado.
- **La solapa abierta siempre se ve.** La fila de solapas de adentro se
  arrastra; ahora se corre sola hasta la que está abierta, igual que la barra de
  arriba, y el degradé del final avisa que hay más a la derecha.
- **El borde de la pantalla del iPhone.** La barra de abajo ya no tapa el final
  del contenido ni el botón del asistente, y acostado la muesca no se come los
  costados de la barra de arriba.

## Dos casillas de correo por cliente

La ficha del cliente tiene dos campos de correo. No hay una principal y una de
respaldo: **las dos reciben lo mismo**. El correo del mes con los papeles, y el
de la liquidación, salen dirigidos a las dos.

Sirve para el caso de siempre: la casilla del titular y la del contador, o la
personal y la de la empresa. Si sólo se carga una, todo funciona como antes —y
si quedaron las dos iguales, el correo sale una sola vez, no dos—.

Los dos correos entran en la búsqueda (la de la grilla y la general), se ven en
el listado de clientes y en la ficha, y salen en el CSV exportado, que ahora
tiene una columna **Email 2**.

## Los tres papeles de ARCA

Un monotributista no presenta una declaración jurada todos los meses. Lo que se
junta es otra cosa, y son los tres botones del bloque de ARCA:

> 📎 Subir VEP de monotributo &nbsp;&nbsp; 📎 Subir credencial de pago &nbsp;&nbsp; 📎 Subir Formulario D960

Los demás tipos siguen en la lista de abajo, para lo que aparezca.

## El papel equivocado no entra

Pegar el VEP de ARBA en el casillero de ARCA es un error que después no se ve
por ningún lado: queda archivado en el impuesto equivocado y sale en el mail
del cliente como si fuera suyo.

Ahora el papel se **lee antes de guardarse**, y entra sólo si:

- **es de ese impuesto** — uno de ARBA en el bloque de ARCA se rechaza, diciendo
  de cuál es y dónde va;
- **es de ese período o de uno anterior** — un VEP de un mes viejo que recién se
  paga es normal y entra (avisando que es de otro mes); uno de un mes que
  todavía no pasó, no.

Dos escapes, a propósito:

- **Cargarlo igual** — la IA propone, no decide. Si sabés que el papel está
  bien, entra.
- **Si la IA no contesta**, el papel entra igual y el aviso dice que *no se pudo
  revisar*. Perder el papel sería peor que archivarlo sin verificar.

## La boleta del municipio, aparte del acuse

El bloque de la tasa municipal tiene sus dos botones:

> 📎 Subir boleta &nbsp;&nbsp; 📎 Subir acuse de presentación

Son **dos documentos distintos** y quedan los dos, uno no pisa al otro. La
**boleta** es la que trae los datos: de ella salen el importe, el número y el
vencimiento. El **acuse** trae su número de transacción, que no se copia al
casillero del número — si se copiara, la liquidación contaría un pago que no
existe.

## Varios papeles juntos, y cada uno a su impuesto

Un mes son tres o cuatro papeles por impuesto, y subirlos de a uno —elegir el
tipo, esperar, volver a abrir el selector— es la parte más tediosa de cargar una
liquidación.

Ahora el campo de papeles acepta **varios a la vez**, y la IA los reparte: lee
cada uno, decide **de qué organismo es** y **qué es**, y lo archiva en el bloque
que corresponda — el VEP de ARBA va a ARBA aunque se lo haya soltado en el
casillero de ARCA—, completando ahí el importe, el número, el vencimiento y las
retenciones.

Mientras trabaja se ve **«3 de 11 — 2 listos»** con un **✕ Frenar**, y al final
queda la lista de qué pasó con cada archivo:

- **✓** `vep-arba.pdf` — VEP → ARBA · $ 230.532,41
- **🚫** `acuse-agip.pdf` — dice ser de AGIP, que este cliente no tiene cargado
- **⚠️** `resumen.pdf` — guardado sin leer en los papeles del mes

Tres decisiones que importan:

- van **de a uno y no todos juntos**: la cuenta de Gemini tiene un límite por
  minuto y en paralelo se lo lleva puesto;
- cada lectura tiene **reloj** (dos minutos y medio): un pedido que no vuelve
  frenaba la tanda entera para siempre, sin error y sin salida;
- un papel que **no se pudo leer** entra igual —perderlo es peor— pero como
  **«otro»**, nunca como VEP: el VEP vive adentro de la liquidación, es el que
  cuenta para «cuántos faltan» y hay uno por impuesto, así que un papel
  desconocido se llevaría puesto el de verdad.

Con **un solo** archivo todo sigue como antes.

## Por qué la IA tardaba tanto

Los modelos **Gemini 3 y 4 razonan antes de contestar**, y vienen con eso
prendido de fábrica: `gemini-3.6-flash`, el que usa el sistema, arranca en nivel
**medium**. Para conversar está bien; para lo que hace acá —mirar un VEP y
devolver cuatro datos que están escritos en el papel— es **tiempo puro**: no hay
nada que razonar, hay que leer.

El backend ahora le pide el **mínimo** de razonamiento a cada modelo, que es
distinto en cada familia:

| Modelo | Qué se le manda |
|---|---|
| Gemini 3 flash y flash-lite | `thinkingLevel: minimal` |
| Gemini 3.8 y la familia Gemini 4 | `thinkingLevel: low` (no aceptan «minimal») |
| Gemini 2.5 | `thinkingBudget: 0` (no entiende `thinkingLevel`) |
| Cualquier otro | nada: un campo que el modelo no conoce es un error |

Y si aun así el modelo lo rechaza, **se reintenta una vez sin eso**: lento es
mejor que roto. Se puede forzar o apagar con la variable `GEMINI_THINKING` en
Railway (un nivel, o `off`).

### Sin saldo no es lo mismo que saturada

El cartel «La IA está saturada» salía también cuando lo que faltaba era
**saldo**, y mandaba a esperar algo que no se iba a arreglar solo. Ahora se mira
el código que devuelve Google:

| Código | Qué pasó | Qué hace el sistema |
|---|---|---|
| 402 | Se acabó el crédito prepago | No reintenta. Dice que hay que cargar saldo y dónde: <https://aistudio.google.com/billing> |
| 429 | Demasiadas consultas por minuto o por día | Reintenta dos veces y dice que es el límite |
| 503 | Google está saturado | Reintenta dos veces, la última con `gemini-3.5-flash-lite` |

Vale para todo lo que usa la IA, porque el mensaje se arma en
`preguntarAGemini`. Si `GEMINI_MODEL` está fijada en Railway, el modelo de
repuesto no se usa: manda la variable.

### Se puede elegir la IA, y una es gratis

En **Configuración → Asistente (IA)** se elige entre **Cloudflare** (gratis) y
**Google Gemini** (necesita saldo). Vale para todo lo que usa la IA. Las claves
de las dos quedan guardadas, así que se puede ir y volver.

Por qué Cloudflare, según su documentación: 10.000 «neuronas» gratis por día
(pasado eso da error; en el plan gratis no cobra), y **no guarda lo que se le
manda ni lo usa para entrenar**, que es lo que importa con papeles de clientes.
El plan gratis de Gemini sí usa lo que se le manda.

Su IA no abre PDF, así que el papel se prepara en el navegador
(`_pedidoCloudflare`):

- PDF **con texto** (un VEP, una DDJJ bajada): se manda sólo el texto. El
  archivo no sale de la computadora.
- **Escaneo o foto**: va como imagen, cortada en tiras para que la letra se lea.
  Hasta 24 tiras, unas 8 páginas; con más avisa, no lee a medias.

Si el papel se leyó como texto, el sistema **comprueba que el importe, el número
y las retenciones estén escritos en el papel**; el que no figura no se carga y se
avisa. De una imagen no se puede comprobar, y pide compararla.

| Qué pasó | Qué hace el sistema |
|---|---|
| Se terminó el cupo del día | No reintenta. Vuelve a las 21 (medianoche UTC) |
| La clave no sirve | No reintenta. Manda a Configuración |
| Saturada o demasiadas consultas | Reintenta dos veces |

El backend lo atiende en `POST /cloudflare`. No hace falta tocar Railway.

### El PDF del organismo se lee sin IA

Un VEP o una boleta bajados de la página del organismo traen el texto adentro,
así que en Liquidación —el papel del mes, los adeudados y la tanda— primero se
leen en el navegador, **sin IA, sin clave y sin costo** (`leerTextoDePapel`): se
busca el rótulo («Importe total a pagar», «Nro. VEP», «Período») y se toma lo que
tiene al lado.

**Ante la duda, vacío.** Con dos importes o dos vencimientos no se elige: queda en
blanco y dice por qué. Tampoco se carga:

- el **Día de Expiración** del VEP como vencimiento: es hasta cuándo sirve el
  volante, no cuándo vence el impuesto, y esa fecha sale en el aviso al cliente;
- un VEP de ARCA de **otro impuesto** (IVA, seguridad social) en Monotributo;
- un archivo con **varios VEP** juntos.

La IA, si hay una que ande, sólo completa lo que no apareció; no pisa lo leído ni
decide lo dudoso. Si contesta que no tiene saldo o clave, no se le vuelve a
preguntar hasta recargar o guardar la configuración.

| Papel | De dónde sale la forma |
|---|---|
| VEP (ARCA, ARBA o AGIP como recaudador) | VEP publicados en anexos de normas |
| AGIP: boleta 5223, DDJJ 5220, acuse 5221 y comprobante de VEP | Instructivo oficial de e-SICOL |
| Credencial del monotributo y boleta de ARBA | **Sin modelo público**: se leen sólo si usan estos rótulos |
| Fotos y escaneos | No tienen texto: necesitan una IA |

### Medir en vez de suponer

«Está lento» no se arregla si no se sabe **dónde** se va el tiempo, y son dos
lugares distintos: la IA, o el viaje hasta el backend —que en Railway **se
duerme solo** cuando nadie lo usa, y la primera consulta del día lo despierta—.

**Configuración → Asistente (IA) → Probar el asistente** hace ahora **dos**
consultas y muestra las dos:

> 1ª consulta (despierta el backend): **8,4 s**
> 2ª consulta: **1,9 s** — de Gemini 1,4 s, de ida y vuelta al backend 0,5 s
> Modelo: **gemini-3.6-flash** · razonamiento: **minimal**

Con eso se ve de una si hay que cambiar de modelo o si lo que hay que resolver
es el backend dormido. Además: el cartel **«Leyendo…»** cuenta los segundos y a
los ocho explica lo del backend; la tanda de varios papeles dice **cuánto tardó
por papel**; y **Probar el backend** avisa si el modelo quedó **fijado en
Railway** (variable `GEMINI_MODEL`), que le gana a lo que se elija en
Configuración — antes uno cambiaba el modelo ahí y no pasaba nada, sin ninguna
explicación.

Si se quiere más rápido todavía, en **Modelo** se puede poner
`gemini-3.5-flash-lite`, que Google da como el más veloz de su familia.

## El VEP se lee solo

En la liquidación, al elegir el archivo del VEP o de la declaración jurada, la
IA lo lee y completa **el importe, el número, el vencimiento** y las
**retenciones y percepciones del mes**.

Las retenciones no vienen del VEP: están en la **declaración jurada o el resumen**
de Ingresos Brutos, que es donde el organismo las lista, y son lo que se
descuenta del impuesto determinado para llegar al saldo. Al subir ese papel, el
casillero se completa solo y el cálculo de arriba pasa a decir el saldo con las
retenciones ya restadas. Un papel que no las informa no toca el casillero: no se
le escribe un cero que nadie leyó de ningún lado.

Lo que está vacío se completa solo. **Lo que ya tiene algo cargado no se pisa**:
se muestra qué dice el papel y se ofrece el cambio, porque un importe escrito
por una persona puede estar corrigiendo al papel a propósito —una compensación,
un plan de pagos— y la IA no tiene manera de saberlo.

Además avisa si el papel **es de otro organismo** o **de otro mes**: pegar el
VEP de ARBA en el casillero de ARCA es un error que después no se ve por ningún
lado.

## Los papeles de cada cliente, mes por mes

Al hacer clic en un cliente, la ficha abre con **Papeles por mes**: una carpeta
por cada mes con todo lo de ese período junto.

Junta las dos cosas que antes vivían separadas:

- lo que se sube desde **Archivos** o desde la propia ficha (declaraciones
  juradas, resúmenes, constancias);
- los **VEP** que se adjuntan al cargar la liquidación del mes — esos no hay que
  volver a subirlos, aparecen solos.

De cada mes se puede **agregar** un papel (ya viene con el cliente y el mes
puestos), **enviárselo al cliente** y **borrarlo**.

### Borrar un papel

El 🗑️ está en las dos listas donde aparece un papel: en la **liquidación**, al
lado de cada adjunto del impuesto, y en los **papeles del cliente**, mes por
mes.

La confirmación aparece **en la propia fila**, no en un cuadro aparte. Es a
propósito: en toda la app hay un solo cuadro de diálogo, y abrir uno encima de
la liquidación borraría lo que se está cargando. De paso, la pregunta queda
pegada al papel del que habla, así que no hay forma de confundirse de archivo.
Decir que no lo deja todo como estaba.

Borra las dos cosas juntas —la ficha del papel y su contenido—, para no dejar
archivos huérfanos ocupando lugar. Un VEP guardado dentro de una liquidación se
borra de ahí, que es donde vive, y el contador de VEP del mes se actualiza solo.

### Se abre Gmail, no el programa del equipo

`mailto:` abre el programa de correo de la máquina —Outlook, el Mail de
Windows, o nada— y si el estudio trabaja con Gmail en el navegador, eso es una
puerta a otro lado.

Por defecto el sistema abre **Gmail** en una pestaña, en la casilla del estudio
(`ebdconsultores@gmail.com`). El `authuser` de la URL es lo que evita que, con
varias cuentas de Google abiertas en el navegador, el correo salga de la
personal.

Se cambia en **Configuración → Datos del estudio**: *Cómo se abre el correo*
(Gmail o el programa del equipo) y *Casilla de Gmail del estudio*.

Un detalle que no se ve: la pestaña se **reserva en el mismo clic**, en blanco
y con un cartel de «Preparando el correo…», y recién se la manda a Gmail cuando
los papeles terminaron de bajar. Abrirla después sería un pop-up para el
navegador, y la bloquearía.

### El aviso y los papeles son dos envíos distintos

«Cuando envío mail no me adjunta el archivo.» No fallaba nada: **ese botón no
adjunta y nunca adjuntó**.

| Botón | Qué manda |
|---|---|
| **Dejar borradores en Gmail** (Mails) | El aviso de pago con los importes, un borrador por cliente tildado. **Texto, sin adjuntos.** Con EmailJS cargado el botón se llama **Enviar seleccionados** y los manda. |
| **📧** de cada fila | Abre Gmail con el texto escrito. Un link de redacción **no puede llevar archivos**: lo prohíbe Gmail, no es algo que falte programar. |
| **📎** de cada fila | **Los papeles del mes, adjuntos.** |

El 📎 es nuevo en esta pantalla: hasta ahora ese camino existía sólo adentro de
la ficha del cliente y al pie de la liquidación, con otro nombre. Ahora está
también en Mails y en la solapa Mails del cliente, y la pantalla lo dice arriba
de la tabla y otra vez en la confirmación del envío en tanda.

Dos arreglos que venían con esto:

- un papel que **no se puede leer** se salteaba en silencio y el mail salía
  igual, nombrándolo en el texto: el cliente recibe «adjunto el VEP» sin el VEP.
  Ahora dice **cuál** faltó, en rojo, tanto al adjuntar como al armar el .zip;
- el **📧** armaba la URL de Gmail a mano y se salteaba el helper de siempre:
  ignoraba el modo «programa del equipo» (abría Gmail igual) y no ponía
  `authuser`, así que abría la **cuenta personal** que hubiera quedado logueada
  en esa computadora en vez de la casilla del estudio.

### La tanda de avisos queda en borradores de Gmail

El botón de **Mails** pedía una cuenta de EmailJS y sin ella no hacía nada.
Ahora usa el mismo permiso de **redactar** del 📎 (Configuración → *Adjuntar en
Gmail*) y deja **un borrador por cada cliente tildado** en la casilla del
estudio. Si EmailJS está cargado, sigue mandando por ahí, como antes.

- **Borrador no es enviado.** El cliente queda con la pastilla «Borrador» y no
  con «Enviado», y en Inicio no cuenta como mail salido. El sistema no se entera
  de cuándo se mandó: el permiso no alcanza para mirar los enviados.
- **No se duplican.** Antes de crear cada uno se anota el intento en
  `liquidaciones/<cliente>/<mes>/borrador`, y al terminar, el número de borrador.
  Si se corta en el medio, el reintento busca en Gmail si aquél llegó a crearse.
  Volver a tildar a uno que ya tiene borrador **lo actualiza**.
- **Va a la casilla del estudio o no va.** Antes de empezar se compara la cuenta
  que dio el permiso con la configurada; si es otra, no crea nada y lo dice.
- Cada cliente muestra su resultado. Un correo mal escrito no frena a los demás;
  un permiso vencido sí, y ofrece seguir con los que faltan.

### VEP adeudados de períodos anteriores

Al pie de cada impuesto de la liquidación hay un lugar para lo que el cliente
**debe de meses anteriores**: uno o varios, cada uno con su mes, importe, número,
vencimiento y archivo. Se suben varios juntos y se leen con la misma IA que los
papeles del mes, o se cargan a mano.

- **Se suman al total** del mes en el que se cargan. El aviso los lista aparte,
  bajo «Adeudado de períodos anteriores», con el mes de cada uno, y el 📎 manda
  también sus archivos.
- **Una deuda está en un solo mes a la vez.** Vive en
  `liquidaciones/<cliente>/<mes en que se reclama>/adeudados/<id>`. Si sigue sin
  pagarse, en la liquidación siguiente aparece **Traerlo a este mes**, que la
  mueve. El mes viejo conserva su importe original: el VEP que se saca después
  trae intereses y es otro número.
- **Ya está pagado** lo saca del total, del aviso y de los papeles, sin borrarlo.
- El mismo número de VEP no se puede cargar dos veces. Dos del mismo mes sí, con
  un aviso.
- Con «No hay deuda» tildado y un adeudado sin pagar, la pantalla lo marca y esa
  frase no sale en el mail.
- Un VEP viejo subido en el lugar del mes **ya no pisa** al del mes: si el mes
  tiene el suyo, el viejo va a los adeudados.

Los archivos van a los papeles del cliente, en el mes que deben. No hace falta
tocar las reglas de Firebase.

### Los adjuntos van adentro del mail

El link de redacción de Gmail **no puede llevar archivos**: acepta
destinatario, asunto y cuerpo, nada más. Por eso durante mucho tiempo esto se
hizo en dos mitades —bajar los papeles y abrir el correo escrito— y los
adjuntos se arrastraban a mano.

Con la **API de Gmail** sí se puede. Configurado eso, «Enviar al cliente» arma
el mail entero —texto y archivos— y lo deja como **borrador** en la casilla del
estudio; después abre ese borrador para revisarlo y mandarlo. No se manda solo
a propósito: un mail al cliente lo mira una persona antes.

**Se configura una vez** en Configuración → *Adjuntar en Gmail*, con el botón
**Cómo se saca** que lleva el paso a paso de la consola de Google Cloud
(proyecto → habilitar la Gmail API → pantalla de consentimiento con la casilla
del estudio como usuario de prueba → ID de cliente OAuth de tipo *Aplicación
web* con este sitio como origen autorizado). Después, **Conectar Gmail** una
vez y listo: el permiso se renueva solo.

El permiso que se pide es **redactar** (`gmail.compose`): el sistema puede
dejar borradores, no leer el correo ni mandar nada por su cuenta.

Si no está configurado —o si Gmail falla— vuelve solo al camino de siempre
(bajar los papeles y abrir el correo escrito), diciendo por qué.

### Sin adjuntos, los papeles bajan en un solo .zip

Mientras Gmail no esté configurado —o si falla— sigue funcionando el camino de
siempre, pero **en una sola descarga**: un `.zip` con todos los papeles del mes,
llamado `Papeles septiembre de 2026 - Cliente.zip`. Cae en Descargas y se arrastra
entero al correo.

Antes bajaba de a uno, con una pausa en el medio. Eso era cuatro veces la misma
pregunta del navegador y, con los PDF, más de una vez el navegador los **abría**
en su visor en lugar de bajarlos: quedaban cuatro pestañas y ningún archivo.

El `.zip` se arma en el navegador, sin librería y sin comprimir (método
*stored*): un PDF ya viene comprimido, así que comprimirlo de nuevo no achica
nada y traer una librería por CDN costaría más que las cuarenta líneas que
ocupa. Dos papeles con el mismo nombre no se pisan: al segundo se le agrega
`(2)`. Si por lo que fuera el `.zip` no se pudiera armar, bajan de a uno como
antes — mejor cuatro archivos que ninguno.

### Decirle al cliente que no tiene deuda

Lo primero que pregunta un cliente cuando recibe la liquidación es si debe
algo. En la liquidación hay dos casillas —**No hay deuda de Monotributo** y
**No hay deuda de Ingresos Brutos**— y lo que se tilda sale escrito en el mail:

```
No registra deuda de monotributo.
No registra deuda de ingresos brutos.
```

**Lo que no se tilda no se menciona.** No tildar no significa «debe»: significa
que no se miró, y afirmar en un mail al cliente algo que no se miró es peor que
no decir nada.

## Un mes puede estar terminado sin importes

El régimen simplificado de AGIP no emite boleta todos los meses, y un cliente
sin actividad tampoco tiene nada que pagar. Esos meses quedaban **Pendiente**
para siempre, y el que mira la grilla no sabía si faltaba cargarlos o si no
había nada.

La liquidación tiene ahora **Mes completado**: el mes pasa a estado **Completa**
aunque no tenga un solo importe. Es una decisión que se toma a mano — un mes
vacío sin tildar sigue pendiente, como debe ser.

### Régimen simplificado (AGIP)

En la ficha del cliente, AGIP tiene su propia casilla: **Régimen simplificado**.
Con eso marcado, la liquidación deja de pedir una alícuota que no aplica —el
importe es fijo por categoría, no sale de lo facturado— y en la grilla un mes
sin importe se muestra con un guion en vez de «falta» en amarillo, porque puede
ser un mes sin boleta y no un olvido. Tampoco cuenta para el filtro «le falta».

### Sin papeles, el mail sale igual

Antes, si el mes no tenía ningún papel cargado, «Enviar al cliente» avisaba que
no había nada y no hacía nada más. Ahora **abre el correo igual**: casi siempre
hay algo que decir —lo facturado del mes, una observación— y quedarse sin
mandar nada porque todavía no se subió un PDF es peor que mandarlo sin
adjuntos.

El cuerpo se adapta: no promete documentación que no va ni deja una lista de
papeles vacía. Dice *«Le escribimos por el período de mayo de 2026»* y abajo,
los comprobantes del mes. El cierre y la firma, iguales.

Y no se llama a Gmail para adjuntar cero archivos: sin papeles, el borrador con
adjuntos no aporta nada sobre el correo de siempre y sólo agrega una forma más
de fallar.

### El mail informa los comprobantes del mes

Abajo de la lista de papeles, el mail dice cuánto facturó y cuánto compró el
cliente en ese período, con la cantidad de comprobantes de cada uno:

```
Comprobantes del período:
  Emitidos: $ 900.000 (3 comprobantes)
  Recibidos: $ 250.000 (1 comprobante)
```

Va sólo si hay algo cargado: una línea en cero no informa nada y hace dudar de
si el sistema anda.

### Cómo funciona «Enviar al cliente»

Descarga los papeles del mes y abre tu programa de correo con el destinatario,
el asunto y el texto ya escritos, diciendo qué se está mandando. **Los adjuntos
hay que arrastrarlos a mano**: un `mailto:` no puede llevar archivos, y eso lo
prohíbe el navegador — no es algo que falte programar. Por eso el sistema hace
las dos mitades que sí puede: bajar los papeles y dejar el correo escrito.

## Un mes que entró mal se da vuelta de una

«Me tomó unos comprobantes recibidos como emitidos.» El selector de
**Emitido / Recibido** existía desde siempre, pero de a **un comprobante por
vez**: un archivo de compras mal importado son cuarenta ediciones. Ahora, en el
detalle de un período (el 🔍 de cada mes), cada comprobante tiene su casilla,
hay una para marcarlos a todos, y dos botones: **Pasar a Recibido** y **Pasar a
Emitido**. Van todos en una sola escritura y un solo recálculo de totales.

Antes de hacerlo pregunta, con el importe a la vista y qué cambia: lo emitido es
lo que suma en la **recategorización**, así que dar vuelta un mes mueve la
categoría del monotributo.

Cuatro cosas más de la misma pantalla:

- un mes con **totales cargados y ningún comprobante** (lo que deja la carga
  manual) decía «sin comprobantes» y no ofrecía nada — ni corregir los totales,
  ni borrar el período. Ahora muestra lo que hay y los dos botones;
- la **carga manual** viene con los importes que ya estaban (arrancaba vacía, y
  guardar «para corregir el emitido» escribía un cero en el recibido), avisa que
  va a pisar lo que haya, y ya no deja meses con «$ 0,00 · 12 comprobantes»;
- si la escritura **rebota** (permiso, red), la pantalla ya no muestra el cambio
  igual: era «lo edito, parece que lo toma, vuelvo y está como antes»;
- el recálculo de totales **ya no borra** lo que se había cargado a mano.

## Cuando no se sabe si es de ventas o de compras, se pregunta

La causa de fondo: el importador decidía por **archivo** —no por fila— mirando
si el encabezado decía «Emisor» o «Receptor», y **ante la duda asumía
«emitido»**, en silencio y con un cartel verde de éxito. Lo emitido es
justamente lo que suma la recategorización, así que un archivo de compras
inflaba la categoría.

Ahora:

- si no se puede saber, **no importa nada**: muestra los encabezados que vio y
  pregunta «¿son emitidos o recibidos?»;
- con las **dos** palabras presentes ya no gana «recibido»: eso es ambiguo;
- el **nombre del archivo** sirve de segunda señal («MisComprobantesRecibidos…»);
- el tipo sale en **su propio renglón** de la confirmación, no interpolado en el
  cartel verde, y con un «No, son recibidos» que lo da vuelta sin volver a leer
  el archivo;
- **cruce de CUIT**: en un archivo de ventas la columna de documento es el
  cliente de él, y en uno de compras es el proveedor. Si la mayoría de las filas
  tienen el CUIT **del propio cliente**, el archivo está al revés y lo dice en
  rojo. (Estaba escrito como comentario desde el primer día y nunca
  implementado.)
- el selector **vuelve a «detectar»** después de importar: quedaba pegado en lo
  último elegido y el archivo siguiente entraba con ese tipo sin consultar nada;
- y si esos meses ya tienen plata cargada **del otro lado**, lo dice y ofrece
  **borrarla en el mismo movimiento**. Sin eso, reimportar bien un archivo que
  había entrado al revés dejaba el mes contado **dos veces** — y el cartel
  prometía un reemplazo que no hacía.

## Corregir los comprobantes importados

Un archivo importado llega mal: una fila con el importe cambiado, el mismo mes
cargado dos veces, o todo un período que se fue al cliente equivocado. Hasta
acá esta pantalla sólo miraba, y la única salida era volver a importar encima.

En **Comprobantes → 🔍** (o dentro del cliente, en *Comprobantes → Ver*) cada
fila del detalle tiene ahora **✏️ editar** y **🗑️ borrar**, y abajo un
**Borrar todo el período** para deshacer una importación entera.

- **Editar** convierte la fila en campos, ahí mismo. Se puede cambiar la fecha,
  el tipo, el número, la contraparte, el importe y si es emitido o recibido.
- Pasar un comprobante de **emitido a recibido** lo mueve de una rama a la
  otra: no queda duplicado ni contado dos veces.
- Ponerle una **fecha de otro mes** lo muda a ese mes, y los totales de los dos
  meses se recalculan.
- **Borrar** pregunta en la propia fila; **borrar el período** pregunta en el
  mismo cuadro y avisa cuántos comprobantes se lleva.

Lo que importa y no se ve: después de cada cambio, **los totales del período se
vuelven a sumar desde los comprobantes que quedaron**. Si no se recalcularan,
la recategorización y el cálculo de ingresos brutos seguirían trabajando con el
número viejo — que es el error que no se nota hasta que ya está presentado. Si
no queda ningún comprobante, el período desaparece en vez de quedar en cero.

Todo esto necesita permiso de escritura: un rol *lector* ve el detalle sin
botones.

## Usuarios y roles

En **Configuración → Usuarios del sistema** está quién puede entrar y con qué
rol. Cada fila tiene **su selector de rol**: se cambia ahí, sin tener que
escribir el UID de Firebase a mano (un dato que uno no tiene ni sabe dónde
buscar). El 🗑️ le quita el acceso, preguntando antes en la propia fila.

| Rol | Qué puede |
|---|---|
| **Admin** | Todo, incluida la configuración y repartir roles |
| **Editor** | Carga y edita datos; no toca la configuración |
| **Lector** | Sólo mira |

Tres cosas que evitan quedarse afuera:

- **Nadie se puede sacar el admin a sí mismo** desde la lista: si es el único,
  el sistema se queda sin quien reparta roles.
- Si **no hay ningún admin** guardado, la tarjeta lo avisa arriba.
- **Dos cuentas con el mismo correo** se marcan. Pasa siempre que una se creó
  con contraseña y otra entrando con Google: son UID distintos, y sin el aviso
  se le termina dando el rol a la que no se usa.

### El correo del dueño, con puntos o sin puntos

En Gmail, `speranza.emiliano@gmail.com` y `speranzaemiliano@gmail.com` son **la
misma casilla**: Gmail ignora los puntos y todo lo que vaya después de un `+`.
Comparar los textos tal cual dejó al dueño del sistema con rol **lector**, sin
un solo admin y sin forma de arreglarlo desde adentro.

Ahora los correos se comparan **normalizados** (fuera de Gmail los puntos sí
cuentan), y si el dueño figura en la base con otro rol, el sistema **lo corrige
en la base**, no sólo en pantalla. Antes se ponía admin en memoria pero la base
seguía diciendo lector, así que las reglas de Firebase le rechazaban todo lo
que guardara.

Las reglas (`database.rules.json`) aceptan las dos escrituras del correo. ⚠️ Hay
que **publicarlas a mano** en Firebase → Realtime Database → Reglas: el archivo
del repo no se aplica solo.

### Si te quedaste sin admin

Es la situación en la que nadie puede arreglar nada desde adentro. La salida no
depende del sistema: en **Firebase Console → Realtime Database**, abrí
`estudioContable / usuarios / <tu-uid> / rol` y escribí `admin`. La tarjeta de
Usuarios muestra tu UID exacto para que no haya que adivinarlo.

## Cerrar una ficha

Las ventanas del sistema **no se cierran tocando afuera**. Para salir están la
**✕**, **Cancelar** y **Escape**, y las tres preguntan antes si hay algo cargado
sin guardar. El motivo es concreto: si el botón del mouse se aprieta adentro de
un campo y se suelta afuera —arrastrando para seleccionar texto— el navegador lo
cuenta como un clic en el fondo, y media hora de carga se iba sin aviso.

## En el celular

El mismo sistema, adaptado a pantalla angosta —no el de escritorio achicado—:

- la barra de arriba se queda con lo imprescindible (logo, bóveda, usuario y salir);
- los formularios pasan a una columna y los indicadores a dos;
- **las tablas dejan de ser tablas**: cada fila se lee como una tarjeta de
  «etiqueta: valor», sin arrastrar para los costados. La etiqueta sale sola del
  encabezado de cada tabla, así que vale para todas las pantallas;
- los modales ocupan la pantalla completa con **Cancelar y Guardar fijos abajo**:
  en una ficha larga no hay que scrollear hasta el final para guardar. Y como no
  hay "afuera" del cuadro, tampoco se cierra de un toque perdido.

## Instalarlo como app

El sistema es una PWA: se instala como aplicación, con ícono propio y ventana
sin barra del navegador.

| Dónde | Cómo |
|---|---|
| **Android** | Abrí el link en Chrome y tocá **Instalar app** arriba a la derecha. |
| **iPhone / iPad** | Abrilo en **Safari** (no Chrome) → botón **Compartir** → **Agregar a inicio**. |
| **Windows / Mac** | Abrilo en Chrome o Edge y tocá **Instalar app**, o el ícono ⊕ de la barra de direcciones. |

Instalado, el ícono deja además accesos directos: mantené apretado el ícono y
saltás directo a Recategorización, Liquidación o Clientes.

> Cada vez que se modifique `index.html`, hay que subir el número de `VERSION`
> en `sw.js`. Si no, algunos navegadores siguen mostrando la versión vieja.

## Cómo está armado

- **`index.html`** — todo el sistema en un solo archivo: HTML, CSS y JavaScript.
  No usa frameworks ni build. Se edita y se sube tal cual.
- **`database.rules.json`** — reglas de seguridad de la base. Se pegan en Firebase.
- **Firebase Realtime Database** — la base de datos. Path raíz: `estudioContable`.
- **Firebase Authentication** — login por correo y contraseña, con roles.
- **GitHub Pages** — hosting.

---

## Paso 1 — Crear el proyecto en Firebase

1. Entrá a <https://console.firebase.google.com> con la cuenta de Google del estudio.
2. **Agregar proyecto** → nombre (ej. `estudio-contable`) → podés desactivar Google Analytics.
3. Cuando termine, entrá al proyecto.

## Paso 2 — Crear la base de datos

1. Menú izquierdo → **Compilación → Realtime Database** → **Crear base de datos**.
2. Ubicación: cualquiera (por ejemplo `us-central1`).
3. Elegí **Iniciar en modo bloqueado**. Las reglas buenas las pegamos en el paso 4.

> Ojo: tiene que ser **Realtime Database**, no Firestore. Son dos productos distintos
> y el sistema usa el primero.

## Paso 3 — Activar el login

1. Menú izquierdo → **Compilación → Authentication** → **Comenzar**.
2. Pestaña **Sign-in method** → habilitá **Correo electrónico/contraseña**.
3. Pestaña **Users** → **Agregar usuario** → poné tu correo y una contraseña.
   Ese es el usuario con el que vas a entrar al sistema.

## Paso 4 — Pegar las reglas de seguridad

1. Realtime Database → pestaña **Reglas**.
2. Borrá lo que haya y pegá el contenido completo de `database.rules.json`.
3. **Publicar**.

Qué hacen estas reglas:

| Nodo | Lectura | Escritura |
|---|---|---|
| `clientes`, `comprobantes`, `totales`, `liquidaciones` | cualquier usuario logueado | admin y editor |
| `escalas`, `config` | cualquier usuario logueado | solo admin |
| `credenciales` (bóveda) | **solo admin** | **solo admin** |
| todo lo que esté fuera de `estudioContable` | nadie | nadie |

La interfaz acompaña esas reglas: al entrar, `aplicarPermisos()` esconde los
botones que el rol no puede usar, y los botones que se dibujan por fila
(editar cliente, cargar liquidación, aplicar recategorización, editar o borrar
un movimiento de caja, cuentas y proveedores) se filtran con `puedeEscribir()`.
Un **lector** ve todo pero no le aparece ningún botón de carga; un **editor**
carga datos pero no ve Escalas, Configuración, plantilla de mail, usuarios ni
bóveda; el **admin** ve todo. Si agregás un botón que guarde algo, sumalo a
`BOTONES_ESCRITURA` o a `BOTONES_ADMIN`, según quién deba poder usarlo.

## Paso 5 — Copiar las credenciales al archivo

1. Rueda dentada (arriba a la izquierda) → **Configuración del proyecto**.
2. Bajá hasta **Tus apps** → ícono **`</>`** (Web) → ponele un apodo → **Registrar app**.
3. Firebase te muestra un bloque `const firebaseConfig = { ... }`. Copialo.
4. Abrí `index.html`, buscá `var firebaseConfig = {` (está arriba de todo del script)
   y reemplazá los siete valores `PEGAR_...` por los tuyos.

Importante: el `databaseURL` a veces **no** viene en ese bloque. Si falta, copialo
de la pantalla de Realtime Database (arriba de la tabla de datos). Tiene esta forma:

```
https://tu-proyecto-default-rtdb.firebaseio.com
```

o, según la región:

```
https://tu-proyecto-default-rtdb.southamerica-east1.firebasedatabase.app
```

> Estas claves **no son secretas**: van en el HTML y cualquiera que abra la página
> las ve. Lo que protege la base son las reglas del paso 4, no las claves.

## Paso 6 — Subir a GitHub Pages

```bash
git init
git add .
git commit -m "Sistema estudio contable"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/estudio-contable.git
git push -u origin main
```

Después: repositorio en GitHub → **Settings → Pages** → Source: `main` / carpeta `/ (root)` → **Save**.
En un par de minutos queda en `https://TU-USUARIO.github.io/estudio-contable/`.

Último paso: volvé a Firebase → **Authentication → Settings → Dominios autorizados**
y agregá `TU-USUARIO.github.io`. Sin esto el login no funciona desde GitHub Pages.

---

## Por qué no alcanza con abrir el archivo con doble clic

Los navegadores bloquean el almacenamiento local en las URLs `file://`, y Firebase
lo necesita para mantener la sesión. Si abrís `index.html` desde el disco vas a ver
un aviso. Usá GitHub Pages, o serví la carpeta por HTTP desde tu máquina.

---

## Primer uso

1. Entrá con el usuario que creaste en el paso 3.
2. **Configuración** → cargá los datos del estudio.
3. **Configuración** → inicializá la bóveda con una contraseña maestra.
   Guardala en un lugar seguro: no se almacena en ningún lado y no hay forma de recuperarla.
4. **Clientes** → cargá el primer contribuyente.
5. **Comprobantes** → importá el archivo de Mis Comprobantes, en CSV o en Excel.
6. **Recategorización** → mirá el semáforo.

La escala de ARCA vigente desde el 01/08/2026 ya viene cargada. Cuando publiquen la
próxima (sale en enero de 2027 y rige desde el 01/02/2027), andá a **Escalas ARCA →
+ Nueva vigencia** en vez de editar la existente: así los cálculos de períodos
anteriores siguen dando bien.

La recategorización de enero se compara con la escala que rige desde el 1/2, y la de
julio con la del 1/8. Mientras esa escala no esté cargada, la pantalla avisa que el
resultado es provisorio y el mail al cliente no menciona la recategorización.

Las **alícuotas de ARBA 2026** también vienen cargadas: se traen con un botón
desde **Alícuotas IIBB → Cargar la tabla** (ver más abajo). Las de AGIP se cargan
con el anexo de la Ley Impositiva de la Ciudad; mientras no estén, los importes
de AGIP siguen yendo a mano.

---

## Traer los comprobantes de ARCA sin importar archivos

El backend que consulta los web services de ARCA está en la carpeta
**`functions/`** — ver `functions/README.md`, que tiene el paso a paso completo.
Trae los comprobantes **emitidos** y la **constancia de inscripción**.

Del lado del sistema ya está todo: en **Configuración → Conexión con ARCA** se
cargan la dirección del backend y el token, con un botón **Probar conexión** que
dice exactamente qué falta. Después, en **Comprobantes**, el botón **Traer de
ARCA** los baja sin pasar por ningún archivo.

Para que empiece a funcionar faltan tres cosas, y ninguna es código:

1. Sacar el certificado digital del estudio en ARCA (clave fiscal nivel 3).
2. Que cada cliente delegue el servicio al estudio desde su clave fiscal.
3. Desplegar la carpeta `functions/` en Railway con el certificado cargado.

Los comprobantes **recibidos** no tienen web service en ARCA: esos se siguen
importando desde el archivo de Mis Comprobantes, en CSV o en Excel.

## Alícuotas de ingresos brutos (ARBA, AGIP y Santa Fe)

La alícuota de IIBB no depende del cliente sino de la **actividad**: el código
NAIIB en ARBA —alineado al NAES—, el mismo NAES en AGIP. Y el porcentaje de cada
código lo fija todos los años la **Ley Impositiva** de la jurisdicción.

La de **ARBA 2026 ya viene cargada**: son las 1.022 actividades del nomenclador
NAIIB-18 con sus tramos por facturación, sacadas del archivo oficial de ARBA
(ver `datos/README.md`). Se traen con un botón desde **Alícuotas IIBB → Cargar la
tabla → Traer la tabla de ARBA 2026**. La de AGIP se carga igual, con el anexo
de la Ley Impositiva de la Ciudad.

Ningún porcentaje está estimado: salen del archivo del organismo, y la pantalla
guarda de dónde salieron.

### Santa Fe

Se elige arriba como **API — Provincia de Santa Fe** y se trae con un botón, para
**2026** (hasta el período diciembre) o **2027** (desde enero). Son las 1.009
actividades del nomenclador NAES. Tres diferencias con ARBA:

- La provincia **no publica una tabla por código**: la ley fija la alícuota por la
  descripción de la actividad. En **Notas** está el artículo que se aplicó en cada una.
- **109 códigos vienen sin alícuota**, con la nota «A CONFIRMAR» y las opciones,
  porque la ley no los define con claridad o el porcentaje depende de la operación.
  Se buscan escribiendo **a confirmar**. Lo que se complete a mano no se borra al
  traer la tabla del otro año.
- Es una tabla **para consultar**: la ficha y la Liquidación todavía no tienen a
  Santa Fe entre los impuestos del cliente.

El detalle está en `datos/README.md`.

### Cargar la tabla

**Cargar la tabla** acepta tres formatos:

- el **Excel o CSV** del nomenclador (reconoce las columnas por el encabezado,
  aunque haya renglones de título arriba);
- el **texto pegado** del anexo (un renglón por actividad: código, nombre y
  porcentaje);
- un **PDF**, del que primero intenta leer el texto solo y, si no alcanza, lo
  lee con IA.

El archivo **Alicuotaria** de ARBA entra tal cual, sin abrirlo ni convertirlo:
se llama `.xls` pero adentro es texto separado por tabulaciones, trae todos los
años y varias filas por actividad. El sistema se queda con el período más nuevo,
arma los tramos y completa solo la vigencia, el mínimo y la fuente.

Salga de donde salga, antes de guardar se muestra todo en una **tabla editable**:
lo que corrijas ahí es lo que se guarda. El sistema no inventa ningún porcentaje.

### Los tramos por facturación

En ARBA la alícuota de una misma actividad **cambia según cuánto facturó el
contribuyente el año anterior** (art. 28 de la Ley Impositiva). Un estudio
jurídico que facturó 8 millones paga **3,5%**; con el mismo código, uno que
facturó 2.000 millones paga **4,5%**. Ignorar el tramo sería cobrarle de más a
casi todos los clientes de un estudio que atiende monotributistas.

El sistema ubica el tramo solo, con lo facturado del año calendario anterior que
ya tiene cargado de los comprobantes. Si de ese año no hay datos usa los últimos
12 meses y lo aclara; si no hay nada, usa la alícuota general de la actividad y
también lo aclara.

Con la tabla cargada:

- en la **ficha del cliente**, debajo de cada alícuota aparece lo que dice la
  tabla para el código de actividad, con un link para copiarla;
- en la **liquidación mensual**, el importe se calcula solo y abajo del cálculo
  dice de dónde salió el porcentaje (ficha, tabla o alícuota general);
- lo que esté escrito en la ficha **siempre gana**: la tabla es el valor por
  defecto, no una imposición.

Además se puede cargar la **alícuota general** (la subsidiaria) de cada
jurisdicción, que se usa cuando la actividad no figura en la tabla, y marcar
actividades **exentas**. Cuando salga la ley del año que viene se vuelve a
importar el anexo: los códigos que ya estaban se actualizan, no se duplican.

La tabla vive en `config/alicuotas/<jurisdicción>` dentro de la base, así que
**no hay que tocar las reglas de Firebase** para usarla: la rama `config` ya está
publicada desde el paso 4. Son mil actividades y más de 100 KB, así que **no se
baja con el arranque**: se carga sola la primera vez que se abre la pantalla de
alícuotas, una ficha de cliente o una liquidación.

## Entrar a ARCA, ARBA y AGIP desde el sistema

En la **bóveda de claves**, cada cliente que tenga credenciales guardadas
muestra un botón **🔑 Entrar** por organismo. Descifra usuario y clave en el
momento, los deja listos para copiar de a uno y abre la página de ingreso.

No entra solo, y no es un tema de programación: ARCA, ARBA y AGIP piden segundo
factor o captcha, y la única forma de saltearlos sería mandarle las claves de
todos los clientes a un servicio de terceros.

### El botón nunca se queda callado

Apretar **🔑 Entrar** y que no pase nada era posible: la lectura de las claves
no tenía tope de tiempo, así que si no volvía —la conexión cortada, la base sin
responder— el botón se quedaba esperando para siempre, sin modal y sin aviso. Y
había dos salidas más que directamente no decían nada.

Ahora cada final tiene su cartel, y son distintos a propósito:

- **tarda** → «Buscando las claves de …» al segundo de apretar;
- **no vuelve** (15 segundos) → «No pude leer las claves de …», con el motivo;
- **vuelve pero no abre** → «No pude descifrar: ¿la contraseña maestra es la
  correcta?» — ése es el único caso en que la contraseña maestra tiene la culpa,
  y antes ese cartel salía también cuando el problema era otro;
- **el cliente no tiene claves de ese organismo** → lo dice con el nombre del
  organismo.

Lo mismo vale para abrir la lista de la bóveda y para **Ver / editar**. «No hace
nada» no se puede arreglar: lo que esto cambia es que el próximo reporte venga
con el motivo adentro.

## Qué falta (próximos pasos)

- **Tasa municipal**: no tiene tabla de alícuotas (cada municipio es distinto), se carga a mano en la ficha.
- **Adjuntar el PDF del VEP** al mail (hoy va como link).
