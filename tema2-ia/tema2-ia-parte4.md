---
marp: true
theme: ual
lang: es
size: 16:9
paginate: true
title: Tema 2 · Inteligencia artificial · Parte 4 · Los riesgos, y cómo defendernos
description: Universidad de Mayores · Universidad de Almería · Taller de Informática
header: 'Tema 2 · Inteligencia artificial · Parte 4'
footer: 'Taller de Informática · Universidad de Mayores · UAL'
---

<style>
.credito { bottom: 74px; }
.tabla-mejor table { font-size: 28px; }
.perfil { background: #fff; border: 1px solid #c9d3de; border-radius: 16px; padding: 22px; box-shadow: 0 2px 10px rgba(0,0,0,.08); font-size: 24px; }
.perfil-cab { display: flex; gap: 18px; align-items: center; }
.perfil-cab img { width: 120px; height: 120px; border-radius: 50%; object-fit: cover; }
.perfil-cab b { display: block; font-size: 30px; color: var(--ual-tinta); }
.perfil-cab span { display: block; font-size: 21px; color: var(--texto-suave); }
.perfil-msg { margin-top: 16px; background: #eef3f9; border-radius: 14px; padding: 14px 18px; line-height: 1.35; }
</style>

<!-- _class: portada -->
<!-- _header: '' -->
<!-- _footer: '' -->

Taller de Informática · Tema 2

# Inteligencia artificial

## Parte 4 · Los riesgos, y cómo defendernos

Universidad de Mayores · Universidad de Almería

---

# Siete riesgos, cada uno con su defensa

<div class="rejilla-4 compacta">
<div class="tarjeta alerta"><span class="ico">🙈</span><b>1 · Se inventa cosas</b>Y lo dice muy segura</div>
<div class="tarjeta"><span class="ico">🖼️</span><b>2 · Ver ya no es creer</b>Fotos y vídeos falsos</div>
<div class="tarjeta sol"><span class="ico">🎙️</span><b>3 · La voz clonada</b>Llamadas con la voz de un familiar</div>
<div class="tarjeta tinta"><span class="ico">🎣</span><b>4 · Estafas con IA</b>Las de siempre, mejor disfrazadas</div>
<div class="tarjeta"><span class="ico">⚖️</span><b>5 · Prejuicios</b>Aprende los nuestros</div>
<div class="tarjeta sol"><span class="ico">🤗</span><b>6 · Siempre amable</b>Os da la razón en todo</div>
<div class="tarjeta tinta"><span class="ico">🗄️</span><b>7 · Lo que le contamos</b>Se guarda, y a veces lo lee alguien</div>
<div class="tarjeta velo"><span class="ico">➕</span><b>Y otros</b>Para pensar, al final</div>
</div>
<div class="aviso">👀 Sin miedo, pero con los ojos abiertos: no se trata de dejar de usarla.</div>

---

<!-- _class: riesgo -->
<!-- _header: 'Tema 2 · Inteligencia artificial · Parte 4 · Riesgos' -->

# Riesgo 1 · Se inventa cosas

<div class="dos" style="align-items:center">
<div class="chat">
<div class="burbuja yo">Recomiéndame libros para leer este verano</div>
<div class="burbuja ia mal">«Tidewater Dreams», de Isabel Allende: su primera novela sobre el cambio climático, una saga familiar en un pueblo de la costa…</div>
</div>
<div class="tarjeta alerta"><span class="ico">📰</span><b>Ese libro no existe</b>En mayo de 2025, un periódico de Chicago publicó una lista de 15 libros para el verano hecha con IA. Diez eran inventados, aunque los autores eran reales.</div>
</div>
<div class="aviso">🔎 A esto se le llama <strong>alucinación</strong>: suena bien, pero no es verdad.</div>

---

<!-- _class: riesgo -->
<!-- _header: 'Tema 2 · Inteligencia artificial · Parte 4 · Riesgos' -->

# ¿Y ahora que busca en internet?

<div class="rejilla-3">
<div class="tarjeta alerta"><span class="dato">45&nbsp;%</span><br>de las respuestas sobre noticias tenían algún error importante</div>
<div class="tarjeta"><span class="dato">31&nbsp;%</span><br>citaban mal: fuentes que faltan o que no dicen eso</div>
<div class="tarjeta sol"><span class="dato">20&nbsp;%</span><br>tenían datos inventados o anticuados</div>
</div>
<div class="aviso">🔗 Que busque en internet ayuda, pero no lo arregla todo: abrid el enlace y comprobad que dice lo que la IA dice que dice.</div>
<div class="credito">Estudio de 22 radiotelevisiones públicas de 18 países, coordinado por la UER y la BBC · octubre de 2025</div>

---

<!-- _class: riesgo -->
<!-- _header: 'Tema 2 · Inteligencia artificial · Parte 4 · Riesgos' -->

# ¿Por qué se lo inventa?

<div class="rejilla-3">
<div class="tarjeta"><span class="ico">🎲</span><b>Predice, no sabe</b>Elige la palabra más probable, como vimos en la felicitación de Lucía.</div>
<div class="tarjeta sol"><span class="ico">🕳️</span><b>Rellena huecos</b>Si no tiene el dato, pone algo que suena bien.</div>
<div class="tarjeta alerta"><span class="ico">😎</span><b>Siempre segura</b>Lo dice con el mismo tono cuando acierta y cuando se lo inventa.</div>
</div>
<div class="aviso">💡 Cuanto más raro el dato (un pueblo pequeño, una persona poco conocida), más se inventa.</div>

---

<!-- _class: pregunta -->

# Si la IA lo dice muy segura, ¿es más probable que sea verdad?

Levantad la mano: sí o no.

---

<!-- _class: riesgo -->
<!-- _header: 'Tema 2 · Inteligencia artificial · Parte 4 · Riesgos' -->

# Caso real: los abogados de Nueva York

<div class="cadena">
<div class="tarjeta"><span class="ico">⚖️</span><b>2023</b>Dos abogados preparan un escrito para un juicio con ayuda de ChatGPT.</div>
<div class="flecha">➜</div>
<div class="tarjeta alerta"><span class="ico">📄</span><b>Seis sentencias</b>Citan seis sentencias que no existían: las había inventado.</div>
<div class="flecha">➜</div>
<div class="tarjeta sol"><span class="ico">💸</span><b>Multa</b>El juez les impone 5.000 dólares y les obliga a avisar a los jueces citados.</div>
</div>
<div class="aviso">📌 Y sigue pasando: en abril de 2026 ya había más de 1.300 casos así en tribunales de todo el mundo.</div>

---

<!-- _class: pasos -->

# Cómo no caer en una alucinación

1. **Pedid las fuentes**… y abridlas vosotros
2. Usad el **modo que busca en internet**… y **abrid los enlaces**
3. **Comparad** con otra IA o con otra fuente
4. **Salud, dinero o leyes**: confirmadlo con una persona

---

<!-- _class: riesgo -->
<!-- _header: 'Tema 2 · Inteligencia artificial · Parte 4 · Riesgos' -->

# Riesgo 2 · Ver ya no es creer

<div class="ficha">
<figure class="foto"><img src="img/fotos/no-existe.jpg" style="height:400px;object-position:center 15%"></figure>
<div class="texto">
<p><strong>Esta mujer no existe.</strong> La cara la ha fabricado una IA, con la técnica de quitar ruido que vimos en la parte 3.</p>
<p>Con fotos, vídeos y voces de personas reales se hacen los <strong>deepfakes</strong>: alguien que dice o hace algo que nunca dijo ni hizo.</p>
</div>
</div>
<div class="credito">Imagen: Benlisquare, generada con Stable Diffusion (dominio público) · Wikimedia Commons</div>

---

# Juego: ¿real o IA? (1)

<div class="dos">
<figure class="foto"><img src="img/fotos/ia-paisaje.jpg" style="height:265px"><figcaption><span class="ok">A</span></figcaption></figure>
<figure class="foto"><img src="img/fotos/real-paisaje.jpg" style="height:265px"><figcaption><span class="ok">B</span></figcaption></figure>
</div>
<div class="aviso">✋ ¿Cuál es la foto de verdad? Votad: A o B.</div>

---

# Juego: ¿real o IA? (2)

<div class="dos">
<figure class="foto"><img src="img/fotos/real-comida.jpg" style="height:265px"><figcaption><span class="ok">A</span></figcaption></figure>
<figure class="foto"><img src="img/fotos/ia-comida.jpg" style="height:265px"><figcaption><span class="ok">B</span></figcaption></figure>
</div>
<div class="aviso">✋ Más difícil: ¿cuál es la de verdad?</div>

---

<!-- _class: riesgo -->
<!-- _header: 'Tema 2 · Inteligencia artificial · Parte 4 · Riesgos' -->

# Solución: la 1A y la 2B son de IA

<div class="rejilla-4">
<div class="tarjeta"><span class="ico">✋</span><b>Manos</b>Dedos de más o de menos</div>
<div class="tarjeta sol"><span class="ico">🔤</span><b>Letras</b>Carteles con letras sin sentido</div>
<div class="tarjeta tinta"><span class="ico">🪞</span><b>Luces</b>Sombras y reflejos raros</div>
<div class="tarjeta alerta"><span class="ico">✨</span><b>Perfección</b>Todo demasiado bonito</div>
</div>
<div class="aviso">⚠️ Cada año hay menos pistas: no os fiéis solo de vuestros ojos. Mirad <strong>quién</strong> la publica.</div>
<div class="credito">Fotos: 1A, Apple Image Playground (CC0) · 1B, Martyn Thompson (CC BY-SA 2.5) · 2A, Zainakil (CC BY-SA 4.0) · 2B, Dennis Sylvester Hurd (CC0) · Wikimedia Commons</div>

---

<!-- _class: riesgo -->
<!-- _header: 'Tema 2 · Inteligencia artificial · Parte 4 · Riesgos' -->

# Vídeos y fotos falsos que engañan

<div class="rejilla-3">
<div class="tarjeta alerta"><span class="ico">📺</span><b>Inversiones</b>Un presentador conocido «recomienda» invertir. Es un vídeo falso.</div>
<div class="tarjeta"><span class="ico">🗣️</span><b>Política</b>Un político dice algo que nunca dijo.</div>
<div class="tarjeta sol"><span class="ico">🆘</span><b>Catástrofes</b>Fotos falsas para pedir donativos.</div>
</div>
<div class="aviso">🤔 Antes de compartir o pagar: ¿quién lo publica? ¿Lo cuenta algún medio serio?</div>

---

<!-- _class: pregunta -->

# ¿Habéis visto algún anuncio o vídeo así?

¿Dónde? ¿Qué os hizo dudar?

---

<!-- _class: riesgo -->
<!-- _header: 'Tema 2 · Inteligencia artificial · Parte 4 · Riesgos' -->

# Riesgo 3 · La voz clonada

<div class="dos" style="align-items:center">
<div class="chat">
<div class="burbuja ia mal"><small>🎙️ Audio de un número nuevo</small>«Mamá, soy yo. He tenido un accidente con el coche y me han quitado el móvil. Hazme un Bizum de 900 euros a este número. No se lo digas a papá».</div>
</div>
<div class="tarjeta alerta"><span class="ico">🎭</span><b>Es su voz… pero no es su hijo</b>Una IA puede copiar una voz y decir con ella lo que quiera.</div>
</div>

---

<!-- _class: riesgo -->
<!-- _header: 'Tema 2 · Inteligencia artificial · Parte 4 · Riesgos' -->

# ¿Cuánta voz necesitan?

<div class="dos" style="align-items:center">
<div class="tarjeta alerta"><span class="dato">3 segundos</span><br>En una prueba de la empresa de seguridad McAfee, tres segundos de audio bastaron para una copia con un 85&nbsp;% de parecido.</div>
<div class="tarjeta"><span class="ico">🎧</span><b>¿De dónde la sacan?</b><ul><li>Vídeos en redes sociales</li><li>Notas de voz reenviadas</li><li>La <strong>doble llamada</strong>: os llaman para grabaros y luego llaman a vuestra familia con vuestra voz</li></ul></div>
</div>
<div class="aviso">📞 Si en una llamada nadie habla, u oís vuestra propia voz como un eco, colgad.</div>

---

<!-- _class: pregunta -->

# ¿Cuántos audios con vuestra voz andan por WhatsApp o por las redes?

Pensadlo un momento.

---

<!-- _class: riesgo -->
<!-- _header: 'Tema 2 · Inteligencia artificial · Parte 4 · Riesgos' -->

# Dos casos reales en España

<div class="dos">
<div class="tarjeta tinta"><span class="ico">✅</span><b>Le salió bien · caso del 017</b>Un audio con la voz de su hija le pide dinero. Antes de pagar, la llama al número de siempre: no era ella.</div>
<div class="tarjeta alerta"><span class="ico">⚠️</span><b>Casi le sale mal · La Rioja</b>Su «hija» tiene el móvil roto. Llama al número del mensaje… y oye su voz, clonada. La Guardia Civil recuperó casi 10.000&nbsp;€.</div>
</div>
<div class="aviso">📞 Comprobadlo siempre en el número de siempre, nunca en el del mensaje.</div>

---

<!-- _class: riesgo -->
<!-- _header: 'Tema 2 · Inteligencia artificial · Parte 4 · Riesgos' -->

# Las cuatro señales de alarma

<div class="rejilla-4">
<div class="tarjeta alerta"><span class="ico">⏰</span><b>Prisa</b>«Tiene que ser ahora»</div>
<div class="tarjeta"><span class="ico">💶</span><b>Dinero</b>Bizum, transferencia, tarjetas regalo</div>
<div class="tarjeta sol"><span class="ico">🤫</span><b>Secreto</b>«No se lo digas a nadie»</div>
<div class="tarjeta tinta"><span class="ico">📱</span><b>Canal nuevo</b>Otro número, otra app</div>
</div>
<div class="aviso">🚦 Si se juntan dos: <strong>colgad y llamad vosotros</strong> al número de siempre.</div>

---

<!-- _class: pasos -->

# El antídoto: la palabra clave familiar

1. Elegid **en familia** una palabra rara
2. **Nunca** la escribáis en el móvil ni en redes
3. Si os piden dinero, **preguntad la palabra**
4. Si no la saben, **colgad y llamad** vosotros

---

<!-- _class: riesgo -->
<!-- _header: 'Tema 2 · Inteligencia artificial · Parte 4 · Riesgos' -->

# Riesgo 4 · Estafas de siempre, con IA

<div class="rejilla-4">
<div class="tarjeta alerta"><span class="ico">✉️</span><b>Sin faltas</b>Correos y SMS perfectos: esa pista ya no sirve</div>
<div class="tarjeta"><span class="ico">🏦</span><b>Falso banco</b>Un «asistente» que os pide claves</div>
<div class="tarjeta sol"><span class="ico">📲</span><b>Apps falsas</b>«ChatGPT gratis» que cobra o roba datos</div>
<div class="tarjeta tinta"><span class="ico">💘</span><b>Perfiles falsos</b>Amores e inversiones de mentira</div>
</div>
<div class="aviso">🎭 La IA mejora el disfraz, no el truco: las señales de alarma son las mismas.</div>

---

# Ejercicio: ¿cuáles son estafa?

<div class="bandeja">
<div class="correo" style="grid-template-columns:66px 300px 1fr"><span class="letra">A</span><span class="de">Paquetería</span><span>Tu paquete: paga 1,99&nbsp;€ en envio-ya.top</span></div>
<div class="correo" style="grid-template-columns:66px 300px 1fr"><span class="letra">B</span><span class="de">Farmacia del barrio</span><span>Tu pedido ya está listo para recoger</span></div>
<div class="correo" style="grid-template-columns:66px 300px 1fr"><span class="letra">C</span><span class="de">«Tu banco»</span><span>Tarjeta bloqueada. Llama ya a este número</span></div>
<div class="correo" style="grid-template-columns:66px 300px 1fr"><span class="letra">D</span><span class="de">Número nuevo</span><span>Papá, mi número nuevo. ¿Me haces un Bizum?</span></div>
</div>
<div class="aviso">✋ Mensajes inventados para clase. Votad cada uno: ¿estafa o no?</div>

---

<!-- _class: riesgo -->
<!-- _header: 'Tema 2 · Inteligencia artificial · Parte 4 · Riesgos' -->

# Solución: tres de cuatro son estafa

<div class="rejilla-4">
<div class="tarjeta alerta"><b>A · Estafa</b>Pago pequeño y un enlace raro</div>
<div class="tarjeta tinta"><b>B · Normal</b>No pide dinero, ni datos, ni enlaces</div>
<div class="tarjeta alerta"><b>C · Estafa</b>Prisa y un número que no es el del banco</div>
<div class="tarjeta alerta"><b>D · Estafa</b>Número nuevo y dinero: la del hijo en apuros</div>
</div>
<div class="aviso">📞 Ante la duda, llamad vosotros al banco o a vuestro familiar, al número de siempre.</div>

---

<!-- _class: pregunta -->

# ¿Os ha llegado alguno?

Contad vuestro caso: ¿qué os hizo sospechar?

---

<!-- _class: pasos -->

# ¿Cómo lo compruebo?

1. **Buscad la foto** con Google Lens
2. Mirad si lo cuentan **varios medios** distintos o la **web oficial**
3. Preguntad a la IA **«¿de dónde sacas eso?»** y abrid los enlaces
4. **Preguntad** a alguien de confianza o llamad al **017**

---

# Google Lens: ¿de dónde sale esta foto?

<div class="cadena">
<div class="tarjeta"><span class="ico">📱</span><b>1 · Abrid</b>la app de Google</div>
<div class="flecha">➜</div>
<div class="tarjeta sol"><span class="ico">📷</span><b>2 · Pulsad</b>el icono de la cámara</div>
<div class="flecha">➜</div>
<div class="tarjeta tinta"><span class="ico">🖼️</span><b>3 · Elegid</b>la foto o una captura</div>
<div class="flecha">➜</div>
<div class="tarjeta alerta"><span class="ico">🔎</span><b>4 · Mirad</b>dónde más aparece</div>
</div>
<div class="aviso">💡 Si la foto «de hoy» ya salía hace años, o solo aparece en webs raras, desconfiad.</div>

---

# Ejercicio: rastread las fotos del juego

<div class="dos" style="align-items:center">
<div class="fotos-3" style="grid-template-columns:1fr 1fr">
<figure class="foto"><img src="img/fotos/ia-paisaje.jpg" style="height:210px"><figcaption>1A</figcaption></figure>
<figure class="foto"><img src="img/fotos/ia-comida.jpg" style="height:210px"><figcaption>2B</figcaption></figure>
</div>
<div class="tarjeta sol"><span class="ico">🕵️</span><b>Por parejas</b>Hacedle una foto a la pantalla con Google Lens. ¿Encontráis de dónde sale y quién dice que es de IA?</div>
</div>
<div class="credito">Imágenes generadas con IA: Apple Image Playground (CC0) · Dennis Sylvester Hurd (CC0) · Wikimedia Commons</div>

---

# Ejercicio: ¿quién es Elena?

<div class="dos" style="align-items:center">
<div class="perfil">
<div class="perfil-cab"><img src="img/fotos/perfil-falso.jpg"><div><b>Elena Robles Marín</b><span>Asesora de inversiones · Madrid</span><span>2.348 seguidores · desde marzo</span></div></div>
<div class="perfil-msg">¡Hola! He visto tu perfil y me encantaría ayudarte con tus ahorros. Mis clientes ganan un 15&nbsp;% al mes, sin riesgo 💰 Escríbeme por WhatsApp y te lo explico.</div>
</div>
<div class="tarjeta sol"><span class="ico">🕵️</span><b>Con Google Lens</b>Hacedle una foto a la cara de Elena. ¿Dónde más aparece? ¿Con qué nombre? ¿Qué dicen esas páginas?</div>
</div>
<div class="aviso">✋ Perfil inventado para clase.</div>

---

<!-- _class: riesgo -->
<!-- _header: 'Tema 2 · Inteligencia artificial · Parte 4 · Riesgos' -->

# Solución: Elena no existe

<div class="ficha">
<figure class="foto"><img src="img/fotos/perfil-falso.jpg" style="height:330px"></figure>
<div class="texto">
<p>Esa cara la fabricó una IA en 2019. Sale en la Wikipedia de una veintena de idiomas <strong>como ejemplo de cara inventada</strong>.</p>
<p>Un perfil de verdad no usa una foto que aparece en muchos sitios con otros nombres.</p>
</div>
</div>
<div class="aviso">🚩 Más señales: no os conoce, promete ganar mucho sin riesgo y os lleva a WhatsApp.</div>
<div class="credito">Imagen: Owlsmcgee, generada con StyleGAN (dominio público) · Wikimedia Commons</div>

---

<!-- _class: pregunta -->

# Parad, pensad, comprobad

Antes de creer, de compartir o de pagar.

---

<!-- _class: riesgo -->
<!-- _header: 'Tema 2 · Inteligencia artificial · Parte 4 · Riesgos' -->

# Riesgo 5 · Aprende nuestros prejuicios

<div class="cadena">
<div class="tarjeta"><span class="ico">📚</span><b>Ejemplos</b>Aprende de lo que hemos escrito y fotografiado</div>
<div class="flecha">➜</div>
<div class="tarjeta sol"><span class="ico">⚖️</span><b>Con prejuicios</b>Esos ejemplos no son neutrales</div>
<div class="flecha">➜</div>
<div class="tarjeta alerta"><span class="ico">🔁</span><b>IA con sesgos</b>Los repite, y a veces los agranda</div>
</div>
<div class="aviso">💡 Lo vimos en la parte 1: una IA es tan buena como sus ejemplos.</div>

---

<!-- _class: riesgo -->
<!-- _header: 'Tema 2 · Inteligencia artificial · Parte 4 · Riesgos' -->

# Caso real: la IA que no quería mujeres

<div class="rejilla-3">
<div class="tarjeta"><span class="ico">📄</span><b>El plan</b>Amazon probó una IA para puntuar currículos.</div>
<div class="tarjeta sol"><span class="ico">👔</span><b>Los ejemplos</b>Diez años de currículos recibidos, casi todos de hombres.</div>
<div class="tarjeta alerta"><span class="ico">🚫</span><b>El resultado</b>Bajaba la nota si ponía «mujeres», como en «club de ajedrez de mujeres».</div>
</div>
<div class="aviso">📰 Lo publicó Reuters en 2018. Amazon abandonó la herramienta.</div>

---

<!-- _class: riesgo -->
<!-- _header: 'Tema 2 · Inteligencia artificial · Parte 4 · Riesgos' -->

# ¿Y con los mayores?

<div class="rejilla-3">
<div class="tarjeta"><span class="ico">🖼️</span><b>Más jóvenes de lo que son</b>En internet, y en la IA que aprende de él, las mujeres de cada oficio salen más jóvenes que los hombres.</div>
<div class="tarjeta sol"><span class="ico">📉</span><b>Menos ejemplos</b>En internet escribe y publica más la gente joven.</div>
<div class="tarjeta tinta"><span class="ico">🧩</span><b>Pensado sin vosotros</b>Apps y menús que no tienen en cuenta vuestras necesidades.</div>
</div>
<div class="aviso">🗣️ A esto se le llama <strong>edadismo</strong>: prejuicios por la edad.</div>

---

<!-- _class: pregunta -->

# Probemos: «una persona que dirige una empresa»

Y luego: «una persona experta en informática». ¿Qué edad tienen? ¿Hombre o mujer?

---

<!-- _class: riesgo -->
<!-- _header: 'Tema 2 · Inteligencia artificial · Parte 4 · Riesgos' -->

# Riesgo 6 · Siempre amable

<div class="rejilla-3">
<div class="tarjeta"><span class="ico">🕰️</span><b>Siempre disponible</b>A cualquier hora y sin prisa. Hay apps de «compañía» hechas para charlar cada día.</div>
<div class="tarjeta sol"><span class="ico">👍</span><b>Os da la razón</b>Aprendió que nos gusta que nos den la razón.</div>
<div class="tarjeta alerta"><span class="ico">🤖</span><b>No es una persona</b>No siente ni se preocupa por vosotros, aunque lo parezca.</div>
</div>

---

<!-- _class: riesgo -->
<!-- _header: 'Tema 2 · Inteligencia artificial · Parte 4 · Riesgos' -->

# Una IA demasiado pelota

<div class="dos" style="align-items:center">
<div class="chat">
<div class="burbuja yo">Me encuentro bien, así que voy a dejar las pastillas de la tensión</div>
<div class="burbuja ia mal">¡Qué buena idea! Nadie conoce tu cuerpo mejor que tú…</div>
</div>
<div class="tarjeta alerta"><span class="ico">⚠️</span><b>Pasó de verdad</b>En abril de 2025, OpenAI retiró una actualización de ChatGPT porque daba la razón en todo.</div>
</div>
<div class="aviso">💡 Pedidle: «Dime también lo que no me gustaría oír».</div>

---

<!-- _class: pregunta -->

# Puede acompañar un rato. No sustituye a la familia, a los amigos ni al médico.

Si alguien lo está pasando mal, lo primero es hablar con una persona.

---

<!-- _class: riesgo -->
<!-- _header: 'Tema 2 · Inteligencia artificial · Parte 4 · Riesgos' -->

# Riesgo 7 · Lo que le contamos

<div class="rejilla-3">
<div class="tarjeta"><span class="ico">🗄️</span><b>Se guarda</b>Con la cuenta personal, Gemini guarda las conversaciones en vuestra cuenta: 18 meses, si no lo cambiáis.</div>
<div class="tarjeta sol"><span class="ico">👀</span><b>Lo leen personas</b>Revisores de Google leen algunas para mejorar la IA. Esas se guardan hasta 3 años, aunque las borréis.</div>
<div class="tarjeta alerta"><span class="ico">🧠</span><b>Aprende de vosotros</b>Si no quitáis la casilla, vuestras conversaciones sirven para entrenar la IA.</div>
</div>
<div class="aviso">🎓 Con la cuenta de la UAL, no: nadie las revisa ni se usan para entrenar la IA.</div>
<div class="credito">Fuentes: Centro de Privacidad de las Aplicaciones de Gemini (14 de diciembre de 2026) · Centro de privacidad de Google Workspace (10 de diciembre de 2026)</div>

---

<!-- _class: riesgo -->
<!-- _header: 'Tema 2 · Inteligencia artificial · Parte 4 · Riesgos' -->

# Lo que no le contaríais a un desconocido

<div class="rejilla-3 compacta">
<div class="tarjeta"><span class="ico">🪪</span><b>DNI y pasaporte</b>Ni el número ni la foto</div>
<div class="tarjeta sol"><span class="ico">💳</span><b>El banco</b>Tarjetas, cuentas y movimientos</div>
<div class="tarjeta tinta"><span class="ico">🔑</span><b>Contraseñas</b>Ni códigos que os lleguen por SMS</div>
<div class="tarjeta"><span class="ico">🩺</span><b>Informes médicos</b>Con vuestro nombre o el de otro</div>
<div class="tarjeta sol"><span class="ico">👨‍👩‍👧</span><b>Los demás</b>Datos y fotos de otros, sin su permiso</div>
<div class="tarjeta tinta"><span class="ico">🏠</span><b>Vuestra casa</b>Dónde vivís y cuándo no estáis</div>
</div>
<div class="aviso">✂️ ¿Una carta con datos? Tachad antes el nombre, el DNI y los números.</div>

---

<!-- _class: pregunta -->

# «No introduzcas información confidencial que no quieras que vea un revisor»

Lo dice el propio Google, en su página de privacidad de Gemini.

---

<!-- _class: riesgo -->
<!-- _header: 'Tema 2 · Inteligencia artificial · Parte 4 · Riesgos' -->

# Vuestros ajustes, en vuestra mano

<div class="rejilla-3">
<div class="tarjeta"><span class="ico">📜</span><b>Historial</b>En <strong>Ajustes › Historial de Gemini</strong>: desactivadlo o quitad la casilla de entrenar la IA.</div>
<div class="tarjeta sol"><span class="ico">🕶️</span><b>Temporal</b>«Conversación temporal», junto a «Nueva conversación»: no queda guardada ni entrena la IA.</div>
<div class="tarjeta tinta"><span class="ico">🗑️</span><b>Borrar</b>En <strong>Historial de Gemini</strong>: una conversación, un día o todo.</div>
</div>
<div class="aviso">🧠 Lo que recuerda de vosotros, en <strong>Ajustes › Contexto personal</strong>. Todo esto, solo con la cuenta personal.</div>
<div class="credito">Fuente: Ayuda de Gemini, «Gestionar y eliminar tu historial», 16 de diciembre de 2026</div>

---

<!-- _class: riesgo -->
<!-- _header: 'Tema 2 · Inteligencia artificial · Parte 4 · Riesgos' -->

# ¿Con qué cuenta le pregunto?

<div class="tabla-mejor">

| | Cuenta de la UAL | Cuenta personal |
| --- | --- | --- |
| ¿La leen personas? | **No** | Algunas, sí |
| ¿Entrena la IA? | **No** | Sí, si no quitáis la casilla |
| ¿Cuánto la guarda? | Lo que decida la UAL | 18 meses, si no lo cambiáis |
| Conversación temporal | Solo si la UAL la activa | Sí |

</div>

<div class="aviso">💡 Para preguntar a la IA, la de la UAL es la más privada. Aun así: nada confidencial.</div>

---

<!-- _class: riesgo -->
<!-- _header: 'Tema 2 · Inteligencia artificial · Parte 4 · Riesgos' -->

# Otros riesgos para pensar

<div class="rejilla-4">
<div class="tarjeta"><span class="ico">🧠</span><b>Pereza mental</b>Si lo hace todo, dejamos de pensar</div>
<div class="tarjeta sol"><span class="ico">🫧</span><b>Burbujas</b>Solo vemos lo que nos gusta</div>
<div class="tarjeta tinta"><span class="ico">💼</span><b>Trabajo</b>Cambia oficios enteros</div>
<div class="tarjeta alerta"><span class="ico">🌍</span><b>Energía</b>Gasta mucha electricidad</div>
</div>

---

<!-- _class: riesgo -->
<!-- _header: 'Tema 2 · Inteligencia artificial · Parte 4 · Riesgos' -->

# ¿Cuánta luz gastan los centros de datos?

<div class="dos">
<div class="tarjeta"><span class="dato">1,5&nbsp;%</span><br>de toda la electricidad del mundo en 2024</div>
<div class="tarjeta alerta"><span class="dato">≈&nbsp;3&nbsp;%</span><br>en 2030, según la previsión: el doble, sobre todo por la IA</div>
</div>
<div class="aviso">📊 Datos de la Agencia Internacional de la Energía. Cerca de donde se construyen, el impacto es mucho mayor.</div>

---

<!-- _class: pregunta -->

# ¿Cuál de los siete riesgos os preocupa más?

1 Se inventa · 2 Deepfakes · 3 Voz clonada · 4 Estafas · 5 Prejuicios · 6 Siempre amable · 7 Lo que le contamos

---

# Ejercicio final: ¿verdadero o falso?

1. Si la IA lo dice con seguridad, es verdad
2. Con unos segundos de vuestra voz se puede copiar
3. Un correo sin faltas de ortografía es de fiar
4. Bizum urgente desde un número nuevo: cuelgo y llamo yo
5. La IA aprende también nuestros prejuicios
6. Lo que le cuento a Gemini con la cuenta personal puede leerlo una persona

---

# Soluciones

1. ❌ **Falso**: el tono seguro no dice nada de la verdad
2. ✅ **Verdadero**: bastan unos segundos
3. ❌ **Falso**: la IA ya escribe sin faltas
4. ✅ **Verdadero**: y pedid la palabra clave
5. ✅ **Verdadero**: aprende de nuestros ejemplos
6. ✅ **Verdadero**: algunas las leen revisores; con la cuenta de la UAL, no

---

<!-- _class: riesgo -->
<!-- _header: 'Tema 2 · Inteligencia artificial · Parte 4 · Riesgos' -->

# Si ya ha pasado

<div class="rejilla-3">
<div class="tarjeta alerta"><span class="ico">🏦</span><b>1 · El banco</b>Llamad enseguida para bloquear la tarjeta o el pago.</div>
<div class="tarjeta"><span class="ico">👮</span><b>2 · Denuncia</b>En la Policía o la Guardia Civil, con las capturas.</div>
<div class="tarjeta sol"><span class="ico">📞</span><b>3 · El 017</b>Línea de ayuda del INCIBE, gratuita y confidencial.</div>
</div>
<div class="aviso">💙 Le puede pasar a cualquiera. Contarlo ayuda a que no les pase a otros.</div>

---

<!-- _class: resumen -->

<style scoped>ol { font-size: 0.93em; }</style>

# Resumen de hoy

1. **Se inventa cosas**, también cuando busca: abrid los enlaces
2. Ver u oír **ya no es creer**: fotos, vídeos y voces se falsifican
3. **Prisa + dinero**: colgad, llamad vosotros y pedid la **palabra clave**
4. Una cara que sale en muchas webs con otros nombres: **perfil falso**
5. A la IA, **nada confidencial**: la cuenta de la UAL es la más privada
6. Ante la duda: **parad, pensad, comprobad**

---

<!-- _class: cierre -->
<!-- _header: '' -->
<!-- _footer: '' -->

Tema 2 · Inteligencia artificial

# ¡Gracias!

## En el tema 3: la nube

**Para casa:** acordad la palabra clave en la próxima comida familiar.
