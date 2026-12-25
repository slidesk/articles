# SliDesk: escribe tus diapositivas en Markdown, sin proyecto front-end

*Serie SliDesk, episodio 1 de 6. Siguiente: [tu primera charla](02-primera-charla.md).*

Das una charla en Madrid, en español, y luego te invitan a repetirla en Berlín, en inglés. Duplicas la presentación. Tres semanas después corriges una captura de pantalla en una versión, te olvidas de la otra y te das cuenta en el escenario.

SliDesk evita este tipo de situaciones. Es una herramienta open source que convierte una carpeta de archivos Markdown en una presentación web. Se distribuye como un único binario: sin `node_modules` y sin aplicación front-end que mantener.

## Qué aspecto tiene

```markdown
# Mi charla

## Hola

Cada `##` empieza una diapositiva.

/*
Estas notas solo aparecen en la vista del ponente.
*/

!include(slides)
```

```sh
slidesk mi-charla
```

La presentación se sirve en `http://localhost:1337` y se recarga cada vez que guardas.

## Qué te aporta SliDesk

**Una sola fuente para varios idiomas.** Las diapositivas contienen variables, los textos viven en `es.lang.json` y `en.lang.json`, y una opción elige el idioma. El diseño se escribe una sola vez. ([Episodio 3](03-una-charla-varios-idiomas.md))

**Una charla dividida en archivos.** `!include(slides)` reúne una carpeta entera, subcarpetas incluidas, por orden alfabético. Para mover un capítulo, basta con renombrar un archivo. ([Episodio 4](04-git-y-ci.md))

**Un público que te sigue desde el móvil.** Mientras presentas, la sala abre la dirección de la charla y ve pasar tus diapositivas, con enlaces en los que hacer clic y código que copiar. ([Episodio 5](05-en-el-escenario.md))

**Una puerta de entrada y otra de salida.** SliDesk importa PowerPoint, Google Slides, Slidev y reveal.js. Exporta a PDF, PPTX, PNG y sitio estático. ([Episodio 6](06-migrar-y-adoptar-en-equipo.md))

## ¿Y frente a Marp o Slidev?

Son dos herramientas excelentes, con comunidades mucho mayores. La elección correcta depende de cómo trabajes:

| | Marp | Slidev | SliDesk |
| --- | --- | --- | --- |
| Formato | Markdown | Markdown + Vue | Markdown |
| Instalación | Node / CLI | proyecto Node | un binario |
| Varios idiomas desde una sola fuente | no | no | sí |
| Includes | no, salvo con un plugin | archivo por archivo | archivo o carpeta |
| El público sigue desde su dispositivo | no | en la red local | red local o alojado |
| Vista previa en el editor | sí | sí | no, recarga en el navegador |
| Dibujar en directo sobre las diapositivas | no | sí | no |
| Ecosistema | grande | grande | pequeño |

- **Elige Marp** para una presentación sencilla, escrita y previsualizada en VS Code.
- **Elige Slidev** si quieres componentes Vue interactivos o dibujar en directo, y no te molesta tener un proyecto Node.
- **Elige SliDesk** si repites tus charlas, en varios idiomas, y las guardas en Git.

SliDesk no es para todo el mundo: si compones tus diapositivas con el ratón, píxel a píxel, Keynote o PowerPoint te irán mejor.

## Probarlo sin instalar nada

El [playground](https://slidesk.link/playground) ejecuta SliDesk en tu navegador: modifica el Markdown y mira cómo cambian las diapositivas. Para ver un resultado terminado, abre la [demo](https://slidesk.github.io/slidesk/demo/).

En el próximo episodio instalamos SliDesk y construimos una primera charla: [tu primera charla con SliDesk](02-primera-charla.md).

---

SliDesk es open source, con licencia MIT: [código](https://github.com/slidesk/slidesk), [documentación](https://slidesk.github.io/slidesk/).
