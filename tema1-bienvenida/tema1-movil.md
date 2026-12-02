---
marp: true
theme: ual
lang: es
size: 16:9
paginate: true
title: 'Primeros pasos en el móvil'
description: 'Taller de Informática'
header: 'Primeros pasos en el móvil'
footer: 'Taller de Informática · Universidad de Mayores · UAL'
---

<style>
.credito { bottom: 74px; }
.ruta { color: var(--ual); font-weight: 900; padding: 0 .12em; }
.num { display: inline-grid; place-items: center; width: 32px; height: 32px; border-radius: 50%; background: var(--sol); color: var(--ual-tinta); font: 900 19px/1 var(--fuente); flex: none; }
.leyenda { font-size: 28px; margin: 0; }
.leyenda > li { margin: 0.34em 0; color: var(--texto); }
.leyenda > li::before { background: var(--sol); color: var(--ual-tinta); }
.rotulo { font-size: 18px !important; font-weight: 800; letter-spacing: .16em; text-transform: uppercase; color: var(--texto-suave) !important; margin: 0 0 12px !important; }
section.pregunta ul { font-size: 38px; font-weight: 700; color: #fff; }
section.pregunta ul > li::marker { color: var(--sol); }
section.pasos ol > li { font-size: 0.86em; }

/* Android a la izquierda y iPhone a la derecha, siempre */
.sistema { display: flex; align-items: center; gap: 14px; font-size: 34px; font-weight: 900; color: var(--ual-tinta); margin: 0 0 10px; line-height: 1; }
.sistema img { height: 40px; width: 40px; object-fit: contain; }
.tarjeta.and { border-top-color: #3a9b57; }
.tarjeta.ios { border-top-color: #3b3f45; }
.tarjeta ol { margin: 0; font-size: 28px; }
.tarjeta ol > li { margin: 0.26em 0; }
.tarjeta.and ol > li::before { background: #2f7f47; }
.tarjeta.ios ol > li::before { background: #3b3f45; }
h1 .marca-h { float: right; display: inline-flex; align-items: center; gap: 12px; font-size: 32px; font-weight: 900; color: var(--ual-tinta); background: var(--ual-velo); border-radius: 999px; padding: 10px 26px 8px 20px; }
h1 .marca-h img { height: 38px; width: 38px; object-fit: contain; }

table.equivale { font-size: 26px; line-height: 1.22; }
table.equivale td { padding: 0.3em 0.8em; }
table.equivale th img { height: 30px; vertical-align: -5px; margin-right: 10px; }
table.equivale th { background: var(--ual-velo); color: var(--ual-tinta); font-weight: 900; font-size: 30px; }
table.equivale td:first-child { font-weight: 800; color: var(--ual-tinta); width: 27%; }

.logos { display: grid; grid-template-columns: repeat(2, 1fr); gap: 16px 28px; }
.logos + .aviso { margin-top: 14px; }
.logos > div { background: #fff; border-radius: 18px; border-top: 8px solid var(--ual); box-shadow: 0 8px 22px rgba(35, 54, 70, .11); padding: 10px 24px; font-size: 27px; line-height: 1.22; display: grid; grid-template-columns: 104px 1fr; gap: 24px; align-items: center; }
.logos > div.and { border-top-color: #3a9b57; }
.logos > div.ios { border-top-color: #3b3f45; }
.logos img { max-height: 84px; max-width: 100px; justify-self: center; }
.logos b { display: block; font-size: 32px; line-height: 1.15; color: var(--ual-tinta); }

/* Móvil dibujado: la app Gemini, oscura como en el móvil */
.movil { justify-self: center; position: relative; width: 300px; height: 330px; border: 9px solid #2b2f36; border-radius: 40px; background: radial-gradient(130% 55% at 50% 112%, #1f3a96 0%, #0d1a4d 45%, #000 85%); box-shadow: 0 12px 30px rgba(35, 54, 70, .3); display: flex; flex-direction: column; overflow: hidden; color: #fff; font-size: 20px; line-height: 1.2; }
.movil svg { width: 26px; height: 26px; fill: none; stroke: currentColor; stroke-width: 2; stroke-linecap: round; stroke-linejoin: round; flex: none; }
.movil .arriba { display: flex; align-items: center; justify-content: space-between; padding: 16px 16px 0; }
.movil .arriba > span { display: inline-flex; align-items: center; gap: 14px; }
.movil .medio { flex: 1; display: grid; place-content: center; justify-items: center; gap: 10px; text-align: center; padding: 0 22px; font-size: 24px; font-weight: 600; }
.movil .medio img { width: 36px; height: 36px; }
.movil .entrada { display: flex; align-items: center; gap: 12px; margin: 0 12px 16px; padding: 7px 7px 7px 14px; border-radius: 999px; background: #1f1f21; }
.movil .entrada .texto { flex: 1; display: inline-flex; align-items: center; gap: 4px; min-width: 0; color: #c4c7cc; font-size: 18px; }
.movil .entrada .texto i { font-style: normal; white-space: nowrap; overflow: hidden; text-overflow: ellipsis; }
.movil .entrada .texto svg { width: 18px; height: 18px; }
.movil .live { display: inline-grid; place-items: center; width: 44px; height: 44px; border-radius: 50%; background: #2c3a91; }
.movil .botones { display: flex; align-items: center; justify-content: space-between; padding: 0 12px 18px; }
.movil .botones .p { display: inline-grid; place-items: center; width: 44px; height: 44px; border-radius: 50%; background: #262729; }
.movil .ondas { width: 80px; height: 50px; border-radius: 999px; background: radial-gradient(90% 75% at 50% 100%, #d7e4ff 0%, #6f93e6 38%, #142045 78%, #05070f 100%); }
.movil .foto-g { width: 36px; height: 36px; font-size: 19px; background: #4f7fb4; }
/* Los números van pegados a cada botón, encima o debajo */
.movil .p { position: relative; display: inline-grid; place-items: center; }
.movil .p > .num { position: absolute; left: 50%; transform: translateX(-50%); width: 28px; height: 28px; font-size: 17px; box-shadow: 0 0 0 3px #000; }
.movil .arriba .p > .num { top: calc(100% + 6px); }
.movil .entrada .p > .num, .movil .botones .p > .num { bottom: calc(100% + 10px); }
.foto-g { display: inline-grid; place-items: center; width: 42px; height: 42px; border-radius: 50%; background: var(--ual); color: #fff; font-weight: 800; font-size: 22px; flex: none; }
.menu-cuenta { justify-self: center; width: 440px; border-radius: 26px; background: var(--ual-velo); padding: 22px 24px; font-size: 24px; box-shadow: 0 10px 28px rgba(35, 54, 70, .18); color: var(--ual-tinta); }
.menu-cuenta .cta { display: flex; align-items: center; gap: 14px; background: #fff; border-radius: 16px; padding: 12px 16px; margin-bottom: 10px; line-height: 1.15; }
.menu-cuenta .cta.si { border: 4px solid var(--sol); }
.menu-cuenta .cta b { display: block; }
.menu-cuenta .foto-g.p { background: #7a5a8c; }
.correo-ual { text-align: center; font-size: 56px; font-weight: 900; line-height: 1.15; color: var(--ual-tinta); background: var(--ual-velo); border-radius: 18px; padding: 18px 10px 12px; margin: 0 0 22px; }
.correo-ual i { font-style: normal; color: var(--ual); background: #fbe6c2; border-radius: 10px; padding: 0 8px; }
</style>

<!-- _class: portada -->
<!-- _header: '' -->
<!-- _footer: '' -->
<!-- _paginate: false -->

Universidad de Mayores · Universidad de Almería

# Primeros pasos en el móvil

## Tu cuenta de la UAL, Gemini y hablar con él. En Android y en iPhone

---

# Lo que vamos a ver

<div class="rejilla-2">
<div class="tarjeta"><span class="ico">📱</span><b>Tu móvil</b>Android o iPhone, los ajustes y la letra más grande</div>
<div class="tarjeta sol"><span class="ico">🎓</span><b>Tu cuenta de la UAL</b>Instalar Gmail, añadirla y cambiar de una cuenta a otra</div>
<div class="tarjeta tinta"><span class="ico">✨</span><b>Gemini</b>Instalarlo y preguntarle escribiendo, hablando o con una foto</div>
<div class="tarjeta"><span class="ico">🎙️</span><b>Gemini Live</b>Tener una conversación con él, como por teléfono</div>
</div>

---

<!-- header: 'Tu móvil' -->

# ¿Cuál es el mío?

<div class="logos">
<div class="and"><img src="img/logo-android.png"><div><b>Android</b>Samsung, Xiaomi, Oppo, Motorola, Google Pixel… Cada marca cambia nombres</div></div>
<div class="ios"><img src="img/logo-apple.png"><div><b>iPhone</b>Solo los de Apple. Lleva una manzana mordida por detrás</div></div>
<div class="and"><img src="img/logo-playstore.png"><div><b>Play Store</b>Si tienes este icono, es un Android</div></div>
<div class="ios"><img src="img/logo-appstore.png"><div><b>App Store</b>Si tienes este icono, es un iPhone</div></div>
</div>

<div class="aviso">🎨 Desde aquí, <strong>Android a la izquierda</strong> y <strong>iPhone a la derecha</strong>.</div>

<div class="credito">Logotipos: Android (Google, CC BY 3.0), Google Play, Apple y App Store · vía Wikimedia Commons</div>

---

# El truco para encontrarlo todo

Los menús cambian de una marca a otra. **El buscador de Ajustes, no.**

<div class="cadena">
<div class="tarjeta"><span class="ico">⚙️</span><b>Abre Ajustes</b>La rueda dentada, en los dos</div>
<div class="flecha">→</div>
<div class="tarjeta sol"><span class="ico">🔍</span><b>Toca la lupa</b>¿No se ve? Desliza un poco hacia abajo</div>
<div class="flecha">→</div>
<div class="tarjeta tinta"><span class="ico">⌨️</span><b>Escribe qué buscas</b>cuentas, letra, sonido, micrófono…</div>
</div>

<div class="aviso">✨ ¿Sigue sin salir? Enseguida se lo preguntaremos a <strong>Gemini</strong>.</div>

---

# Lo primero: verlo bien

<div class="dos">
<div class="tarjeta and"><div class="sistema"><img src="img/logo-android.png">Android</div>
<ol>
<li>Abre <strong>Ajustes</strong></li>
<li>Busca <strong>tamaño de fuente</strong></li>
<li>Mueve el control hasta que lo leas bien</li>
</ol></div>
<div class="tarjeta ios"><div class="sistema"><img src="img/logo-apple.png">iPhone</div>
<ol>
<li>Abre <strong>Ajustes</strong></li>
<li>Busca <strong>tamaño del texto</strong></li>
<li>Mueve el control hasta que lo leas bien</li>
</ol></div>
</div>

<div class="aviso">👓 Es solo para ti y no se rompe nada: si no te gusta, vuelve a moverlo.</div>

---

<!-- _class: portada -->
<!-- header: 'Tu cuenta de la UAL' -->
<!-- _header: '' -->
<!-- _footer: '' -->

Parte 1

# Tu cuenta de la UAL

## La añadimos a tu móvil, sin tocar la tuya

---

# Dos cuentas en el mismo móvil

<div class="rejilla-2">
<div class="tarjeta"><span class="ico">🎓</span><b>La de la UAL</b>La del taller: ejercicios, Drive de clase y Gemini</div>
<div class="tarjeta sol"><span class="ico">🔑</span><b>La tuya</b>Tus fotos, contactos, trámites, salud y banco. <strong>No se toca</strong></div>
</div>

<div class="aviso">🚪 Es como tener dos llaveros: <strong>añadir</strong> uno no quita el otro.</div>

---

# Lo que necesitas

<div class="correo-ual">abc123<i>@inlumine.ual.es</i></div>

<div class="rejilla-3">
<div class="tarjeta"><span class="ico">✉️</span><b>Tu correo</b>Completo, sin espacios</div>
<div class="tarjeta sol"><span class="ico">🔐</span><b>Tu contraseña</b>La de campus.ual.es</div>
<div class="tarjeta tinta"><span class="ico">📶</span><b>Conexión</b>Wifi o datos</div>
</div>

<div class="aviso">⚠️ Tiene que estar ya <strong>activada</strong> en campus.ual.es. Si el teclado pone un espacio al final, bórralo.</div>

---

<!-- _class: pasos -->

# Instalar una app, paso a paso

1. **Abre la tienda**<br>Play Store en Android, App Store en iPhone
2. **Busca la app**<br>Con la lupa, por su nombre: **Gmail**
3. **Mira que sea la buena**<br>El nombre, el dibujo y quién la hace: **Google**
4. **Instálala**<br>Android: **Instalar**. iPhone: **Obtener** y cara, huella o código

---

<!-- _class: riesgo -->

# ¿Es la app oficial?

<div class="rejilla-3">
<div class="tarjeta"><span class="ico">📢</span><b>Los anuncios</b>La primera de la lista puede ser un anuncio de <strong>otra</strong> app</div>
<div class="tarjeta"><span class="ico">🎭</span><b>Las parecidas</b>Nombre y dibujo casi iguales. Mira <strong>quién la hace</strong></div>
<div class="tarjeta"><span class="ico">💳</span><b>Las de pago</b>Gmail y Gemini se instalan <strong>gratis</strong>. No hay que dar la tarjeta</div>
</div>

> Las apps, **solo desde la tienda**: nunca desde un enlace que te llega por mensaje.

---

# Añadirla <span class="marca-h"><img src="img/logo-android.png">Android</span>

1. Abre **Ajustes** y busca **cuentas**
2. Entra en **Contraseñas y cuentas** y toca **Añadir cuenta**
3. Elige **Google**
4. Escribe tu correo de la UAL y toca **Siguiente**
5. Escribe tu contraseña y acepta las condiciones

<div class="aviso">🏷️ Según la marca se llama «Cuentas», «Gestionar cuentas» o «Usuarios y cuentas».</div>

---

# Añadirla <span class="marca-h"><img src="img/logo-apple.png">iPhone</span>

1. Abre la app **Gmail** (si no la tienes, instálala)
2. Toca **tu foto o tu inicial**, arriba a la derecha
3. Toca **Añadir otra cuenta** y elige **Google**
4. Si avisa de que quiere usar google.com, **Continuar**
5. Escribe tu correo de la UAL, **Siguiente**, y tu contraseña

<div class="aviso">💡 ¿Es la primera vez que abres Gmail? Toca <strong>Iniciar sesión</strong> y sigue en el paso 3.</div>

---

# Comprobar y cambiar de cuenta

<div class="dos">
<div class="menu-cuenta">
<div class="cta si"><span class="foto-g">A</span><span><b>Cuenta de la UAL</b>abc123@inlumine.ual.es</span></div>
<div class="cta"><span class="foto-g p">A</span><span><b>Tu cuenta</b>ana@gmail.com</span></div>
<div class="cta"><span><b>＋ Añadir otra cuenta</b></span></div>
</div>
<div>
<p class="rotulo">Igual en Android y en iPhone</p>

- Abre **Gmail** y toca **tu foto**, arriba a la derecha
- Toca la cuenta que quieras usar
- La foto de arriba dice **con cuál estás**

</div>
</div>

<div class="aviso">🔀 Lo mismo en <strong>Drive</strong> y en <strong>Gemini</strong>. Mira la foto antes de empezar.</div>

---

# ¿No te deja añadirla?

<div class="rejilla-2">
<div class="tarjeta"><b>«No se ha encontrado tu cuenta»</b>¿Lleva la <strong>@</strong>? ¿Acaba en <strong>inlumine.ual.es</strong>? ¿Hay un espacio al final? Si está bien, quizá falta activarla</div>
<div class="tarjeta sol"><b>«Contraseña incorrecta»</b>El móvil pone la primera letra en mayúscula: revísala con el dibujo del ojo</div>
</div>

<div class="aviso">🔑 ¿No recuerdas la contraseña? En <strong>campus.ual.es</strong>, «¿Olvidó su contraseña?».</div>

---

<!-- _class: riesgo -->

# Si un día quieres quitarla

<div class="dos">
<div class="tarjeta"><div class="sistema"><img src="img/logo-android.png">Android</div>Ajustes, <strong>Contraseñas y cuentas</strong>, toca la de la UAL y <strong>Quitar cuenta</strong></div>
<div class="tarjeta"><div class="sistema"><img src="img/logo-apple.png">iPhone</div>En Gmail, tu foto, <strong>Gestionar las cuentas de este dispositivo</strong> y, en la de la UAL, <strong>Quitar de este dispositivo</strong></div>
</div>

> Mira **dos veces** cuál quitas. En Android, al quitar una cuenta se van del móvil sus correos y sus contactos. **La tuya no se quita nunca.**

---

<!-- _class: portada -->
<!-- header: 'Gemini' -->
<!-- _header: '' -->
<!-- _footer: '' -->

Parte 2

# Gemini

## Tu ayudante para resolver dudas, siempre en el bolsillo

---

# Instalar Gemini

<div class="dos">
<div class="tarjeta and"><div class="sistema"><img src="img/logo-android.png">Android</div>
<ol>
<li>En <strong>Play Store</strong>, busca <strong>Gemini</strong></li>
<li>La de <strong>Google</strong>: <strong>Instalar</strong>, o <strong>Abrir</strong> si ya está</li>
<li>Ábrela y acepta</li>
</ol></div>
<div class="tarjeta ios"><div class="sistema"><img src="img/logo-apple.png">iPhone</div>
<ol>
<li>En <strong>App Store</strong>, busca <strong>Google Gemini</strong></li>
<li>La de <strong>Google</strong>: <strong>Obtener</strong></li>
<li>Ábrela e <strong>inicia sesión</strong></li>
</ol></div>
</div>

<div class="aviso">🕰️ ¿La tienda dice que no es compatible? Úsalo en el navegador: <strong>gemini.google.com</strong></div>

---

# En Android, una cosa antes

<div class="dos">
<div>

Al instalarlo, Gemini puede **ocupar el sitio del Asistente de Google**: el que sale con «Hey Google» o con el botón de encendido.

</div>
<div class="tarjeta and"><b>¿Prefieres el de antes?</b>
<ol>
<li>Abre Gemini y toca tu foto</li>
<li>Entra en <strong>Ajustes</strong></li>
<li>Busca <strong>Cambiar al Asistente de Google</strong></li>
</ol></div>
</div>

<div class="aviso">⏰ Con la cuenta de la UAL, algunas órdenes rápidas de voz no funcionan.</div>

---

# ¿Con qué cuenta estoy en Gemini?

<div class="cadena">
<div class="tarjeta"><span class="ico">👤</span><b>Toca tu foto</b>Arriba a la derecha</div>
<div class="flecha">→</div>
<div class="tarjeta sol"><span class="ico">🎓</span><b>Elige la de la UAL</b>Acaba en @inlumine.ual.es</div>
<div class="flecha">→</div>
<div class="tarjeta tinta"><span class="ico">✅</span><b>Compruébalo</b>La foto ha cambiado</div>
</div>

<div class="aviso">🛡️ Con la cuenta educativa, Google dice que nadie lee tus conversaciones ni entrena su IA con ellas.</div>

---

# Así es por dentro

<div class="dos">
<div class="movil">
<div class="arriba"><span class="p"><svg viewBox="0 0 24 24"><path d="M4 9h16M4 15h16"/></svg><b class="num">1</b></span><span><svg viewBox="0 0 24 24"><path d="M14 5l5 5-9 9H5v-5z"/><path d="M12 3a9 9 0 1 0 9 9" stroke-dasharray="1.5 3"/></svg><span class="p"><i class="foto-g">A</i><b class="num">2</b></span></span></div>
<div class="medio"><img src="img/logo-gemini.png">Hola, Ana. ¿Cuál es el plan?</div>
<div class="entrada"><span class="p"><svg viewBox="0 0 24 24"><path d="M12 4v16M4 12h16"/></svg><b class="num">3</b></span><span class="texto"><svg viewBox="0 0 24 24"><path d="M12 3l7 3v5c0 5-3 8-7 10-4-2-7-5-7-10V6z"/></svg><i>Pregunta a Gemini</i></span><span class="p"><svg viewBox="0 0 24 24"><rect x="9" y="3" width="6" height="11" rx="3"/><path d="M5 11a7 7 0 0 0 14 0M12 18v3"/></svg><b class="num">4</b></span><span class="p live"><svg viewBox="0 0 24 24"><path d="M7 9v6M12 5v14M17 9v6"/></svg><b class="num">5</b></span></div>
</div>
<div>
<ol class="leyenda">
<li><strong>El menú:</strong> tus conversaciones</li>
<li><strong>Tu foto:</strong> la cuenta y los ajustes</li>
<li><strong>El «+»:</strong> añadir una foto o un documento</li>
<li><strong>El micrófono:</strong> dictarle la pregunta</li>
<li><strong>Las ondas:</strong> Live, hablar de viva voz</li>
</ol>
</div>
</div>

<div class="aviso">🔄 La pantalla cambia a menudo, pero estas cinco piezas siguen ahí.</div>

---

# Tu primera pregunta

<div class="dos">
<div class="chat">
<div class="burbuja yo"><small>Tú</small>Tengo un Samsung. ¿Cómo lo pongo en silencio por la noche?</div>
<div class="burbuja ia"><small>Gemini</small>Puedes usar el modo «No molestar»…</div>
<div class="burbuja yo"><small>Tú, después</small>No encuentro ese menú. Dímelo paso a paso</div>
</div>
<div>
<p class="rotulo">Para preguntar bien</p>

- Di **qué móvil** tienes
- Di **qué quieres** hacer
- Pide los pasos **de uno en uno**
- Si no te sale, cuéntale **qué ves**

</div>
</div>

---

# Tres maneras de preguntarle

<div class="rejilla-3">
<div class="tarjeta"><span class="ico">⌨️</span><b>Escribiendo</b>Toca la caja, escribe y envía con la flecha</div>
<div class="tarjeta sol"><span class="ico">🎤</span><b>Dictando</b>Toca el micrófono y habla. Él lo escribe por ti</div>
<div class="tarjeta tinta"><span class="ico">📷</span><b>Con una foto</b>Toca el «＋», haz la foto y pregunta por ella</div>
</div>

<div class="aviso">🎙️ La primera vez te pide <strong>permiso</strong> para el micrófono o la cámara: toca <strong>Permitir</strong>, mejor «mientras se usa».</div>

---

# Con una foto

<div class="dos">
<div class="chat">
<div class="burbuja yo"><small>Tú, con la foto de una planta</small>¿Qué planta es? ¿Cada cuánto la riego en Almería?</div>
<div class="burbuja yo"><small>Tú, con la foto de un mando</small>¿Para qué sirve este botón?</div>
<div class="burbuja yo"><small>Tú, con la foto de una etiqueta</small>¿A cuántos grados se lava esto?</div>
</div>
<div>
<p class="rotulo">Antes de enviarla</p>

- Que se vea **nítido** y de cerca
- **Sin caras** de otras personas
- **Sin papeles** con tus datos
- Y la respuesta, **compruébala**

</div>
</div>

---

<!-- _class: riesgo -->

# Lo que no se le cuenta

<div class="rejilla-3">
<div class="tarjeta"><span class="ico">🔑</span><b>Claves</b>Contraseñas, PIN, códigos que llegan por SMS</div>
<div class="tarjeta"><span class="ico">🪪</span><b>Datos tuyos</b>DNI, dirección, tarjeta, cuenta del banco</div>
<div class="tarjeta"><span class="ico">🩺</span><b>Tu salud</b>Informes y medicinas: con tu médico o en la farmacia</div>
</div>

> Y **puede equivocarse**: si es importante, se comprueba en la web oficial o con una persona.

---

<!-- _class: portada -->
<!-- header: 'Gemini Live' -->
<!-- _header: '' -->
<!-- _footer: '' -->

Parte 3

# Gemini Live

## Hablar con él, como por teléfono

---

# ¿Qué cambia con Live?

| | Dictar | Live |
|---|---|---|
| **Tú** | Hablas una vez | Hablas **todo el rato** |
| **Gemini** | Contesta en la pantalla | Contesta **de viva voz** |
| **Si quieres cortarlo** | Esperas a que termine | Le **interrumpes** hablando |
| **Dónde** | En el PC y en el móvil | Solo en la **app del móvil** |

<div class="aviso">🧑‍🍳 Ideal con las manos ocupadas, para practicar un idioma o si te cuesta escribir.</div>

---

<!-- _class: pasos -->

# Empezar, paso a paso

1. **Abre la app Gemini**<br>Con el móvil desbloqueado y con la cuenta de la UAL
2. **Toca el botón de las ondas**<br>Abajo a la derecha, junto al micrófono
3. **La primera vez**<br>Sigue las instrucciones: elegir una voz y permitir el micrófono
4. **Habla con normalidad**<br>Cuando termines, calla un momento y te contesta

---

# Los botones de Live

<div class="dos">
<div class="movil">
<div class="arriba"><svg viewBox="0 0 24 24"><path d="M4 9h16M4 15h16"/></svg><span><svg viewBox="0 0 24 24"><rect x="4" y="4" width="16" height="16" rx="4"/><path d="M8 11h8M8 15h5"/></svg><svg viewBox="0 0 24 24"><path d="M4 10v4h4l5 4V6l-5 4z"/><path d="M16 9a4 4 0 0 1 0 6M18.5 6.5a8 8 0 0 1 0 11"/></svg><svg viewBox="0 0 24 24"><path d="M5 12h.01M12 12h.01M19 12h.01" stroke-width="3"/></svg></span></div>
<div class="medio"><img src="img/logo-gemini.png">Te escucho…</div>
<div class="botones"><span class="p"><svg viewBox="0 0 24 24"><path d="M12 4v16M4 12h16"/></svg><b class="num">1</b></span><span class="p"><svg viewBox="0 0 24 24"><rect x="3" y="6" width="13" height="12" rx="3"/><path d="M16 10l5-3v10l-5-3"/></svg><b class="num">2</b></span><span class="ondas"></span><span class="p"><svg viewBox="0 0 24 24"><rect x="9" y="3" width="6" height="11" rx="3"/><path d="M5 11a7 7 0 0 0 14 0M12 18v3"/></svg><b class="num">3</b></span><span class="p"><svg viewBox="0 0 24 24"><path d="M6 6l12 12M18 6L6 18"/></svg><b class="num">4</b></span></div>
</div>
<div>
<ol class="leyenda">
<li><strong>El «+»:</strong> una foto, o compartir pantalla. Con cuidado</li>
<li><strong>Cámara:</strong> le enseñas lo que tienes delante</li>
<li><strong>Silenciar:</strong> deja de oírte, pero la charla sigue abierta</li>
<li><strong>Finalizar:</strong> se acaba, y la conversación queda escrita</li>
</ol>
</div>
</div>

<div class="aviso">👀 El dibujo y el orden cambian según el móvil. Busca estas cuatro cosas.</div>

---

# Cómo se habla con Live

<div class="rejilla-2">
<div class="tarjeta"><span class="ico">✋</span><b>Interrúmpele</b>Habla encima, o toca la pantalla</div>
<div class="tarjeta sol"><span class="ico">🐢</span><b>Pídele calma</b>«Más despacio», «más corto», «repítelo»</div>
<div class="tarjeta tinta"><span class="ico">🎭</span><b>Dale un papel</b>«Eres un mecánico experto»</div>
<div class="tarjeta"><span class="ico">📝</span><b>Léelo después</b>Al finalizar queda escrito en la conversación</div>
</div>

<div class="aviso">🤖 Suena muy humano, pero <strong>no es una persona</strong>: ni te conoce ni siente.</div>

---

# Enséñale lo que ves

<div class="dos">
<div class="tarjeta and"><div class="sistema"><img src="img/logo-android.png">Android</div>En Live, toca <strong>Activar streaming de vídeo</strong> (el dibujo de la cámara)</div>
<div class="tarjeta ios"><div class="sistema"><img src="img/logo-apple.png">iPhone</div>En Live, toca <strong>Cámara</strong></div>
</div>

- «¿Qué es esto y para qué sirve?» «¿Cómo se enciende?»
- «Léeme lo que pone en letra pequeña»

<div class="aviso">📴 La cámara se apaga si pausas, sales de la app o bloqueas el móvil. No enfoques a nadie <strong>sin permiso</strong>.</div>

---

# Ideas para una conversación

<div class="rejilla-2">
<div class="tarjeta"><span class="ico">🗣️</span><b>Un idioma</b>«Hablemos en francés, despacio, y corrígeme»</div>
<div class="tarjeta sol"><span class="ico">📞</span><b>Ensayar una llamada</b>«Eres la compañía de teléfono y quiero reclamar una factura»</div>
<div class="tarjeta tinta"><span class="ico">🧩</span><b>Un juego</b>«Hazme preguntas de cine de los setenta»</div>
<div class="tarjeta"><span class="ico">📱</span><b>Tu móvil</b>«Ayúdame a ordenar las apps, de paso en paso»</div>
</div>

---

# ¿No te sale Live?

<div class="rejilla-2 compacta">
<div class="tarjeta"><b>Estás en el navegador</b>Live solo está en la <strong>app</strong>. Instálala</div>
<div class="tarjeta sol"><b>La app está antigua</b>Actualízala en la tienda. En Android, también la app <strong>Google</strong></div>
<div class="tarjeta tinta"><b>No te oye</b>¿Está en <strong>Silenciar</strong>? Si no, Ajustes, busca <strong>micrófono</strong> y permite Gemini (en Android, también Google)</div>
<div class="tarjeta alerta"><b>Con la cuenta de la UAL no aparece</b>Depende de lo que active la universidad. Sigue dictando con el <strong>micrófono</strong></div>
</div>

<div class="aviso">🔊 ¿No le oyes tú? Sube el volumen <strong>mientras habla</strong>.</div>

---


<!-- _class: resumen -->
<!-- header: 'Primeros pasos en el móvil' -->

# Para recordar

1. En **Ajustes**, usa la lupa: vale en Android y en iPhone
2. **Añadir** la cuenta de la UAL no toca la tuya
3. La **foto** de arriba dice con qué cuenta estás
4. Para preguntar: **qué móvil**, **qué quieres** y **qué ves**
5. Con **Live** hablas con Gemini. Y lo que te diga, **compruébalo**

---

<!-- _class: cierre -->
<!-- _header: '' -->
<!-- _footer: '' -->
<!-- _paginate: false -->

Taller de Informática

# Ahora, a hablar
