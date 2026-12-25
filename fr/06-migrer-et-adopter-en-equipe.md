# Passer à SliDesk : reprendre l'existant et embarquer son équipe

*Série SliDesk, épisode 6 sur 6. Précédent : [sur scène](05-sur-scene.md).*

Changer d'outil de présentation, c'est rarement une question de fonctionnalités. Ce sont plutôt les trente decks existants, la charte graphique et les collègues qui n'ont rien demandé. Prenons ces obstacles un par un.

## « J'ai déjà tous mes talks ailleurs »

```sh
slidesk import deck.pptx -o mon-talk
slidesk import "https://docs.google.com/presentation/d/…/edit" -o mon-talk
slidesk import ./mon-talk-slidev -o mon-talk
slidesk import talk/index.html -o mon-talk     # reveal.js
```

Vous obtenez un talk ordinaire, avec un fichier par slide. Pour Google Slides, le deck doit être partagé avec toute personne disposant du lien. S'il est privé, téléchargez-le en `.pptx` et importez ce fichier.

Soyons clairs sur ce que fait l'import :

| Repris | Perdu |
| --- | --- |
| titres, listes, tableaux, liens | mise en page et couleurs |
| images | formes, graphiques, SmartArt |
| notes du speaker | animations et transitions |

Les images d'un PowerPoint sont extraites. Pour Slidev et reveal.js, les chemins sont conservés : copiez aussi votre dossier d'images. Les composants Vue d'un deck Slidev, eux, sont à remplacer.

Un deck fait surtout de texte se reprend bien. Un deck fait surtout de schémas dessinés dans PowerPoint demandera du travail. N'essayez pas de tout migrer : convertissez un talk le jour où vous devez le redonner.

## « Il nous faut la charte de l'entreprise »

Générez une base à partir de votre site, puis ajustez le CSS avec la personne qui s'occupe de la marque :

```sh
slidesk design https://votre-entreprise.com --name marque --local
```

Placez ensuite ce thème dans son propre dépôt Git, avec un `theme.json` contenant `{}` à la racine. Chaque talk le déclare :

```toml
[addons]
themes = ["git@github.com:votre-entreprise/theme-marque.git#v1"]
```

SliDesk le clone avec votre `git`, donc un dépôt privé convient. Le jour où la charte évolue, vous publiez une nouvelle version et chaque talk l'adopte quand il est prêt.

## « Tout le monde n'écrit pas du Markdown »

C'est vrai, et SliDesk ne conviendra pas à toute l'entreprise. Il s'adresse d'abord aux personnes à l'aise avec un éditeur de texte.

Pour les autres, l'export PowerPoint sert de passerelle, avec une limite à connaître : chaque slide y est une image. On peut changer l'ordre et les notes, pas le texte.

## « Il faut apprendre une syntaxe de plus »

Assez peu : `##` pour une slide, `/* */` pour les notes, `!include()` pour découper. Si vous utilisez Claude Code, un plugin apprend le reste à votre assistant :

```
/plugin marketplace add slidesk/slidesk
/plugin install slidesk@slidesk
```

Vous pouvez alors demander : « Écris un talk de 20 minutes sur notre migration vers Kubernetes, un fichier par chapitre, avec des notes et une version anglaise. » Vous aurez un premier jet à retravailler, pas un talk fini : vos anecdotes et vos opinions restent à écrire.

Les autres assistants peuvent lire le fichier [llms.txt](https://slidesk.github.io/slidesk/llms.txt).

## « Et si le projet s'arrête ? »

La question est légitime : la communauté est petite. Mais vos talks sont des fichiers Markdown, lisibles partout. Un site statique ou un PDF déjà exporté n'a plus besoin de SliDesk, et le code est sous licence MIT. Le risque est limité.

## Un plan d'adoption raisonnable

1. **Essayez** une idée dans le [playground](https://slidesk.link/playground), sans rien installer.
2. **Donnez un talk** court et sans enjeu, un meetup interne par exemple.
3. **Créez le thème** partagé, si l'essai est concluant.
4. **Préparez un dépôt modèle** pour l'équipe, à partir du [talk-template](https://github.com/slidesk/talk-template).
5. **Migrez au fil de l'eau**, un talk à la fois.

## À vous

Quelque chose vous bloque, ou vous manque ? Ouvrez une [issue](https://github.com/slidesk/slidesk/issues) : sur un projet de cette taille, un retour pèse vraiment. Et si vous créez un thème ou un plugin utile, partagez-le sur [slidesk.link](https://slidesk.link).

---

Toute la série : [1. Pourquoi SliDesk](01-pourquoi-slidesk.md) · [2. Premier talk](02-premier-talk.md) · [3. Plusieurs langues](03-un-talk-plusieurs-langues.md) · [4. Git et CI](04-git-et-ci.md) · [5. Sur scène](05-sur-scene.md) · 6. Migrer et adopter en équipe

Pour aller plus loin : [créer un thème](creer-un-theme.md) · [écrire un plugin](ecrire-un-plugin.md) · [préparer un talk avec un assistant IA](ecrire-avec-une-ia.md)
