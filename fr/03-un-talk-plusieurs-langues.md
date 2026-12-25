# Un talk, plusieurs langues, une seule source

*Série SliDesk, épisode 3 sur 6. Précédent : [votre premier talk](02-premier-talk.md). À suivre : [Git et CI](04-git-et-ci.md).*

Pour donner un talk en deux langues, la solution habituelle est de copier le dossier : `talk-fr/` et `talk-en/`. Dès lors, chaque coquille, chaque capture et chaque changement d'ordre est à reporter deux fois. En pratique, les deux versions finissent par diverger.

SliDesk sépare ce qui change d'une langue à l'autre, les mots, de ce qui ne change pas : l'ordre, la mise en page, les images, le code.

## Le principe

Dans les slides, les textes deviennent des clés entourées de `$$` :

```markdown
## $$intro_title$$

$$intro_text$$

/*
$$intro_note$$
*/
```

Chaque langue a son fichier, à côté de `main.md`.

`fr.lang.json` :

```json
{
  "default": true,
  "translations": {
    "intro_title": "Pourquoi migrer ?",
    "intro_text": "Une **minute** suffit avec `brew`",
    "intro_note": "Raconter la panne de mars"
  }
}
```

`en.lang.json` :

```json
{
  "translations": {
    "intro_title": "Why migrate?",
    "intro_text": "It takes **one minute** with `brew`",
    "intro_note": "Tell the story of the March outage"
  }
}
```

Puis :

```sh
slidesk mon-talk          # en français, la langue par défaut
slidesk -l en mon-talk    # en anglais
```

## Traduire des phrases, pas des mots

Dans l'exemple, le gras n'est pas au même endroit dans les deux langues. C'est voulu : la mise en forme fait partie de la traduction. Gras, italique, code et liens s'écrivent en Markdown dans la valeur.

Donnez donc une clé à une phrase entière, plutôt que d'assembler des fragments dont l'ordre changera à la prochaine langue.

## Les notes suivent aussi

Les notes du speaker sont traduites comme le reste. C'est précieux quand on présente dans une langue qui n'est pas la sienne : les transitions délicates sont déjà rédigées dans la bonne langue.

Le titre de l'onglet peut l'être également, dans `slidesk.toml` :

```toml
[slidesk]
TITLE="$$title$$"
```

## Ce qu'il vaut mieux ne pas traduire

Inutile de tout transformer en clés. Laissez en dur les extraits de code, les noms de produits et les slides réduites à une image. Moins il y a de clés, plus les slides restent lisibles.

C'est le vrai coût de cette approche : une slide pleine de `$$clés$$` se lit moins bien qu'une slide pleine de texte. Si vous êtes certain de ne donner le talk que dans une langue, écrivez-le directement. Vous pourrez extraire les textes le jour où une conférence étrangère vous invitera.

## Un PDF par langue

L'option `-l` marche aussi à l'export :

```sh
slidesk export -l fr mon-talk -o talk-fr.pdf
slidesk export -l en mon-talk -o talk-en.pdf
```

Une correction de mise en page se retrouve dans les deux fichiers, puisqu'ils sortent des mêmes slides.

Prochaine étape : confier ce travail à une machine, avec [Git et la CI](04-git-et-ci.md).

---

Pour aller plus loin : la [référence de l'internationalisation](https://slidesk.github.io/slidesk/reference/syntax/internationalisation/), y compris les thèmes traduits.
