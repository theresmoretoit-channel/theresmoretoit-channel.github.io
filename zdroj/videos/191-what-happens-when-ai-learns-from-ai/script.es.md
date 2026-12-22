<!-- S01 -->
Este párrafo trata de torres de iglesias.
Quién las construyó en la Inglaterra medieval,
y cómo.

<!-- S02 -->
Unos investigadores le dieron un texto así
a un modelo de IA pequeño
y le pidieron que siguiera escribiendo.

<!-- S03 -->
Luego entrenaron un modelo nuevo
con lo que había escrito el primero.
Luego otro,
con lo que escribió el segundo.

<!-- S04 -->
Nueve generaciones después,
con el mismo párrafo,
el modelo escribió esto.

<!-- S05 -->
Liebres de cola negra.
Liebres de cola blanca.
Liebres de cola azul.
Liebres de cola roja.
Liebres de cola amari...
y ahí se corta el fragmento, a mitad de palabra.

<!-- S06 -->
Para ser justos, el primer modelo
tampoco era gran cosa.
Es diminuto,
y se equivocaba con las iglesias
desde el principio.

<!-- S07 -->
Pero lo importante no son los errores.
Lo importante es la deriva.
Cada generación aprendió
de la anterior,
y cada vez
algo se perdía.

<!-- S08 -->
Entonces, ¿por qué un modelo olvida
lo que antes sabía?
¿Y qué olvida primero?

<!-- S09 -->
No se vuelve loco de la noche a la mañana.
Primero, olvida sin hacer ruido
lo poco frecuente.

<!-- S10 -->
Los estadísticos llaman a lo poco frecuente
en los extremos de una distribución
«las colas».
Con tanta liebre,
es una coincidencia.
Pero de las buenas.

<!-- S11 -->
Para ver lo rápido que ocurre,
hicimos una simulación sencilla
del mismo mecanismo.
No es el experimento del artículo.
Solo la idea que hay detrás.

<!-- S12 -->
Toma 10 000 palabras.
Unas pocas son comunes,
la mayoría son poco frecuentes.
Escribe un texto de 100 000 palabras
y usa cada palabra tan a menudo
como aparece en realidad.

<!-- S13 -->
Luego crea una nueva lista de palabras
solo a partir de ese texto,
y escribe con ella el texto siguiente.

<!-- S14 -->
Tras una sola generación,
el 14 % del vocabulario
había desaparecido.
Todas las palabras que se perdieron
eran poco frecuentes.

<!-- S15 -->
¿Y por qué nadie lo notaría?
En un texto normal, las palabras perdidas
suman apenas un 2 %
de todas las palabras usadas.

<!-- S16 -->
En esta simulación,
cuando una palabra desaparece de los datos,
ya no puede transmitirse.
La siguiente generación nunca la ve,
así que nunca la aprende.

<!-- S17 -->
Ese es todo el problema
en una sola frase.
Un modelo solo ve una muestra,
y una muestra nunca lo refleja todo.

<!-- S18 -->
Así se ve con más claridad.
La forma más famosa en estadística,
la campana de Gauss.
La mayoría de los valores están en el centro,
y cada vez menos hacia los extremos.

<!-- S19 -->
Elige al azar 100 puntos de ella.
Calcula la curva que sugieren esos puntos.
Elige al azar 100 puntos nuevos
de esa curva.
Y otra vez.

<!-- S20 -->
Cada vez,
la nueva curva sale
un poco demasiado ancha,
o un poco demasiado estrecha.
Puro azar.
Debería compensarse.

<!-- S21 -->
No se compensa.
Tras 50 generaciones,
en una ejecución típica,
los valores alejados del centro
se habían vuelto más de 20 veces más raros
que al principio.

<!-- S22 -->
Tras 100 generaciones,
la varianza de la curva
había bajado a poco más de un tercio
de su valor inicial.

<!-- S23 -->
Y ahora viene lo extraño.

<!-- S24 -->
Repetimos todo
10 000 veces.
Y si promedias la varianza
de todas esas ejecuciones,
se queda justo donde empezó.

<!-- S25 -->
No es una rareza de nuestra simulación.
En este tipo de muestreo repetido,
está garantizado matemáticamente.
Y aun así, casi todas las ejecuciones
están colapsando.

<!-- S26 -->
Ejecución tras ejecución,
las curvas se estrechan.
Y cada una se desplaza a otro sitio.
Una acaba por aquí.
Otra, por allá.

<!-- S27 -->
La media se mantiene estable
porque en un puñado de ejecuciones
las curvas se ensanchan enormemente
y compensan
todas las que se están encogiendo.

<!-- S28 -->
Tras 1000 generaciones,
en 96 de cada 100 ejecuciones
la varianza había bajado a menos de una décima parte
de su valor inicial.

<!-- S29 -->
Para este modelo sencillo,
hay investigadores que han demostrado
cómo termina.
Con probabilidad uno,
la varianza tiende a cero.
Cada ejecución se convierte en un único pico estrecho.
Solo que cada vez es un pico distinto.

<!-- S30 -->
Así que no es que la media mienta.
Describe un mundo
al que no llega ninguna ejecución.

<!-- S31 -->
Y por eso es tan difícil de detectar.
Cada generación se parece
casi exactamente a la anterior.
Cada paso es diminuto,
y podría ir en un sentido o en el otro.

<!-- S32 -->
Pero los pasos no se anulan.
Se acumulan.
Y los extremos son lo primero en irse.

<!-- S33 -->
Ese es el mecanismo.
La verdadera pregunta es
si este bucle está ocurriendo de verdad.

<!-- S34 -->
Las empresas de IA entrenan sus modelos
con enormes copias de la web.
Y la web se está llenando
de texto escrito por IA.

<!-- S35 -->
Un análisis examinó 55 000
artículos en inglés
de uno de esos archivos públicos de la web.
En 2025, cerca de la mitad de los artículos nuevos
estaban escritos sobre todo por IA.

<!-- S36 -->
Pero ya no sigue subiendo.
Desde hace cerca de un año,
se mantiene en torno a la mitad.
Y los detectores de IA a veces marcan
también textos escritos por personas,
así que toma la cifra exacta con cautela.

<!-- S37 -->
Quizá te haya llegado una cifra mayor.
Hasta el 90 % de todo lo que hay en internet
podría estar generado por IA en 2026.

<!-- S38 -->
Salió de un informe de 2022
de Europol, la agencia policial de la UE.
La fuente de la cifra era una nota al pie
que remitía a un libro.

<!-- S39 -->
En una versión revisada de 2024,
esa frase ya no está.
El informe solo dice
que el capítulo se actualizó.
Y ya estamos en 2026.

<!-- S40 -->
Y hay otra cosa que conviene saber.
No encontramos ni un solo caso documentado
de un modelo de IA comercial
que empeorara por culpa del texto de IA
de la web.

<!-- S41 -->
Y el experimento del principio
de este vídeo era pequeño.
Un modelo diminuto, reentrenado nueve veces.
El colapso total en un único pico
se demostró en modelos matemáticos más simples.

<!-- S42 -->
Así que el colapso de modelos existe
como mecanismo.
Si le está pasando
a la IA que usas hoy
sigue siendo una pregunta abierta.

<!-- S43 -->
Así que la regla obvia sería:
dejar el texto escrito por IA fuera del entrenamiento.
Solo que algunas empresas de IA
hacen justo lo contrario.

<!-- S44 -->
En diciembre de 2024,
Microsoft lanzó un modelo llamado Phi-4.
El 40 % del texto
con el que se entrenó
lo habían escrito otros modelos de IA.

<!-- S45 -->
A propósito.
Y funcionó.
En las pruebas de Microsoft, dar más pasadas
por el texto escrito por IA
funcionó mejor que añadir texto nuevo
de la web.

<!-- S46 -->
Así que la IA puede aprender de la IA.
Ese no es el problema.

<!-- S47 -->
Eso no significa que el 40 %
sea una cifra segura para todos.
Funcionó por cómo
se creó ese texto.

<!-- S48 -->
Lo escribió un modelo más potente
que el que se estaba entrenando.
Se filtró y se revisó.
Partía de textos escritos por personas.
Y los datos creados por personas
siempre siguieron ahí.

<!-- S49 -->
Compáralo con el bucle
del artículo de Nature.
Allí, cada generación aprendía
de la anterior.
No se revisaba nada,
y en su versión más dura,
el original se desechaba.

<!-- S50 -->
Y esa última parte
resulta ser la que más importa.

<!-- S51 -->
En 2024, otro equipo
repitió el bucle con un solo cambio.
En lugar de sustituir los datos antiguos
por los nuevos,
lo conservó todo
y siguió añadiendo datos.

<!-- S52 -->
Cuando los datos se sustituían,
los errores seguían creciendo,
generación tras generación.
Cuando se acumulaban los datos,
los errores se estabilizaban.
Según sus cálculos,
el error ni siquiera podía llegar a duplicarse.

<!-- S53 -->
Nuestra pequeña simulación coincide.
Basta con que haya 10 valores nuevos
en cada 100,
y la curva sigue sin colapsar
después de 1000 generaciones.

<!-- S54 -->
Qué parte de los datos puede ser de IA sin riesgo
todavía se discute.
Algunos investigadores dicen que puede ser la mayoría,
si se filtran.
Un artículo teórico sostiene
que, en algunos contextos,
incluso un 1 % puede hacer daño.

<!-- S55 -->
Pero en una cosa coinciden.
Desecha los datos humanos originales
y los extremos desaparecen.

<!-- S56 -->
Y los extremos no son solo números.
Los autores del artículo de Nature señalan
que los sucesos raros suelen ser justo los que
importan a los grupos marginados.

<!-- S57 -->
El texto escrito por IA no va a desaparecer
por sí solo.
Si los textos de personas han de perdurar,
alguien tiene que conservarlos
y dejar constancia de dónde proceden.

<!-- S58 -->
Así que, si la IA puede aprender
de sus propias creaciones,
¿cómo nos aseguramos
de que no acabe olvidando
el mundo que la creó?

<!-- S59 -->
Así que aquí va una pregunta para ti.
¿Deberían los datos generados por IA
sustituir alguna vez a los creados por personas
en el entrenamiento?
Y si es así, ¿dónde pondrías el límite?
Cuéntamelo en los comentarios.
