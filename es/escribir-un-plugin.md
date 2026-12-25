# Escribir un plugin de SliDesk en tres archivos

*Para ir más allá. Necesitas: [tu primera charla](02-primera-charla.md) y un poco de JavaScript.*

«¿Cuántas diapositivas quedan?» Añadamos un contador en la parte inferior de la pantalla. Es una buena excusa para ver cómo se amplía SliDesk, sin paso de build ni dependencias.

## Antes de escribir, buscar

Quizá alguien ya lo haya hecho:

```sh
slidesk plugin search progress
```

El hub [slidesk.link](https://slidesk.link) ofrece, entre otras cosas, listas que aparecen paso a paso, diagramas Mermaid y una barra de progreso. Si nada encaja, sigamos.

## ¿Plugin o component?

SliDesk tiene dos mecanismos que no hay que confundir:

- un **component** transforma el Markdown **antes** de mostrarlo. Sirve para inventar una sintaxis;
- un **plugin** actúa **durante** la presentación. Sirve para añadir un comportamiento.

Nuestro contador cambia en cada diapositiva: es un plugin.

## El plugin

```
mi-charla/
└── plugins/
    └── counter/
        ├── plugin.json
        ├── counter.js
        └── counter.css
```

`plugin.json` indica a SliDesk qué cargar y cuándo:

```json
{
  "addHTML": "<div id=\"sd-counter\" aria-hidden=\"true\"></div>",
  "addStyles": ["./plugins/counter/counter.css"],
  "addScripts": ["./plugins/counter/counter.js"],
  "onSlideChange": "window.slidesk.updateCounter();",
  "tags": ["counter", "presentation"]
}
```

Las rutas parten de la raíz de la charla, no de la carpeta del plugin. Es el error clásico cuando «no pasa nada».

`counter.js` define la función que se llama en cada cambio de diapositiva:

```js
window.slidesk.updateCounter = () => {
  const { currentSlide, slides } = window.slidesk;
  document.querySelector("#sd-counter").textContent =
    `${currentSlide + 1} / ${slides.length}`;
};
```

`currentSlide` empieza en cero, de ahí el `+ 1`. La diapositiva de título cuenta en el total.

Y `counter.css` lo coloca en su sitio:

```css
#sd-counter {
  position: fixed;
  right: 2vw;
  bottom: 2vh;
  z-index: 10;
  color: var(--sd-text-color);
  font-size: 1.2vw;
}
```

Al reutilizar `--sd-text-color`, el contador sigue el tema de la charla. Ejecuta `slidesk`: ahí está, y también aparece al exportar.

## Lo que te da `window.slidesk`

El objeto `window.slidesk` es tu punto de entrada. Lo más útil:

| | |
| --- | --- |
| `next()`, `previous()`, `goto(n)` | navegar |
| `slides`, `currentSlide` | saber dónde estás |
| `env` | leer los valores de `slidesk.toml` |
| `lang` | conocer el idioma de la charla |

Con `env`, un plugin se vuelve configurable: añade `COUNTER_LABEL="Slide"` bajo `[slidesk]` y lee `window.slidesk.env.COUNTER_LABEL`. No pongas ahí ningún secreto: esos valores llegan al navegador y, por tanto, al público.

## Y un component

Para comparar, este es `components/kbd.mjs`, que marca una tecla del teclado:

```js
export default (data) =>
  data.replace(/!kbd\(([^)]*)\)/g, (_, key) => `<kbd>${key}</kbd>`);
```

En una diapositiva:

```markdown
Sal con !kbd(Ctrl) + !kbd(C).
```

Una función recibe el Markdown de toda la charla y lo devuelve modificado. De toda la charla, así que también los bloques de código: elige un nombre que no aparezca en ellos.

## En el servidor

Un plugin también puede añadir rutas HTTP (`addRoutes`) y responder a mensajes WebSocket (`addWS`), por ejemplo para lanzar un comando en plena demo. Dos precauciones:

- esta parte necesita el servidor de SliDesk, así que no funcionará en un sitio exportado;
- cualquier espectador puede enviar un mensaje WebSocket. Comprueba `canSend`, que distingue al ponente, antes de cualquier acción delicada:

```js
export default async (message, server, { canSend }) => {
  if (!canSend) return { error: "solo para el ponente" };
  // …
};
```

Por la misma razón, lee el código de un plugin antes de instalarlo: su parte de servidor se ejecuta en tu equipo.

## Compartirlo

Añade un `README.md` con un ejemplo y publica:

```sh
slidesk link login
cd plugins
slidesk plugin push counter
```

También puedes dejarlo en un repositorio Git, con `plugin.json` en la raíz: `slidesk plugin install` acepta su URL.

---

Para saber más: [todos los hooks](https://slidesk.github.io/slidesk/reference/plugin-hooks/), [la API `window.slidesk`](https://slidesk.github.io/slidesk/reference/slidesk-api/) y los [plugins existentes](https://github.com/slidesk/extras), que son buenos modelos.
