# Enviar formularios con el cliente BrowserKit

Vamos a crear una prueba que rellene el formulario «Solicitar una reparación» y luego confirme que se ha
creado un ticket. Primero, echa un vistazo a cómo se ve en el navegador. Elige una nave, pon `quick@espresso.space` en el correo electrónico, establece la prioridad en «Baja» y, en la
descripción: «El núcleo de warp zumba en si bemol». Haz clic en «Solicitar reparación» y… aparece un
mensaje emergente. Es un buen punto que podemos comprobar. Nuestra prueba también se asegurará de que el ticket se haya creado en la base de datos.

## El `BookRepairTest`

Esto requiere una nueva clase de prueba. Podríamos usar el generador, pero la crearé a mano: en
el directorio `Feature/`, crea una nueva clase PHP llamada `BookRepairTest`. Haz que herede de
nuestra nueva clase `FeatureTestCase`. Eso es todo lo que tenemos que hacer ahora para cada nueva clase de prueba de funcionalidades: el
restablecimiento de la base de datos ya está listo.

Añade un nuevo método de prueba: `public function testBooksRepair()`. Empieza creando el
cliente: `$client = static::createClient()`.

Lo primero que quiero es una preasertión. Sabemos que la base de datos se está reiniciando, pero
vamos a comprobarlo. Esta prueba creará un ticket de reparación, así que coge `RepairTicketFactory`, llama a
`assert()` sobre él y, a continuación, a `empty()`. Es una comprobación básica para asegurarnos de que no hay tickets
cuando empieza la prueba.

A continuación, crea una nave: `$ship = ShipFactory::createOne()` con `'name' => 'Ship A'`. Después,`$client->request()`: una petición de tipo « `GET` » a `/book-repair`.

Añade algunas comprobaciones rápidas: `$this->assertResponseIsSuccessful()`. De vuelta en el
navegador, pulsa «Reservar una reparación»: el `h1` dice «Reservar una reparación». Así que,
`$this->assertSelectorTextContains()` con `h1` y «Reservar una reparación»:

[[[ code('eeeb0a6f8018c04c9b79c3e6d9a1ed4c') ]]]

Hay más cosas que hacer en esta prueba, pero ejecuta ya para obtener una respuesta rápida:

```terminal
symfony php bin/phpunit
```

Funciona: vamos por buen camino.

## Enviar el formulario

Ahora tenemos que enviar el formulario. Hazlo con `$client->submitForm()`. Su primer
argumento selecciona el formulario, y la forma más fácil es mediante su botón de envío: «Reservar reparación».
El segundo argumento es una matriz con los datos que queremos enviar.

Esta parte es un poco complicada. Echa un vistazo al campo del correo electrónico en el navegador. El nombre del formulario
es `book_repair`, y el nombre de este campo es `book_repair[reporterEmail]`. Así es como
Symfony construye los formularios: es como una matriz «aplanada» en HTML. Nuestra prueba tiene que seguir la misma
estructura, pero podemos usar un array anidado. Para el segundo argumento de ` `submitForm()``, usa un array
con una clave ` `book_repair` `: el nombre del formulario. Sus datos utilizan los nombres que hay entre corchetes.

El primer campo es `book_repair[ship]`, así que añade `ship`. Es un menú desplegable, así que el valor es
el ID del barco, como cadena: `$ship->getId()`. El siguiente campo es `reporterEmail`: configúralo como `captain@shipshape.space`. Luego viene la prioridad. Son botones de opción, todos llamados `book_repair[priority]`, y cada uno tiene un `value`. Configura `priority` como `low`. El último campo es el área de texto de la descripción: configura `description` como «El núcleo de warp zumba en si bemol»:

[[[ code('5708229d12f02459b40b1ae0bcdceb13') ]]]

## Redirigencias y el mensaje flash

Cuando se envía este formulario, se produce una redirección. Compruébalo con
`$this->assertResponseRedirects()`. Podemos indicar a dónde debe redirigir.
Tras enviarlo, llegamos a la página de la nave, así que introduce `'/ships/'.$ship->getSlug()`.

Al enviar el formulario, la redirección no se realiza automáticamente: se intercepta. Para
seguirla, llama a `$client->followRedirect()`.

Ahora comprueba el mensaje flash con `$this->assertSelectorTextContains()`, mirando dentro de
`main`. Podríamos comprobarlo dentro del propio elemento flash, pero limitémonos a asegurarnos de que el
texto existe. El flash también tiene el número de ticket, pero lo voy a simplificar al máximo y
comprobaré el final del mensaje: «Solicitud para el barco A. ¡Nuestros ingenieros ya están en ello!». Así te
aseguras de que la nave está incluida:

[[[ code('52e19d2f7dc28bcd3afda320b7e479c7') ]]]

Un recordatorio: no tienes que probar todo lo que hay en la página. Haz lo que te parezca más lógico
a ti.

Paremos aquí. Todavía queremos comprobar que el ticket se ha creado en la base de datos,
pero primero asegúrate de que esto pasa:

```terminal-silent
symfony php bin/phpunit
```

¡Un error! Apunta a la línea 34 de `BookRepairTest`... y es que tengo un error tipográfico: el
mensaje de la página dice «filed for Ship A», y yo escribí «file». Lo corregiré y volveré a ejecutar las pruebas:

```terminal-silent
symfony php bin/phpunit
```

¡Todo bien!

## Aserciones de la base de datos

A continuación, unas verificaciones de la base de datos. Primero, haz lo contrario de nuestra pre-verificación: comprueba que ahora hay un ticket con `RepairTicketFactory::assert()->count(1)`.

Después, recupera ese ticket para que podamos hacer afirmaciones sobre él. Sabemos que solo hay uno, así que
escribe `$ticket = RepairTicketFactory::first()`. Ese es sin duda el que
acaba de crearse.

Ahora escribe `$this->assertSame()` con nuestro «ship» de antes, `$ship->getId()`, y
`$ticket->getShip()->getId()`. Luego, `$this->assertSame()` con
`captain@shipshape.space` y `$ticket->getReporterEmail()`. Otra
`$this->assertSame()`: copia el texto de la descripción de antes y compáralo con
`$ticket->getDescription()`. La última es la prioridad: `$this->assertSame()` con
`TicketPriority::Low` y `$ticket->getPriority()`:

[[[ code('07757a0532422bc5df5930696a299998') ]]]

Esto garantiza que todo lo que hemos rellenado en el formulario haya acabado en el nuevo ticket de la
base de datos. Ejecuta las pruebas:

```terminal-silent
symfony php bin/phpunit
```

¡Todo bien! 37 aserciones frente a las 32 de antes.

No sé tú, pero enviar el formulario con el cliente BrowserKit de Symfony me parece
bastante pesado. Siguiente paso: ¡vamos a refactorizar esto para crear una interfaz más fluida con
zenstruck/browser!