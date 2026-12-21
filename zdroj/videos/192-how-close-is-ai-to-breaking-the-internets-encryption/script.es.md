<!-- S01 -->
En noviembre de 2026 corrió un rumor por internet.
Uno de los grandes laboratorios de IA, decía,
había roto RSA en secreto,
uno de los candados más antiguos
que internet todavía usa.

<!-- S02 -->
Elon Musk respondió:
«Esto se lo he oído a varias personas».
Un conocido informático escribió
que estaba «prácticamente seguro»
de que los laboratorios tenían guardados auténticos bombazos
para la criptografía.

<!-- S03 -->
Luego, el 2 de diciembre,
la Casa Blanca, la NSA y la CISA
emitieron un comunicado conjunto.
Empresas estadounidenses de IA, decía,
habían revelado descubrimientos
que afectan a parte de la criptografía
que se usa actualmente.

<!-- S04 -->
¿Qué criptografía?
No lo dijeron.

<!-- S05 -->
Entonces, ¿cuánto le falta a la IA
para romper el cifrado de internet?
Empecemos por la parte
que sí podemos medir.

<!-- S06 -->
En septiembre de 2026
cayó un récord público.
Un investigador que usaba Claude,
el modelo de IA de Anthropic,
en los ordenadores de Anthropic,
descompuso el número RSA más grande
que se ha descompuesto nunca públicamente.

<!-- S08 -->
Para entender qué significa ese récord,
hay que ver qué es realmente RSA.

<!-- S09 -->
Toma dos números primos
y multiplícalos entre sí.
Eso es fácil.
Un móvil lo hace con números enormes
en una fracción de segundo.

<!-- S10 -->
Ahora hazlo al revés.
Aquí tienes el producto.
Encuentra los dos primos.

<!-- S11 -->
Para 15, es 3 por 5.
Para un número de 617 cifras,
nadie conoce una forma rápida de hacerlo.

<!-- S11b -->
¿Por qué tienen que ser primos?
Un primo no se puede descomponer
en números más pequeños multiplicados entre sí.
Así que el producto de dos primos grandes
solo se puede descomponer de una manera:
en esos mismos dos primos.
No hay ningún factor pequeño que encontrar primero.

<!-- S11c -->
Y no puedes probarlos todos sin más.
La cantidad de primos de ese tamaño
es más o menos un 1 seguido de 305 ceros.
Son muchísimos más que los átomos
que hay en todo el universo.

<!-- S12 -->
Ese es todo el truco.
El número grande es público.
Los dos primos siguen siendo secretos.
Quien los conozca puede firmar en tu nombre
y leer lo que te han enviado.

<!-- S13 -->
Un número así, de 617 cifras,
se llama RSA-2048.
Las claves de este tamaño se siguen usando a diario,
por ejemplo, en muchos de los certificados
con los que los sitios web demuestran quiénes son.

<!-- S14 -->
Así que la forma más directa de romper RSA
es descomponer ese número público
otra vez en sus dos primos.
De eso van los récords.

<!-- S15 -->
La gente lleva intentándolo
casi cincuenta años.
Y hay una clasificación que se va actualizando:
una lista de números publicados como reto,
cada uno más grande que el anterior.

<!-- S16 -->
En febrero de 2020,
un equipo de seis investigadores
descompuso un número de 829 bits.
Hizo falta el equivalente
a un solo núcleo de procesador
funcionando durante 2700 años,
con el trabajo repartido entre muchas máquinas.

<!-- S17 -->
Luego, nada.
Durante seis años,
ese récord se mantuvo.

<!-- S18 -->
El 3 de septiembre de 2026,
cayó.
Eric Lu,
trabajando con un agente de IA llamado Devin,
descompuso un número de 862 bits.

<!-- S19 -->
Dieciséis días después,
volvió a caer.
Steve Weis, trabajando con Claude,
descompuso uno de 896 bits.

<!-- S20 -->
Seis años sin nada,
y luego dos récords en dieciséis días,
ambos con IA.

<!-- S21 -->
Si solo miras eso,
parece obvio hacia dónde va todo esto.

<!-- S22 -->
Pero fíjate en lo que hizo realmente la IA.

<!-- S23 -->
En ambos récords se usó el mismo método:
la criba general del cuerpo de números.
Es la mejor forma que se conoce
de descomponer un número grande,
y lo es desde los años noventa.

<!-- S24 -->
Ninguna de las dos IA encontró un método nuevo.
Lu escribió que no hubo
prácticamente ningún avance algorítmico.
Weis escribió que el trabajo no
mejoró de forma significativa el método en sí.

<!-- S25 -->
Lo que hizo la IA fue ingeniería.
Reescribió el software
para que funcionara en chips gráficos
en lugar de en procesadores normales.

<!-- S26 -->
Luego ejecutó el trabajo
en los ratos libres entre otras tareas,
en máquinas que, si no,
habrían estado paradas.

<!-- S27 -->
Weis usó hasta 2048 chips
durante unos diez días.
El cálculo de Lu habría costado
unos 400.000 dólares a precios de mercado.

<!-- S28 -->
Eso es un avance real.
En ambos casos, un investigador y una IA
adaptaron software especializado
a un hardware nuevo
y batieron un récord que llevaba seis años en pie.

<!-- S29 -->
Pero es el mismo método de siempre,
solo que más rápido.
Y lo de «más rápido» tiene un límite.

<!-- S30 -->
Cada bit de más
no supone siempre el mismo trabajo extra.
El trabajo crece mucho más rápido
que el número.

<!-- S31 -->
Pasar de 896 bits a 1024
hace la tarea unas 30 veces más difícil.
Lu calculó que descomponer
un número de 1024 bits hoy
costaría unos 30 millones de dólares.

<!-- S32 -->
Y pasar de 1024 a 2048,
el tamaño que de verdad protege la web,
la hace aproximadamente
mil millones de veces más difícil todavía.

<!-- S33 -->
Mil millones por 30 millones de dólares.
Eso son cientos de veces
toda la economía mundial.

<!-- S34 -->
Los dos investigadores lo dijeron claramente.
Sus récords no ponen en riesgo
las claves estándar actuales de 2048 bits.

<!-- S35 -->
Así que, según esta medida,
a la IA le falta muchísimo.

<!-- S36 -->
Pero hay dos pegas.

<!-- S37 -->
La primera son las claves antiguas.
Weis escribió que su cálculo demuestra
que romper claves de 1024 bits ya está al alcance
de muchas organizaciones
con tantos chips gráficos
como un centro de datos.

<!-- S38 -->
Esas claves se retiraron hace años.
Pero que se retiraran no significa que hayan desaparecido.
Algunos dispositivos y sistemas antiguos
todavía las usan,
y no siempre se pueden actualizar.

<!-- S38b -->
Si tú también usas todavía una clave de 1024 bits,
por ejemplo, una vieja clave SSH para iniciar sesión,
ahora es un buen momento para cambiarla.

<!-- S39 -->
En noviembre de 2026,
Google DeepMind informó
de que unos agentes de IA habían encontrado nuevas formas
de atacar precisamente esas claves.

<!-- S40 -->
Uno de los ataques apuntaba a cómo firma RSA,
sin llegar a descomponer el número.
Sobre el papel, hacía que falsificar una firma
fuera unas 1600 veces más barato,
en un caso concreto.
Al ejecutarlo de verdad, en una prueba conocida,
redujo el trabajo
unas tres veces y media.

<!-- S41 -->
El otro sí iba contra los números.
Si ya estás descomponiendo
muchas claves de este tamaño,
hacerlo con otra más costaría
unas 30 veces menos.
De nuevo, solo sobre el papel.

<!-- S42 -->
Ninguno afecta a las claves de 2048 bits.
Pero fíjate en lo que ha cambiado.
Esta vez, la IA no se limitó
a hacer funcionar más rápido un método antiguo.
Dio con un método matemático mejor.
Al menos sobre el papel.

<!-- S43 -->
Y esa es la segunda pega.

<!-- S44 -->
Todo lo que hemos medido hasta ahora
supone que el método sigue siendo el mismo.
Solo mejora el hardware.

<!-- S45 -->
Nadie ha demostrado nunca
que descomponer números grandes sea difícil.
Solo sabemos que nadie
ha encontrado todavía una forma rápida.

<!-- S46 -->
Y ya nos hemos llevado sorpresas antes.

<!-- S47 -->
En 1977, los tres inventores de RSA
plantearon un desafío en Scientific American:
un mensaje cifrado con un número
de 129 cifras.

<!-- S48 -->
Uno de ellos, Ron Rivest,
calculó que descomponer
un número de más o menos ese tamaño llevaría
40.000 billones de años.

<!-- S49 -->
Diecisiete años después,
se consiguió.

<!-- S50 -->
En 1994,
unos 600 voluntarios trabajaron juntos.
El cálculo en sí llevó ocho meses.
El mensaje oculto decía:
«Las palabras mágicas son squeamish ossifrage».

<!-- S51 -->
Los ordenadores se habían vuelto más rápidos, sí.
Pero, sobre todo, había cambiado el método.
La estimación no falló por unos pocos bits.
Falló
porque a alguien se le ocurrió una idea mejor.

<!-- S52 -->
Así que «cuánto falta»
no se puede medir realmente en bits.
Un método mejor
no está ni un bit más cerca ni un bit más lejos.
O existe,
o no existe.

<!-- S53 -->
Y aquí es donde vuelve el rumor.

<!-- S54 -->
El científico que dijo
«prácticamente seguro»
añadió después que lo que tenía claro
se quedaba muy lejos de una forma rápida
de factorizar números grandes.
Un rumor, escribió,
es un rumor es un rumor.

<!-- S55 -->
Pero el 5 de diciembre,
Anthropic y OpenAI
emitieron un comunicado conjunto.

<!-- S56 -->
Investigadores de ambas empresas,
trabajando por separado,
habían encontrado debilidades
«en parte de la criptografía
que protege internet»
mientras probaban modelos
que todavía no son públicos.

<!-- S56b -->
Se las habían comunicado
al Gobierno de Estados Unidos.
Esos eran los descubrimientos
detrás del comunicado del 2 de diciembre.

<!-- S57 -->
Las debilidades, escribieron,
«están en las matemáticas subyacentes
y siempre han existido».

<!-- S58 -->
Dijeron que los hallazgos
no son una amenaza inmediata para el público
y que no afectan
a los nuevos estándares poscuánticos,
que «se basan en principios matemáticos distintos
que no comparten esas debilidades».

<!-- S58b -->
No dijeron
qué criptografía está afectada.
Y no van a publicar cómo lo hicieron.

<!-- S59 -->
Sí dijeron una cosa más.
Ambas empresas van a pasar antes de lo previsto
sus propios sistemas
a la criptografía poscuántica,
diseñada para resistir a los futuros ordenadores cuánticos:
no dentro de varios años,
sino en la primera mitad de 2027.

<!-- S59b -->
¿Y qué pintan aquí los ordenadores cuánticos?
En 1994, un matemático llamado Peter Shor
encontró una forma rápida de descomponer números grandes.
Pero ese método necesita un ordenador cuántico grande,
y nadie ha construido todavía uno lo bastante grande.

<!-- S59c -->
Criptografía poscuántica significa candados nuevos,
basados en otras matemáticas,
que ningún método conocido puede forzar rápido,
en ningún tipo de ordenador.

<!-- S60 -->
Nada de eso dice que RSA esté roto.
Solo nos dice lo que las dos empresas
están haciendo con sus propios sistemas.

<!-- S63 -->
Entonces, ¿cuánto le falta a la IA
para romper el cifrado de internet?

<!-- S64 -->
Por fuerza bruta,
está a una distancia insalvable.
Con una idea nueva,
nadie fuera de los laboratorios lo sabe.

<!-- S65 -->
Así que la verdadera pregunta no es
lo difícil que es forzar el candado hoy.
Es lo rápido que podemos cambiar los candados
en cuanto a alguien se le ocurra la idea.

<!-- S66 -->
Así que aquí va una pregunta para ti.
Si un laboratorio encontrara una forma
de romper el cifrado que usa todo el mundo,
¿debería publicar el método
o mantenerlo en secreto?
Cuéntamelo en los comentarios.
