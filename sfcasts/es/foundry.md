# Restablecimiento de la base de datos y datos de prueba con Foundry

Tenemos una prueba para la página de envíos, pero necesitamos una forma de reiniciar la base de datos y crear
nuestros datos directamente dentro de la prueba, para que quede claro y fácil de leer. La herramienta que he elegido es
Zenstruck Foundry. Ya la tenemos instalada y se integra con PHPUnit... pero
instalamos PHPUnit después de Foundry, así que la receta nunca llegó a añadir su configuración de PHPUnit
.

## Reinstalar la receta de Foundry

La solución es reinstalar la receta:

```terminal
symfony composer recipe:install zenstruck/foundry --force --reset
```

Veamos qué ha cambiado con eso:

```terminal
git status
```

Ha restablecido nuestra configuración de Foundry y nuestro ` `AppStory``. Echa un vistazo a ` `AppStory``: ¡se ha borrado
por completo! Restaura ambos:

```terminal
git restore src/Story/AppStory.php
```

Y:

```terminal
git restore config/packages/zenstruck_foundry.yaml
```

Comprueba de nuevo `git status`... perfecto: solo ha cambiado `phpunit.dist.xml`. Echa un vistazo rápido:
la receta ha añadido unas líneas al final:

[[[ code('22e7acf789ba1e6532e2151cfc87db7c') ]]]

Esta es la extensión PHPUnit de Foundry, y nos permite usar la función de restablecimiento de la base de datos
y las fábricas en nuestras pruebas.

## Restablecer la base de datos

¡Veamos cómo funciona! Encima de la clase `ShipTest`, añade el atributo `#[ResetDatabase]`
. Esto le indica a Foundry que restablezca la base de datos antes de cada prueba de esta clase.

## Crear la nave en la prueba

A continuación, al principio de nuestra prueba, crea la nave que queramos: `$ship = ShipFactory::createOne()`. Foundry rellena
los valores por defecto por nosotros: abre `ShipFactory` y echa un vistazo a `defaults()`: establece datos ficticios para
todo. Así que solo sobrescribimos los campos que esta prueba comprueba realmente: el nombre de la nave
y el modelo. Pasa `'name' => 'USS Espresso'` y `'model' => 'Latte-class'`.

En la petición, sabemos que el slug de la nave se genera a partir de su nombre… pero tenemos la
nave justo aquí, así que vamos a asegurarnos del todo y usarla: `'/ships/'.$ship->getSlug()`.
De todos modos, lo que estamos probando aquí no es la generación del slug. Todo lo demás se queda igual:

[[[ code('416bfbe7fa64910d24ea03a8541528a0') ]]]

Solo para asegurarnos doblemente, borra `var/data_test.db`. Después, ve a tu terminal y
ejecuta el conjunto de pruebas:

```terminal
symfony php bin/phpunit
```

Aparece un error: «No se admite el arranque del kernel antes de llamar a `createClient()` ». Es
posible que veas esto al usar Foundry. `createClient()` comprueba si el kernel ya
se ha arrancado en esta prueba… y, aunque no se nota a simple vista, en segundo plano,`createOne()` arranca el kernel: necesita Doctrine del contenedor para guardar el
ship. La solución es sencilla: mueve la llamada a `createClient()` por encima de `createOne()`:

[[[ code('d3978bf5c4b11f99f40ab19f483baac9') ]]]

Ejecuta las pruebas nuevamente:

```terminal-silent
symfony php bin/phpunit
```

¡Y todo en verde!

## Probando el 404

Añadamos otra prueba rápida: el caso en el que no se encuentra ninguna nave. Copia todo el método de prueba
y pégalo más abajo. Esta vez no hace falta crear una nave, y la URL puede
quedarse como `/ships/uss-espresso`. En realidad, podría ser cualquier cosa: la base de datos debería estar
vacía. En lugar de comprobar el contenido, escribe
`$this->assertResponseStatusCodeSame(404)`. A continuación, cambia el nombre del método a
`testUnknownShipIs404()`:

[[[ code('b1d5ac441b0cb43ea5691ddbc37ad730') ]]]

Sabemos que la prueba anterior sí crea un USS Espresso. Pero gracias a `#[ResetDatabase]`,
la base de datos se restablece antes de que empiece esta prueba, así que esa nave ya no está. Ejecuta el conjunto de pruebas
otra vez:

```terminal-silent
symfony php bin/phpunit
```

¡Tres pruebas, todas superadas!

Siguiente paso: ¡vamos a probar la página de listado de barcos!
