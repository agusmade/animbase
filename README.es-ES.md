

# AnimBase

[![CI](https://github.com/agusmade/animbase/actions/workflows/ci.yml/badge.svg)](https://github.com/agusmade/animbase/actions/workflows/ci.yml)

[![npm](https://img.shields.io/npm/v/animbase)](https://www.npmjs.com/package/animbase)
[![install size](https://packagephobia.com/badge?p=animbase)](https://packagephobia.com/result?p=animbase)
[![bundlephobia](https://img.shields.io/bundlephobia/minzip/animbase)](https://bundlephobia.com/package/animbase)
[![codecov](https://codecov.io/gh/agusmade/animbase/branch/main/graph/badge.svg)](https://codecov.io/gh/agusmade/animbase)
[![license](https://img.shields.io/badge/license-MIT-green)](https://github.com/agusmade/animbase/blob/main/LICENSE)
[![gh-pages](https://img.shields.io/badge/demo-gh--pages-orange)](https://agusmade.github.io/animbase/)

**El motor de animación declarativo** – Anima elementos HTML usando solo atributos `data-*`. No se requiere JavaScript personalizado.

### 🎮 ¡Pruébalo al instante!

No se requiere instalación. Experimenta con AnimBase directamente en tu navegador:
👉 **[Entorno interactivo](https://agusmade.github.io/animbase/playground/)** (con la función "Descargar HTML")

## ✨ Características

- 🔧 **Totalmente declarativo** vía `data-anim-init` y `data-anim-config`
- 🎮 **Línea de tiempo basada en fotogramas**
- 🎨 Soporta valores numéricos y colores
- ⚡ Suavizado por subvalor (p. ej., `transform: translateY(20px.out)`, `color: #00f.out`)
- 🧠 Detecta e interpola cada número o color en una sola propiedad (p. ej., `box-shadow`, `filter`, `transform`, `outline`, etc.)
- 🎯 Múltiples fuentes de línea de tiempo (2 tipos):
    - Controladas externamente (scroll, rango de entrada, otras)
    - Temporizador activado (en bucle o de ejecución única)
- 🔂 Animación activada con API de control en tiempo de ejecución
- ⏰ Control de reproducción: activar, pausar, reanudar, detener, buscar
- 🔁 Control de dirección con `reverse`
- ☝️ Soporte de reproducción única con `once`
- 🪝 Ganchos (hooks): `onStart` y `onFinish`
- 🧩 Fácil de extender e integrar

---

## 🚀 Instalación

### Usando NPM

```bash
npm install animbase
```

Luego impórtalo manualmente:

```js
import AnimBase from 'animbase';
```

### Usando CDN

```html
<script src="https://cdn.jsdelivr.net/npm/animbase@1.2.0/dist/animbase.iife.min.js"></script>
```

---

## 🧭 Inicio Rápido

### 1. Incluir el script

```html
<script src="https://cdn.jsdelivr.net/npm/animbase@1.2.0/dist/animbase.iife.min.js"></script>
```

### 2. Agrega el elemento animado usando uno de los dos modos de animación:

#### A. Animador Controlado Externamente

Estos usan `data-anim-controller-ref` y/o `data-anim-controlled-by`.

```html
<input type="range" id="range" min="0" max="100" />
<div
	data-anim-controller-ref="#range"
	data-anim-controlled-by="value"
	data-anim-init='{"opacity": "0"}'
	data-anim-config='{"100": {"opacity": "1"}}'
></div>

<!-- Or using scrollY on window -->
<div
	data-anim-controlled-by="scrollY"
	data-anim-init='{"transform": "translateY(100px.out)"}'
	data-anim-config='{"200": {"transform": "translateY(0px.out)"}}'
></div>
```

- `data-anim-controller-ref`: selector del elemento controlador (predeterminado: `window`)
- `data-anim-controlled-by`: propiedad a leer (p. ej. `value`, `scrollTop`, `scrollLeft`)
- `data-anim-listen` (opcional): evento a escuchar (p. ej. `input`, `scroll`, `timeupdate`, etc.)

Comportamiento predeterminado:

- Si solo hay `data-anim-controller-ref` → la propiedad predeterminada es `value`, escucha `input`
- Si solo hay `data-anim-controlled-by` → el objetivo predeterminado es `window`, usa eventos de scroll comunes

#### B. Animador por Tiempo

```html
<!-- Config element (required once per group) -->
<div
	data-anim-trigger-group="hero"
	data-anim-trigger-config='{"speed": 60, "once": false, "reverse": false, "autostart": true}'
></div>

<!-- Animated element(s) -->
<div data-anim-init='{"opacity": "0"}' data-anim-config='{"100": {"opacity": "1"}}' data-anim-trigger-group="hero"></div>

<!-- Optional JS control -->
<script>
	AnimBase.trigger('hero');
</script>
```

> La configuración del grupo debe colocarse en un elemento separado y no animado.

---

## 📚 Documentación

Referencia de la API y guía de uso:  
👉 [https://agusmade.github.io/animbase/docs](https://agusmade.github.io/animbase/docs)

---

## 🎨 Galería de Demos

Explora demos en vivo de AnimBase en acción:  
👉 [https://agusmade.github.io/animbase/demo](https://agusmade.github.io/animbase/demo)

Incluye coverflow, giros de libro, tarjetas 3D, animaciones de scroll y más.

---

## 📁 Compilaciones

AnimBase incluye varias versiones de compilación:

| Archivo                     | Tipo       | Notas                       |
| --------------------------- | ---------- | --------------------------- |
| `animbase.esm.js`           | ESM        | Para empaquetadores modernos|
| `animbase.cjs.js`           | CommonJS   | Para Node o herramientas legadas |
| `animbase.iife.js`          | IIFE       | Versión global no minimizada|
| `animbase.iife.min.js`      | IIFE (min) | Uso en producción vía CDN   |
| `animbase-core-only.*.js`   | Core only  | Excluye la lógica de auto-inicialización |

> ⚠️ Los mapas de fuentes no se incluyen en el paquete de npm para mantenerlo ligero.

---

## 🧠 Cómo funciona AnimBase (Resumen)

AnimBase te permite definir animaciones potentes **únicamente usando atributos HTML** — no se requiere JavaScript en la mayoría de los casos.

Funciona analizando dos atributos clave:

### 1. `data-anim-init`

Define los **estilos iniciales** del elemento como una cadena JSON.

```html
data-anim-init='{"opacity": "0", "transform": "scale(0.5)"}'
```

### 2. `data-anim-config`

Define una **línea de tiempo de fotogramas clave**, donde cada clave (número de fotograma) mapea un cambio de estilo. Los valores se interpolan a lo largo del tiempo.

```html
data-anim-config='{ "500": {"opacity": "1.out", "transform": "scale(1.spring)"} }'
```

### 3. `data-anim-strict` (opcional)

Por defecto, AnimBase **falla de forma silenciosa**: JSON, colores o suavizado inválidos solo generarán una advertencia y no romperán la página.  
Agrega el modo estricto para que los errores lancen excepciones (útil durante el desarrollo):

```html
<div data-anim-strict="true" data-anim-init='{"opacity": "0"}' data-anim-config='{"100": {"opacity": "1"}}'></div>
```

### ✨ Suavizado por Valor

Cada variable dentro de una cadena de valor (p. ej. `5rem.outQuad`) puede tener **su propio suavizado**. AnimBase analiza:

- Números: `100`, `50px`, `-2.5rem`, `10%`
- Colores: `#fff`, `#5bf.outBounce`
- Funciones de suavizado: `linear`, `spring`, `outQuad`, etc.

### ⚙️ Ejemplo

```html
<div
	data-anim-init='{"boxShadow": "1px -2.5rem 10% #5bf"}'
	data-anim-config='{"300": {"boxShadow": "3px 5rem.in 10% #fa2.outBounce"}}'
>
	AnimBase
</div>
```

Cada variable se anima de forma independiente con su propio suavizado. AnimBase **asocia las variables por posición**, por lo que la estructura del valor debe mantenerse consistente entre fotogramas clave.

👉 ¿Quieres más detalles? Consulta la [explicación completa aquí](https://agusmade.github.io/animbase/docs/how-it-works.html)

---

## 💪 API Avanzada (solo para `trigger-group`)

```js
AnimBase.trigger('group'); // Start animation
AnimBase.pause('group'); // Pause
AnimBase.resume('group'); // Resume
AnimBase.stop('group'); // Stop and reset
AnimBase.seek('group', 50); // Jump to frame 50
AnimBase.setReverse('group', true); // Reverse playback
AnimBase.setOnce('group', true); // Play once only

AnimBase.setHooks('group', {
	onStart: () => console.log('Started'),
	onFinish: () => console.log('Finished'),
});

// Extend how properties are applied
AnimBase.registerHandlerType('dataSet', (el, key, val) => {
	el.dataset[key] = val;
});
AnimBase.registerKeyHandler('dataCount', 'dataSet');

// Add element programmatically
AnimBase.getAnimator('group').addElement(domElement, {init, config});
```

---

## 📆 Licencia

MIT

---

🎉 ¡Consulta los [demos en vivo](https://agusmade.github.io/animbase/) para ver AnimBase en acción, o intégralo en tu próxima creación web!

🔗 GitHub: [github.com/agusmade/animbase](https://github.com/agusmade/animbase)  
📦 NPM: [npmjs.com/package/animbase](https://www.npmjs.com/package/animbase)

---

👋 AnimBase es de código abierto y está listo para crecer con tu creatividad.  
¡Contribuye, sugiere características o simplemente saluda!

Hecho con ❤️ por Agus Made
