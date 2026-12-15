# Cómo escribir pruebas con Fluent usando zenstruck/browser

Este `BookRepairTest` tiene un aspecto un poco complicado. Aquí hay un montón de cosas pasando, y muchas
de ellas no están realmente relacionadas. Pero el mayor problema, para mí, es `submitForm()`: tenemos
que saber los nombres subyacentes de cada campo para rellenarlos. Vamos a mejorar esta prueba
reestructurándola con zenstruck/browser.

## Instalación de zenstruck/browser

En tu terminal, instálalo con:

```terminal
symfony composer require --dev zenstruck/browser
```

Este paquete ofrece una interfaz fluida para tus pruebas, pero en el fondo sigue utilizando
el cliente de pruebas de Symfony.

Antes de empezar con la refactorización, comprueba bien que todas nuestras pruebas pasan:

```terminal
symfony php bin/phpunit
```

Todo en verde: el momento perfecto para empezar a refactorizar.

## Añadir `HasBrowser`

En `FeatureTestCase`, añade un trait: `use HasBrowser`. Esto añade un método especial `browser()`
a todas nuestras pruebas de características:
[[[ code('20eab09d95ff2f8011d9196854f25f71') ]]]

## Reestructuración `HomepageTest`

Empieza por `HomepageTest`. Dejaré el código antiguo ahí por ahora y, encima, llamaré a`$this->browser()`. Todo se encadena a partir de aquí. Primero, `->visit('/')` para la
página de inicio. Luego, `->assertSuccessful()`. A continuación viene `->assertSeeIn()`: esto comprueba si hay
texto dentro de un elemento. Queremos comprobar el elemento `title` —eso es lo que
hacía`assertPageTitleContains()` — y debería contener «Reparación de naves espaciales». Luego,
otro `->assertSeeIn()`: el `nav` debería contener «Reservar una reparación».

Eso duplica toda la prueba, así que borra el código antiguo:

[[[ code('96aad9900eb64230c55531f8538cefbe') ]]]

Vuelve a la terminal y ejecuta de nuevo la suite:

```terminal-silent
symfony php bin/phpunit
```

¡Perfecto! Sigue en verde. Creo que esto se lee un poco mejor que antes… pero claro,
eso es subjetivo.

## Refactorización `ShipTest`

Siguiente paso: `ShipTest`. Una cosa genial de zenstruck/browser: ya no tienes que llamar a`createClient()` antes de crear tus datos. Quítalo de `testShipShow()`, para que
realmente creemos nuestros datos primero.

Llama a `$this->browser()` y, a continuación, a `->visit()`: copia la URL de la nave que aparece más abajo. Después,`->assertSuccessful()`, y `->assertSeeIn()` con `h1` y «USS Espresso»: el
nombre de la nave.

El navegador no tiene un `assertAnySelectorTextContains()`. Pero en este caso,
no me importa mucho en qué etiqueta esté «Latte-class», así que usa `->assertSee('Latte-class')`.
Esto no analiza la respuesta sin procesar: analiza el texto real que hay dentro de todo el
HTML de la página. Ya está, así que borra el código antiguo de abajo:

[[[ code('93668502fc4d7684ef420d1e816d5c85') ]]]

Ahora `testUnknownShipIs404()`: `$this->browser()`, `->visit()` con la ruta del barco,
y luego `->assertStatus(404)`. Ya está todo listo para esta prueba:

[[[ code('bfed804ab1c4c7686e3ac584ccf601f5') ]]]

A continuación, la prueba de la página de listado. De nuevo, quita el cliente de la parte superior, para que realmente
creemos primero todos nuestros datos. Luego `$this->browser()`, `->visit('/ships')`,`->assertSuccessful()` y `->assertSeeIn()` con `h1` y «Barcos atracados». En lugar de
mirar dentro del elemento `main`, usa `->assertSee()` con «3 barcos actualmente atracados».

Para los nombres de los barcos, usa también `->assertSee()`: `->assertSee('Ship A')`, y luego duplícalo
dos veces para el Barco B y el Barco D. Y hay un caso opuesto a `assertSee()`:
`->assertNotSee('Ship C')`:

[[[ code('0120c6f88b321ea448235a284388d63b') ]]]

Esta prueba también está hecha. Perfecto.

## Reestructuración `BookRepairTest`

Lo siguiente es `BookRepairTest`, y aquí es donde el navegador se pone realmente interesante.
De nuevo, quita el cliente al principio, manteniendo la preasertión y creando el
barco. Luego llama a `$this->browser()`, `->visit('/book-repair')`, `->assertSuccessful()`,
y `->assertSeeIn()` con `h1` y «Reservar una reparación».

Rellenar y enviar un formulario con el navegador es bastante diferente. Actúas
como un usuario de verdad, usando las etiquetas reales de la página. Para el barco, lo seleccionamos por su
etiqueta y elegimos su nombre en lugar de su ID: `->selectField('Ship', 'Ship A')`. Creo que
se lee mucho mejor que usar los ID: antes creamos el «Barco A» y ahora lo seleccionamos
en el campo.

A continuación, rellena el correo electrónico: un campo de texto. Su nombre es `reporterEmail`, pero usa la
etiqueta real del campo: `->fillField('Your email', 'captain@shipshape.space')`. Para la
prioridad, usa también `->selectField()` y pasa solo la etiqueta de la opción: `Low`.

Por último, rellena la descripción. De nuevo, no se llama «descripción»: la etiqueta es
«¿Qué pasa?». Usa `->fillField()` junto con `What's wrong` y la descripción que aparece más abajo.

Para enviar el formulario, haz clic en el botón: `->click('Book repair')`.

Hay algo que cambia un poco con el navegador: por defecto, sigue automáticamente
las redirecciones. Así que, en lugar de comprobar la redirección, solo comprobamos en qué página
estamos ahora: `->assertOn()` con la ruta del barco. También deberíamos comprobar que la página se ha
cargado correctamente, algo que no habíamos hecho antes: `->assertSuccessful()`. A continuación, comprueba si aparece el mensaje
parpadeante con `->assertSee()`: en este momento, no nos importa dónde esté en la página.

Ahora borra todo lo de la versión antigua… excepto las aserciones de Foundry que están al
final:
[[[ code('e6ae1f4990164212d70f39b0b98b8cf1') ]]]

No sé tú, pero a mí me parece que esto se lee muchísimo mejor que la
versión anterior. Veamos si la refactorización ha sido correcta. Ve a tu terminal y vuelve a ejecutar
el conjunto de pruebas:

```terminal-silent
symfony php bin/phpunit
```

¡Todo bien! Todas nuestras pruebas han pasado y se han convertido a la
interfaz fluida de zenstruck/browser.

## Cambiando a `KernelTestCase`

Una última cosa, opcional. Las pruebas que usan el navegador no necesitan `WebTestCase`, así que
`FeatureTestCase` puede heredar de `KernelTestCase` en su lugar:
[[[ code('37b625a1da6b5f0d88755900478393f6') ]]]

Eso depende totalmente de ti. A mí me gusta porque elimina la gran cantidad de métodos extra
que añade `WebTestCase` y que ya no usamos: ahora usamos el navegador.

A continuación: ¡probemos los errores de validación en este formulario!
