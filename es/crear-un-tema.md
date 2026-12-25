# Crear un tema de SliDesk, de los colores a los diseños

*Para ir más allá. Necesitas: [tu primera charla](02-primera-charla.md) y nociones básicas de CSS.*

`slidesk design` genera un tema a partir de un sitio web. Es un buen comienzo, pero tarde o temprano querrás una diapositiva de capítulo, un diseño para las citas o, simplemente, entender qué hay en esa carpeta. Construyamos un tema a mano: bastan tres archivos.

```
mi-charla/
└── themes/
    └── marca/
        ├── theme.json
        ├── theme.css
        └── templates/
            └── quote.sdt
```

Un tema colocado en `themes/` se carga automáticamente, sin declarar nada. `theme.json` solo contiene `{}`: servirá el día en que compartas el tema por Git.

## 1. Los colores y los tamaños

SliDesk expone sus ajustes como variables CSS. En `theme.css`, redefine las que te interesen:

```css
:root {
  --sd-background-color: #ffffff;
  --sd-heading-color: #14213d;
  --sd-text-color: #22223b;
  --sd-primary-color: #b5179e;
  --sd-heading2-size: 4vw;
  --sd-text-size: 2vw;
}
```

`--sd-primary-color` da color a los enlaces y al texto en negrita. Los tamaños están en `vw`, es decir, son proporcionales al ancho de la pantalla: conserva esa unidad y tus diapositivas tendrán las mismas proporciones en tu portátil y en el proyector.

Ejecuta `slidesk` y deja el navegador al lado del editor: cada vez que guardes, verás el cambio al instante.

## 2. Una diapositiva de capítulo

Una clase añadida al título acaba en la diapositiva:

```markdown
## Primera parte .[chapter]
```

Solo falta darle estilo:

```css
.sd-slide.chapter {
  background: var(--sd-primary-color);
}

.sd-slide.chapter h2 {
  color: #ffffff;
  font-size: 7vw;
}
```

La mayoría de las necesidades terminan aquí. Mientras se trate del aspecto, basta con una clase.

## 3. Un diseño para las citas

Cuando hay que cambiar la estructura de la diapositiva, y no solo sus colores, se usa un template. Es un archivo HTML con huecos por rellenar. Este es `templates/quote.sdt`:

```html
<div class="quote">
  <sd-title />
  <div class="quote-text"><sd-content /></div>
  <div class="quote-author"><sd-author /></div>
</div>
```

`<sd-title />` recibe el título y `<sd-content />` el texto. `<sd-author />` es un hueco que acabamos de inventar: recibe el bloque del mismo nombre.

```markdown
## Lo que dicen .[#quote]

Encontramos la avería en cinco minutos.

[[author]]

Una persona de guardia

[[/author]]
```

El `#` marca la diferencia: `.[chapter]` añade una clase, `.[#quote]` aplica un template. Recuerda las líneas en blanco alrededor de las marcas de bloque.

Y el CSS correspondiente:

```css
.quote {
  max-width: 70vw;
  margin: 0 auto;
}

.quote-text {
  font-size: 3.5vw;
  font-style: italic;
}

.quote-author {
  color: var(--sd-primary-color);
}
```

## 4. Comprobarlo antes que la sala

Un tema que luce bien en tu pantalla puede decepcionar en el proyector. Tres comprobaciones útiles:

- **El contraste.** Los proyectores apagan los colores. Un gris claro sobre blanco desaparece.
- **Sin conexión.** Una fuente cargada desde la web no se mostrará sin wifi. Ponla en el tema y declárala con `@font-face`.
- **El conjunto.** `slidesk export -t png -o capturas` da una imagen por diapositiva. La que se desborda se detecta enseguida.

## 5. Un tema claro, un tema oscuro

Si `themes/` contiene varios temas, se cargan **todos** y sus estilos se mezclan. Elige uno al arrancar:

```sh
slidesk -T oscuro mi-charla
slidesk export -T claro mi-charla
```

Así puedes presentar en oscuro y enviar un PDF claro, más agradable de imprimir.

## 6. Reutilizarlo

Pon el contenido de `themes/marca/` en la raíz de un repositorio Git, crea un tag y decláralo en el `slidesk.toml` de cada charla:

```toml
[addons]
themes = ["https://github.com/mi-equipo/marca.git#v1.0.0"]
```

Para que lo aproveche todo el mundo, publícalo en [slidesk.link](https://slidesk.link):

```sh
slidesk link login
cd themes
slidesk theme push marca
```

Un tema viste las diapositivas. Para añadirles un comportamiento, hay que [escribir un plugin](escribir-un-plugin.md).

---

Todas las variables y clases están en la [documentación de los temas](https://slidesk.github.io/slidesk/how-to/create-themes/).
