# Probar páginas que necesitan la base de datos

Vamos a añadir una prueba de funcionalidad que use la base de datos. Nuestro primer objetivo es la página de un barco.
En el navegador, haz clic en «Barcos atracados» y, a continuación, en USS Espresso. Comprobaremos que esta
página se carga y muestra el texto correcto.

Ve a tu terminal y crea una nueva prueba:

```terminal
symfony console make:test
```

Vuelve a elegir « `WebTestCase` » y llámala « `ShipTest` ». Recuerda que se crea directamente en
«`tests/` », así que muévela a « `Feature/` ». Esta clase probará todo lo relacionado con
los barcos: primero la página de detalles y luego la de listado.

Cambia el nombre del método de esbozo a `testShowsShip()`. Primero, necesitamos la URL. Seamos un poco
ingenuos y cojámosla directamente del navegador: `/ships/uss-espresso`. Pégala en
la llamada a `request()`. Mantén « `assertResponseIsSuccessful()` » y cambia la afirmación « `h1`» 
para que busque «USS Espresso». A continuación, añade
«`$this->assertAnySelectorTextContains()` »: esto revisa todas las etiquetas « `p` » de la página,
no solo la primera. Pasa « `p` » y «Latte-class», ya que sé que el modelo está en una
etiqueta «`p` »:

[[[ code('74a42bda5bed757bdf588a98dcefd3c3') ]]]

Ejecuta las pruebas:

```terminal
symfony php bin/phpunit
```

¡Un error! «no such table: ship». Es un error 500.

## La base de datos de pruebas

El motivo es que nuestras pruebas usan una base de datos independiente. Abre el archivo `.env` y fíjate
en `DATABASE_URL`. Es SQLite, y el archivo en el que almacena la base de datos es
`var/data_%kernel.environment%.db`. Echa un vistazo al directorio `var/`: ahí está
`data_dev.db`, que contiene todos nuestros fixtures, y un nuevo `data_test.db`. La base de datos
de pruebas se creó automáticamente… pero no se le ha añadido nada. Ni tablas, ni naves.

Por cierto, echa un vistazo a cómo son nuestras entidades: en `src/Entity/`, está
`Ship`, la entidad que estamos comprobando en esta prueba. Y ya tenemos Zenstruck Foundry
instalado, con algunas fábricas, como `ShipFactory`. Luego, en `src/Story/`, abre
`AppStory`. Aquí están los datos de los fixtures de desarrollo para todas las naves: de ahí es de donde viene el USS
Espresso.

## Cargar los fixtures en la base de datos de pruebas

Así que, para nuestra prueba, vamos a cargar los fixtures en el entorno de pruebas:

```terminal
symfony console foundry:load-fixtures --env=test
```

Ejecuta las pruebas nuevamente:

```terminal-silent
symfony php bin/phpunit
```

¡Todo bien!

## Por qué esto es frágil

Pero aquí hay algunos problemas. Primero, siempre tenemos que acordarnos de ejecutar ese
comando. Borra « `var/data_test.db` » —como en un clon nuevo— y vuelve a ejecutar las pruebas...
fallan con el mismo error. Tener que cargar los fixtures antes de cada
ejecución de pruebas es un rollo.

Segundo, ¿de dónde sale el USS Espresso? Bueno, sabemos que está en nuestros fixtures, pero
los fixtures cambian con el tiempo: `AppStory` en realidad es para nuestros datos de desarrollo. Hay una
desconexión entre la prueba y la nave de la que depende. La propia prueba debería definir
la nave que necesita.

Y en tercer lugar, imagina que una prueba que se ejecutó antes que esta borró esa nave. Ahora esta prueba
falla, porque la nave ya no está en la base de datos.

Lo que necesitamos es una forma de restablecer la base de datos antes de cada prueba, y que cada prueba
cree sus propios datos en lugar de depender del comando « `foundry:load-fixtures` ». A continuación:
¡vamos a hacerlo con Foundry!
