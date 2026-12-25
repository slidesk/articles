# Trata tus diapositivas como código: Git, revisión y publicación

*Serie SliDesk, episodio 4 de 6. Anterior: [una charla, varios idiomas](03-una-charla-varios-idiomas.md). Siguiente: [en el escenario](05-en-el-escenario.md).*

`charla_v3_final_DEFINITIVA.pptx`: todo el mundo se ha cruzado con este archivo. Y eso que sabemos gestionar versiones, revisar en equipo y publicar automáticamente. Lo hacemos a diario con el código.

Una charla de SliDesk es una carpeta de texto, así que todas esas herramientas sirven tal cual.

## Un capítulo, un archivo

Basta una línea en `main.md`:

```markdown
# Mi charla

!include(slides)
```

SliDesk recorre la carpeta y sus subcarpetas por orden alfabético:

```
slides/
├── 01-intro.md
├── 02-demo/
│   ├── 01-instalacion.md
│   └── 02-primera-ejecucion.md
└── 99-preguntas.md
```

Esta división tiene tres efectos concretos:

- si dos personas comparten una charla, cada una trabaja en su archivo y los conflictos de Git se vuelven raros;
- una pull request muestra exactamente qué frase ha cambiado;
- para mover un capítulo, se renombra un archivo.

Revisar una charla se convierte en una revisión normal: comentarios línea a línea, sugerencias, historial.

## Publicar en cada push

```sh
cd mi-charla
slidesk deploy -t github
```

El comando escribe `.github/workflows/slidesk.yml`. En los ajustes del repositorio, elige **GitHub Actions** como fuente de **Pages**. Desde ese momento, cada push a `main` instala los addons de la charla, actualiza el sitio y publica el PDF al lado, en `talk.pdf`. Para GitLab Pages, usa `-t gitlab`.

Si la charla tiene varios idiomas, cada uno se publica con su PDF en su propia subcarpeta, `/es/` y `/en/`, con el idioma por defecto en la raíz.

## Partir de una plantilla

¿Prefieres no configurar nada? El [repositorio plantilla](https://github.com/slidesk/talk-template) está listo para usar. Haz clic en **Use this template**, activa Pages con GitHub Actions y sube tus diapositivas. Aquí tienes [el resultado](https://slidesk.github.io/talk-template/).

## Exportar desde tu propio job

¿Ya tienes una CI? La exportación solo necesita además un navegador:

```yaml
- run: bunx playwright install --with-deps chromium-headless-shell
- run: bunx slidesk export -o talk.pdf
```

Usa `-t pptx` para obtener un PowerPoint, o `-t png` para una imagen por diapositiva, práctico para ilustrar un artículo.

## No subas las dependencias

Los plugins y temas de la charla se declaran en `slidesk.toml`:

```toml
[addons]
plugins = ["@gouz/steps"]
themes = ["https://github.com/mi-equipo/mi-tema.git#v1.2.0"]
```

`slidesk install` instala los que faltan, después de un clone o en un job. Presentar o exportar la charla también lo hace. Para un tema tomado de un repositorio Git, `#v1.2.0` fija la versión: nada de sorpresas la víspera de la conferencia.

## Cuidado con tus notas

El sitio publicado contiene la vista del ponente y, por tanto, **tus notas**. No se ven en las diapositivas, pero cualquiera puede leerlas si busca un poco. No pongas nada confidencial en ellas si la charla está en línea, o comparte mejor el PDF, que por defecto no incluye las notas.

La charla está escrita, revisada y publicada. Solo queda darla: [en el escenario con SliDesk](05-en-el-escenario.md).
