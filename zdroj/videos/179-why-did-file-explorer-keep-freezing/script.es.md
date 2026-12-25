<!-- S01 -->
En noviembre de 2026,
Microsoft tenía buenas noticias
para los usuarios de Windows 11.
El Explorador de archivos, decía,
se había vuelto bastante más rápido.

<!-- S02 -->
La empresa por fin había descubierto
por qué se congelaba una y otra vez,
iba a tirones y mostraba
indicadores de carga interminables.

<!-- S03 -->
¿Y la solución?
Muchas tareas para las que podía hacer falta
la red o el disco
se sacaron del hilo
que ejecuta la interfaz de usuario.

<!-- S04 -->
Espera.
¿Lo estaban ejecutando
en el hilo de la interfaz?

<!-- S05 -->
Por lo visto, sí.
Comprobar si un archivo estaba disponible
en OneDrive podía frenar
justo el hilo que dibuja la ventana
y responde a tus clics.

<!-- S06 -->
Para la mayoría de los programadores que crean
aplicaciones gráficas,
esta es una de las primeras reglas
que aprenden.

<!-- S07 -->
Entonces, ¿cómo acaba una de las mayores
empresas de software del mundo
arreglando esto en 2026,
en uno de sus programas más usados?
¿Y por qué la solución no es tan simple como
«usa otro hilo y listo»?

<!-- S08 -->
Empecemos por lo básico.
La mayoría de las aplicaciones gráficas
tienen un hilo principal
para la interfaz de usuario.

<!-- S09 -->
Se encarga de los clics del ratón,
del teclado y de los eventos de la ventana,
y mantiene actualizado
lo que ves en la pantalla.

<!-- S10 -->
Haces clic en una carpeta.
La aplicación tiene que notar el clic,
abrir la carpeta, mostrar su contenido
y estar lista para lo que hagas después.

<!-- S11 -->
Todo eso pasa por el hilo de la interfaz.
Y un hilo solo puede hacer
una cosa a la vez.

<!-- S12 -->
Si se pone a esperar algo lento,
no puede responder a tu ratón
mientras espera.
La ventana sigue ahí,
pero deja de reaccionar.

<!-- S13 -->
Haces clic.

<!-- S13b -->
No pasa nada.

<!-- S13c -->
Vuelves a hacer clic.

<!-- S13d -->
Sigue sin pasar nada.

<!-- S14 -->
Al cabo de unos cinco segundos,
Windows decide
que la ventana no responde,
y lo pone en su barra de título.

<!-- S15 -->
Puede que tu procesador esté casi inactivo.
Puede que tu SSD esté perfectamente.
Da igual.
El único hilo que habla contigo
está ocupado esperando.

<!-- S16 -->
Por eso una de las primeras reglas
al construir una interfaz gráfica es:
nunca hagas que el hilo de la interfaz espere
a algo que pueda ser lento.

<!-- S17 -->
Un disco lento. Una unidad de red.
Un servidor remoto. Un cálculo grande.
Ese trabajo va en otro sitio,
en un hilo en segundo plano,
o en una llamada asíncrona.

<!-- S18 -->
Da igual si empezaste con C++ Builder,
con Qt o con una app de Android,
te topaste con esta regla muy pronto.

<!-- S19 -->
Android incluso lo vigila.
Si el hilo principal de una app no responde
a la entrada durante unos cinco segundos,
el sistema ofrece cerrar la app.

<!-- S20 -->
Porque a los usuarios les da igual
lo importante que sea el trabajo.
Si un clic no hace nada,
la aplicación parece rota.

<!-- S21 -->
Entonces, ¿por qué no mover sin más
todas las operaciones lentas a otro hilo
y olvidarse del asunto?

<!-- S22 -->
Porque el hilo en segundo plano
puede encontrar la respuesta,
pero no puede meterse sin más en la ventana
y cambiarla.
Tiene que devolver el resultado
al hilo de la interfaz.

<!-- S23 -->
Y para cuando llega la respuesta,
puede que ya no haga falta.
Quizá ya estés
en otra carpeta.
El programa tiene que darse cuenta
y tirar la respuesta vieja.

<!-- S24 -->
Mientras tanto, la interfaz
tiene que mostrar algo.
Un marcador de posición. Una rueda de carga.
Una opción de menú que dice «cargando».

<!-- S25 -->
Mover trabajo a otro hilo
es la parte fácil.
Lo difícil es diseñar pensando
en el momento
en que todavía no sabes la respuesta.

<!-- S26 -->
Tenlo presente,
porque justo ahí
es donde el Explorador de archivos tropezó.

<!-- S27 -->
La explicación vino de Ian LeGrow,
vicepresidente corporativo de Microsoft
responsable del núcleo de Windows,
cuando respondía preguntas en Microsoft Ignite.

<!-- S28 -->
Un ejemplo era una pregunta
que el Explorador se hacía una y otra vez.
En palabras de LeGrow:
«Oh, ¿ese archivo de OneDrive
está disponible o no?
Lo comprobaré por la red».

<!-- S29 -->
Piensa en lo que eso significa.
Abres una carpeta.
Algunos de sus archivos
puede que solo existan en la nube.

<!-- S30 -->
Averiguarlo puede requerir la red.
Y si esa comprobación se ejecuta en el hilo de la interfaz,
toda la ventana espera la respuesta.

<!-- S31 -->
LeGrow también mencionó comprobaciones de disco
y otras operaciones
que podrían tener que acceder
al almacenamiento o a la red.

<!-- S32 -->
Lo mismo pasaba
en el menú contextual.
Algunas de sus opciones
decían «cargando, cargando,
cargando, cargando»,
porque estaban trayendo cosas
de la red.

<!-- S33 -->
Según lo describió
el sitio tecnológico Windows Latest,
el menú crecía
y se desplazaba bajo el cursor
a medida que esas opciones se iban completando,
así que la gente hacía clic en la opción equivocada.

<!-- S34 -->
Esa es la parte difícil de antes.
El menú apareció
antes de saber qué contenía,
y luego se reorganizó
justo bajo tu cursor.

<!-- S35 -->
No es solo lento.
Es desagradable de usar.

<!-- S36 -->
LeGrow describió la solución
como una limpieza a fondo.
Muchas de las cosas para las que podía hacer falta
la red o una comprobación de disco
se trasladaron a hilos separados.

<!-- S37 -->
Microsoft dice que así se eliminó
alrededor del 80 %
de lo que causaba bloqueos en el Explorador.

<!-- S38 -->
Fíjate en lo que significa ese número.
No significa que el Explorador
sea un 80 % más rápido.
Significa que el 80 %
de las causas de los bloqueos
ha desaparecido.

<!-- S39 -->
Así que algunos bloqueos siguen ahí.
Y por ahora, nadie fuera de Microsoft
ha medido
cuánto ayuda de verdad.

<!-- S40 -->
Aun así, fíjate en qué consiste la solución.
No es un nuevo motor de renderizado.
No es un nuevo sistema de archivos.
Es sacar las operaciones lentas del hilo
que mantiene viva la ventana.

<!-- S41 -->
Entonces, ¿cómo acabó ese trabajo
ahí, para empezar?
No hace falta adivinarlo.
LeGrow lo dijo directamente:

<!-- S42 -->
«Lo que pasó con el tiempo
fue que se añadieron cosas al hilo de la interfaz
que no deberían haber estado ahí».

<!-- S43 -->
Con el tiempo.
Nadie se sentó a decidir
que la interfaz
esperara a la red.

<!-- S43b -->
Una empresa con tanto dinero
y experiencia
no olvidó sin más una regla
que los principiantes aprenden muy pronto.
Se fue alejando de esa regla,
un pequeño añadido tras otro.

<!-- S44 -->
El Explorador de archivos tiene décadas de historia.
No es solo una ventana
que muestra los archivos de tu SSD.

<!-- S45 -->
Se ocupa de ubicaciones de red,
almacenamiento en la nube, vistas previas,
detalles de archivos y menús contextuales,
y muchas otras partes de Windows.

<!-- S46 -->
Cada una de esas cosas la añadió
alguien, en algún momento,
y cada añadido
seguramente parecía inofensivo por sí solo.

<!-- S47 -->
Se toma un atajo.
Una dependencia se vuelve permanente.
Un componente que empezó siendo simple
acaba siendo responsable
de diez cosas que no tienen nada que ver.

<!-- S48 -->
Un componente llama a otro.
Ese le pregunta a otro componente.
Y en algún punto de la cadena,
una llamada de aspecto inocente
espera a la red.

<!-- S49 -->
Todo sigue funcionando
la mayor parte del tiempo,
así que nadie quiere arriesgarse
a tocarlo.

<!-- S50 -->
Y la gente sí se dio cuenta.
En 2021, antes incluso de que saliera Windows 11,
un tester en los foros de la propia Microsoft
dijo que las carpetas de OneDrive en el Explorador
tardaban una eternidad en abrirse,
y a veces se congelaban.

<!-- S51 -->
Microsoft sí intentó
que el Explorador pareciera más rápido.
En 2025 empezó a probar
a cargar el Explorador en segundo plano,
antes incluso de que lo abrieras.
Y en junio de 2026,
una actualización aceleró su arranque.

<!-- S52 -->
Eso hace que la ventana aparezca antes.
Pero no ayuda
cuando haces clic derecho en un archivo
y una opción del menú se pone a buscar
algo en la red.

<!-- S53 -->
Hay una diferencia
entre hacer que una aplicación
parezca más rápida,
y eliminar la causa
de que se atasque una y otra vez.

<!-- S54 -->
Y aquí la cosa se pone
más interesante que lo de los hilos.
No tiene nada de malo
que el Explorador de archivos conozca OneDrive.

<!-- S55 -->
Mostrar un pequeño icono de nube
junto a un archivo es integración.
Es lo que esperarías
de un gestor de archivos moderno.

<!-- S56 -->
El problema empieza
cuando de que OneDrive responda
depende que el Explorador
pueda responderte a ti.
Eso ya no es integración.
Eso es dependencia.

<!-- S57 -->
Un gestor de archivos puede trabajar
con un servicio en la nube.
No debería necesitar ese servicio
solo para abrir una carpeta
o mostrar un menú.

<!-- S58 -->
Pregúntale a la nube, claro.
Pero no la esperes.
Muestra lo que ya sabes,
y completa el resto
cuando llegue la respuesta.

<!-- S59 -->
Si la red va lenta,
el icono de la nube puede aparecer
un momento después.
La ventana no.

<!-- S60 -->
Así que el verdadero problema
no era que Microsoft
no supiera cómo hacer
que el Explorador de archivos fuera rápido.

<!-- S61 -->
Microsoft hace Windows,
las herramientas que usan los desarrolladores
para crear aplicaciones de Windows,
y la documentación
que les dice
que no bloqueen el hilo de la interfaz.

<!-- S62 -->
El problema era que
una regla básica de ingeniería
no se hizo cumplir de forma constante
a medida que el software evolucionaba.

<!-- S63 -->
Una interfaz que responde con agilidad
no debería ser algo que se anuncia
como una mejora de rendimiento.
Debería ser un requisito
que toda función nueva tiene que cumplir.

<!-- S64 -->
A veces la mejor mejora
no es otra función más.
Ni otro asistente,
ni otro panel de recomendaciones,
ni otro menú rediseñado.

<!-- S65 -->
A veces es simplemente asegurarse
de que cuando alguien hace clic en una carpeta,
la aplicación no pase
los siguientes tres segundos
esperando a la red.

<!-- S66 -->
Microsoft dice
que ya ha hecho buena parte de eso en el Explorador.
Si se confirma, es una buena noticia.
Ya veremos cómo se nota
cuando llegue a todo el mundo.

<!-- S67 -->
Pero la lección va más allá
de un gestor de archivos.
El software no sigue siendo bueno
solo porque cada función funcione.
Sigue siendo bueno cuando las reglas
se aplican a la función número cien
igual que a la primera.

<!-- S68 -->
Así que aquí va una pregunta para ti.
¿Qué programa de tu ordenador
todavía se congela cuando no debería,
y qué crees
que está esperando?
Cuéntamelo en los comentarios.
