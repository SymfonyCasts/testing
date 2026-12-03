# Recorrido por la app e instalación del paquete de pruebas

¡Hola, amigos! ¡Bienvenidos a nuestro curso de pruebas de aplicaciones de principio a fin para Symfony! Las pruebas de extremo a extremo —
yo suelo llamarlas «pruebas de funcionalidades», y así las llamaremos en este curso—
son mis pruebas favoritas a la hora de escribirlas. Imitan lo que tus usuarios hacen realmente en tu sitio web:
visitar páginas, ver resultados, hacer clic en botones, enviar formularios… lo de verdad.

Una vez que tienes todo bien configurado, también me parecen las pruebas más fáciles y divertidas de escribir.
No hay que simular nada ni lidiar con dependencias: solo dices «ve a esta URL, haz clic en estos
botones, rellena este formulario» y luego compruebas lo que esperas ver después. También son
geniales para el servicio de asistencia. Cuando un cliente te informa de un problema, normalmente te dice los
pasos para reproducirlo: «Fui a esta página, rellené este formulario, hice clic en “Enviar” y me salió
un error». Escribe una prueba de funcionalidad que siga esos mismos pasos. Ahora tienes un caso de prueba que falla:
corrige el error, comprueba que la prueba pasa y, luego, responde al cliente para decirle
que ya está solucionado.

## Recorrido por Shipshape

Para empezar, descárgate el código del curso desde esta página y sigue las instrucciones de `README.md` para
configurarlo todo. Cuando estés listo, inicia el servidor web:

```terminal
symfony serve -d
```

Abre la app en tu navegador y... ¡saluda a Shipshape! Es un muelle de reparación de naves espaciales,
y esta es la página de inicio. Haz clic en «Naves en el muelle» en la barra de navegación superior para ver todas las naves
que están esperando a ser reparadas. Cada ficha muestra los fallos detectados en la nave… y esta
está en perfecto estado.

Haz clic en la ficha de una nave para ir a su página. Aquí, haz clic en «Ejecuta diagnóstico completo»: comprueba
cada sistema, uno por uno. Esto se ejecuta mediante JavaScript, y ya veremos
cómo probarlo en concreto.

Como usuario anónimo, también puedes reservar una reparación: haz clic en «Reservar una reparación» justo aquí, en
la página de la nave. El formulario ya tiene seleccionada esta nave. Envía el formulario sin
rellenar nada más y… aparecerán errores de validación. ¡Un buen punto de partida para algunas pruebas! Ahora rellénalo
de verdad: usa `quick@espresso.space` como correo electrónico, deja la prioridad en «Normal»,
y en «¿Qué le pasa?», escribe «¡El núcleo warp huele a café quemado!». Haz clic en «Solicitar
reparación» y… nos redirige a la página de la nave con un mensaje emergente: ¡nuestros ingenieros
ya están en ello!

El formulario también ha enviado un correo. En la barra de herramientas de depuración web, pasa el cursor por encima del código de estado:
muestra la petición POST que nos ha redirigido hasta aquí. Haz clic en su token para abrir esa petición
en el perfilador y, a continuación, haz clic en «Correos electrónicos» a la izquierda: se nos ha enviado un correo de confirmación
. Y si hubiéramos elegido la prioridad «Crítica», los ingenieros también habrían recibido una notificación
inmediata.

Los ingenieros también pueden iniciar sesión. Haz clic en «Inicio de sesión de ingeniero» en el menú de navegación: hay algunos usuarios de demostración
en la lista justo debajo del formulario. Inicia sesión como `scotty@shipshape.space` con la contraseña `engage`.
A Scotty le aparece un nuevo enlace «Cola de reparaciones» en la barra de navegación. Haz clic en él para ver todas las
reparaciones enviadas… con la nuestra al final de la lista. Después, haz clic en «Cerrar sesión».

Por último, hay una API con la misma funcionalidad que la interfaz web. En la barra
de direcciones, ve a `/api/ships`. Voy a marcar «Pretty print» para que se vea mejor: una lista de
todas las naves en formato JSON. Ahora prueba con `/api/tickets`... ¡un error 401! Eso es solo para ingenieros y
requiere un token de API.

¡Este ha sido el recorrido rápido! Vamos a añadir pruebas de extremo a extremo para todas estas funciones.
Y no vamos a cambiar nada del código de la app: en este curso, solo vamos a escribir las pruebas.

## Instalación del paquete de pruebas

Primero, necesitamos algunas herramientas de pruebas. En tu terminal, ejecuta:

```terminal
symfony composer require symfony/test-pack
```

Se trata de un conjunto de dependencias que proporcionan buenas herramientas de pruebas para Symfony. Para ver qué
tenemos, ejecuta:

```terminal
git status
```

Se han añadido algunas cosas a `.gitignore` y, por supuesto, han cambiado `composer.json`, `composer.lock`
y `symfony.lock`. También tenemos un nuevo archivo `.env.test`, un script `bin/phpunit`,
un directorio `tests/` y `phpunit.dist.xml`, que es la configuración para PHPUnit.

Ve a tu editor y abre `.env.test`. Este archivo establece algunas variables de entorno específicas para las pruebas.
A continuación, echa un vistazo a `phpunit.dist.xml`: una configuración predeterminada sensata para
empezar con PHPUnit, añadida por su receta.

Por último, en `composer.json`, fíjate en los paquetes instalados en `require-dev`, al
final: PHPUnit, el BrowserKit de Symfony y el CssSelector de Symfony. Esa es la configuración
por defecto para realizar pruebas con Symfony.

## Ejecuta `bin/phpunit`

Veamos qué pasa cuando ejecutamos nuestras pruebas:

```terminal
symfony php bin/phpunit
```

«¡No se ha ejecutado ninguna prueba!» PHPUnit ya está en marcha, ahora solo tenemos que añadirle pruebas.

Siguiente paso: ¡vamos a crear nuestra primera prueba de funcionalidad!
