# Preparar una charla con un asistente de IA sin perder tu voz

*Para ir más allá. Necesitas: [tu primera charla](02-primera-charla.md).*

Un asistente de código trabaja bien con archivos de texto, y una charla de SliDesk no es otra cosa. Puede crear los archivos, dividir los capítulos y traducir. Lo que no sabe es qué has vivido ni qué piensas de ello. Así puedes repartir el trabajo.

## Enseñarle SliDesk

Con Claude Code, instala el plugin:

```
/plugin marketplace add slidesk/slidesk
/plugin install slidesk@slidesk
```

Aporta la sintaxis y los comandos de SliDesk, además de acceso al hub para encontrar plugins y temas. Para activarlo solo en un proyecto, ejecuta mejor `slidesk skills` en su carpeta.

¿Usas otro asistente? Dale [llms.txt](https://slidesk.github.io/slidesk/llms.txt). Si admite servidores MCP, añade también `https://slidesk.link/mcp`.

## Empezar por el guion, no por las diapositivas

«Hazme una charla sobre Kubernetes» dará una charla que todo el mundo ya ha visto. Aporta tú el material:

> Preparo una charla de 20 minutos sobre nuestra migración a Kubernetes, para desarrolladores que nunca lo han usado.
> Mensaje principal: deberíamos haber empezado por la monitorización.
> Para contar: la caída del primer fin de semana, la marcha atrás, lo que cambiamos después.
> Propón un guion en cinco partes, con una duración para cada una. No escribas todavía las diapositivas.

Corrige el guion en este punto. Mover una línea cuesta menos que reescribir diez diapositivas.

## Escribir capítulo a capítulo

Una vez validado el guion:

> Escribe la primera parte en `slides/01-contexto.md`. Una idea por diapositiva, diez palabras por punto como máximo. El detalle va en las notas. No inventes cifras ni anécdotas: escribe `POR COMPLETAR` cuando te falte información.

Esta última frase es la más importante. Sin ella, puedes descubrir un porcentaje salido de la nada, quizá en pleno escenario.

Deja `slidesk` en marcha al lado: las diapositivas aparecen a medida que se escriben. Antes de terminar, busca lo que queda:

```sh
grep -rn "POR COMPLETAR" .
```

## Las tareas que se le dan bien

- **Traducir.** «Extrae los textos a `es.lang.json` y crea `en.lang.json`.» Es largo a mano y fácil de revisar. ([Cómo funciona](03-una-charla-varios-idiomas.md))
- **Cronometrar.** «Añade puntos de control para que quepa en 20 minutos.» Ajústalos después de un ensayo de verdad.
- **Criticar.** «Haz de persona escéptica del público: ¿cuáles son tus cinco preguntas?» A menudo es más útil que pedirle que escriba diapositivas.
- **Acortar.** «Me dan 10 minutos en vez de 20. ¿Qué hay que cortar?»
- **Trastear.** Un tema, un template, un [pequeño plugin](escribir-un-plugin.md).

## Dar a revisar el borrador

Con el plugin o el servidor MCP, pide un **enlace de vista previa**. Abre la charla en el [playground](https://slidesk.link/playground), sin instalar nada. Los archivos viajan en el propio enlace y no se almacenan en slidesk.link. Consecuencia: quien tenga el enlace tiene el contenido, notas incluidas.

## Mantener la prudencia

- **Comprueba** cada cifra, cita y comando. Las preguntas las responderás tú.
- **Revisa con Git.** Un commit antes de cada petición, un `git diff` después: ves qué ha cambiado y puedes volver atrás.
- **Elige lo que compartes.** Un post-mortem interno o el nombre de un cliente no tienen por qué acabar en manos de tu proveedor de IA. Sigue las normas de tu empresa.

## La prueba final

Lee tus notas en voz alta. En cuanto una frase suene a folleto, cámbiala por lo que le dirías a alguien de tu equipo. El público no ha venido a escuchar un resumen, ha venido a escuchar a una persona.

---

Para saber más: [escribir una charla con Claude](https://slidesk.github.io/slidesk/how-to/write-with-claude/), en la documentación.
