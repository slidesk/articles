# Una charla, varios idiomas, una sola fuente

*Serie SliDesk, episodio 3 de 6. Anterior: [tu primera charla](02-primera-charla.md). Siguiente: [Git y CI](04-git-y-ci.md).*

Para dar una charla en dos idiomas, la solución habitual es copiar la carpeta: `charla-es/` y `charla-en/`. A partir de ahí, cada errata, cada captura y cada cambio de orden hay que aplicarlos dos veces. En la práctica, las dos versiones acaban divergiendo.

SliDesk separa lo que cambia de un idioma a otro, las palabras, de lo que no cambia: el orden, el diseño, las imágenes y el código.

## El principio

En las diapositivas, los textos se convierten en claves rodeadas de `$$`:

```markdown
## $$intro_title$$

$$intro_text$$

/*
$$intro_note$$
*/
```

Cada idioma tiene su archivo, junto a `main.md`.

`es.lang.json`:

```json
{
  "default": true,
  "translations": {
    "intro_title": "¿Por qué migrar?",
    "intro_text": "Basta **un minuto** con `brew`",
    "intro_note": "Contar la caída de marzo"
  }
}
```

`en.lang.json`:

```json
{
  "translations": {
    "intro_title": "Why migrate?",
    "intro_text": "With `brew`, it takes **one minute**",
    "intro_note": "Tell the story of the March outage"
  }
}
```

Y después:

```sh
slidesk mi-charla          # en español, el idioma por defecto
slidesk -l en mi-charla    # en inglés
```

## Traducir frases, no palabras

En el ejemplo, la negrita no está en el mismo sitio en los dos idiomas. Es a propósito: el formato forma parte de la traducción. La negrita, la cursiva, el código y los enlaces se escriben en Markdown dentro del valor.

Así que asigna una clave a una frase entera, en lugar de juntar fragmentos cuyo orden cambiará con el siguiente idioma.

## Las notas también se traducen

Las notas del ponente se traducen como todo lo demás. Es una gran ayuda cuando presentas en un idioma que no es el tuyo: las transiciones delicadas ya están escritas en el idioma correcto.

El título de la pestaña también se puede traducir, en `slidesk.toml`:

```toml
[slidesk]
TITLE="$$title$$"
```

## Lo que es mejor no traducir

No hace falta convertirlo todo en claves. Deja tal cual los fragmentos de código, los nombres de productos y las diapositivas que son solo una imagen. Cuantas menos claves haya, más legibles serán las diapositivas.

Ese es el verdadero coste de este enfoque: una diapositiva llena de `$$claves$$` se lee peor que una llena de texto. Si tienes la certeza de que solo darás la charla en un idioma, escríbela directamente. Ya extraerás los textos el día en que te invite una conferencia extranjera.

## Un PDF por idioma

La opción `-l` también funciona al exportar:

```sh
slidesk export -l es mi-charla -o charla-es.pdf
slidesk export -l en mi-charla -o charla-en.pdf
```

Una corrección de diseño aparece en los dos archivos, porque salen de las mismas diapositivas.

Siguiente paso: dejar este trabajo en manos de una máquina, con [Git y la CI](04-git-y-ci.md).

---

Para saber más: la [referencia de internacionalización](https://slidesk.github.io/slidesk/reference/syntax/internationalisation/), que incluye los temas traducidos.
