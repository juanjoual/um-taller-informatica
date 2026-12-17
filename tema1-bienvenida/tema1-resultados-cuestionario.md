---
marp: true
theme: ual
lang: es
size: 16:9
paginate: true
title: 'Resultados del cuestionario'
description: 'Taller de Informática'
header: 'Resultados del cuestionario inicial'
footer: 'Taller de Informática · Universidad de Mayores · UAL'
---

<style>
.rotulo { font-size: 18px !important; font-weight: 800; letter-spacing: .16em; text-transform: uppercase; color: var(--texto-suave) !important; margin: 0 0 12px !important; }
.datos { display: flex; gap: 16px; flex-wrap: wrap; margin: 6px 0 26px; }
.datos span {
  display: inline-flex; align-items: center; gap: 10px;
  background: var(--ual-velo); border: 2px solid var(--ual-claro);
  border-radius: 999px; padding: 8px 24px; font-size: 27px; font-weight: 700; color: var(--ual-oscuro);
}

/* Barras horizontales (una o varias partes) */
.grafico { display: flex; flex-direction: column; gap: 9px; margin-top: 2px; }
.fila { display: grid; grid-template-columns: 270px 1fr 92px; align-items: center; gap: 16px; font-size: 24px; font-weight: 700; line-height: 1.1; color: var(--ual-tinta); }
.fila > span:first-child { text-align: right; }
.fila .pista { display: flex; height: 30px; border-radius: 8px; overflow: hidden; background: var(--ual-velo); }
.fila .pista i { display: block; height: 100%; }
.fila .pista i.si { background: var(--ual); }
.fila .pista i.con { background: #8fb0d3; }
.fila .pista i.no { background: #e3e8ee; }
.fila .cifra { font-weight: 900; color: var(--ual); }
.fila.foco > span:first-child, .fila.foco .cifra { color: var(--alerta); font-weight: 900; }
.fila.destaca { color: var(--ual); font-weight: 900; }
.fila.destaca .pista i.si { background: var(--sol); }
.grafico.grande .fila { font-size: 28px; grid-template-columns: 330px 1fr 80px; }
.grafico.grande .fila .pista { height: 36px; }
.grafico.grande { gap: 13px; }
.grafico.ancho .fila { grid-template-columns: 400px 1fr 60px; font-size: 26px; }
.grafico.ancho { gap: 11px; }
.grafico.medio .fila { font-size: 25px; grid-template-columns: 330px 1fr 60px; }
.grafico.medio .fila .pista { height: 28px; }
.leyenda-g { display: flex; gap: 30px; margin: 0 0 14px 286px; font-size: 21px; font-weight: 700; color: var(--texto-suave); }
.leyenda-g span::before { content: ''; display: inline-block; width: 20px; height: 20px; border-radius: 5px; margin-right: 9px; vertical-align: -3px; }
.leyenda-g .si::before { background: var(--ual); }
.leyenda-g .con::before { background: #8fb0d3; }
.leyenda-g .no::before { background: #e3e8ee; border: 1px solid #c9d2dc; }
.leyenda-g .derecha { margin-left: auto; }

/* Dos cifras enfrentadas */
.cara { text-align: center; }
.cara .dato { font-size: 96px; }
.cara .dato small { font-size: 40px; color: var(--texto-suave); }
.cara b { display: block; font-size: 32px; margin: 10px 0 4px; }

/* Citas del alumnado */
.citas .tarjeta { font-size: 28px; font-weight: 700; line-height: 1.3; color: var(--ual-tinta); }
.citas .tarjeta::before { content: '“'; display: block; font: 900 70px/0.6 Georgia, serif; color: var(--sol); margin: 18px 0 4px; }
</style>

<!-- _class: portada -->
<!-- _header: '' -->
<!-- _footer: '' -->
<!-- _paginate: false -->

Taller de Informática

## Tema 1 · Bienvenida

# Resultados del cuestionario

Universidad de Mayores · Universidad de Almería

---

# El móvil, nuestro aparato común

<div class="rejilla-3">
<div class="tarjeta"><span class="dato">13</span><b>de 13</b>tenéis wifi en casa</div>
<div class="tarjeta sol"><span class="dato">12</span><b>de 13</b>traeréis el móvil a clase</div>
<div class="tarjeta tinta"><span class="dato">8 · 4</span><b>Android · iPhone</b>los dos sistemas, en el mismo grupo</div>
</div>

<div class="aviso">📱 Por eso las fichas tendrán <strong>dos versiones</strong>: una para Android y otra para iPhone.</div>

---

# Vuestras cuentas

| | Resultado |
|---|---|
| ✉️ Correo electrónico | **12 de 13** lo tenéis y sabéis entrar |
| 🔑 Contraseña de Google o Apple | **6** la sabéis · **3** la tenéis apuntada · **4** no |
| 🪪 Cl@ve o certificado digital | **6** las dos · **3** solo el certificado |

<div class="aviso">🔑 La contraseña de Google o Apple es la llave de la nube, las copias de seguridad y las actualizaciones. <strong>¡Buscadla y conservadla a buen recaudo!</strong></div>

---

# Sabéis más de lo que creéis

<div class="dos">
<div class="tarjeta cara"><span class="dato">47<small>/100</small></span><b>Lo que creéis</b>Vuestra confianza con el móvil, el ordenador e internet</div>
<div class="tarjeta sol cara"><span class="dato">59<small>/100</small></span><b>Lo que sabéis hacer</b>Las 28 tareas: sin ayuda, con ayuda o todavía no</div>
</div>

<div class="aviso">💻 8 de 13 decís tener poca confianza con el ordenador… pero la mayoría escribe una carta, rellena un PDF e imprime <strong>sin ayuda</strong>.</div>

---

<!-- _class: portada -->
<!-- header: '¿Qué sabéis hacer?' -->
<!-- _header: '' -->
<!-- _footer: '' -->

Parte 1

# ¿Qué sabéis hacer?

## Lo que ya domináis y lo que vamos a aprender

---

# Esto ya lo domináis

<p class="rotulo">Personas que lo hacen sin ayuda (de 13)</p>

<div class="grafico grande">
<div class="fila"><span>🔎 Buscar en Google</span><span class="pista"><i class="si" style="width: 92%"></i></span><span class="cifra">12</span></div>
<div class="fila"><span>📲 Instalar una aplicación</span><span class="pista"><i class="si" style="width: 85%"></i></span><span class="cifra">11</span></div>
<div class="fila"><span>🎙️ Nota de voz o foto</span><span class="pista"><i class="si" style="width: 85%"></i></span><span class="cifra">11</span></div>
<div class="fila"><span>🚫 Bloquear un número</span><span class="pista"><i class="si" style="width: 85%"></i></span><span class="cifra">11</span></div>
<div class="fila"><span>🏦 Consultar el banco</span><span class="pista"><i class="si" style="width: 85%"></i></span><span class="cifra">11</span></div>
<div class="fila"><span>🗑️ Liberar espacio</span><span class="pista"><i class="si" style="width: 77%"></i></span><span class="cifra">10</span></div>
<div class="fila"><span>🖨️ Imprimir</span><span class="pista"><i class="si" style="width: 77%"></i></span><span class="cifra">10</span></div>
</div>

---

# Área por área

<div class="leyenda-g"><span class="si">Sin ayuda</span><span class="con">Con ayuda</span><span class="no">Todavía no</span><span class="derecha">% todavía no</span></div>

<div class="grafico">
<div class="fila"><span>WhatsApp</span><span class="pista"><i class="si" style="flex: 77"></i><i class="con" style="flex: 8"></i><i class="no" style="flex: 15"></i></span><span class="cifra">15 %</span></div>
<div class="fila"><span>Correo</span><span class="pista"><i class="si" style="flex: 62"></i><i class="con" style="flex: 23"></i><i class="no" style="flex: 15"></i></span><span class="cifra">15 %</span></div>
<div class="fila"><span>Documentos</span><span class="pista"><i class="si" style="flex: 64"></i><i class="con" style="flex: 13"></i><i class="no" style="flex: 23"></i></span><span class="cifra">23 %</span></div>
<div class="fila"><span>Archivos y fotos</span><span class="pista"><i class="si" style="flex: 46"></i><i class="con" style="flex: 29"></i><i class="no" style="flex: 25"></i></span><span class="cifra">25 %</span></div>
<div class="fila"><span>Trámites</span><span class="pista"><i class="si" style="flex: 63"></i><i class="con" style="flex: 11"></i><i class="no" style="flex: 26"></i></span><span class="cifra">26 %</span></div>
<div class="fila"><span>Móvil</span><span class="pista"><i class="si" style="flex: 59"></i><i class="con" style="flex: 14"></i><i class="no" style="flex: 27"></i></span><span class="cifra">27 %</span></div>
<div class="fila"><span>Internet</span><span class="pista"><i class="si" style="flex: 51"></i><i class="con" style="flex: 15"></i><i class="no" style="flex: 33"></i></span><span class="cifra">33 %</span></div>
<div class="fila foco"><span>Seguridad</span><span class="pista"><i class="si" style="flex: 42"></i><i class="con" style="flex: 13"></i><i class="no" style="flex: 45"></i></span><span class="cifra">45 %</span></div>
<div class="fila foco"><span>Inteligencia artificial</span><span class="pista"><i class="si" style="flex: 31"></i><i class="con" style="flex: 15"></i><i class="no" style="flex: 54"></i></span><span class="cifra">54 %</span></div>
<div class="fila foco"><span>La nube</span><span class="pista"><i class="si" style="flex: 4"></i><i class="con" style="flex: 23"></i><i class="no" style="flex: 73"></i></span><span class="cifra">73 %</span></div>
</div>

---

# Lo que más cuesta

<p class="rotulo">Personas que todavía no saben hacerlo (de 13)</p>

<div class="grafico grande ancho">
<div class="fila"><span>☁️ Copia de las fotos</span><span class="pista"><i class="si" style="width: 77%"></i></span><span class="cifra">10</span></div>
<div class="fila"><span>🔐 Verificación en dos pasos</span><span class="pista"><i class="si" style="width: 69%"></i></span><span class="cifra">9</span></div>
<div class="fila"><span>☁️ Guardar en la nube</span><span class="pista"><i class="si" style="width: 69%"></i></span><span class="cifra">9</span></div>
<div class="fila"><span>🤖 Detectar lo hecho con IA</span><span class="pista"><i class="si" style="width: 69%"></i></span><span class="cifra">9</span></div>
<div class="fila"><span>📰 ¿Esta web es de fiar?</span><span class="pista"><i class="si" style="width: 62%"></i></span><span class="cifra">8</span></div>
<div class="fila"><span>🔠 Agrandar la letra</span><span class="pista"><i class="si" style="width: 46%"></i></span><span class="cifra">6</span></div>
<div class="fila"><span>🎣 Reconocer un engaño</span><span class="pista"><i class="si" style="width: 46%"></i></span><span class="cifra">6</span></div>
</div>
<p>
<p class="nota">Casi todo sirve para proteger y conservar lo que ya usáis cada día.</p>

---

<!-- _class: portada -->
<!-- header: 'Lo que queréis aprender' -->
<!-- _header: '' -->
<!-- _footer: '' -->

Parte 2

# Lo que queréis aprender

## Y cómo os gusta hacerlo

---

# Vuestros temas favoritos

<p class="rotulo">Personas que lo eligen entre sus temas (de 13)</p>

<div class="grafico medio">
<div class="fila destaca"><span>☁️ La nube</span><span class="pista"><i class="si" style="width: 77%"></i></span><span class="cifra">10</span></div>
<div class="fila"><span>🤖 Inteligencia artificial</span><span class="pista"><i class="si" style="width: 54%"></i></span><span class="cifra">7</span></div>
<div class="fila"><span>📷 Fotos y archivos</span><span class="pista"><i class="si" style="width: 54%"></i></span><span class="cifra">7</span></div>
<div class="fila"><span>🏦 Banco y compras</span><span class="pista"><i class="si" style="width: 46%"></i></span><span class="cifra">6</span></div>
<div class="fila"><span>📄 Documentos</span><span class="pista"><i class="si" style="width: 46%"></i></span><span class="cifra">6</span></div>
<div class="fila"><span>🎣 Estafas y engaños</span><span class="pista"><i class="si" style="width: 38%"></i></span><span class="cifra">5</span></div>
<div class="fila"><span>✉️ Correo</span><span class="pista"><i class="si" style="width: 31%"></i></span><span class="cifra">4</span></div>
<div class="fila"><span>🏥 Cita médica y Cl@ve</span><span class="pista"><i class="si" style="width: 23%"></i></span><span class="cifra">3</span></div>
<div class="fila"><span>💬 WhatsApp</span><span class="pista"><i class="si" style="width: 8%"></i></span><span class="cifra">1</span></div>
</div>

---

# Lo que más queréis es lo que menos domináis

<div class="dos">
<div class="tarjeta sol cara"><span class="dato">10<small> de 13</small></span><b>quieren aprender la nube</b>Es el tema más pedido</div>
<div class="tarjeta cara"><span class="dato">73<small> %</small></span><b>«todavía no» en la nube</b>Es el área que menos domináis</div>
</div>

<div class="aviso">☁️ La nube y la inteligencia artificial serán el <strong>bloque principal</strong> del taller.</div>

---

# Cómo aprendéis mejor

<p class="rotulo">Personas que lo eligen (de 13)</p>

<div class="grafico grande">
<div class="fila"><span>👀 Viendo al profesor</span><span class="pista"><i class="si" style="width: 85%"></i></span><span class="cifra">11</span></div>
<div class="fila"><span>📋 Ficha paso a paso</span><span class="pista"><i class="si" style="width: 77%"></i></span><span class="cifra">10</span></div>
<div class="fila"><span>🏠 Repasando en casa</span><span class="pista"><i class="si" style="width: 54%"></i></span><span class="cifra">7</span></div>
<div class="fila"><span>🎬 Vídeos en casa</span><span class="pista"><i class="si" style="width: 38%"></i></span><span class="cifra">5</span></div>
<div class="fila"><span>🤝 Compañero al lado</span><span class="pista"><i class="si" style="width: 31%"></i></span><span class="cifra">4</span></div>
</div>

<div class="aviso">💡 Primero lo veis en la pantalla grande, después lo hacéis con la ficha, y la ficha os la lleváis a casa.</div>

---

# Con vuestras palabras

<div class="rejilla-2 citas">
<div class="tarjeta">Me gustaría manejar mi portátil al 100 %. Ahora, solo al 25 % si acaso</div>
<div class="tarjeta sol">Usar ordenador, móvil e internet con seguridad y sin miedo</div>
<div class="tarjeta tinta">No tengo claro si el sistema de la nube realmente es aconsejable</div>
<div class="tarjeta">Que nos quedemos atrás las personas mayores</div>
</div>

---

<!-- _class: riesgo -->

# 12 de 13 habéis recibido un intento de engaño

| Engaño | Personas |
|---|---|
| 🏦 Se hacen pasar por el banco | **4** |
| 👨‍👩‍👧 Un falso hijo o familiar pide un Bizum | **4** |
| 📞 Llamadas con ofertas «fantásticas» | **2** |
| 📦 Un paquete de Correos que no existe | **1** |

> Pero solo **4 de 13** os veis capaces de reconocerlo sin ayuda. 
Lo trabajaremos con **casos reales**.

---

<!-- _class: portada -->
<!-- header: 'Qué cambia en el taller' -->
<!-- _header: '' -->
<!-- _footer: '' -->

Parte 3

# Qué cambia en el taller

## Gracias a vuestras respuestas

---

# Un taller a vuestra medida

<div class="rejilla-2">
<div class="tarjeta alerta"><span class="ico">🛡️</span><b>La seguridad, cuanto antes</b>Reconocer engaños, verificación en dos pasos y comprar sin riesgos</div>
<div class="tarjeta sol"><span class="ico">☁️</span><b>Más tiempo para la nube y las fotos</b>Copias de seguridad, liberar espacio y pasar fotos al ordenador</div>
<div class="tarjeta"><span class="ico">🤖</span><b>IA útil y con ojo crítico</b>Preguntarle bien y sospechar de fotos, vídeos y voces falsas</div>
<div class="tarjeta tinta"><span class="ico">⏩</span><b>Más rápido en lo que ya sabéis</b>WhatsApp, correo e impresión: repaso corto y trucos nuevos</div>
</div>

---

<!-- _class: pasos -->

# Cómo vamos a trabajar

1. **Demostración y ficha**<br>Lo veis en pantalla y lo hacéis paso a paso
2. **Android e iPhone**<br>Cada ficha, en las dos versiones y con letra grande
3. **Cada uno a su ritmo**<br>Ficha básica para todos y retos para quien vaya rápido
4. **Ver lo conseguido**<br>Al final de cada sesión repasamos lo que ya sabéis hacer

---

<!-- _class: pregunta -->

# ¿Os reconocéis en estos resultados?

- ¿Qué os ha **sorprendido**?
- ¿Echáis en falta algún tema?

