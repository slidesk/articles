# Pasar a SliDesk: recuperar lo que ya tienes y convencer a tu equipo

*Serie SliDesk, episodio 6 de 6. Anterior: [en el escenario](05-en-el-escenario.md).*

Cambiar de herramienta de presentación rara vez es una cuestión de funcionalidades. Son más bien las treinta presentaciones que ya existen, la identidad corporativa y los compañeros que no han pedido nada. Veamos estos obstáculos uno a uno.

## «Ya tengo todas mis charlas en otro sitio»

```sh
slidesk import deck.pptx -o mi-charla
slidesk import "https://docs.google.com/presentation/d/…/edit" -o mi-charla
slidesk import ./mi-charla-slidev -o mi-charla
slidesk import talk/index.html -o mi-charla     # reveal.js
```

Obtienes una charla normal, con un archivo por diapositiva. Para Google Slides, la presentación debe estar compartida con cualquiera que tenga el enlace. Si es privada, descárgala como `.pptx` e importa ese archivo.

Seamos claros sobre lo que hace la importación:

| Se conserva | Se pierde |
| --- | --- |
| títulos, listas, tablas, enlaces | diseño y colores |
| imágenes | formas, gráficos, SmartArt |
| notas del ponente | animaciones y transiciones |

Las imágenes de un PowerPoint se extraen. En Slidev y reveal.js se conservan las rutas: copia también tu carpeta de imágenes. Los componentes Vue de una presentación Slidev habrá que sustituirlos.

Una presentación hecha sobre todo de texto se recupera bien. Una hecha sobre todo de esquemas dibujados en PowerPoint dará trabajo. No intentes migrarlo todo: convierte una charla el día en que tengas que repetirla.

## «Necesitamos la identidad de la empresa»

Genera una base a partir de tu sitio web y ajusta el CSS con quien se ocupe de la marca:

```sh
slidesk design https://tu-empresa.com --name marca --local
```

Después pon ese tema en su propio repositorio Git, con un `theme.json` que contenga `{}` en la raíz. Cada charla lo declara:

```toml
[addons]
themes = ["git@github.com:tu-empresa/tema-marca.git#v1"]
```

SliDesk lo clona con tu propio `git`, así que un repositorio privado sirve. Cuando la identidad evoluciona, publicas una nueva versión y cada charla la adopta cuando esté lista.

## «No todo el mundo escribe Markdown»

Es cierto, y SliDesk no le servirá a toda la empresa. Está pensado ante todo para personas que se sienten cómodas con un editor de texto.

Para los demás, la exportación a PowerPoint sirve de puente, con un límite que conviene conocer: cada diapositiva es una imagen. Se pueden cambiar el orden y las notas, no el texto.

## «Es una sintaxis más que aprender»

Hay poca: `##` para una diapositiva, `/* */` para las notas, `!include()` para dividir. Si usas Claude Code, un plugin enseña el resto a tu asistente:

```
/plugin marketplace add slidesk/slidesk
/plugin install slidesk@slidesk
```

Entonces puedes pedirle: «Escribe una charla de 20 minutos sobre nuestra migración a Kubernetes, un archivo por capítulo, con notas y una versión en inglés». Tendrás un primer borrador que retocar, no una charla terminada: tus anécdotas y opiniones siguen siendo cosa tuya.

Otros asistentes pueden leer el archivo [llms.txt](https://slidesk.github.io/slidesk/llms.txt).

## «¿Y si el proyecto se para?»

Es una pregunta legítima: la comunidad es pequeña. Pero tus charlas son archivos Markdown, legibles en cualquier parte. Un sitio estático o un PDF ya exportado no necesita SliDesk, y el código tiene licencia MIT. El riesgo es limitado.

## Un plan de adopción razonable

1. **Prueba** una idea en el [playground](https://slidesk.link/playground), sin instalar nada.
2. **Da una charla** corta y sin presión, por ejemplo en un meetup interno.
3. **Crea el tema** compartido, si la prueba convence.
4. **Prepara un repositorio plantilla** para el equipo, a partir de [talk-template](https://github.com/slidesk/talk-template).
5. **Migra poco a poco**, una charla cada vez.

## Te toca

¿Algo te bloquea o echas algo en falta? Abre una [issue](https://github.com/slidesk/slidesk/issues): en un proyecto de este tamaño, cada opinión cuenta de verdad. Y si creas un tema o un plugin útil, compártelo en [slidesk.link](https://slidesk.link).

---

Toda la serie: [1. Por qué SliDesk](01-por-que-slidesk.md) · [2. Primera charla](02-primera-charla.md) · [3. Varios idiomas](03-una-charla-varios-idiomas.md) · [4. Git y CI](04-git-y-ci.md) · [5. En el escenario](05-en-el-escenario.md) · 6. Migrar y adoptar en equipo

Para ir más allá: [crear un tema](crear-un-tema.md) · [escribir un plugin](escribir-un-plugin.md) · [preparar una charla con un asistente de IA](escribir-con-ia.md)
