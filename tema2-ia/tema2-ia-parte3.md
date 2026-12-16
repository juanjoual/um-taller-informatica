---
marp: true
theme: ual
lang: es
size: 16:9
paginate: true
title: Tema 2 · Inteligencia artificial · Parte 3 · Vuestras fotos y vídeos, con Gemini
description: Universidad de Mayores · Universidad de Almería · Taller de Informática
header: 'Tema 2 · Inteligencia artificial · Parte 3'
footer: 'Taller de Informática · Universidad de Mayores · UAL'
---

<style>
.credito { bottom: 74px; }
.tabla-mejor table { font-size: 28px; }
.barras.grandes.modelos .barra { grid-template-columns: 340px 1fr 70px; }
.barras.grandes.modelos .barra small { display: block; font-size: 20px; font-weight: 600; color: var(--texto-suave); margin-top: -2px; }
.ruta { color: var(--ual); font-weight: 900; padding: 0 .12em; }
.sistema { display: flex; align-items: center; gap: 14px; font-size: 34px; font-weight: 900; color: var(--ual-tinta); margin: 0 0 10px; line-height: 1; }
.sistema img { height: 40px; width: 40px; object-fit: contain; }
.tarjeta.and { border-top-color: #3a9b57; }
.tarjeta.ios { border-top-color: #3b3f45; }
.tarjeta ol { margin: 0; font-size: 26px; }
.tarjeta ol > li { margin: 0.26em 0; }
.tarjeta.and ol > li::before { background: #2f7f47; }
.tarjeta.ios ol > li::before { background: #3b3f45; }
.ideas .tarjeta { font-size: 27px; }
.receta .pieza { font-weight: 800; padding: 1px 0; border-radius: 4px; }
.p1 { background: #dfe9f5; } .p2 { background: #fbe9c8; } .p3 { background: #e3efe4; } .p4 { background: #f6dcd5; }
.leyenda { display: flex; gap: 14px; justify-content: center; margin-top: 14px; font-size: 22px; font-weight: 700; }
.leyenda span { padding: 3px 12px; border-radius: 8px; }
</style>

<!-- _class: portada -->
<!-- _header: '' -->
<!-- _footer: '' -->

Taller de Informática · Tema 2

# Inteligencia artificial, sin miedo y con cabeza

## Parte 3 · Vuestras fotos y vídeos, con Gemini

Universidad de Mayores · Universidad de Almería

---

<!-- _class: portada -->
<!-- _header: '' -->
<!-- _footer: '' -->

Por dentro

# Cómo dibuja una IA

## De ruido a imagen, paso a paso

---

# De ruido a imagen

<div class="flujo">
<figure class="foto" style="flex:1"><img src="img/fotos/difusion-0.jpg"><figcaption>Ruido</figcaption></figure>
<div class="flecha">➜</div>
<figure class="foto" style="flex:1"><img src="img/fotos/difusion-1.jpg"><figcaption>Paso a paso…</figcaption></figure>
<div class="flecha">➜</div>
<figure class="foto" style="flex:1"><img src="img/fotos/difusion-2.jpg"><figcaption>…limpia…</figcaption></figure>
<div class="flecha">➜</div>
<figure class="foto" style="flex:1"><img src="img/fotos/difusion-3.jpg"><figcaption>…y limpia</figcaption></figure>
<div class="flecha">➜</div>
<figure class="foto" style="flex:1"><img src="img/fotos/difusion-4.jpg"><figcaption><span class="ok">La Alcazaba</span></figcaption></figure>
</div>

<div class="dos" style="margin-top:22px;font-size:27px;align-items:start">
<div class="tarjeta velo"><b>Para aprender</b>A millones de fotos se les añade ruido, y el modelo aprende a quitarlo.</div>
<div class="tarjeta sol"><b>Para crear</b>Parte de puro ruido y lo limpia poco a poco, guiado por lo que le pedimos.</div>
</div>
<div class="credito">Foto: Jebulon · CC0 · Wikimedia Commons · Ruido añadido para ilustrar el proceso</div>

---

<!-- _class: pasos -->

# Así la entrenan: estropeando fotos

1. **Cogen una foto con su frase** y la estropean a propósito: le echan ruido, poco o mucho
2. **Le preguntan qué ruido le han echado**, enseñándole la foto estropeada y la frase
3. **Se corrige sola**: el ruido lo pusieron ellos, así que saben cuánto ha fallado
4. **Y vuelta a empezar**, miles de millones de veces

---

# Mucho ruido, poco ruido

<div class="dos" style="align-items:start">
<figure class="foto"><img src="img/fotos/difusion-1.jpg" style="height:200px"><figcaption><span class="ok">Mucho ruido: aprende lo grande</span></figcaption></figure>
<figure class="foto"><img src="img/fotos/difusion-3.jpg" style="height:200px"><figcaption><span class="ok">Poco ruido: aprende lo fino</span></figcaption></figure>
</div>

<div class="dos" style="font-size:26px;margin-top:10px">
<div>Dónde va el cielo, que hay un edificio en el centro, que es de noche.</div>
<div>Las piedras de la muralla, el brillo de las luces, la pincelada.</div>
</div>

<div class="aviso">👀 Como entornar los ojos. Y al crear, igual: primero lo grande, al final los detalles.</div>

<div class="credito">Foto: Jebulon · CC0 · Wikimedia Commons · Ruido añadido para ilustrar el proceso</div>

---

# Por dentro: tres piezas

<div class="cadena">
<div class="tarjeta"><span class="ico">🔤</span><b>1 · El lector</b>Convierte vuestra frase en números que resumen lo que pedís</div>
<div class="flecha">➜</div>
<div class="tarjeta sol"><span class="ico">🧹</span><b>2 · El limpiador</b>En cada paso predice qué es ruido y lo quita, guiado por esos números: de 20 a 50 pasos</div>
<div class="flecha">➜</div>
<div class="tarjeta tinta"><span class="ico">🔍</span><b>3 · El ampliador</b>Todo pasa en una versión pequeña y comprimida. Al final, la amplía a tamaño real</div>
</div>
<div class="aviso">⏳ Por eso tarda unos segundos: son decenas de pasadas por un modelo enorme.</div>

---

# Trabaja en pequeño y luego amplía

<div class="dos" style="align-items:center">
<figure class="foto"><img src="img/fotos/alcazaba-pequena.png" style="height:290px"><figcaption>Lo que limpia: un resumen de 64 × 48</figcaption></figure>
<figure class="foto"><img src="img/fotos/difusion-4.jpg" style="height:290px"><figcaption><span class="ok">Lo que veis, a tamaño real</span></figcaption></figure>
</div>
<div class="aviso">💡 Limpiar en pequeño es mucho más rápido: luego solo hay que ampliar.</div>
<div class="credito">Foto: Jebulon · CC0 · Wikimedia Commons · Reducción hecha para ilustrar</div>

---

# ¿Cómo sabe qué dibujar?

<div class="cadena">
<div class="tarjeta"><span class="ico">🖼️</span><b>Aprendió con descripciones</b>Millones de fotos, cada una con su frase: «un gato negro en una ventana»</div>
<div class="flecha">➜</div>
<div class="tarjeta sol"><span class="ico">🧭</span><b>Vuestra frase hace de brújula</b>En cada paso de limpieza le dice hacia dónde ir</div>
<div class="flecha">➜</div>
<div class="tarjeta tinta"><span class="ico">🎨</span><b>Cuanto más detalle, mejor</b>Estilo, colores, luz, de cerca o de lejos</div>
</div>
<div class="aviso">🎲 Si se lo pedís dos veces, sale distinto: cada vez parte de un ruido diferente.</div>

---

# La frase es la pista

<div class="cadena">
<div class="tarjeta velo"><span class="ico">📷</span><b>Una foto casi borrada</b>¿Qué será esa mancha blanca del centro?</div>
<div class="flecha">➜</div>
<div class="tarjeta sol"><span class="ico">✏️</span><b>Por detrás pone…</b>«Boda de la abuela, 1960». ¡Es el vestido!</div>
<div class="flecha">➜</div>
<div class="tarjeta tinta"><span class="ico">🌅</span><b>A la IA, igual</b>Si la frase dice «atardecer», arriba va naranja</div>
</div>

<div class="aviso">🧭 Al crear parte de ruido puro: la imagen no le da ninguna pista, solo vuestra frase. Por eso la obedece.</div>

---

# Dicho en una frase

<div class="cadena grande">
<div class="tarjeta"><span class="ico">🔧</span><b>Para entrenarla</b>Le estropean fotos a propósito y le piden que las arregle.</div>
<div class="flecha">➜</div>
<div class="tarjeta sol"><span class="ico">✨</span><b>Para crear</b>Cuando ya sabe arreglar cualquier cosa, le dais una foto totalmente estropeada que nunca existió… y la «arregla» hasta convertirla en lo que le pedís.</div>
</div>

---

# Lo más alucinante

<div class="rejilla-2">
<div class="tarjeta"><span class="ico">🎨</span><b>Nadie le enseña a dibujar</b>Nunca le explican qué es una nariz o la acuarela: solo practica a quitar ruido.</div>
<div class="tarjeta sol"><span class="ico">🐶</span><b>No recorta ni pega</b>No busca un perro y le pone un gorro: el perro, el gorro y la acuarela salen a la vez del ruido.</div>
<div class="tarjeta tinta"><span class="ico">💧</span><b>La idea viene de la física</b>Una gota de tinta se mezcla en el agua; la IA hace el camino al revés.</div>
<div class="tarjeta"><span class="ico">💡</span><b>Aprende sola la luz</b>Sombras al lado contrario de la luz, reflejos en el agua: nadie se lo dice.</div>
</div>

---

# Ejemplo · una felicitación de Navidad

<div class="dos" style="align-items:stretch">
<div class="tarjeta velo"><b>😕 Pobre</b>«Un dibujo de Navidad»</div>
<div class="tarjeta sol receta"><b>😃 Rica</b>«<span class="pieza p1">Una felicitación de Navidad:</span> <span class="pieza p2">la Alcazaba de Almería nevada al atardecer, con luces cálidas en las ventanas,</span> <span class="pieza p3">en acuarela y con colores suaves.</span> <span class="pieza p4">Plano general, formato horizontal y sin texto.</span>»</div>
</div>
<div class="leyenda"><span class="p1">Qué</span><span class="p2">Escena</span><span class="p3">Estilo</span><span class="p4">Encuadre</span></div>

---

# Lo que todavía le cuesta

<div class="rejilla-4">
<div class="tarjeta"><span class="ico">⛪</span><b>Lo poco conocido</b>Pedid la iglesia de vuestro pueblo: os dibuja una iglesia, no la vuestra.</div>
<div class="tarjeta sol"><span class="ico">🔢</span><b>Contar</b>Pedid siete globos: a veces salen seis u ocho.</div>
<div class="tarjeta tinta"><span class="ico">👥</span><b>Repetir a alguien</b>Cada vez mejor, pero la misma cara aún cambia a veces de una imagen a otra.</div>
<div class="tarjeta alerta"><span class="ico">✋</span><b>Los detalles</b>Manos, letras pequeñas, relojes: cada vez menos, pero aún pasa.</div>
</div>
<div class="aviso">🎨 Si sale mal, no empecéis de cero: decidle qué cambiar.</div>

---

<!-- _class: portada -->
<!-- _header: '' -->
<!-- _footer: '' -->

Las apps

# ¿Quién dibuja mejor?

## Imagen y vídeo: las clasificaciones

---

<!-- _class: pregunta -->

# ¿Con qué app haríais la felicitación de Navidad?

¿ChatGPT, Gemini, WhatsApp…? Cada una dibuja con un modelo distinto.

---

# ¿Qué modelo dibuja en cada app?

<div class="rejilla-3 compacta">
<div class="tarjeta sol"><span class="ico">🍌</span><b>Gemini · Google</b>Nano Banana 3, del 8 de diciembre. Gratis, con límite</div>
<div class="tarjeta tinta"><span class="ico">💬</span><b>ChatGPT · OpenAI</b>GPT Image 2.6, de noviembre. Gratis, pocas al día</div>
<div class="tarjeta"><span class="ico">🪟</span><b>Copilot · Microsoft</b>MAI-Image, su modelo propio. La versión 2.7, de noviembre</div>
<div class="tarjeta velo"><span class="ico">🟢</span><b>WhatsApp · Meta AI</b>Muse Image, de julio. El círculo azul también dibuja</div>
<div class="tarjeta"><span class="ico">✖️</span><b>Grok · SpaceXAI</b>Grok Imagine 2.0, de agosto</div>
<div class="tarjeta alerta"><span class="ico">🇨🇳</span><b>Las chinas</b>Kling Image 4.0 y Seedream 5.5 (la de TikTok)</div>
</div>
<div class="aviso">🔄 Como con el texto: cada empresa tiene el suyo, y cambia cada pocos meses.</div>

---

# Crear imágenes: la clasificación

<div class="barras grandes modelos" style="gap:0">
<div class="barra top"><span>GPT Image 2.6<small>OpenAI · en ChatGPT</small></span><span class="pista"><i style="width:94%"></i></span><span class="pc">1264</span></div>
<div class="barra"><span>Nano Banana 3<small>Google · en Gemini · el nuevo</small></span><span class="pista"><i style="width:76%;background:var(--ual)"></i></span><span class="pc">1212</span></div>
<div class="barra"><span>MAI-Image 2.7<small>Microsoft</small></span><span class="pista"><i style="width:74%"></i></span><span class="pc">1206</span></div>
<div class="barra"><span>FLUX 3.1<small>Black Forest Labs · Alemania</small></span><span class="pista"><i style="width:66%"></i></span><span class="pc">1186</span></div>
<div class="barra"><span>Kling Image 4.0<small>Kuaishou · China</small></span><span class="pista"><i style="width:63%;background:var(--alerta)"></i></span><span class="pc">1177</span></div>
</div>
<div class="aviso">♟️ Puntos como en el ajedrez: la gente vota a ciegas entre dos imágenes.</div>
<div class="credito">Clasificación de texto a imagen de Artificial Analysis (v2.1), un modelo por empresa · 15 de diciembre de 2026</div>

---

# Retocar fotos: la clasificación

<div class="barras grandes modelos" style="gap:0">
<div class="barra top"><span>MAI-Image 2.7<small>Microsoft</small></span><span class="pista"><i style="width:78%"></i></span><span class="pc">1217</span></div>
<div class="barra"><span>GPT Image 2.6<small>OpenAI · en ChatGPT</small></span><span class="pista"><i style="width:76%;background:var(--ual-tinta)"></i></span><span class="pc">1212</span></div>
<div class="barra"><span>Nano Banana 3<small>Google · en Gemini</small></span><span class="pista"><i style="width:68%;background:var(--ual)"></i></span><span class="pc">1191</span></div>
<div class="barra"><span>Kling Image 4.0<small>Kuaishou · China</small></span><span class="pista"><i style="width:66%;background:var(--alerta)"></i></span><span class="pc">1184</span></div>
<div class="barra"><span>FLUX 3.1<small>Black Forest Labs · Alemania</small></span><span class="pista"><i style="width:61%"></i></span><span class="pc">1170</span></div>
</div>
<div class="aviso">🤝 Los dos primeros, prácticamente empatados.</div>
<div class="credito">Clasificación de edición de imágenes de Artificial Analysis (v2.1), un modelo por empresa · 15 de diciembre de 2026</div>

---

# Nano Banana 3: lo nuevo de Google

<div class="rejilla-4">
<div class="tarjeta"><span class="ico">🧅</span><b>Por capas</b>Separa la foto en fondo, personas y letras, y rellena lo que quedaba tapado</div>
<div class="tarjeta sol"><span class="ico">👆</span><b>Una sola cosa</b>Tocáis o nombráis un objeto y cambia solo ese: el resto queda igual</div>
<div class="tarjeta tinta"><span class="ico">🪟</span><b>Sin fondo</b>Recorta a alguien con fondo transparente, para un cartel o una tarjeta</div>
<div class="tarjeta alerta"><span class="ico">🔤</span><b>Mejores letras</b>Escribe mejor los textos y mantiene la misma cara de una imagen a otra</div>
</div>
<div class="aviso">🆓 Gratis en la app de Gemini desde el 8 de diciembre. Lleva una marca invisible que dice que es de IA.</div>
<div class="credito">Fuente: Google DeepMind, 8 de diciembre de 2026</div>

---

# Vídeo: ¿quién hace qué?

<div class="rejilla-3 compacta">
<div class="tarjeta sol"><span class="ico">🎞️</span><b>Gemini Omni</b>De Google, con sonido. Gratis en Google Vids: hasta 25 hasta el 31 de enero</div>
<div class="tarjeta velo"><span class="ico">🚫</span><b>OpenAI · Sora</b>Cerró en marzo de 2026, a los seis meses. ChatGPT ya no hace vídeos</div>
<div class="tarjeta alerta"><span class="ico">🇨🇳</span><b>Kling 4.0</b>De Kuaishou. App propia, con algunos vídeos gratis</div>
<div class="tarjeta alerta"><span class="ico">🇨🇳</span><b>HappyWan</b>De Alibaba, de diciembre: de los mejores del mundo</div>
<div class="tarjeta alerta"><span class="ico">🇨🇳</span><b>Seedance</b>De ByteDance, la de TikTok, en su app Dreamina</div>
<div class="tarjeta"><span class="ico">🎬</span><b>PixVerse V7</b>El primero del mundo, de diciembre</div>
</div>
<div class="aviso">💸 El vídeo es lo más caro de fabricar: casi todo es de pago.</div>

---

# Vídeo: la clasificación

<div class="barras grandes modelos" style="gap:0">
<div class="barra top"><span>PixVerse V7<small>PixVerse · diciembre</small></span><span class="pista"><i style="width:84%"></i></span><span class="pc">1209</span></div>
<div class="barra"><span>HappyWan<small>Alibaba · China · diciembre</small></span><span class="pista"><i style="width:79%;background:var(--alerta)"></i></span><span class="pc">1197</span></div>
<div class="barra"><span>Seedance 2.5<small>ByteDance · China</small></span><span class="pista"><i style="width:60%;background:var(--alerta)"></i></span><span class="pc">1151</span></div>
<div class="barra"><span>Gemini Omni Flash 1.2<small>Google · noviembre</small></span><span class="pista"><i style="width:59%;background:var(--ual)"></i></span><span class="pc">1148</span></div>
<div class="barra"><span>Kling 4.0<small>Kuaishou · China</small></span><span class="pista"><i style="width:57%;background:var(--alerta)"></i></span><span class="pc">1143</span></div>
</div>
<div class="aviso">🇨🇳 En vídeo mandan las chinas. Google, la más fácil de usar aquí, va 12.ª.</div>
<div class="credito">Clasificación de texto a vídeo con sonido de Artificial Analysis (v2.1), un modelo por empresa · 16 de diciembre de 2026</div>

---

# ¿Cuál es mejor para cada cosa?

<div class="tabla-mejor">

| Para… | El mejor ahora | Lo mejor que tenéis gratis |
| --- | --- | --- |
| Preguntar y escribir | Claude Fable 5.2 · de pago | **Gemini 4 Neon**, con la cuenta de la UAL |
| Crear una imagen | GPT Image 2.6 · ChatGPT | **Nano Banana 3**, en Gemini |
| Retocar una foto | MAI-Image 2.7 · Microsoft | **Nano Banana 3**, en Gemini |
| Hacer un vídeo | PixVerse V7 · de pago | **Gemini Omni**, en Google Vids |

</div>

<div class="aviso">💡 Con una sola app, Gemini, tenéis gratis casi lo mejor en todo.</div>

---

# Cuatro cosas que podéis hacer

<div class="rejilla-4">
<div class="tarjeta"><span class="ico">🎨</span><b>Crear</b>Una imagen nueva a partir de una frase: una postal, una invitación, un dibujo.</div>
<div class="tarjeta sol"><span class="ico">✂️</span><b>Editar</b>Cambiar algo de una foto vuestra: quitar, añadir, otro color u otro fondo.</div>
<div class="tarjeta tinta"><span class="ico">✨</span><b>Mejorar</b>Arreglar una foto: más luz, más nítida, sin manchas o en color.</div>
<div class="tarjeta alerta"><span class="ico">🎬</span><b>Animar</b>Convertir una foto en un vídeo de unos segundos, con sonido.</div>
</div>
<div class="aviso">🔒 Gemini no toca vuestra foto: hace una copia nueva, y la original sigue en el móvil.</div>

---

<!-- _class: portada -->
<!-- _header: '' -->
<!-- _footer: '' -->

1 · Crear

# Una imagen nueva, con una frase

## Postales, invitaciones, carteles y dibujos

---

<!-- _class: pasos -->

# Paso a paso · crear una imagen

1. **Abrid Gemini**: la app o gemini.google.com, con la cuenta de la UAL
2. **Escribid «Crea una imagen de…»**: qué, escena, estilo y encuadre
3. **Esperad unos segundos** y, si no os gusta, pedid cambios ahí mismo
4. **Guardadla**: mantened pulsada la imagen y tocad **Guardar**

---

<!-- _class: pregunta -->

# Pidámosle una imagen en directo

«Un gato tomando café en la Alcazaba, en acuarela». ¿Qué le pedimos después?

---

# Crear · ideas para casa

<div class="rejilla-2 ideas">
<div class="tarjeta"><span class="ico">💌</span><b>Una invitación</b>«Una invitación para unas bodas de oro, con flores y tonos dorados, con el texto “Bodas de oro · 14 de junio”»</div>
<div class="tarjeta sol"><span class="ico">🖍️</span><b>Para los nietos</b>«Un dibujo para colorear de un dinosaurio jugando al fútbol, con líneas negras gruesas y fondo blanco»</div>
<div class="tarjeta tinta"><span class="ico">📢</span><b>Un cartel</b>«Un cartel alegre para el mercadillo solidario del barrio: sábado 10 de enero, en la plaza»</div>
<div class="tarjeta alerta"><span class="ico">🍅</span><b>Una receta</b>«La receta del gazpacho ilustrada paso a paso, como en un libro de cocina antiguo»</div>
</div>

---

# Si no sale a la primera, pedid cambios

<div class="dos" style="align-items:center">
<div class="chat" style="font-size:24px;gap:10px">
<div class="burbuja yo">Crea una postal de la Alcazaba nevada, en acuarela</div>
<div class="burbuja ia">🖼️ Aquí tienes tu postal.</div>
<div class="burbuja yo">Igual, pero al atardecer</div>
<div class="burbuja yo">Añade abajo «Feliz Navidad, familia Martínez»</div>
</div>
<div class="tarjeta sol"><span class="ico">💬</span><b>Como con una persona</b>Una petición cada vez y decid qué se queda igual. No hace falta empezar de cero: sigue en la misma conversación.</div>
</div>
<div class="aviso">✍️ Revisad las letras: a veces cambia una palabra o se come una tilde.</div>

---

<!-- _class: portada -->
<!-- _header: '' -->
<!-- _footer: '' -->

2 · Editar

# Cambiar algo de una foto vuestra

## Quitar, añadir, otro color u otro fondo

---

# Paso a paso · editar una foto vuestra

<div class="dos">
<div class="tarjeta and"><div class="sistema"><img src="img/logo-android.png">Android</div>
<ol>
<li>Abrid Gemini y tocad <strong>+</strong></li>
<li>Elegid <strong>Galería</strong>, o <strong>Cámara</strong> para hacerla en el momento</li>
<li>Escribid qué cambiar y enviad</li>
<li>Mantened pulsada la imagen <span class="ruta">›</span> <strong>Guardar</strong>: va a Google Fotos</li>
</ol></div>
<div class="tarjeta ios"><div class="sistema"><img src="img/logo-apple.png">iPhone</div>
<ol>
<li>Abrid Gemini y tocad <strong>+</strong></li>
<li>Elegid <strong>Fotos</strong>; la primera vez, dadle permiso</li>
<li>Escribid qué cambiar y enviad</li>
<li>Mantened pulsada la imagen <span class="ruta">›</span> <strong>Guardar</strong>: va a Fotos</li>
</ol></div>
</div>
<div class="aviso">💻 En el PC: gemini.google.com, <strong>+</strong> para subir la foto y <strong>Descargar</strong> para guardarla.</div>

---

# Editar · ejemplos

<div class="rejilla-3 compacta">
<div class="tarjeta"><span class="ico">🧹</span><b>Quitar</b>«Quita la papelera de la derecha. Lo demás, igual»</div>
<div class="tarjeta sol"><span class="ico">🎅</span><b>Añadir</b>«Ponle al perro un gorro de Papá Noel»</div>
<div class="tarjeta tinta"><span class="ico">🎨</span><b>Probar una reforma</b>«Pinta las paredes de este salón de color beige»</div>
<div class="tarjeta"><span class="ico">🌤️</span><b>Otro cielo</b>«Cambia el cielo gris por uno azul con nubes»</div>
<div class="tarjeta sol"><span class="ico">🪟</span><b>Recortar</b>«Recorta el jarrón con fondo transparente», para un anuncio</div>
<div class="tarjeta tinta"><span class="ico">↔️</span><b>Otra forma</b>«Hazla horizontal, para el fondo del ordenador»</div>
</div>
<div class="aviso">🎯 Una cosa cada vez, y decid qué se queda igual.</div>

---

# Lo nuevo: cambiar solo un objeto

<div class="cadena">
<div class="tarjeta"><span class="ico">👆</span><b>1 · Elegid</b>Abrid la imagen para editarla y tocad el objeto, rodeadlo con el dedo o decid cuál es</div>
<div class="flecha">➜</div>
<div class="tarjeta sol"><span class="ico">✏️</span><b>2 · Pedid el cambio</b>Otro color, otro texto, más grande o que desaparezca</div>
<div class="flecha">➜</div>
<div class="tarjeta tinta"><span class="ico">✅</span><b>3 · El resto, igual</b>Gemini reconoce cada objeto por separado y no toca lo demás</div>
</div>
<div class="aviso">🆕 Llegó con Nano Banana 3. Si aún no os aparece, pedidlo con palabras: «cambia solo…».</div>
<div class="credito">Fuente: Google, 8 de diciembre de 2026</div>

---

<!-- _class: portada -->
<!-- _header: '' -->
<!-- _footer: '' -->

3 · Mejorar

# Arreglar una foto

## Luz, nitidez, manchas y color

---

# Mejorar · qué se puede arreglar

<div class="rejilla-3 compacta">
<div class="tarjeta"><span class="ico">💡</span><b>Luz</b>«Aclara esta foto, que salió oscura, sin cambiar los colores»</div>
<div class="tarjeta sol"><span class="ico">🔍</span><b>Nitidez</b>«Hazla más nítida». Ojo: lo que no se ve, lo rellena</div>
<div class="tarjeta tinta"><span class="ico">📐</span><b>Encuadre</b>«Endereza el horizonte y recorta los bordes»</div>
<div class="tarjeta"><span class="ico">👁️</span><b>Ojos y reflejos</b>«Quita los ojos rojos y el reflejo de las gafas»</div>
<div class="tarjeta sol"><span class="ico">🖼️</span><b>Fotos antiguas</b>Manchas, arañazos, dobleces y rotos</div>
<div class="tarjeta tinta"><span class="ico">🌈</span><b>Color</b>De blanco y negro a color</div>
</div>
<div class="aviso">📱 Para la luz, recortar o enderezar, también vale el editor de la galería del móvil, y ese no inventa nada.</div>

---

<!-- _class: pasos -->

# Paso a paso · arreglar una foto antigua

1. **Hacedle una foto** de frente, con buena luz y sin reflejos
2. **Pedid solo arreglarla**: «Restaura esta foto: quita manchas y arañazos. No cambies las caras ni el fondo»
3. **Comparad las caras** con la original. Si cambian: «Las caras, como en la original»
4. **Después, el color**: «Coloréala con colores naturales de los años 50»

---

<!-- _class: portada -->
<!-- _header: '' -->
<!-- _footer: '' -->

4 · Animar

# De foto a vídeo

## Una foto vuestra que se mueve y suena

---

# Cómo funciona

<div class="cadena">
<div class="tarjeta"><span class="ico">🖼️</span><b>Una foto vuestra</b>O hasta cinco: una postal, un paisaje, un plato</div>
<div class="flecha">➜</div>
<div class="tarjeta sol"><span class="ico">✍️</span><b>Una frase</b>Qué se mueve, cómo se mueve la cámara y qué se oye</div>
<div class="flecha">➜</div>
<div class="tarjeta tinta"><span class="ico">🎬</span><b>Un vídeo</b>De unos segundos, con sonido, listo para mandar</div>
</div>
<div class="aviso">🎞️ Lo hace Gemini Omni, el modelo de vídeo de Google que vimos en la clasificación.</div>

---

# Dónde, y gratis: Google Vids

<div class="rejilla-3">
<div class="tarjeta sol"><span class="ico">🎁</span><b>Hasta el 31 de enero</b>Hasta 25 vídeos gratis con cualquier cuenta de Google: es su oferta de Navidad.</div>
<div class="tarjeta"><span class="ico">📅</span><b>Después</b>Tres vídeos al mes, de 15 segundos, también gratis.</div>
<div class="tarjeta tinta"><span class="ico">💳</span><b>En la app de Gemini</b>También hace vídeos, pero solo con un plan de pago.</div>
</div>
<div class="aviso">💻 Mejor en el ordenador: <strong>vids.new</strong>. Si con la cuenta de la UAL no os deja, usad la personal.</div>
<div class="credito">Fuentes: Google, 5 de noviembre y 16 de diciembre de 2026 · Gemini Omni</div>

---

<!-- _class: pasos -->

# Paso a paso · de foto a vídeo

1. **Entrad en vids.new** con vuestra cuenta de Google
2. **Pedid un vídeo con IA** y subid la foto: del ordenador, de Drive o de Google Fotos
3. **Describid qué se mueve y qué se oye**, y esperad un poco
4. **Miradlo y descargadlo** para mandarlo por WhatsApp o por correo

---

# Ejemplo · la postal que nieva

<div class="dos" style="align-items:stretch">
<div class="tarjeta velo"><b>😕 Pobre</b>«Que se mueva»</div>
<div class="tarjeta sol receta"><b>😃 Rica</b>«<span class="pieza p1">Anima esta postal:</span> <span class="pieza p2">que caiga nieve despacio y titilen las luces de las ventanas.</span> <span class="pieza p3">La cámara se acerca muy poco a poco,</span> <span class="pieza p4">con un villancico suave de fondo.</span> Sin texto nuevo.»</div>
</div>
<div class="leyenda"><span class="p1">Qué</span><span class="p2">Movimiento</span><span class="p3">Cámara</span><span class="p4">Sonido</span></div>

---

# Ideas para dar vida a una foto

<div class="rejilla-2 ideas">
<div class="tarjeta"><span class="ico">🎄</span><b>Vuestra postal</b>«Que caiga nieve y se enciendan las luces del árbol, una a una»</div>
<div class="tarjeta sol"><span class="ico">🍲</span><b>El plato de la abuela</b>«Que salga humo del puchero y se oiga cómo hierve»</div>
<div class="tarjeta tinta"><span class="ico">🔔</span><b>Vuestro pueblo</b>«Que suenen las campanas de la iglesia y pasen las nubes despacio»</div>
<div class="tarjeta alerta"><span class="ico">📷</span><b>Una foto antigua</b>«Que se mueva el mar del fondo y la brisa mueva el pelo, con movimientos suaves»</div>
</div>

---

# No es un recuerdo de verdad

<div class="rejilla-3">
<div class="tarjeta"><span class="ico">🎭</span><b>Se lo inventa</b>Los gestos, la voz y lo que hay fuera de la foto no estaban en ella.</div>
<div class="tarjeta sol"><span class="ico">🤝</span><b>Con permiso</b>Si sale alguien, preguntadle antes. Y si ya no está, habladlo con la familia.</div>
<div class="tarjeta alerta"><span class="ico">🚫</span><b>Nunca en boca de otro</b>No hagáis decir a nadie lo que no dijo: así se hacen los vídeos falsos.</div>
</div>
<div class="aviso">🏷️ Decid que está hecho con IA. En la parte 4 veremos sus malos usos.</div>

---

<!-- _class: pregunta -->

# ¿Qué foto vuestra os gustaría ver moverse?

Animamos juntos una postal en directo.

---

# Chuleta: frases que funcionan

<div class="tabla-mejor">

| Para… | Decidle… |
| --- | --- |
| Crear | «Crea una imagen de… en acuarela, horizontal y sin texto» |
| Quitar algo | «Quita… Lo demás, igual» |
| Probar un cambio | «Pinta… de color…» |
| Aclarar | «Aclara la foto sin cambiar los colores ni las caras» |
| Restaurar | «Restaura esta foto: quita manchas y arañazos, sin cambiar las caras» |
| Colorear | «Coloréala con colores naturales de los años…» |
| Animar | «Anima esta foto: que… se mueva despacio, con… de fondo» |

</div>

---

# Antes de compartirla

<div class="rejilla-2">
<div class="tarjeta"><span class="ico">💾</span><b>Guardad la original</b>Lo que falta, la IA no lo recupera: lo inventa.</div>
<div class="tarjeta sol"><span class="ico">👵</span><b>Mirad las caras</b>A veces las cambia un poco: que siga siendo la abuela.</div>
<div class="tarjeta tinta"><span class="ico">🏷️</span><b>Decid que está retocada</b>Lleva una marca invisible, y Gemini sabe si la ha hecho su IA.</div>
<div class="tarjeta alerta"><span class="ico">🤝</span><b>Pedid permiso</b>Antes de retocar o compartir fotos de otras personas.</div>
</div>
<div class="credito">Marca SynthID y credenciales C2PA · Fuente: Google, 8 de diciembre de 2026</div>

---

<!-- _class: pregunta -->

# Probad: elegid una foto de vuestro móvil

Pedidle un cambio o un arreglo, y enseñádsela al compañero junto a la original.

---

# La ficha: vuestra postal de Navidad

<div class="cadena">
<div class="tarjeta"><span class="ico">🎁</span><b>1 · Para quién</b>Alguien, y algo que le guste</div>
<div class="flecha">➜</div>
<div class="tarjeta sol"><span class="ico">🖼️</span><b>2 · Anverso</b>La imagen, con Gemini</div>
<div class="flecha">➜</div>
<div class="tarjeta tinta"><span class="ico">✍️</span><b>3 · Reverso</b>Vuestro mensaje</div>
<div class="flecha">➜</div>
<div class="tarjeta alerta"><span class="ico">📨</span><b>4 · Enviadla</b>Por WhatsApp o correo</div>
</div>
<div class="aviso">🎄 Quien vaya rápido, que la convierta en un vídeo que nieva.</div>

---

<!-- _class: resumen -->

# Resumen de hoy

1. **Crear**: una frase rica, con qué, escena, estilo y encuadre
2. **Editar**: una cosa cada vez, y decid qué se queda igual
3. **Mejorar**: primero arreglar, luego colorear, y **mirad las caras**
4. **Animar**: en Google Vids, **25 vídeos gratis** hasta el 31 de enero
5. **Guardad la original** y decid que está hecho con IA

---

<!-- _class: cierre -->
<!-- _header: '' -->
<!-- _footer: '' -->

Tema 2 · Inteligencia artificial

# ¡Gracias!

## En la parte 4: los riesgos, y cómo defendernos

**Para casa:** terminad vuestra postal de Navidad y mandádsela a quien se la habéis hecho.
