# Cómo escribir tu primera prueba funcional con WebTestCase

Antes de escribir nuestra primera prueba, repasemos los tres tipos de pruebas más
habituales. En el directorio « `tests/` », me gusta crear un directorio para cada tipo: así
me resulta más fácil diferenciarlos a simple vista.

## Pruebas unitarias

Crea el primer directorio: `Unit/`. A modo de repaso, las pruebas unitarias prueban una sola unidad —
normalmente una clase— y cualquier dependencia compleja que tenga esa clase la simulas. Son las
pruebas más rápidas de ejecutar. Para organizarlas, reproduzco la estructura de espacios de nombres del
directorio`src/` dentro de `Unit/`.

## Pruebas de integración

El siguiente tipo son las pruebas de integración: crea un directorio `Integration/`. Estas inician un
núcleo de Symfony, lo que te da acceso al contenedor de servicios. En general,
no necesitan simulaciones… salvo algunas excepciones, como simular las respuestas HTTP de
una API a la que recurres. Son un poco más lentas que las pruebas unitarias, sobre todo porque pueden acceder
a la base de datos. Al igual que con las pruebas unitarias, reproduzco la estructura de espacios de nombres de `src/` dentro de
`Integration/`.

## Pruebas de funcionalidades

El último tipo, y el tema central de este curso, son las pruebas de extremo a extremo (o de funcionalidades):
crea un directorio `Feature/`. Suelen ser las más lentas, porque realizan
peticiones reales a tu app. Pero hay un montón de herramientas geniales que podemos usar para
acelerarlas, y hablaremos de ellas.

Las nombro por característica: algo así como `BookRepairTest` o `HomepageTest`. Solo
uso subdirectorios cuando agrupo un conjunto de características.

## Uso `make:test`

Para crear nuestra primera prueba, ve a tu terminal y ejecuta:

```terminal
symfony console make:test
```

Esto nos ofrece varias opciones entre las que elegir. `TestCase` es para pruebas unitarias. `KernelTestCase`,
que tiene acceso a los servicios de Symfony, es para pruebas de integración. Y `WebTestCase` es la
que nos interesa ahora mismo. No te preocupes por las dos últimas.

Elige `WebTestCase` y luego asígnale el nombre `HomepageTest`.

¡Vamos a echarle un vistazo! Se ha creado directamente en `tests/`, así que muévelo a `Feature/`
y asegúrate de que su espacio de nombres sea ahora `App\Tests\Feature`. Ya nos ha generado una prueba inicial:
primero, cambia el nombre del método a `testHomepageLoads()`:

[[[ code('8649aeb7f1b893699ad16e9affa50bc7') ]]]

Como esta clase hereda de `WebTestCase` de FrameworkBundle, tenemos acceso a
herramientas especiales para realizar peticiones a nuestra app. Ten en cuenta que esto inicia
el núcleo de tu app en memoria: no se carga un navegador web ni nada por el estilo.
Así, estas pruebas son lo más rápidas posible, ya que no hay que cargar nada como Chrome
en segundo plano.

## Ejecutar la prueba

Vamos a ejecutarlo y a ver qué pasa:

```terminal
symfony php bin/phpunit
```

¡Un error! Tiene sentido: no hemos cambiado nada en el stub. Nos dice
que el selector `h1` que contiene «Hello World» ha fallado, en la línea 15 de `HomepageTest`.
Echa un vistazo a esa línea. La aserción de arriba sí que pasó: obtuvimos un 200 en nuestra
página de inicio. ¡Genial! Pero claro, no tenemos «Hello World» en una etiqueta `h1`.

Entonces, ¿qué podemos probar? Echa un vistazo a la página de inicio en tu navegador. Comprobemos que el
título de la página incluye «Reparación de naves espaciales» y que «Reservar una reparación» aparece en la barra de navegación
.

Volviendo a la prueba, sustituye la afirmación `h1` por
`$this->assertPageTitleContains('Starship repair')`. A continuación, añade una afirmación sobre un
elemento HTML: `$this->assertSelectorTextContains()`. El selector es el elemento HTML que queremos
analizar: `nav`, porque esa es nuestra barra de navegación. Y queremos que contenga «Reserva una
reparación»:

[[[ code('acf729bcda3bb244ef567d9325b7f5f1') ]]]

Ejecuta nuevamente el conjunto de pruebas:

```terminal-silent
symfony php bin/phpunit
```

¡Aprobado! 5 afirmaciones: todo va bien.

Esta ha sido fácil, ya que la página de inicio es una página estática. Siguiente paso: ¡vamos a probar una página
que necesite la base de datos!
