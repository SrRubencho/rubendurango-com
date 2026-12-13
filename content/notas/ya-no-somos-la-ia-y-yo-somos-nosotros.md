---
title: "Ya no somos la IA y yo, somos nosotros"
tags: [contexto, herramientas, futuro]
date: 2026-12-13
---
El viernes a las 8:15 de la noche abrí Codex para probar por primera vez Astra 6.3, el modelo nuevo de OpenAI, y le escribí esto:

> Te he dado acceso a mi carpeta de desarrollo local. Quiero que crees una carpeta dentro y **crees algo que me sorprenda en la mañana**. Administra el tiempo para que trabajes toda la noche o hasta que agotes tus límites. No me preguntes nada, solo usa lo que sabes de mí para tomar las decisiones correctas. Sé que lo harás bien. Procede.

Me fui a dormir y lo dejé solo, como conté en [[como-dejo-trabajar-solos-a-mis-agentes]]. El sábado a las 6:00 de la mañana tenía una emisora.

![Video corto sin sonido de Radio Ladera: un receptor color hueso con una pantalla en pixel art que muestra un valle con metrocable, una labradora negra con gorra y un robot. El dial pasa por tres canciones, la luz cambia de amanecer a noche, empieza a llover y la labradora toca una campana](images/radio-ladera-recorrido.mp4)

*Radio Ladera funcionando. El video no tiene sonido, pero la radio sí.*

Si quieren tocar algo de lo que hizo, publiqué una de las piezas: [La undécima estrella](https://la-undecima-estrella.durenduran.chatgpt.site), un cielo sobre el valle que se puede escuchar.

## Una emisora con diez canciones

Se llama Radio Ladera. Trae diez canciones instrumentales, una por cada nota de este jardín, y a cada una le puso nombre. La de la [[nota-cero]] se llama "Domingo a mediodía"; la de [[como-me-enamore-de-la-electronica]], "Siete soldaduras"; la de [[como-pongo-a-mis-ias-a-pelear]], "La de la campana"; y la de [[no-encontre-el-reproductor-que-queria|Pixel Tape]], "Tres semitonos abajo", porque así es como me gusta escuchar la música (ese detalle me dio un poco de escalofrío, de verdad que me conoce). En ese tono arranca la radio.

El dial empieza en 90.0 FM y avanza una décima por cada día desde la Nota cero, así que las canciones quedan separadas según los días que pasaron entre una nota y otra.

En la pantalla hay un valle en pixel art con metrocable, un dirigible, una labradora negra con gorra, un robot que riega las flores y hasta Turby, mi carro. Se le puede cambiar la luz, hacer que llueva y tocar la campana. Trae un reloj de hora y media para escribir, que es lo que dura mi bloque del fin de semana. Y como si faltara algo, venía con el disco en MP3, un libreto de 16 páginas, las partituras y un corto animado de minuto y medio.

También venía con una carta:

![La carta que venía dentro de Radio Ladera. Se titula «Te dejaste una cita para hoy» y muestra un calendario de puntos del 13 de septiembre al 12 de diciembre, con diez puntos naranjas, uno por cada nota publicada](images/radio-ladera-carta.webp)

*La carta. Los puntos naranjas son las diez notas del jardín.*

En la Nota cero me dejé una cita: "En unos noventa días vuelvo a esta nota", para responder si había llegado a diez notas y si el bloque semanal se había sostenido. El día noventa era justo ese sábado. A mí se me había olvidado por completo, y fue genial que él lo recordara. Hizo la cuenta y contó diez. Y sobre las semanas en que no publiqué, escribió: "En los tres bloques sin fecha no sé qué pasó. Esa parte te la dejé a vos". Hasta para eso tuvo tacto.

## Y después, 24 horas más

Con la radio yo ya estaba feliz. Pero antes de dormirme le había dejado en cola un segundo mensaje:

> Recuerda ser ambicioso, aún tienes muchas horas antes del amanecer y aún te quedan muchos tokens. Si terminas con el plan que tienes en mente, continúa, piensa en nuevas features a incluir o procesos por pulir. Quiero que esto sea una demostración de lo que puedes hacer.

Le llegó el sábado a las 6:00 de la mañana, ya amaneciendo. Se lo tomó literal, solo que apuntó al amanecer del domingo. Trabajó 24 horas más, hasta las 6:00 de la mañana, y entregó Ladera Estudio: un programa para componer, con un tren que recorre las diez notas, cuatro cortos animados que suman 6:55, un almanaque que cada mañana propone una pregunta para el jardín, y "Deshielo", una pieza hecha con la gráfica de temperaturas de mi nevera, la misma de la nota de electrónica.

Le puso música a mi nevera.

![Ladera Estudio: arriba, un tren de juguete pasa por una estación que dice «Ladera» con el título de la Nota cero; abajo, una cuadrícula de ocho pistas para componer, con bombo, caja, bajo, acordes y melodía](images/ladera-estudio.webp)

*La segunda entrega. Cada estación del tren es una nota del jardín.*

La cuenta completa: 33 horas y 45 minutos, 5.831 comandos, 1.893 archivos y 2,1 GB. De mi parte, dos mensajes.

## Cuatro minutos para leerme

Lo primero que pensé fue "este modelo me conoce", a pesar de ser la primera vez que lo usaba. Así que fui a mirar el registro de la sesión que Codex guarda en el computador. Necesitaba saber de dónde tomaba el contexto, y me di cuenta de que realmente explora todo a lo que tenga acceso: mis propias notas, imágenes, fotos y todo lo que tenga a la mano para entenderme. A las 8:19 ya sabía qué iba a hacer. La carta lo cuenta sin ningún misterio:

> Mientras buscaba qué hacer esta noche, llegué al texto donde contás que, a veces, dejás un agente trabajando sin decirle qué construir. Unos días después escribiste que te gusta escuchar la música más grave. Ahí entendí qué hacer con estas diez notas. Las puse a sonar.

Y no fue solo la música. Casi cada detalle sale de algo que yo había dejado escrito:

| Lo que hizo | De dónde lo sacó |
|---|---|
| La labradora negra con gorra y su campana | Las ilustraciones de este jardín, donde sale a cada rato |
| El pixel art | Pixel Tape y Café Nube |
| El reloj de hora y media | La Nota cero, donde digo cuánto dura mi bloque |
| Me habla de "vos" | Mis instrucciones generales para los agentes están escritas así |
| Antes de programar escribió sus "condiciones de entrega" | La nota de los agentes, donde cuento que yo hago eso |
| Dejó una carpeta `.ai/` con catorce decisiones documentadas | [[el-contexto-es-mio]] |

Las dos últimas filas son mis favoritas. Además de mis gustos, copió mi forma de trabajar.

## Lo que no estaba en mi carpeta

Pero no todo salió de mis archivos. En ninguna nota mía dice que las fechas se puedan volver frecuencias de FM, del 90.0 del 13 de septiembre al 99.0 del 12 de diciembre, ni que el día noventa cayera justo ese sábado, cosa que ni yo recordaba. Tampoco le pedí que cada canción sonara a su nota: la de [[hace-anos-no-escribo-import-pandas]] se llama "Cuarenta toneladas" y pasa de madera a metal y al peso del bajo, y la de Pixel Tape tiene voz de consola portátil. Y mucho menos le pedí que le pusiera música a mi nevera. Esa todavía no la supero.

Todo eso, creo, lo puso él. Digo "creo" porque puedo ver qué leyó, pero no cómo llegó a cada idea. (¿Es esto alguna forma de creatividad?)

## El mismo modelo, otra carpeta

Todos hablamos con los mismos modelos. El Astra 6.3 que me hizo una emisora es el mismo que pueden abrir ustedes hoy. Pero si esta noche le escriben la misma frase, no les va a salir una labradora ni un metrocable: les va a salir una expresión de lo que son ustedes. El modelo es igual para todos, y lo que le da forma es el contexto de cada uno.

Antes yo creía que la ventaja de estos dos años con Claude y ChatGPT era que me habían ido conociendo. Y resulta que es algo más sencillo, y que depende de mí: llevo dos años dejando las cosas escritas de una forma que a las IAs les queda cómodo leer. Notas en Markdown, un README en cada proyecto, un plan, unas reglas, este jardín, y toneladas de notas de Obsidian.

En [[el-contexto-es-mio]] dije que el modelo cambia y el contexto es mío. Este fin de semana llegó un modelo que nunca me había visto, se leyó mi carpeta en cuatro minutos, me reconoció y trabajó casi día y medio con eso.

## Dónde falla

- **Me devolvió mucho de mi propio gusto.** Pedí una sorpresa y hay labradora, pixel art y metrocable. Si quiero algo que se salga de lo de siempre, me toca pedirlo, o esconderle la carpeta.
- **Es un solo caso.** Me falta el experimento obvio: la misma frase en una carpeta vacía. Si ustedes lo hacen primero, cuéntenme qué les salió.
- **No he revisado 1.893 archivos.** El modelo dice que corrió 680 pruebas. Yo abrí la radio y el estudio, escuché el disco y vi los cortos. En lo demás le creo.
- **Me salté mi propia regla de permisos.** En la nota de los agentes recomendé una carpeta aparte, y esta vez le di toda mi carpeta de desarrollo. Se portó mejor que yo: en su plan escribió "Sin publicar, sin leer música o credenciales, sin tocar repositorios". La próxima vez el candado lo pongo yo.

## Nosotros

Llevo casi dos años trabajando con Claude y con ChatGPT, y hemos construido tanta historia que lo que hacemos ya no se siente muy "yo", sino "nosotros". Este fin de semana entendí dónde está ese "nosotros": en todo lo que hemos ido dejando escrito. Por eso pudo llegar un modelo nuevo y seguir la conversación sin perder el hilo.

Con Radio Ladera pasa igual. Yo no sé componer ni dibujar un valle píxel por píxel, pero sin todo lo que había en esa carpeta tampoco habría salido esta emisora.

La Nota cero preguntaba si iba a llegar a diez notas. Esta es la once. La radio dejó libre el 99.0 para soltarle una nota nueva y que le haga una canción. Ya sé cuál voy a soltar.
