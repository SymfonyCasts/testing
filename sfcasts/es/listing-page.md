# Probar una página de listados

Ahora probemos nuestra página de listado de naves: «Naves en el muelle». En nuestro entorno de desarrollo, hay
ocho naves espaciales atracadas. Pero abre `src/Story/AppStory.php`: en realidad estamos
creando más de ocho naves aquí. Algunas de ellas usan `departed()`, un estado en
`ShipFactory` que… hace que la nave zarpe. Una nave que ha zarpado no aparece en esta página, así que
nuestra prueba tiene que tenerlo en cuenta.

## Creando las naves A, B, C y D

En lugar de crear una nueva clase de prueba, vamos a integrarlo directamente en nuestra clase ya existente `ShipTest`. Añade un nuevo
método: `public function testShipsInDock()`. Primero, crea el cliente con
`$client = static::createClient()`.

Ahora, crea cuatro naves espaciales. Llama a ` `ShipFactory::createOne()``, y lo único que necesitamos para esta
es el nombre: ` `'name' => 'Ship A'``. Cuando pruebo una lista, me gusta nombrar
las cosas como A, B, C... Así queda muy claro lo que se supone que debe aparecer en la página.
Duplica esto tres veces para la nave B, la nave C y la nave D.

Hagamos que el Barco C haya zarpado: uno justo en el medio. Para esto, tenemos que establecer
ese estado en la fábrica. Cambia `createOne()` por `new()` para acceder a la propia fábrica,
luego llama a `->departed()` en ella y, por último, a `->create()`:

[[[ code('1f98d06790988e9085f2021f4716d01b') ]]]

Así que tenemos cuatro barcos, y uno de ellos ha zarpado. Nuestra prueba debería detectar los barcos A, B y
D... pero no el barco C.

## Comprobación en la página

Copia la línea `$client->request()` de arriba y pégala aquí abajo. No hace falta
cambiarla a `$crawler`, ya que en realidad no estamos usando un rastreador. Convierte
esto en una petición `GET` a `/ships`.

¿Qué debemos comprobar? Vuelve a la página: el `h1` dice «Ships in dock», y hay un
pequeño subtítulo debajo que te indica cuántas naves hay atracadas. Eso también es algo
que conviene comprobar.

Primero, asegúrate de que la respuesta se ha realizado correctamente: `$this->assertResponseIsSuccessful()`.
A continuación, `$this->assertSelectorTextContains()` con `h1` y «Ships in dock».

Para el subtítulo, escribe `$this->assertAnySelectorTextContains()`. Sé que todo esto
está dentro de una etiqueta `main`, y ese es un selector genérico genial cuando solo quieres
saber si hay algún texto en la página: usa el elemento contenedor. Incluso podrías usar
`body`. Debería contener «3 naves actualmente atracadas»:

[[[ code('8810edf8612e76c97d38cb0c3fa791e0') ]]]

Antes de seguir adelante, asegúrate de que esto pasa la prueba. Ejecuta todo el conjunto de pruebas:

```terminal
symfony php bin/phpunit
```

Genial: ¡ha pasado!

## Comprobando los nombres de las naves

A continuación, comprobemos que vemos los nombres correctos de las naves. Para averiguar cómo aparecen en la lista,
haz clic con el botón derecho en una de ellas y selecciona «Inspeccionar». El nombre está en una etiqueta `h2`, dentro de un elemento
de lista, en una lista desordenada, dentro de `main`. Podemos usar eso para refinar nuestro
selector.

Escribe `$this->assertAnySelectorTextContains()` con `main ul h2`. Con eso debería bastar.
Debería contener «Ship A». Duplica esto para Ship B y luego otra vez
para... recuerda, no deberíamos ver Ship C, así que este es Ship D.

Para asegurarnos de que no vemos el «Ship C», usa `assertAnySelectorTextNotContains()`: pasa
`main` y «Ship C»:

[[[ code('bcc13df161f77be67ddd2bdd1e63e429') ]]]

Vuelve a la terminal y vuelve a ejecutar las pruebas:

```terminal-silent
symfony php bin/phpunit
```

¡Ha pasado! Y podemos comprobar que realmente se están ejecutando las nuevas aserciones: antes
teníamos 16 aserciones y ahora tenemos 24.

## Una clase base `FeatureTestCase`

Antes de seguir adelante, no quiero añadir `#[ResetDatabase]` a cada clase de prueba.
Una buena práctica es crear una clase base para todas tus pruebas de funcionalidades. En el directorio `Feature/`
, crea una nueva clase PHP llamada `FeatureTestCase`. Haz que sea de tipo `abstract`, haz que
extienda `WebTestCase`, y añade el atributo `#[ResetDatabase]` encima:

[[[ code('478bbcc589b1d57b0cc76ad9a3bce5d9') ]]]

Ahora, en `ShipTest`, haz que extienda `FeatureTestCase` en su lugar. Elimina `#[ResetDatabase]`, ya que
eso se hereda de la clase padre, y elimina estas dos importaciones:

[[[ code('8d34c76c8f9513b3e45915b70ab16f48') ]]]

Nuestro `HomepageTest` no usa la base de datos, pero no pasa nada si también hereda de
`FeatureTestCase`. Hazlo y elimina la importación de `WebTestCase`:

[[[ code('bd623620861bbf7856f2f50eafb5bc65') ]]]

Siguiente paso: ¡una prueba que interactúe con la página enviando un formulario!
