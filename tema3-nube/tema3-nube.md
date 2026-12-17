---
marp: true
theme: ual
lang: es
size: 16:9
paginate: true
title: Tema 3 · La nube · Introducción a la nube
description: Universidad de Mayores · Universidad de Almería · Taller de Informática
header: 'Tema 3 · La nube'
footer: 'Taller de Informática · Universidad de Mayores · UAL'
---

<style>
.credito { bottom: 74px; }
.ruta { color: var(--ual); font-weight: 900; padding: 0 .12em; }
.rotulo { font-size: 18px !important; font-weight: 800; letter-spacing: .16em; text-transform: uppercase; color: var(--texto-suave) !important; margin: 0 0 12px !important; }

/* Android a la izquierda y iPhone a la derecha, siempre (como en el tema 1) */
.sistema { display: flex; align-items: center; gap: 14px; font-size: 34px; font-weight: 900; color: var(--ual-tinta); margin: 0 0 10px; line-height: 1; }
.sistema img { height: 40px; width: 40px; object-fit: contain; }
.tarjeta.and { border-top-color: #3a9b57; }
.tarjeta.ios { border-top-color: #3b3f45; }
.tarjeta ol { margin: 0; font-size: 28px; }
.tarjeta ol > li { margin: 0.26em 0; }
.tarjeta.and ol > li::before { background: #2f7f47; }
.tarjeta.ios ol > li::before { background: #3b3f45; }

/* Escena de la vida real */
.escena { background: var(--ual-velo); border-radius: 22px; padding: 26px 32px 18px; border-left: 10px solid var(--sol); }
.escena small { display: block; margin: 0 0 12px; font-size: 18px; font-weight: 800; letter-spacing: .16em; text-transform: uppercase; color: var(--texto-suave); }
.escena p { font-size: 31px; font-weight: 700; line-height: 1.25; color: var(--ual-tinta); margin: 0 0 .55em; }

/* Cuánto ocupa */
.barras.grandes.pesos .barra { grid-template-columns: 380px 1fr 150px; }
.barras.grandes.pesos .barra small { display: block; font-size: 20px; font-weight: 600; color: var(--texto-suave); margin-top: -2px; }

/* Tabla de servicios */
table.servicios { font-size: 26px; line-height: 1.22; }
table.servicios td { padding: 0.32em 0.8em; }
table.servicios th { background: var(--ual-velo); color: var(--ual-tinta); font-weight: 900; }
table.servicios td:first-child { font-weight: 800; color: var(--ual-tinta); }
table.servicios img { height: 28px; vertical-align: -5px; margin-right: 8px; }

/* Buscador dibujado */
.buscadores { display: flex; flex-direction: column; gap: 14px; }
.buscador { background: #fff; border: 3px solid var(--ual-claro); border-radius: 999px; padding: 10px 28px; font-size: 30px; font-weight: 700; color: var(--ual-tinta); box-shadow: 0 6px 18px rgba(35, 54, 70, .08); }
</style>

<!-- _class: portada -->
<!-- _header: '' -->
<!-- _footer: '' -->

Taller de Informática

## Tema 3 · La nube

# Introducción a la nube

Universidad de Mayores · Universidad de Almería

---

<!-- _class: pregunta -->

# Si mañana perdéis el móvil, ¿perdéis las fotos?

Levantad la mano: sí, no o no lo sé.

---

# ¿Os suena?

<div class="dos">
<div class="escena">
<small>En casa</small>
<p>«El móvil dice que no tiene espacio y no me deja hacer fotos»</p>
<p>«Me llega un mensaje: tu almacenamiento está lleno»</p>
<p>«Mi nieto dice que lo tengo todo en la nube… ¿qué nube?»</p>
</div>
<div class="tarjeta velo"><span class="ico">☁️</span><b>De lo que más pedisteis</b>La nube fue el tema más votado en el cuestionario. Y en el que más gente marcó «no sé hacerlo».</div>
</div>

---

<!-- _class: pasos -->

# Lo que vamos a ver

1. **Qué es la nube**: dónde están vuestras cosas y cuánto ocupan
2. **Vuestras fotos**: a salvo, fáciles de encontrar y sin llenar el móvil
3. **La nube lista**: buscar por lo que sale en la foto y otros trucos
4. **Los papeles de casa**: escanear, guardar, rellenar y enviar

---

<!-- _class: modulo -->
<!-- _header: '' -->

# I

## Qué es la nube

---

<!-- _class: pregunta -->

# ¿Qué es la nube?

Antes de verlo: ¿qué os imagináis?

---

# La nube es el ordenador de otro

<div class="dos">
<div class="tarjeta con-foto tinta"><img src="img/fotos/centrodatos.jpg" style="height:170px"><b>Un centro de datos</b><p>Naves llenas de ordenadores, encendidos día y noche.</p></div>
<div>
<ul>
<li>Vuestras fotos <strong>salen del móvil</strong> por internet</li>
<li>Se guardan en los ordenadores de <strong>Google, Apple o Microsoft</strong></li>
<li>Desde cualquier aparato con vuestra cuenta, <strong>las volvéis a ver</strong></li>
</ul>
</div>
</div>
<div class="aviso">☁️ «La nube»: no importa en qué ordenador exacto están, solo que están.</div>
<div class="credito">Foto: BalticServers.com (CC BY-SA 3.0) · Wikimedia Commons</div>

---

# El dinero: ¿en el colchón o en el banco?

<div class="rejilla-2">
<div class="tarjeta sol"><span class="ico">🛏️</span><b>En el colchón: solo en el móvil</b>Lo tenéis a mano y sin internet. Pero si se pierde, se rompe o se moja, se pierde todo.</div>
<div class="tarjeta"><span class="ico">🏦</span><b>En el banco: en la nube</b>Está a salvo aunque perdáis el móvil, y lo sacáis desde cualquier sitio… con vuestra <strong>llave</strong>.</div>
</div>
<div class="aviso">🔑 La llave es vuestra <strong>cuenta</strong>: correo y contraseña. Sin ella, no hay manera de entrar.</div>

---

# Ya la usáis, aunque no lo sepáis

<div class="rejilla-3 compacta">
<div class="tarjeta"><span class="ico">✉️</span><b>El correo</b>Gmail, Outlook… Los mensajes no están en el móvil: los leéis desde la nube</div>
<div class="tarjeta sol"><span class="ico">📷</span><b>Las fotos</b>Si al cambiar de móvil aparecieron solas, estaban en la nube</div>
<div class="tarjeta tinta"><span class="ico">👥</span><b>Los contactos</b>Guardados en vuestra cuenta de Google o de Apple</div>
<div class="tarjeta alerta"><span class="ico">💬</span><b>WhatsApp</b>Puede guardar una copia de los chats en Google Drive o en iCloud</div>
<div class="tarjeta"><span class="ico">🎬</span><b>Series y música</b>Netflix o Spotify: no se descargan, se ven desde la nube</div>
<div class="tarjeta velo"><span class="ico">🤖</span><b>La IA</b>Gemini o ChatGPT funcionan en sus centros de datos, no en el móvil</div>
</div>

---

<!-- _class: pregunta -->

# ¿Cuántas fotos creéis que tenéis en el móvil?

Mirad en la app de Fotos o la Galería: ¿quién tiene más?

---

# ¿Cuánto ocupan las cosas?

<div class="rejilla-4">
<div class="tarjeta"><b>KB</b>Kilobyte. Un mensaje de texto, una lista de la compra</div>
<div class="tarjeta sol"><b>MB</b>Megabyte = 1.000 KB. Una foto, una canción</div>
<div class="tarjeta tinta"><b>GB</b>Gigabyte = 1.000 MB. Una película, miles de fotos</div>
<div class="tarjeta alerta"><b>TB</b>Terabyte = 1.000 GB. Todas las fotos de una familia en una vida</div>
</div>
<div class="aviso">📏 Igual que el gramo, el kilo y la tonelada: cada paso es 1.000 veces más.</div>

---

# Lo que ocupa cada cosa, más o menos

<div class="barras grandes pesos">
<div class="barra"><span>Un audio de WhatsApp<small>De un minuto</small></span><span class="pista"><i style="width:1%"></i></span><span class="pc">0,2 MB</span></div>
<div class="barra"><span>Una carta escaneada<small>En PDF, una hoja</small></span><span class="pista"><i style="width:1%"></i></span><span class="pc">0,5 MB</span></div>
<div class="barra"><span>Una foto del móvil<small>Normal, sin zoom</small></span><span class="pista"><i style="width:2%"></i></span><span class="pc">3 MB</span></div>
<div class="barra top"><span>Un minuto de vídeo<small>Con la calidad que trae el móvil</small></span><span class="pista"><i style="width:40%"></i></span><span class="pc">130 MB</span></div>
<div class="barra top"><span>Un minuto de vídeo en 4K<small>La calidad más alta</small></span><span class="pista"><i style="width:100%"></i></span><span class="pc">350 MB</span></div>
</div>
<div class="aviso">🎥 Lo que llena el móvil y la nube son <strong>los vídeos</strong>: un minuto ocupa como 40 fotos.</div>
<div class="credito">Valores aproximados: dependen del móvil y de sus ajustes</div>

---

# 15 GB: ¿eso es mucho o poco?

<div class="rejilla-3">
<div class="tarjeta"><span class="ico">📷</span><b>Unas 5.000 fotos</b>Si solo guardáis fotos</div>
<div class="tarjeta sol"><span class="ico">🎥</span><b>Unas 2 horas de vídeo</b>Si solo guardáis vídeos</div>
<div class="tarjeta tinta"><span class="ico">📄</span><b>Unos 30.000 papeles</b>Si solo guardáis cartas escaneadas</div>
</div>
<div class="aviso">🧮 15 GB es lo que da Google gratis. Con las fotos de los nietos y algún vídeo, se llena antes de lo que parece.</div>

---

# Dos almacenes distintos

<div class="rejilla-2">
<div class="tarjeta sol"><span class="ico">📱</span><b>La memoria del móvil</b>Viene con el aparato: 64, 128 o 256 GB. Cuando se llena, el móvil no deja hacer fotos ni instalar apps.</div>
<div class="tarjeta"><span class="ico">☁️</span><b>El espacio en la nube</b>Va con vuestra cuenta, no con el móvil: 15 GB en Google, 5 GB en Apple. Cuando se llena, deja de hacer copia.</div>
</div>
<div class="aviso">⚠️ Son dos avisos distintos: «memoria del móvil llena» y «almacenamiento de la cuenta lleno». Cada uno se arregla de una forma.</div>

---

<!-- _class: pregunta -->

# Si borro una foto del móvil, ¿se borra de la nube?

Votad: sí, no o depende.

---

# Copia de seguridad y sincronización

<div class="rejilla-2">
<div class="tarjeta tinta"><span class="ico">🗄️</span><b>Copia de seguridad</b>Una fotocopia guardada en otro sitio. Si se estropea el original, tenéis la copia.<span style="display:block;margin-top:12px;color:var(--ual);font-weight:800">Ej.: la copia de WhatsApp</span></div>
<div class="tarjeta sol"><span class="ico">🔄</span><b>Sincronización</b>El mismo álbum visto desde varios sitios. Lo que cambiáis en uno, cambia en todos.<span style="display:block;margin-top:12px;color:var(--ual);font-weight:800">Ej.: Google Fotos y Fotos de iCloud</span></div>
</div>
<div class="aviso">💡 La respuesta era «depende»: en Google Fotos y en iCloud, si borráis en el móvil, <strong>se borra también en la nube</strong>.</div>

---

<!-- _class: riesgo -->

# Lo que se borra en un sitio, se borra en todos

<div class="cadena">
<div class="tarjeta"><span class="ico">🗑️</span><b>Lo borráis</b>Del móvil, «para hacer sitio»: las fotos de 2019</div>
<div class="flecha">➜</div>
<div class="tarjeta"><span class="ico">☁️</span><b>Se va de la nube</b>Y de la tableta, y del ordenador</div>
<div class="flecha">➜</div>
<div class="tarjeta"><span class="ico">⏳</span><b>A la papelera</b>Google las guarda 60 días; Apple, 30. Después, adiós</div>
</div>

> Para hacer sitio en el móvil **no se borra**: se usa «Liberar espacio».

---

# La regla de los dos sitios

<div class="cadena">
<div class="tarjeta sol"><span class="ico">📱</span><b>En el móvil</b>Para verlo a mano</div>
<div class="flecha">+</div>
<div class="tarjeta"><span class="ico">☁️</span><b>En la nube</b>Para que no se pierda</div>
<div class="flecha">+</div>
<div class="tarjeta tinta"><span class="ico">💾</span><b>Y lo más valioso, en un tercero</b>Un disco o un pendrive en casa, para las fotos de toda la vida</div>
</div>
<div class="aviso">📌 Lo que solo está en un sitio, no está a salvo.</div>

---

<!-- _class: pregunta -->

# ¿Qué cuenta tenéis en el móvil: Google o Apple?

¿Y sabéis su contraseña? Sin ella, la nube no sirve.

---

# Quién os da espacio en la nube

<table class="servicios">
<tr><th></th><th>Gratis</th><th>Va unido a…</th></tr>
<tr><td><img src="img/logo-google.png">Google</td><td>15 GB</td><td>Gmail, Google Fotos y Drive, todo junto</td></tr>
<tr><td><img src="img/logo-apple.png">Apple · iCloud</td><td>5 GB</td><td>Fotos, copia del iPhone, iCloud Drive</td></tr>
<tr><td><img src="img/logo-microsoft.png">Microsoft · OneDrive</td><td>5 GB</td><td>Outlook, Word y Windows</td></tr>
<tr><td><img src="img/logo-ual.png">Cuenta de la UAL</td><td>150 GB</td><td>Drive. Y otros 150 GB en OneDrive. Para clase</td></tr>
</table>
<div class="aviso">🧩 En Google los 15 GB se reparten: si el correo ocupa mucho, quedan menos para fotos.</div>

---

# Android y iPhone: dónde va cada cosa

<div class="dos">
<div class="tarjeta and"><div class="sistema"><img src="img/logo-android.png">Android</div>
<ol>
<li>Fotos: <strong>Google Fotos</strong></li>
<li>Papeles: <strong>Google Drive</strong></li>
<li>Contactos: <strong>la cuenta de Google</strong></li>
<li>WhatsApp: copia en <strong>Google Drive</strong></li>
</ol></div>
<div class="tarjeta ios"><div class="sistema"><img src="img/logo-apple.png">iPhone</div>
<ol>
<li>Fotos: <strong>Fotos de iCloud</strong></li>
<li>Papeles: <strong>iCloud Drive</strong> (app Archivos)</li>
<li>Contactos: <strong>la cuenta de Apple</strong></li>
<li>WhatsApp: copia en <strong>iCloud</strong></li>
</ol></div>
</div>
<div class="aviso">🍏 En el iPhone también podéis usar Google Fotos y Drive: muchos lo hacen porque dan más espacio gratis.</div>

---

# Cuando no basta: los planes de pago

<div class="rejilla-2">
<div class="tarjeta"><b><img src="img/logo-google.png" style="height:34px;vertical-align:-6px;margin-right:10px">Google One</b>100 GB: 1,99&nbsp;€ al mes<br>400 GB: 4,99&nbsp;€ al mes<br>2 TB: 9,99&nbsp;€ al mes<br><small>Los dos grandes, con más Gemini. Y en familia</small></div>
<div class="tarjeta tinta"><b><img src="img/logo-apple.png" style="height:34px;vertical-align:-6px;margin-right:10px">iCloud+</b>50 GB: 0,99&nbsp;€ al mes<br>200 GB: 2,99&nbsp;€ al mes<br>2 TB: 9,99&nbsp;€ al mes<br><small>También se puede compartir en familia</small></div>
</div>
<div class="aviso">💡 Antes de pagar, mirad qué ocupa: suelen ser vídeos o adjuntos enormes.</div>
<div class="credito">Precios en España con impuestos · one.google.com y support.apple.com · diciembre de 2026</div>

---

# ¿Y dónde están mis datos?

<div class="rejilla-3">
<div class="tarjeta"><span class="ico">🇺🇸</span><b>Empresas de EE. UU.</b>Google, Apple y Microsoft. Muchos de sus centros de datos están en Europa.</div>
<div class="tarjeta sol"><span class="ico">🇪🇺</span><b>Con leyes europeas</b>El Reglamento de Protección de Datos os protege: podéis pedir ver o borrar lo vuestro.</div>
<div class="tarjeta tinta"><span class="ico">🔒</span><b>Cifrado</b>Viaja y se guarda «en clave». Quien lo intercepte por el camino no puede leerlo.</div>
</div>
<div class="aviso">🤔 Como vimos con la IA: mirad siempre <strong>quién está detrás</strong> de una app antes de darle vuestras fotos.</div>

---

<!-- _class: riesgo -->

# Sin la llave, no se entra

<div class="rejilla-3">
<div class="tarjeta"><span class="ico">🔑</span><b>Solo 6 de 13</b>En el cuestionario, menos de la mitad sabía la contraseña de su cuenta de Google o Apple</div>
<div class="tarjeta"><span class="ico">📱</span><b>Móvil nuevo</b>Para recuperar las fotos en otro móvil, os la pedirá. Sin ella, no hay fotos</div>
<div class="tarjeta"><span class="ico">🆘</span><b>Recuperarla</b>Hace falta el teléfono o el correo de recuperación al día, como vimos en el tema 1</div>
</div>

> Apuntad la contraseña en un papel y guardadlo en casa, **nunca** en el móvil ni en la cartera.

---

<!-- _class: riesgo -->

# «Su almacenamiento está lleno»

<div class="dos">
<div class="chat">
<div class="burbuja ia mal"><small>iCloud · Aviso</small>Su almacenamiento está lleno. Sus fotos se eliminarán hoy. Amplíe GRATIS aquí: icloud-ampliar.com</div>
</div>
<div class="rejilla-2 compacta" style="grid-template-columns:1fr">
<div class="tarjeta"><span class="ico">⏰</span><b>Prisa</b>«Se eliminarán hoy»</div>
<div class="tarjeta"><span class="ico">🔗</span><b>Un enlace raro</b>No es apple.com ni google.com</div>
</div>
</div>

> Google y Apple **no borran** vuestras fotos de un día para otro: dejan de hacer copia. Mirad el espacio desde **Ajustes**, nunca desde un enlace.

---

<!-- _class: pregunta -->

# Manos a la obra: ¿cuánto espacio os queda?

Primero en la memoria del móvil, luego en la nube.

---

# 1 · La memoria del móvil

<div class="dos">
<div class="tarjeta and"><div class="sistema"><img src="img/logo-android.png">Android</div>
<ol>
<li>Abrid <strong>Ajustes</strong></li>
<li>Buscad <strong>almacenamiento</strong></li>
<li>Mirad cuánto está ocupado y qué ocupa más</li>
</ol></div>
<div class="tarjeta ios"><div class="sistema"><img src="img/logo-apple.png">iPhone</div>
<ol>
<li>Abrid <strong>Ajustes</strong> <span class="ruta">›</span> <strong>General</strong></li>
<li>Tocad <strong>Almacenamiento del iPhone</strong></li>
<li>Mirad cuánto está ocupado y qué ocupa más</li>
</ol></div>
</div>
<div class="aviso">🔎 Si no lo encontráis, usad la lupa de Ajustes, como en el tema 1.</div>

---

# 2 · El espacio en la nube

<div class="dos">
<div class="tarjeta and"><div class="sistema"><img src="img/logo-android.png">Android</div>
<ol>
<li>Abrid <strong>Google Fotos</strong> o <strong>Drive</strong></li>
<li>Tocad <strong>vuestra foto</strong>, arriba a la derecha</li>
<li>Leed «… de 15 GB usados»</li>
</ol></div>
<div class="tarjeta ios"><div class="sistema"><img src="img/logo-apple.png">iPhone</div>
<ol>
<li>Abrid <strong>Ajustes</strong></li>
<li>Tocad <strong>vuestro nombre</strong>, arriba</li>
<li>Tocad <strong>iCloud</strong> y mirad la barra de colores</li>
</ol></div>
</div>
<div class="aviso">✍️ Apuntadlo en un papel: lo volveremos a mirar al final del tema.</div>

---

# ¿Qué habéis encontrado?

<div class="rejilla-3 compacta">
<div class="tarjeta"><span class="ico">📱</span><b>Móvil casi lleno</b>Enseguida liberamos espacio sin perder nada</div>
<div class="tarjeta sol"><span class="ico">☁️</span><b>Nube casi llena</b>Vemos qué ocupa: muchas veces es el correo</div>
<div class="tarjeta tinta"><span class="ico">0️⃣</span><b>Nube a cero</b>Puede que no se esté haciendo copia. ¡Lo activamos!</div>
<div class="tarjeta alerta"><span class="ico">🔑</span><b>Me pide contraseña</b>Es el momento de recuperarla, con calma</div>
<div class="tarjeta"><span class="ico">👥</span><b>Dos cuentas</b>¿En cuál están las fotos? Lo miramos juntos</div>
<div class="tarjeta velo"><span class="ico">🤔</span><b>¿Y vosotros?</b>¿Algo que no esperabais?</div>
</div>

---


<!-- _class: resumen -->

# Para recordar: la nube

1. La nube son **los ordenadores de otro**: se entra con **vuestra cuenta**
2. Lo que llena el móvil y la nube son **los vídeos**
3. **Memoria del móvil** y **espacio de la cuenta** son cosas distintas
4. Fotos sincronizadas: **lo que se borra en uno, se borra en todos**
5. Lo importante, **en dos sitios**. Y la contraseña, **apuntada en casa**

---

<!-- _class: modulo -->
<!-- _header: '' -->

# II

## Vuestras fotos, a salvo

---

<!-- _class: pregunta -->

# ¿Se está haciendo copia de vuestras fotos?

¿Sí, no o no tengo ni idea? Ahora lo comprobamos.

---

# Dos apps para la copia de las fotos

<div class="dos">
<div class="tarjeta and"><div class="sistema"><img src="img/logo-android.png">Android</div><b>Google Fotos</b>Viene instalada. Guarda la copia en vuestra cuenta de Google, con los 15 GB gratis.</div>
<div class="tarjeta ios"><div class="sistema"><img src="img/logo-apple.png">iPhone</div><b>Fotos, con iCloud</b>La app de siempre. Guarda la copia en vuestra cuenta de Apple, con 5 GB gratis.</div>
</div>
<div class="aviso">🍏 En el iPhone, si los 5 GB no llegan, podéis instalar Google Fotos y usar los 15 GB de Google.</div>

---

# Activar la copia

<div class="dos">
<div class="tarjeta and"><div class="sistema"><img src="img/logo-android.png">Android</div>
<ol>
<li>Abrid <strong>Google Fotos</strong></li>
<li>Tocad <strong>vuestra foto</strong>, arriba a la derecha</li>
<li>Tocad <strong>Activar copia de seguridad</strong></li>
</ol></div>
<div class="tarjeta ios"><div class="sistema"><img src="img/logo-apple.png">iPhone</div>
<ol>
<li>Abrid <strong>Ajustes</strong> <span class="ruta">›</span> <strong>vuestro nombre</strong></li>
<li>Tocad <strong>iCloud</strong> <span class="ruta">›</span> <strong>Fotos</strong></li>
<li>Activad <strong>Sincronizar este iPhone</strong></li>
</ol></div>
</div>
<div class="aviso">📶 La primera copia tarda: dejad el móvil enchufado y con wifi una noche.</div>

---

# ¿Está hecha? Cómo comprobarlo

<div class="rejilla-3">
<div class="tarjeta"><span class="ico">✅</span><b>Todo bien</b>Al tocar vuestra foto en Google Fotos pone «Copia de seguridad completada»</div>
<div class="tarjeta alerta"><span class="ico">🚫</span><b>Nube tachada</b>Una foto con una nube tachada encima todavía <strong>no</strong> está en la nube</div>
<div class="tarjeta tinta"><span class="ico">🖥️</span><b>La prueba de oro</b>Entrad en photos.google.com o icloud.com desde el PC: si la foto de hoy está, hay copia</div>
</div>

---

# La calidad de la copia

<div class="rejilla-2">
<div class="tarjeta sol"><span class="ico">🪶</span><b>Ahorro de almacenamiento</b>Guarda las fotos un poco comprimidas. Se ven igual de bien en el móvil y en la tele, y ocupan menos.</div>
<div class="tarjeta"><span class="ico">💎</span><b>Calidad original</b>Tal cual las hizo el móvil. Solo hace falta si vais a imprimirlas en grande.</div>
</div>
<div class="aviso">💡 Para casi todos, <strong>Ahorro de almacenamiento</strong>: los 15 GB duran mucho más. Está en Google Fotos <span class="ruta">›</span> Ajustes <span class="ruta">›</span> Copia de seguridad.</div>

---

# Liberar espacio sin perder nada

<div class="dos">
<div class="tarjeta and"><div class="sistema"><img src="img/logo-android.png">Android</div>
<ol>
<li>En <strong>Google Fotos</strong>, tocad <strong>vuestra foto</strong></li>
<li>Tocad <strong>Liberar espacio</strong></li>
<li>Se borra del móvil <strong>solo lo que ya tiene copia</strong></li>
</ol></div>
<div class="tarjeta ios"><div class="sistema"><img src="img/logo-apple.png">iPhone</div>
<ol>
<li>Abrid <strong>Ajustes</strong> <span class="ruta">›</span> <strong>vuestro nombre</strong> <span class="ruta">›</span> <strong>iCloud</strong> <span class="ruta">›</span> <strong>Fotos</strong></li>
<li>Elegid <strong>Optimizar almacenamiento del iPhone</strong></li>
<li>Las fotos grandes quedan <strong>en iCloud</strong></li>
</ol></div>
</div>
<div class="aviso">🧹 Es seguro: siguen en la nube. Lo peligroso es borrarlas a mano.</div>

---

<!-- _class: riesgo -->

# La papelera: la última oportunidad

<div class="rejilla-3">
<div class="tarjeta"><span class="ico">🗑️</span><b>Google Fotos</b>Lo borrado se guarda <strong>60 días</strong> en la Papelera, en la pestaña Colecciones</div>
<div class="tarjeta"><span class="ico">🍏</span><b>iPhone</b>Se guarda <strong>30 días</strong> en «Eliminado», dentro de Utilidades</div>
<div class="tarjeta"><span class="ico">⏳</span><b>Después</b>Se borra para siempre, del móvil y de la nube</div>
</div>

> ¿Habéis borrado algo sin querer? Id a la papelera **antes de que pase un mes** y tocad **Restaurar**.

---

# Álbumes: las fotos de la boda, juntas

<div class="cadena">
<div class="tarjeta"><span class="ico">✔️</span><b>Elegid</b>Mantened el dedo sobre una foto y tocad las demás</div>
<div class="flecha">➜</div>
<div class="tarjeta sol"><span class="ico">➕</span><b>Añadid</b>Tocad <strong>Añadir a</strong> <span class="ruta">›</span> <strong>Álbum</strong> y ponedle nombre</div>
<div class="flecha">➜</div>
<div class="tarjeta tinta"><span class="ico">📒</span><b>Listo</b>Las fotos no se mueven ni se copian: el álbum solo las agrupa</div>
</div>
<div class="aviso">❤️ Truco rápido: tocad el <strong>corazón</strong> de una foto y irá a Favoritos.</div>

---

# Compartir un álbum con la familia

<div class="rejilla-3">
<div class="tarjeta"><span class="ico">🔗</span><b>Un enlace</b>En el álbum, tocad <strong>Compartir</strong> y enviad el enlace por WhatsApp</div>
<div class="tarjeta sol"><span class="ico">👨‍👩‍👧</span><b>Todos aportan</b>Cada uno puede añadir sus fotos: las de la boda, desde todos los móviles</div>
<div class="tarjeta tinta"><span class="ico">📏</span><b>Sin perder calidad</b>Mejor que mandar 50 fotos por WhatsApp, que las comprime</div>
</div>
<div class="aviso">🔒 Quien tenga el enlace, ve el álbum. Compartidlo solo con la familia.</div>

---

<!-- _class: riesgo -->

# Cambiar de móvil sin perder nada

<div class="rejilla-4 compacta">
<div class="tarjeta"><span class="ico">🔑</span><b>La contraseña</b>De vuestra cuenta de Google o de Apple. Sin ella, nada</div>
<div class="tarjeta"><span class="ico">📷</span><b>Las fotos</b>Comprobad que la copia está completa</div>
<div class="tarjeta"><span class="ico">👥</span><b>Los contactos</b>Que estén en la cuenta, no solo en el móvil</div>
<div class="tarjeta"><span class="ico">💬</span><b>WhatsApp</b>Ajustes <span class="ruta">›</span> Chats <span class="ruta">›</span> Copia de seguridad <span class="ruta">›</span> Guardar</div>
</div>

> El móvil viejo **no se borra ni se regala** hasta comprobar que todo está en el nuevo.

---

<!-- _class: modulo -->
<!-- _header: '' -->

# III

## La nube lista

---

<!-- _class: pregunta -->

# ¿Cuánto tardáis en encontrar una foto con un perro?

Probad ahora, bajando con el dedo. Que alguien cuente el tiempo.

---

# Buscar por lo que sale en la foto

<div class="dos">
<div class="buscadores">
<div class="buscador">🔍 perro</div>
<div class="buscador">🔍 playa</div>
<div class="buscador">🔍 tarta de cumpleaños</div>
<div class="buscador">🔍 nieve en Granada</div>
</div>
<div class="tarjeta"><span class="ico">🤖</span><b>La IA ha mirado vuestras fotos</b>Como vimos en el tema 2, sabe <strong>clasificar</strong>: reconoce perros, playas o tartas sin que nadie las etiquete.</div>
</div>
<div class="aviso">🔎 En Google Fotos, la pestaña <strong>Buscar</strong>. En el iPhone, la <strong>lupa</strong> de la app Fotos.</div>

---

# Buscar por el texto que aparece

<div class="rejilla-3">
<div class="tarjeta"><span class="ico">🪪</span><b>«DNI»</b>La foto que le hicisteis al carné para un trámite</div>
<div class="tarjeta sol"><span class="ico">🍳</span><b>«Receta»</b>La foto del recetario de la abuela</div>
<div class="tarjeta tinta"><span class="ico">🍽️</span><b>«Casa Pepe»</b>El restaurante del cartel de aquel viaje</div>
</div>
<div class="aviso">📝 La IA también <strong>lee</strong> las fotos: si una palabra sale escrita, la encuentra.</div>

---

# Caras y mascotas

<div class="dos">
<div class="tarjeta sol"><span class="ico">👧</span><b>Todas las fotos de la nieta</b>El móvil agrupa las caras que se parecen. Le ponéis un nombre una vez y luego basta con buscarlo.</div>
<div class="tarjeta"><span class="ico">🐕</span><b>Y las del perro</b>También reconoce a las mascotas, cada una por separado.</div>
</div>
<div class="aviso">⚙️ En Google Fotos hay que activar los <strong>Grupos de caras</strong> en Ajustes. En el iPhone sale solo, en <strong>Personas y mascotas</strong>.</div>

---

# Preguntarle a vuestras fotos

<div class="dos" style="align-items:center">
<div class="chat">
<div class="burbuja yo">¿Cómo se llamaba el restaurante donde comimos en Granada?</div>
<div class="burbuja ia">Fue en «Casa Pepe», el 14 de mayo. Aquí tienes las tres fotos de la comida.</div>
</div>
<div class="tarjeta tinta"><span class="ico">✨</span><b>Pregunta a Fotos</b>Gemini dentro de Google Fotos: se le pregunta con frases, como a una persona. En el iPhone 15 Pro o posterior, la app Fotos también entiende frases.</div>
</div>
<div class="aviso">🧪 Está llegando a España poco a poco y es para mayores de 18. Si no os sale, aún no ha llegado a vuestro móvil.</div>

---

# Copiar el texto de una foto

<div class="cadena">
<div class="tarjeta"><span class="ico">📸</span><b>Foto a un cartel</b>Un teléfono, una dirección, un horario</div>
<div class="flecha">➜</div>
<div class="tarjeta sol"><span class="ico">👆</span><b>Tocad el texto</b>Con <strong>Lens</strong> en Android o <strong>Texto en vivo</strong> en el iPhone</div>
<div class="flecha">➜</div>
<div class="tarjeta tinta"><span class="ico">📞</span><b>Usadlo</b>Llamar, copiarlo en WhatsApp o traducirlo</div>
</div>
<div class="aviso">🌍 Sirve también para traducir el menú de un restaurante en el extranjero.</div>

---

# Recuerdos que se hacen solos

<div class="rejilla-3">
<div class="tarjeta"><span class="ico">📅</span><b>«Hace 5 años»</b>Arriba en Google Fotos y en «Para ti» en el iPhone: las fotos de un día como hoy</div>
<div class="tarjeta sol"><span class="ico">🎞️</span><b>Vídeos con música</b>Juntan las fotos de un viaje o de una persona en un vídeo corto</div>
<div class="tarjeta tinta"><span class="ico">🖼️</span><b>Collages</b>Varias fotos en una, lista para mandar por WhatsApp</div>
</div>
<div class="aviso">🎁 Un vídeo de recuerdos de la familia es un regalo estupendo para los nietos.</div>

---

# Retocar una foto pidiéndolo con palabras

<div class="rejilla-3">
<div class="tarjeta"><span class="ico">🧽</span><b>Borrar lo que sobra</b>«Quita a esa persona del fondo» o «quita el cable de la luz»</div>
<div class="tarjeta sol"><span class="ico">💡</span><b>Arreglar la luz</b>«Aclara la foto», «quita el reflejo de las gafas»</div>
<div class="tarjeta tinta"><span class="ico">📱</span><b>Dónde</b>En Google Fotos, en Android. En el iPhone 15 Pro o posterior, la herramienta <strong>Limpiar</strong></div>
</div>
<div class="aviso">🔙 Siempre se puede volver atrás: tocad <strong>Deshacer</strong> o guardad el retoque como copia.</div>

---

<!-- _class: riesgo -->

# Una foto retocada ya no es la foto real

<div class="rejilla-3">
<div class="tarjeta"><span class="ico">🎭</span><b>Lo que pasó y lo que no</b>Si quitáis a alguien de la foto, ese día también estaba allí</div>
<div class="tarjeta"><span class="ico">🏷️</span><b>Queda marcada</b>Google apunta en los detalles que la foto se ha editado con IA</div>
<div class="tarjeta"><span class="ico">👀</span><b>Y al revés</b>Por eso, una foto que os llega ya no demuestra nada. Lo vimos en el tema 2</div>
</div>

> Guardad **siempre** la foto original. El retoque, como copia.

---

# Las fotos de papel, a la nube

<div class="cadena">
<div class="tarjeta"><span class="ico">📒</span><b>El álbum de toda la vida</b>Las fotos en papel, que se estropean y no tienen copia</div>
<div class="flecha">➜</div>
<div class="tarjeta sol"><span class="ico">📲</span><b>FotoScan</b>App gratuita de Google: quita los brillos y recorta la foto sola</div>
<div class="flecha">➜</div>
<div class="tarjeta tinta"><span class="ico">☁️</span><b>A Google Fotos</b>Con copia, para buscar y compartir con la familia</div>
</div>
<div class="aviso">👵 Un buen plan de domingo con los nietos: escanear juntos el álbum de la boda.</div>

---

<!-- _class: riesgo -->

# Lo listo también mira

<div class="rejilla-3">
<div class="tarjeta"><span class="ico">🔍</span><b>Para buscar, mira</b>Para encontrar «perro», la IA tiene que mirar todas vuestras fotos</div>
<div class="tarjeta"><span class="ico">🍏</span><b>Apple</b>Lo hace casi todo dentro del iPhone, sin mandar las fotos fuera</div>
<div class="tarjeta"><span class="ico">🔤</span><b>Google</b>Lo hace en su nube. Dice que no lo usa para anuncios. Las caras y Gemini se pueden apagar en Ajustes</div>
</div>

> Las funciones listas se **pueden apagar**. Decidid vosotros qué os compensa.

---

# Concurso: ¿quién lo encuentra antes?

<div class="rejilla-3 compacta">
<div class="tarjeta"><span class="ico">🐕</span><b>1 · Un perro</b>Con la búsqueda, no con el dedo</div>
<div class="tarjeta sol"><span class="ico">🪧</span><b>2 · Un cartel</b>Buscad una palabra que salga escrita</div>
<div class="tarjeta tinta"><span class="ico">📅</span><b>3 · La más antigua</b>¿De qué año es?</div>
<div class="tarjeta alerta"><span class="ico">👤</span><b>4 · Una persona</b>Ponedle nombre a una cara</div>
<div class="tarjeta"><span class="ico">📒</span><b>5 · Un álbum</b>Con las fotos de ese viaje</div>
<div class="tarjeta velo"><span class="ico">🏆</span><b>¡Comparad!</b>¿Cuánto habéis tardado ahora?</div>
</div>

---

<!-- _class: modulo -->
<!-- _header: '' -->

# IV

## Los papeles de casa

---

<!-- _class: pregunta -->

# ¿Dónde guardáis los papeles importantes?

¿En un cajón, en una carpeta, en el móvil…?

---

# Google Drive: un archivador en la nube

<div class="dos">
<div class="tarjeta"><b><img src="img/logo-drive.png" style="height:34px;vertical-align:-6px;margin-right:10px">Google Drive</b>Carpetas y papeles, igual que en un archivador. Lo veis desde el móvil y desde cualquier ordenador.</div>
<div>
<ul>
<li>En el <strong>PC del aula</strong>: drive.google.com, con la cuenta de la UAL</li>
<li>En el <strong>móvil</strong>: la app Google Drive</li>
<li>En el <strong>iPhone</strong>, también la app <strong>Archivos</strong>, con iCloud Drive</li>
</ul>
</div>
</div>
<div class="aviso">🔐 Recordad la regla de oro del tema 1: en el aula, para practicar. Los papeles de verdad, en vuestra cuenta personal.</div>

---

<!-- _class: pasos -->

# Ordenar Drive, paso a paso

<style scoped>section.pasos ol > li { font-size: 0.84em; }</style>

1. **Nueva carpeta**<br>Botón <strong>+ Nuevo</strong> <span class="ruta">›</span> Carpeta: «Casa», «Salud», «Banco»
2. **Subir un papel**<br>Arrastrad el archivo a la carpeta, o + Nuevo <span class="ruta">›</span> Subir archivo
3. **Cambiar el nombre**<br>Tres puntos <span class="ruta">›</span> Cambiar nombre: «Recibo luz enero 2026»
4. **Buscar**<br>Escribid arriba una palabra: Drive busca en los nombres y dentro de los papeles

---

# Escanear un papel con el móvil

<div class="dos">
<div class="tarjeta and"><div class="sistema"><img src="img/logo-android.png">Android</div>
<ol>
<li>Abrid <strong>Google Drive</strong></li>
<li>Tocad el botón de la <strong>cámara</strong> o <strong>+ Nuevo</strong> <span class="ruta">›</span> <strong>Escanear</strong></li>
<li>Haced la foto, recortad y <strong>Guardar</strong></li>
</ol></div>
<div class="tarjeta ios"><div class="sistema"><img src="img/logo-apple.png">iPhone</div>
<ol>
<li>Abrid <strong>Notas</strong> y cread una nota</li>
<li>Tocad el <strong>clip</strong> o la cámara <span class="ruta">›</span> <strong>Escanear documentos</strong></li>
<li>Haced la foto y <strong>Guardar</strong></li>
</ol></div>
</div>
<div class="aviso">📄 Sale un <strong>PDF</strong>, recto y legible, mucho mejor que una foto. Poned el papel sobre una mesa oscura.</div>

---

# Drive también es listo

<div class="rejilla-3">
<div class="tarjeta"><span class="ico">🔎</span><b>Lee los papeles</b>Buscad «IBI» y encuentra el recibo escaneado, aunque se llame «Escaneo 3»</div>
<div class="tarjeta sol"><span class="ico">🤖</span><b>Pedidle a Gemini</b>Adjuntad el PDF en Gemini: «Explícame este papel con palabras sencillas»</div>
<div class="tarjeta tinta"><span class="ico">📋</span><b>Resúmenes</b>«¿Qué tengo que pagar y antes de qué fecha?»</div>
</div>
<div class="aviso">🎓 Como en el tema 2: con la cuenta de la UAL, lo que subáis a Gemini no se usa para entrenarlo. Y lo importante, comprobadlo vosotros.</div>

---

# Rellenar y firmar un PDF

<div class="rejilla-3">
<div class="tarjeta and"><div class="sistema"><img src="img/logo-android.png">Android</div>Abrid el PDF con <strong>Drive</strong> y tocad el <strong>lápiz</strong>: escribid en las casillas o firmad con el dedo</div>
<div class="tarjeta ios"><div class="sistema"><img src="img/logo-apple.png">iPhone</div>Abrid el PDF con <strong>Archivos</strong> y tocad el <strong>rotulador</strong>: texto y firma</div>
<div class="tarjeta tinta"><span class="ico">🖥️</span><b>En el PC</b>Abrid el PDF con Chrome o Edge: los formularios se rellenan escribiendo</div>
</div>
<div class="aviso">✍️ Una firma con el dedo vale para una autorización del colegio, no para Hacienda: ahí hace falta Cl@ve o el certificado digital.</div>

---

# Enviar un papel: adjunto o enlace

<div class="rejilla-2">
<div class="tarjeta"><span class="ico">📎</span><b>Adjunto</b>Va una copia dentro del correo o del WhatsApp. Si luego lo cambiáis, no se entera.</div>
<div class="tarjeta sol"><span class="ico">🔗</span><b>Enlace</b>Mandáis la dirección del papel en Drive. Sirve para cosas grandes: vídeos o muchas fotos.</div>
</div>
<div class="aviso">💬 En WhatsApp, mandad los papeles con <strong>📎 › Documento</strong>, no como foto: así no pierden calidad.</div>

---

<!-- _class: riesgo -->

# ¿Quién puede verlo?

<div class="rejilla-3">
<div class="tarjeta"><span class="ico">🔒</span><b>Restringido</b>Solo las personas que añadáis con su correo. Lo más seguro</div>
<div class="tarjeta"><span class="ico">🌐</span><b>Cualquiera con el enlace</b>Si el enlace se reenvía, lo ve cualquiera. Nunca para el DNI o la salud</div>
<div class="tarjeta"><span class="ico">✏️</span><b>Lector o editor</b>Lector solo mira. Editor puede cambiarlo… y borrarlo</div>
</div>

> En Drive, **Compartir** os dice quién lo ve. Y desde ahí se le **quita el acceso** cuando ya no haga falta.

---

# Ejercicio final: la carpeta de casa

<div class="rejilla-3 compacta">
<div class="tarjeta"><span class="ico">📁</span><b>1 · Una carpeta</b>«Papeles de casa», en el Drive de la UAL</div>
<div class="tarjeta sol"><span class="ico">📄</span><b>2 · Escanead</b>La factura de la luz del tema 2</div>
<div class="tarjeta tinta"><span class="ico">🏷️</span><b>3 · Un buen nombre</b>Qué es y de qué fecha</div>
<div class="tarjeta alerta"><span class="ico">🔍</span><b>4 · Buscadla</b>Por una palabra que salga dentro</div>
<div class="tarjeta"><span class="ico">🤖</span><b>5 · Gemini</b>Que os la explique en sencillo</div>
<div class="tarjeta velo"><span class="ico">🤝</span><b>6 · Compartid</b>Con un compañero, solo como lector</div>
</div>
<div class="aviso">✍️ Y para terminar: volved a mirar el espacio de vuestra nube y comparadlo con lo que apuntasteis al principio.</div>

---

<!-- _class: resumen -->

# Resumen del tema

1. La nube: **ordenadores de otro**. La llave: **vuestra cuenta**
2. **Comprobad la copia** de las fotos. Para hacer sitio, **Liberar espacio**
3. Buscad por **lo que sale** o **lo que pone**. Lo listo **también mira**
4. Los papeles, **escaneados en PDF**, con buen nombre y en su carpeta
5. Para compartir, **restringido**. El DNI, nunca con un enlace abierto

---

<!-- _class: cierre -->
<!-- _header: '' -->
<!-- _footer: '' -->

Tema 3 · La nube

# ¡Gracias!

## Vuestras cosas, a salvo y a mano

**Para casa:** comprobad que sabéis la contraseña de vuestra cuenta y que la copia de las fotos está completa.
