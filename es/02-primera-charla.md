# Tu primera charla con SliDesk

*Serie SliDesk, episodio 2 de 6. Anterior: [por qué SliDesk](01-por-que-slidesk.md). Siguiente: [una charla, varios idiomas](03-una-charla-varios-idiomas.md).*

Al terminar este artículo tendrás una charla funcionando en local, con código resaltado, un diseño en columnas, un tema con tus colores y un PDF para enviar.

## 1. Instalar

En macOS o Linux, elige una opción:

```sh
curl -fsSL https://slidesk.link/install.sh | sh
brew install gouz/tools/slidesk
```

Si ya tienes Bun, basta con `bunx slidesk`. Para Windows, Debian y Docker, sigue la [guía de instalación](https://slidesk.github.io/slidesk/tutorials/01-installation/).

## 2. Crear la charla

```sh
slidesk create mi-charla
cd mi-charla
slidesk
```

Abre `http://localhost:1337`. La charla generada ya contiene algunas diapositivas de ejemplo:

```
mi-charla/
├── main.md         # el punto de entrada
├── slides/         # un archivo por parte
├── slidesk.toml    # la configuración
├── plugins/        # resaltado de código y fórmulas
├── templates/      # diseños
└── themes/
```

Deja el comando en marcha, modifica un archivo y guarda: el navegador se actualiza.

## 3. Escribir

Casi todo es Markdown corriente. Tres reglas que recordar:

- `#` da el título de la charla, que se muestra en la primera diapositiva;
- `##` empieza una nueva diapositiva;
- el texto entre `/*` y `*/` queda reservado para la vista del ponente.

````markdown
## El problema

- Los builds tardan **12 minutos**
- Nadie lee los logs

/*
Preguntar a la sala quién está esperando a su CI ahora mismo.
*/

## La solución

```js
const cache = new Map();
```
````

Para una imagen, solo la ruta es obligatoria. Después van el texto alternativo y el ancho:

```markdown
!image(assets/esquema.png, Esquema de la arquitectura, 800)
```

## 4. Dar forma

Una clase CSS se añade junto al título con `.[mi-clase]`, y un template con `.[#nombre]`. El template `split`, instalado por defecto, te da dos columnas:

```markdown
## Antes / después .[#split]

[[left]]

12 minutos

[[/left]]

[[right]]

90 segundos

[[/right]]
```

Deja una línea en blanco alrededor de las marcas de bloque.

Para mostrar una lista elemento a elemento, instala un plugin:

```sh
slidesk plugin install @gouz/steps
```

```markdown
## El plan .[steps]

- Medir
- Poner en caché
- Volver a medir
```

## 5. Ponerle tus colores

```sh
slidesk design https://tu-empresa.com --name marca
slidesk -T marca
```

SliDesk lee el sitio web y escribe un tema con sus colores, sus fuentes y su logo. Tómalo como punto de partida: todo está en `themes/marca/theme.css`, listo para ajustarlo en CSS.

## 6. Presentar y compartir

Muévete con las flechas. `f` pasa a pantalla completa, `o` muestra todas las diapositivas y `b` pone la pantalla en negro.

Y cuando alguien te pregunte «¿me pasas las diapositivas?»:

```sh
slidesk export -T marca            # PDF
slidesk export -T marca -t pptx    # PowerPoint, con las notas
```

La exportación usa un navegador Chromium que ya tengas en tu equipo (Chrome, Edge, Brave…).

## Antes de la conferencia

Cuenta con que el wifi puede fallar. El plugin de resaltado instalado por defecto carga su biblioteca desde la web, y un tema generado puede hacer lo mismo con sus fuentes. En el caso de las fuentes, `slidesk design … --local` las descarga en el tema. En cualquier caso, ensaya una vez con el wifi apagado y ten un PDF a mano.

A continuación: [dar la misma charla en varios idiomas](03-una-charla-varios-idiomas.md), sin duplicar una sola diapositiva.
