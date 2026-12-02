---
marp: true
theme: ual
lang: es
size: 16:9
paginate: true
title: 'El ordenador del aula'
description: 'Taller de Informática'
header: 'El ordenador del aula'
footer: 'Taller de Informática · Universidad de Mayores · UAL'
---

<style>
.credito { bottom: 74px; }
.ruta { color: var(--ual); font-weight: 900; padding: 0 .15em; }
.num { display: inline-grid; place-items: center; width: 30px; height: 30px; border-radius: 50%; background: var(--sol); color: var(--ual-tinta); font: 900 18px/1 var(--fuente); flex: none; }
.leyenda { font-size: 27px; margin: 0; }
.leyenda > li { margin: 0.32em 0; color: var(--texto); }
.leyenda > li::before { background: var(--sol); color: var(--ual-tinta); }
.leyenda.dos-col { columns: 2; column-gap: 48px; margin-top: 22px; }
.leyenda.dos-col > li { break-inside: avoid; margin: 0 0 0.35em; }
.dir { font-weight: 900; color: var(--ual); white-space: nowrap; }
.rotulo { font-size: 18px !important; font-weight: 800; letter-spacing: .16em; text-transform: uppercase; color: var(--texto-suave) !important; margin: 0 0 12px !important; }

/* Logotipos en tarjetas */
.logos { display: grid; grid-template-columns: repeat(5, 1fr); gap: 16px; margin-top: 4px; }
.logos.cuatro { grid-template-columns: repeat(4, 1fr); gap: 22px; }
.logos.tres { grid-template-columns: repeat(3, 1fr); gap: 24px; }
.logos > div { background: #fff; border-radius: 18px; border-top: 7px solid var(--ual); box-shadow: 0 8px 22px rgba(35, 54, 70, .11); padding: 22px 16px 22px; font-size: 24px; line-height: 1.25; text-align: center; color: var(--texto); }
.logos > div.aqui { border-top-color: var(--sol); background: #fff8ea; }
.logos .marca { height: 96px; display: grid; place-items: center; margin-bottom: 14px; font-size: 80px; line-height: 1; }
.logos .marca img { max-height: 92px; max-width: 160px; }
.logos b { display: block; font-size: 29px; line-height: 1.1; color: var(--ual-tinta); margin-bottom: 6px; }
.logos .dir { display: block; font-size: 25px; margin-bottom: 6px; }

/* Pantallas dibujadas */
.escritorio { position: relative; height: 318px; border-radius: 18px; background: linear-gradient(135deg, #4b83bb, var(--ual-oscuro)); box-shadow: 0 10px 28px rgba(35, 54, 70, .2); border: 8px solid var(--ual-tinta); }
.escritorio .iconos { position: absolute; left: 22px; top: 18px; display: flex; flex-direction: column; gap: 12px; color: #fff; font-size: 18px; font-weight: 700; text-align: center; }
.escritorio .iconos span { display: block; font-size: 42px; line-height: 1.1; }
.escritorio .iconos .num { position: absolute; left: 96px; top: 2px; }
.escritorio .barra { position: absolute; left: 0; right: 0; bottom: 0; height: 64px; background: rgba(255,255,255,.93); display: flex; align-items: center; justify-content: center; gap: 18px; font-size: 32px; color: var(--ual-tinta); }
.escritorio .barra img { height: 38px; }
.escritorio .barra .par { display: inline-flex; align-items: center; gap: 6px; }
.escritorio .barra .reloj { position: absolute; right: 14px; font-size: 18px; font-weight: 700; }
.escritorio .win { display: inline-grid; grid-template-columns: 17px 17px; gap: 3px; }
.escritorio .win i { width: 17px; height: 17px; background: #0a74d1; border-radius: 2px; }

.nav { flex: none; border: 3px solid var(--ual-claro); border-radius: 18px; overflow: hidden; background: #fff; box-shadow: 0 10px 28px rgba(35, 54, 70, .14); font-size: 25px; color: var(--ual-tinta); }
.nav .pestanas { display: flex; align-items: flex-end; gap: 8px; background: var(--ual-claro); padding: 10px 14px 0; }
.nav .pestana { background: rgba(255,255,255,.5); border-radius: 12px 12px 0 0; padding: 6px 16px; display: inline-flex; align-items: center; gap: 12px; font-weight: 700; font-size: 22px; white-space: nowrap; }
.nav .pestana.activa { background: #fff; }
.nav .ventana { margin-left: auto; display: inline-flex; gap: 22px; align-items: center; padding-bottom: 8px; font-weight: 800; }
.nav .mas { padding: 0 6px 6px; font-weight: 800; display: inline-flex; gap: 8px; align-items: center; }
.nav .fila { display: flex; align-items: center; gap: 14px; padding: 12px 16px; border-bottom: 2px solid var(--ual-claro); font-weight: 800; }
.nav .url { flex: 1; display: flex; align-items: center; gap: 12px; border: 2px solid var(--ual); border-radius: 999px; padding: 5px 20px; font-weight: 700; white-space: nowrap; }
.nav .cuerpo { padding: 22px 26px; min-height: 60px; }
.nav .hueco { display: grid; place-items: center; min-height: 84px; color: var(--texto-suave); font-weight: 700; grid-auto-flow: column; justify-content: center; gap: 12px; }
.nav .menu { font-size: 34px; line-height: 1; }
.foto-g { display: inline-grid; place-items: center; width: 46px; height: 46px; border-radius: 50%; background: var(--ual); color: #fff; font-weight: 800; font-size: 23px; flex: none; }
.solo-barra { margin: 0 0 12px; }
.solo-barra + ol { font-size: 32px; }
.solo-barra .fila { border-bottom: none; padding: 14px 18px; }
.solo-barra .url { font-size: 34px; padding: 8px 26px; }

/* Resultados de un buscador */
.res { border-radius: 12px; padding: 9px 16px; margin-bottom: 9px; background: var(--ual-velo); line-height: 1.22; font-size: 22px; }
.res:last-child { margin-bottom: 0; }
.res b { display: block; font-size: 24px; color: var(--ual); }
.res b.num, .res.anuncio b.num { float: right; display: inline-grid; color: var(--ual-tinta); font-size: 18px; }
.res.anuncio { background: var(--alerta-velo); }
.res.anuncio b { color: var(--alerta); }
.resultados .cuerpo { padding: 14px 16px; }

/* Partes de una dirección */
.partes { display: flex; justify-content: center; align-items: flex-start; gap: 6px; margin: 0 0 18px; }
.partes > div { text-align: center; font-size: 24px; line-height: 1.25; color: var(--texto); }
.partes b { display: block; font-size: 60px; font-weight: 900; line-height: 1.2; padding: 0 12px; border-radius: 12px; margin-bottom: 12px; color: var(--ual-tinta); background: var(--ual-velo); }
.partes .gris b { color: var(--texto-suave); font-weight: 600; background: none; }
.partes .clave b { background: var(--sol); }

/* Teclas */
.teclas { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px 22px; }
.teclas > div { display: grid; grid-template-columns: auto 1fr; align-items: center; gap: 18px; background: var(--ual-velo); border-radius: 16px; padding: 8px 16px; font-size: 24px; line-height: 1.15; min-height: 84px; }
.teclas.ancho { grid-template-columns: repeat(2, 1fr); }
.teclas.ancho > div { font-size: 28px; }
kbd { display: inline-block; font: 800 24px/1 var(--fuente); color: var(--ual-tinta); background: #fff; border: 2px solid #b9c8d8; border-bottom-width: 6px; border-radius: 10px; padding: 10px 14px 8px; box-shadow: none; white-space: nowrap; }
.arroba { display: flex; align-items: center; justify-content: center; gap: 22px; font-size: 48px; font-weight: 900; color: var(--ual); margin: 18px 0 20px; }
.arroba kbd { font-size: 46px; padding: 22px 28px 18px; }

/* Dirección o búsqueda */
table.juego td:first-child { font-weight: 800; color: var(--ual-tinta); width: 46%; }
table.juego { font-size: 28px; }
table.juego td.d { color: var(--ual-oscuro); font-weight: 800; }
section.pregunta ul { font-size: 40px; font-weight: 700; color: #fff; }
section.pregunta ul > li::marker { color: var(--sol); }

.correo-ual { text-align: center; font-size: 58px; font-weight: 900; line-height: 1.15; color: var(--ual-tinta); background: var(--ual-velo); border-radius: 18px; padding: 20px 10px 14px; margin: 0 0 24px; }
.correo-ual i { font-style: normal; color: var(--ual); background: #fbe6c2; border-radius: 10px; padding: 0 8px; }
.menu-cuenta { justify-self: center; width: 430px; border-radius: 26px; background: var(--ual-velo); padding: 24px 26px; text-align: center; font-size: 25px; box-shadow: 0 10px 28px rgba(35, 54, 70, .18); color: var(--ual-tinta); }
.menu-cuenta .foto-g { width: 84px; height: 84px; font-size: 40px; margin: 10px 0; }
.menu-cuenta b { display: block; font-size: 25px; }
.menu-cuenta .boton { background: #fff; border-radius: 999px; padding: 10px; margin-top: 16px; font-weight: 800; }
.menu-cuenta .boton.si { border: 4px solid var(--sol); }
section.pasos ol > li { font-size: 0.86em; }
</style>

<!-- _class: portada -->
<!-- _header: '' -->
<!-- _footer: '' -->
<!-- _paginate: false -->

Universidad de Mayores · Universidad de Almería

# El ordenador del aula

## Lo básico para moverse por internet y entrar en tu cuenta

---

# Lo que vamos a ver

<div class="rejilla-2">
<div class="tarjeta"><span class="ico">🖥️</span><b>El ordenador</b>El escritorio, el ratón, el teclado y las ventanas</div>
<div class="tarjeta sol"><span class="ico">🧭</span><b>El navegador</b>El programa para ver páginas de internet</div>
<div class="tarjeta tinta"><span class="ico">🔎</span><b>Direcciones y buscadores</b>Cómo llegar a cualquier página</div>
<div class="tarjeta"><span class="ico">🎓</span><b>Tu cuenta de la UAL</b>Entrar en Gmail, Drive y Gemini, y salir al terminar</div>
</div>

---

<!-- _class: portada -->
<!-- header: 'El ordenador' -->
<!-- _header: '' -->
<!-- _footer: '' -->

Parte 1

# El ordenador

## Pantalla, ratón, teclado y ventanas

---

# El escritorio de Windows

<div class="dos">
<div class="escritorio">
<div class="iconos"><div><span>🗑️</span>Papelera</div><div><span>📁</span>Carpeta</div><b class="num">1</b></div>
<div class="barra"><span class="par"><b class="num">2</b><span class="win"><i></i><i></i><i></i><i></i></span></span><span class="par"><b class="num">3</b><img src="img/logo-edge.png"><span>📁</span></span><span class="reloj">9:30</span></div>
</div>
<div>
<ol class="leyenda">
<li><strong>Los iconos:</strong> se abren con <strong>doble clic</strong></li>
<li><strong>El botón Inicio:</strong> todos los programas y el botón de apagar</li>
<li><strong>La barra de tareas:</strong> los programas más usados y los que están abiertos. Con <strong>un clic</strong></li>
</ol>
</div>
</div>

<div class="aviso">🖱️ En el <strong>escritorio</strong>, doble clic. En la <strong>barra de tareas</strong> y en <strong>Inicio</strong>, un solo clic.</div>

---

# Cuatro formas de abrir un programa

<div class="rejilla-4">
<div class="tarjeta"><span class="ico">📌</span><b>Barra de tareas</b>Si su icono está abajo, <strong>un clic</strong> y listo</div>
<div class="tarjeta sol"><span class="ico">🖥️</span><b>Escritorio</b>Si tiene icono en el escritorio, <strong>doble clic</strong></div>
<div class="tarjeta tinta"><span class="ico">🪟</span><b>Menú Inicio</b>Arriba, los fijados. En <strong>«Todas»</strong> (o bajando), la lista completa de la A a la Z</div>
<div class="tarjeta"><span class="ico">⌨️</span><b>Escribiendo</b>Pulsa Inicio y escribe su nombre. <strong>La que siempre funciona</strong></div>
</div>

<div class="aviso">💡 Un programa abierto sale en la barra de tareas con una <strong>rayita debajo</strong>. Si ya está abierto, pulsa ahí en vez de abrirlo otra vez.</div>

---

<!-- _class: pasos -->

# Buscar un programa escribiendo

1. **Pulsa Inicio**<br>El botón de las cuatro ventanitas, o la tecla <kbd>⊞</kbd> del teclado
2. **Escribe su nombre**<br>Sin hacer clic en ningún sitio: basta con el principio, como **calcu**
3. **Mira la «Mejor coincidencia»**<br>Arriba del todo, con su icono. Comprueba que es el que buscas
4. **Pulsa Intro**<br>O haz un clic en él. Espera un momento a que se abra

---

<!-- _class: pregunta -->

# Ahora os toca: abrid…

- La **Calculadora**, escribiendo su nombre
- El **Bloc de notas**, buscándolo en «Todas»
- **Edge**, desde la barra de tareas
- Y cerrad los tres con la **✕** de la esquina

---

# Las teclas que más vas a usar

<div class="teclas">
<div><kbd>Intro ↵</kbd><span>Aceptar, buscar o ir a la página</span></div>
<div><kbd>⟵</kbd><span>Borrar lo de la izquierda</span></div>
<div><kbd>Supr</kbd><span>Borrar lo de la derecha</span></div>
<div><kbd>⇧ Mayús</kbd><span>Con ella pulsada, mayúscula</span></div>
<div><kbd>Bloq Mayús</kbd><span>Todo en mayúsculas</span></div>
<div><kbd>Esc</kbd><span>Cancelar o cerrar un menú</span></div>
<div><kbd>Tab ⇥</kbd><span>Pasar a la casilla siguiente</span></div>
<div><kbd>.</kbd><span>El punto de las direcciones</span></div>
<div><kbd>-</kbd><span>El guion, al lado del punto</span></div>
</div>

<div class="aviso">🔑 Antes de escribir una contraseña, mira que <strong>Bloq Mayús</strong> esté apagado.</div>

---

# Cómo se escribe la arroba

Las teclas con tres símbolos: el de abajo a la derecha sale con **Alt Gr**.

<div class="arroba"><kbd>Alt Gr</kbd><span>+</span><kbd>2</kbd><span>=</span><span>@</span></div>

<div class="rejilla-2 compacta">
<div class="tarjeta"><b>1. Mantén pulsada Alt Gr</b>Está a la derecha de la barra espaciadora</div>
<div class="tarjeta sol"><b>2. Pulsa el 2 y suelta las dos</b>El 2 de la fila de arriba, no el del teclado numérico</div>
</div>

---

# Atajos que sacan de apuros

<div class="teclas ancho">
<div><span><kbd>Ctrl</kbd> <kbd>Z</kbd></span><span>Deshacer lo último</span></div>
<div><span><kbd>Ctrl</kbd> <kbd>+</kbd></span><span>Ver la página más grande</span></div>
<div><span><kbd>Ctrl</kbd> <kbd>C</kbd></span><span>Copiar lo seleccionado</span></div>
<div><span><kbd>Ctrl</kbd> <kbd>−</kbd></span><span>Ver la página más pequeña</span></div>
<div><span><kbd>Ctrl</kbd> <kbd>V</kbd></span><span>Pegar lo copiado</span></div>
<div><span><kbd>Ctrl</kbd> <kbd>0</kbd></span><span>Volver al tamaño normal</span></div>
</div>

<div class="aviso">👓 Si la letra de una página se te queda corta, <strong>Ctrl</strong> y <strong>+</strong> las veces que haga falta.</div>

---

# Hacer una captura de pantalla

<div class="arroba"><kbd>⊞ Win</kbd><span>+</span><kbd>⇧ Mayús</kbd><span>+</span><kbd>S</kbd></div>

<div class="rejilla-3 compacta">
<div class="tarjeta"><b>1. Pulsa las tres teclas</b>La pantalla se oscurece y el ratón se vuelve una cruz</div>
<div class="tarjeta sol"><b>2. Arrastra un rectángulo</b>Mantén pulsado el botón izquierdo sobre lo que quieras y suelta</div>
<div class="tarjeta tinta"><b>3. Pégala con Ctrl + V</b>En Gemini, en un correo o en un documento</div>
</div>

<div class="aviso">📁 También se guarda sola en <strong>Imágenes</strong> <span class="ruta">›</span> <strong>Capturas de pantalla</strong>. Antes de enviarla, mira que no salga nada privado.</div>

---

<!-- _class: pasos -->

# ¿Para qué sirve una captura?

1. **Pedir ayuda**<br>Me sale un mensaje que no entiendo: lo capturo y se lo enseño a alguien, o a Gemini
2. **Guardar un dato**<br>Una cita, un horario, un número de reserva: sin copiarlo a mano
3. **Preguntar a la IA**<br>Pego la captura en Gemini y le pregunto: «¿qué significa esto?»
4. **Explicar un paso**<br>A un familiar o a mí en clase: «me he quedado aquí»

---

<!-- _class: portada -->
<!-- header: 'El navegador' -->
<!-- _header: '' -->
<!-- _footer: '' -->

Parte 2

# El navegador

## El programa para entrar en internet

---

# Cuatro palabras que se confunden

<div class="rejilla-2">
<div class="tarjeta"><span class="ico">🛣️</span><b>Internet</b>La red que une los ordenadores del mundo. Las <strong>carreteras</strong></div>
<div class="tarjeta sol"><span class="ico">🚗</span><b>El navegador</b>El programa con el que viajas: Edge, Chrome… El <strong>coche</strong></div>
<div class="tarjeta tinta"><span class="ico">🏠</span><b>La página web</b>El sitio al que vas: la UAL, un periódico… La <strong>casa</strong></div>
<div class="tarjeta"><span class="ico">🗺️</span><b>El buscador</b>Una página que te dice dónde están las demás: Google, Bing… La <strong>guía</strong></div>
</div>

---

# Los navegadores más populares

<div class="logos">
<div class="aqui"><div class="marca"><img src="img/logo-edge.png"></div><b>Edge</b>De Microsoft. Viene con Windows</div>
<div><div class="marca"><img src="img/logo-chrome.png"></div><b>Chrome</b>De Google. El más usado</div>
<div><div class="marca">🧭</div><b>Safari</b>De Apple. En el iPhone, el iPad y el Mac</div>
<div><div class="marca"><img src="img/logo-firefox.png"></div><b>Firefox</b>De Mozilla, una fundación sin ánimo de lucro</div>
<div><div class="marca"><img src="img/logo-opera.png"></div><b>Opera</b>De origen noruego</div>
</div>

<div class="aviso">🖥️ En el aula tenemos <strong>Edge</strong>. En casa, el que quieras: todos se manejan casi igual.</div>

<div class="credito">Logotipos: Microsoft, Google, Mozilla y Opera · vía Wikimedia Commons</div>

---

<!-- _class: pasos -->

# Abrir Edge

1. **Busca su icono**<br>La ola azul y verde, en la barra de tareas
2. **Haz un clic**<br>Solo uno, con el botón izquierdo
3. **¿No está?**<br>Pulsa Inicio, escribe **edge** y pulsa Intro
4. **¿Te sale alguna bienvenida?**<br>Ciérrala: no inicies sesión en Edge ni importes nada

---

# Así es por dentro

<div class="nav">
<div class="pestanas"><span class="pestana activa"><b class="num">1</b>Universidad de Almería ✕</span><span class="pestana">Gmail ✕</span><span class="mas"><b class="num">2</b>＋</span><span class="ventana"><span>—</span><span>▢</span><span>✕</span></span></div>
<div class="fila"><b class="num">3</b><span>←</span><span>→</span><b class="num">4</b><span>⟳</span><span class="url"><b class="num">5</b>www.ual.es</span><b class="num">6</b><span class="menu">···</span></div>
<div class="hueco"><b class="num">7</b>Aquí se ve la página</div>
</div>

<ol class="leyenda dos-col">
<li><strong>Pestaña:</strong> cada página abierta</li>
<li><strong>Pestaña nueva</strong></li>
<li><strong>Atrás</strong> y <strong>adelante</strong></li>
<li><strong>Actualizar:</strong> volver a cargar la página</li>
<li><strong>Barra de direcciones</strong></li>
<li><strong>Menú:</strong> más opciones y ajustes</li>
<li><strong>La página:</strong> se baja con la rueda</li>
</ol>

---

# Tres botones para no perderse

<div class="rejilla-3 grande">
<div class="tarjeta"><b>← &nbsp;Atrás</b>Vuelve a la página anterior. El más útil de todos</div>
<div class="tarjeta sol"><b>→ &nbsp;Adelante</b>Si has vuelto atrás y te arrepientes</div>
<div class="tarjeta tinta"><b>⟳ &nbsp;Actualizar</b>Si la página no carga bien o se queda parada</div>
</div>

<div class="aviso">💡 ¿<strong>Atrás</strong> está en gris? Quizá se abrió otra pestaña: ciérrala y verás la anterior.</div>

---

# Las pestañas

Como los separadores de una carpeta: **varias páginas abiertas a la vez** en la misma ventana.

<div class="rejilla-4">
<div class="tarjeta"><b>Abrir</b>Pulsa el <strong>＋</strong> que hay tras la última pestaña</div>
<div class="tarjeta sol"><b>Cambiar</b>Haz clic en la pestaña que quieras ver</div>
<div class="tarjeta alerta"><b>Cerrar</b>Pulsa la <strong>✕</strong> de esa pestaña</div>
<div class="tarjeta tinta"><b>Recuperar</b>¿La cerraste sin querer? <strong>Ctrl + Mayús + T</strong></div>
</div>

<div class="aviso">⚠️ La <strong>✕</strong> de la pestaña cierra una página. La <strong>✕</strong> de la esquina cierra <strong>todo</strong> el navegador.</div>

---

<!-- _class: portada -->
<!-- header: 'La barra de direcciones' -->
<!-- _header: '' -->
<!-- _footer: '' -->

Parte 3

# La barra de direcciones

## Cómo llegar a una página

---

# ¿Qué es una dirección?

Cada página de internet tiene la suya, como las casas. Es la **URL**.

<div class="partes">
<div class="gris"><b>https://</b>Conexión cifrada.<br>No hace falta escribirlo</div>
<div><b>gemini</b>El servicio<br>concreto</div>
<div class="clave"><b>.google.com</b>De quién es:<br>lo más importante</div>
</div>

<div class="rejilla-3 compacta">
<div class="tarjeta"><b>Sin espacios</b>Todo seguido, con sus puntos</div>
<div class="tarjeta sol"><b>Sin tildes</b>Y da igual en mayúsculas o minúsculas</div>
<div class="tarjeta tinta"><b>Al final, Intro</b>Hasta entonces no va a ningún sitio</div>
</div>

---

# La barra sirve para dos cosas

<div class="dos">
<div class="tarjeta"><b>📍 Escribes una dirección</b>
<div class="nav solo-barra"><div class="fila"><span class="url">ual.es</span></div></div>
Lleva un punto y no tiene espacios. Te lleva <strong>directamente</strong> a esa página.
</div>
<div class="tarjeta sol"><b>🔎 Escribes palabras</b>
<div class="nav solo-barra"><div class="fila"><span class="url">universidad almería</span></div></div>
Se las pasa al <strong>buscador</strong>, y te sale una lista de páginas para elegir.
</div>
</div>

<div class="aviso">⚠️ Basta un espacio de más para que una dirección se convierta en una búsqueda.</div>

---

# Escribir en la barra

<div class="nav solo-barra"><div class="fila"><span>←</span><span>→</span><span>⟳</span><span class="url">gemini.google.com</span><kbd>Intro ↵</kbd></div></div>

1. **Haz un clic** en la barra: lo que había se queda en azul
2. **Escribe encima**: no hace falta borrarlo antes
3. **Pulsa Intro** y espera a que cargue

<div class="aviso">💡 La barra suele autocompletar las búsquedas o las URLs con las más frecuentemente usadas. Si no acierta con lo que querías, pulsa <strong>Supr</strong> o sigue escribiendo por tu cuenta.</div>

---

# Cuando yo diga «id a…»

Hay dos caminos, y los dos valen:

<div class="rejilla-2">
<div class="tarjeta"><span class="ico">📍</span><b>Escribir la dirección</b>Si os la digo o la veis en la pantalla: <span class="dir">drive.google.com</span> e Intro. Es lo más <strong>directo y seguro</strong>.</div>
<div class="tarjeta sol"><span class="ico">🔎</span><b>Escribir el nombre</b>Si no os acordáis: <span class="dir">google drive</span> e Intro. Después, <strong>elegid bien</strong> en la lista de resultados.</div>
</div>

<div class="aviso">🙋 ¿No te ha salido lo mismo que en mi pantalla? Levanta la mano: lo vemos juntos.</div>

---

<!-- _class: pregunta -->

# ¿Dirección o búsqueda?

- ual.es
- el tiempo en Almería
- gmail.com
- receta de gazpacho
- drive. google. com

---

# ¿Dirección o búsqueda?

<table class="juego">
<tr><th>Si escribo…</th><th>Edge hace esto</th></tr>
<tr><td>ual.es</td><td class="d">📍 Va a la web de la UAL</td></tr>
<tr><td>el tiempo en Almería</td><td>🔎 Lo busca</td></tr>
<tr><td>gmail.com</td><td class="d">📍 Va a Gmail</td></tr>
<tr><td>receta de gazpacho</td><td>🔎 La busca</td></tr>
<tr><td>drive. google. com</td><td>🔎 Lo busca: le sobran los espacios</td></tr>
</table>

---

<!-- _class: portada -->
<!-- header: 'El buscador' -->
<!-- _header: '' -->
<!-- _footer: '' -->

Parte 4

# El buscador

## La guía para encontrar páginas

---

# ¿Qué es un buscador?

<div class="cadena">
<div class="tarjeta"><span class="ico">⌨️</span><b>Escribes</b>Unas pocas palabras sobre lo que quieres</div>
<div class="flecha">→</div>
<div class="tarjeta sol"><span class="ico">🗂️</span><b>Busca</b>En una lista enorme de páginas que ya ha recorrido</div>
<div class="flecha">→</div>
<div class="tarjeta tinta"><span class="ico">📋</span><b>Te propone</b>Una lista de resultados, y tú decides cuál abrir</div>
</div>

<div class="aviso">📚 Es como el fichero de una biblioteca: te dice <strong>dónde está</strong> cada libro.</div>

---

# Los buscadores más populares

<div class="logos cuatro">
<div><div class="marca"><img src="img/logo-google.png"></div><b>Google</b><span class="dir">google.com</span>El más usado, con diferencia</div>
<div class="aqui"><div class="marca"><img src="img/logo-bing.png"></div><b>Bing</b><span class="dir">bing.com</span>De Microsoft. El que trae Edge</div>
<div><div class="marca"><img src="img/logo-yahoo.png"></div><b>Yahoo</b><span class="dir">yahoo.com</span>Uno de los veteranos</div>
<div><div class="marca"><img src="img/logo-duckduckgo.png"></div><b>DuckDuckGo</b><span class="dir">duckduckgo.com</span>No te sigue para la publicidad</div>
</div>

<div class="aviso">💡 ¿Prefieres Google? Escribe <strong>google.com</strong> en la barra, o haz que Edge lo use siempre: lo vemos enseguida.</div>

<div class="credito">Logotipos: Google, Microsoft, Yahoo y DuckDuckGo · vía Wikimedia Commons</div>

---

# Navegador y buscador no son lo mismo

| | Navegador | Buscador |
|---|---|---|
| **¿Qué es?** | Un **programa** del ordenador o del móvil | Una **página web** |
| **¿Para qué?** | Para **ver** cualquier página | Para **encontrar** páginas |
| **De Microsoft** | Edge | Bing |
| **De Google** | Chrome | Google |

<div class="aviso">🔀 Se pueden mezclar: con <strong>Edge</strong> se entra en <strong>Google</strong>, y con <strong>Chrome</strong>, en <strong>Bing</strong>.</div>

---

<!-- _class: pasos -->

# Que Edge busque con Google

1. **Abre la configuración**<br>Menú **···** <span class="ruta">›</span> «Configuración»
2. **Busca el ajuste**<br>En la casilla «Buscar en la configuración», escribe **motor**
3. **Elige Google**<br>En «Motor de búsqueda usado en la barra de direcciones», despliega la lista
4. **Compruébalo**<br>Busca **gazpacho** en la barra: tiene que salir Google

---

# Bing todavía asoma a veces

<div class="rejilla-3">
<div class="tarjeta"><span class="ico">🆕</span><b>En la pestaña nueva</b>Su casilla de búsqueda sigue usando Bing. Escribe en la <strong>barra de arriba</strong></div>
<div class="tarjeta sol"><span class="ico">🙅</span><b>Si Edge insiste</b>A veces te propone volver a Bing. No hace falta aceptar: <strong>quédate con Google</strong></div>
<div class="tarjeta tinta"><span class="ico">🔄</span><b>En el aula</b>Al reiniciar el PC puede volver a Bing. Se cambia otra vez en un minuto</div>
</div>

<div class="aviso">🏠 En casa se cambia <strong>una sola vez</strong> y se queda así. En Chrome no hace falta: ya viene con Google.</div>

---

# La lista de resultados

<div class="dos">
<div class="nav resultados">
<div class="fila"><span class="url"><b class="num">1</b>google drive</span></div>
<div class="cuerpo">
<div class="res"><b class="num">2</b><b>✨ Resumen con IA</b>Google Drive es un servicio para guardar…</div>
<div class="res anuncio"><b class="num">3</b><b>Patrocinado</b>Guarda tus archivos con nosotros</div>
<div class="res"><b class="num">4</b><small>drive.google.com</small><b>Google Drive: iniciar sesión</b></div>
</div>
</div>
<div>
<ol class="leyenda">
<li><strong>Lo que has buscado:</strong> se puede corregir</li>
<li><strong>Resumen con IA:</strong> no siempre sale, y puede equivocarse</li>
<li><strong>Anuncio:</strong> han pagado por salir ahí</li>
<li><strong>Resultado:</strong> fíjate en la dirección y pulsa en el título</li>
</ol>
</div>
</div>

---

<!-- _class: riesgo -->

# El primero no siempre es el bueno

<div class="rejilla-3">
<div class="tarjeta"><span class="ico">📢</span><b>Los anuncios</b>Salen arriba y llevan la palabra «Patrocinado»</div>
<div class="tarjeta"><span class="ico">🎭</span><b>Las imitaciones</b>Webs que se hacen pasar por la oficial para cobrarte o robarte la clave</div>
<div class="tarjeta"><span class="ico">🔍</span><b>Qué mirar</b>La <strong>dirección</strong>, antes de pulsar y otra vez al entrar</div>
</div>

> Donde tengas que poner una **contraseña**, mejor escribe tú manualmente la dirección en la barra.

---

<!-- _class: portada -->
<!-- header: 'Tu cuenta de la UAL' -->
<!-- _header: '' -->
<!-- _footer: '' -->

Parte 5

# Tu cuenta de la UAL

## Entrar en Gmail, Drive y Gemini, y salir al terminar

---

# Lo que necesitas para entrar

<div class="correo-ual">abc123<i>@inlumine.ual.es</i></div>

<div class="rejilla-2">
<div class="tarjeta"><span class="ico">✉️</span><b>Tu correo, completo</b>Tu usuario (3 letras y 3 números) y detrás <strong>@inlumine.ual.es</strong></div>
<div class="tarjeta sol"><span class="ico">🔑</span><b>Tu contraseña</b>La misma con la que entras en <strong>campus.ual.es</strong></div>
</div>

<div class="aviso">⚠️ No termina en <strong>@gmail.com</strong> ni en <strong>@ual.es</strong>, pero es una cuenta de Google.</div>

---

# Una cuenta, muchos servicios

<div class="logos tres">
<div><div class="marca"><img src="img/logo-gmail.png"></div><b>Gmail</b><span class="dir">gmail.com</span>El correo: leer, escribir y enviar mensajes</div>
<div><div class="marca"><img src="img/logo-drive.png"></div><b>Drive</b><span class="dir">drive.google.com</span>La nube: guardar archivos y abrirlos desde cualquier sitio</div>
<div><div class="marca"><img src="img/logo-gemini.png"></div><b>Gemini</b><span class="dir">gemini.google.com</span>La inteligencia artificial: preguntar y pedir ayuda</div>
</div>

<div class="aviso">🎟️ Se entra <strong>una sola vez</strong>: si estás en Gmail, estás en Drive y en Gemini.</div>

<div class="credito">Logotipos: Google · vía Wikimedia Commons</div>

---

# Antes de entrar: una ventana InPrivate

El PC del aula lo usa más gente. Al cerrar las ventanas **InPrivate**, Edge borra tu sesión y tu historial.

<div class="rejilla-2">
<div class="tarjeta"><b>Cómo se abre</b>En Edge, menú <strong>···</strong> <span class="ruta">›</span> «Nueva ventana InPrivate»</div>
<div class="tarjeta sol"><b>Cómo se reconoce</b>Es oscura y pone <strong>InPrivate</strong> arriba, junto a las pestañas</div>
</div>

<div class="aviso">📥 Lo que descargues sí se queda en el PC: bórralo, y vacía la Papelera.</div>

---

<!-- _class: pasos -->

# Entrar, paso a paso (1 de 2)

1. **Ve a Google**<br>Escribe **google.com** en la barra y pulsa Intro
2. **Si pregunta por las cookies**<br>Pulsa «Rechazar todo»
3. **Inicia sesión**<br>Botón «Iniciar sesión», arriba a la derecha
4. **Escribe tu correo completo**<br>abc123<b>@inlumine.ual.es</b> y pulsa «Siguiente»

---

<!-- _class: pasos -->

# Entrar, paso a paso (2 de 2)

<ol style="counter-reset: paso 4">
<li><strong>Escribe tu contraseña</strong><br>La misma del campus virtual y del aula virtual</li>
<li><strong>Si Google pregunta algo más</strong><br>La primera vez, acepta la bienvenida. El resto, «Ahora no»</li>
<li><strong>¿Guardar la contraseña?</strong><br>Si Edge lo pregunta: <strong>Nunca</strong>, en un PC del aula, en casa sí</li>
<li><strong>Comprueba que estás dentro</strong><br>Arriba a la derecha sale tu inicial o tu foto de perfil</li>
</ol>

---

# ¿Con qué cuenta he entrado?

<div class="dos">
<div class="menu-cuenta">
<b>abc123@inlumine.ual.es</b>
<span class="foto-g">L</span>
<div>¡Hola, Lucía!</div>
<div class="boton">Añadir otra cuenta</div>
<div class="boton">Cerrar sesión</div>
</div>
<div>
<p class="rotulo">Arriba a la derecha</p>

- Pulsa en el **círculo** con tu inicial o tu foto
- Mira el **correo**: tiene que acabar en **@inlumine.ual.es**
- Si es la cuenta de **otra persona**, cierra su sesión y entra con la tuya

</div>
</div>

---

# Ir de Gmail a Drive y a Gemini

<div class="rejilla-2">
<div class="tarjeta"><span class="ico">📍</span><b>Con la dirección</b>Abre una pestaña con el <strong>＋</strong> y escribe <span class="dir">gmail.com</span>, <span class="dir">drive.google.com</span> o <span class="dir">gemini.google.com</span></div>
<div class="tarjeta sol"><span class="ico">⠿</span><b>Con los nueve puntos</b>En las páginas de Google, junto a tu foto. Ahí están todas sus aplicaciones</div>
</div>

<div class="aviso">🗂️ Una pestaña para cada cosa: así pasas de una a otra sin perder nada.</div>

---

# ¿No te deja entrar?

<div class="rejilla-2 compacta">
<div class="tarjeta"><b>«No se ha encontrado tu cuenta»</b>Revisa el correo: ¿lleva la <strong>@</strong>? ¿Acaba en <strong>inlumine.ual.es</strong>? Si está bien, quizá falta activarla en campus.ual.es</div>
<div class="tarjeta sol"><b>«Contraseña incorrecta»</b>Mira <strong>Bloq Mayús</strong> y pulsa «Mostrar contraseña» si nadie más ve tu pantalla</div>
<div class="tarjeta tinta"><b>Sale la cuenta de otra persona</b>Pulsa «Usar otra cuenta» y escribe la tuya</div>
<div class="tarjeta alerta"><b>No recuerdo la contraseña</b>En campus.ual.es, «¿Olvidó su contraseña?». No la pruebes muchas veces seguidas</div>
</div>

---

<!-- _class: pasos -->

# Salir, paso a paso

1. **Pulsa tu foto o tu inicial**<br>Arriba a la derecha, en Gmail, Drive o Gemini
2. **Pulsa «Cerrar sesión»**<br>Si pone «en todas las cuentas», también vale
3. **Quita tu cuenta de la lista**<br>Si sigue saliendo: «Quitar una cuenta» y elige la tuya
4. **Cierra todas las ventanas**<br>Con la ✕ de la esquina, también las InPrivate

---

<!-- _class: riesgo -->

# Cerrar la ventana no siempre es salir

<div class="dos">
<div class="tarjeta"><b>Ventana normal</b>Si solo la cierras, tu sesión <strong>sigue abierta</strong>: quien se siente después puede leer tu correo.</div>
<div class="tarjeta tinta"><b>Ventana InPrivate</b>La sesión se borra al cerrar <strong>todas</strong> las ventanas InPrivate. Si queda una, sigues dentro.</div>
</div>

> Por eso, siempre las dos cosas: **primero cerrar sesión** y **después cerrar las ventanas**.

---

# ¿Y si se me olvida salir?

Con tu cuenta de la UAL, **desde otro ordenador o desde el móvil**:

<ol style="font-size:32px">
<li>Entra en <span class="dir">myaccount.google.com</span></li>
<li>Abre <strong>Seguridad e inicio de sesión</strong></li>
<li>En «Tus dispositivos», <strong>Gestionar todos los dispositivos</strong></li>
<li>Elige el PC del aula y pulsa <strong>Cerrar sesión</strong></li>
</ol>

<div class="aviso">💡 Si el PC sale varias veces, ciérralas todas, de una en una.</div>

---

# La rutina de cada jueves

<div class="rejilla-2">
<div class="tarjeta"><b>☀️ Al llegar</b>
<ul>
<li>Abrir Edge y una ventana InPrivate</li>
<li>Entrar con la cuenta de la UAL</li>
<li>Comprobar que es la mía</li>
</ul>
</div>
<div class="tarjeta alerta"><b>👋 Al irme</b>
<ul>
<li>Guardar mi trabajo en Drive</li>
<li>Borrar mis descargas y capturas</li>
<li>Cerrar sesión y las ventanas</li>
</ul>
</div>
</div>

<div class="aviso">🔐 En el PC del aula, solo la cuenta de la UAL. Lo personal, en tu móvil.</div>

---

<!-- _class: resumen -->
<!-- header: 'El ordenador del aula' -->

# Para recordar

1. El **navegador** es el programa; el **buscador**, una página
2. En la barra, una **dirección** te lleva y unas **palabras** buscan
3. Antes de poner una contraseña, mira la **dirección**
4. Tu cuenta acaba en **@inlumine.ual.es** y sirve para todo Google
5. Al terminar: **cerrar sesión** y cerrar las ventanas

---

<!-- _class: cierre -->
<!-- _header: '' -->
<!-- _footer: '' -->
<!-- _paginate: false -->

Taller de Informática

# ¡A navegar!
