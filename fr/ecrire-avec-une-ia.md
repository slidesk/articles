# Préparer un talk avec un assistant IA, sans perdre sa voix

*Pour aller plus loin. Prérequis : [votre premier talk](02-premier-talk.md).*

Un assistant de code travaille bien sur des fichiers texte, et un talk SliDesk n'est rien d'autre. Il peut donc créer les fichiers, découper les chapitres et traduire. Il ne sait pas, en revanche, ce que vous avez vécu ni ce que vous en pensez. Voici comment répartir le travail.

## Lui apprendre SliDesk

Avec Claude Code, installez le plugin :

```
/plugin marketplace add slidesk/slidesk
/plugin install slidesk@slidesk
```

Il apporte la syntaxe et les commandes de SliDesk, ainsi qu'un accès au hub pour trouver plugins et thèmes. Pour ne l'activer que dans un projet, lancez plutôt `slidesk skills` dans son dossier.

Vous utilisez un autre assistant ? Donnez-lui [llms.txt](https://slidesk.github.io/slidesk/llms.txt). S'il accepte les serveurs MCP, ajoutez aussi `https://slidesk.link/mcp`.

## Commencer par le plan, pas par les slides

« Fais-moi un talk sur Kubernetes » donnera un talk que tout le monde a déjà vu. Fournissez la matière :

> Je prépare un talk de 20 minutes sur notre migration vers Kubernetes, pour des développeurs qui n'en ont jamais fait.
> Message principal : nous aurions dû commencer par la supervision.
> À raconter : la panne du premier week-end, le retour en arrière, ce qu'on a changé ensuite.
> Propose un plan en cinq parties, avec une durée pour chacune. N'écris pas encore les slides.

Corrigez le plan à ce stade. Déplacer une ligne coûte moins cher que réécrire dix slides.

## Écrire chapitre par chapitre

Une fois le plan validé :

> Écris la première partie dans `slides/01-contexte.md`. Une idée par slide, dix mots par puce au maximum. Le détail va dans les notes. N'invente ni chiffre ni anecdote : écris `À COMPLÉTER` quand il te manque une information.

Cette dernière phrase est la plus importante. Sans elle, vous risquez de découvrir un pourcentage sorti de nulle part, parfois sur scène.

Laissez `slidesk` tourner à côté : les slides apparaissent au fur et à mesure. Avant de finir, cherchez ce qui reste :

```sh
grep -rn "À COMPLÉTER" .
```

## Les tâches qui lui vont bien

- **Traduire.** « Extrais les textes dans `fr.lang.json` et crée `en.lang.json`. » C'est long à la main, et facile à relire. ([Le principe](03-un-talk-plusieurs-langues.md))
- **Minuter.** « Ajoute des points d'étape pour tenir en 20 minutes. » À ajuster après une vraie répétition.
- **Critiquer.** « Joue une personne sceptique du public : quelles sont tes cinq questions ? » Souvent plus utile que de lui faire écrire des slides.
- **Raccourcir.** « On me donne 10 minutes au lieu de 20. Que faut-il couper ? »
- **Bricoler.** Un thème, un template, un [petit plugin](ecrire-un-plugin.md).

## Faire relire le brouillon

Avec le plugin ou le serveur MCP, demandez un **lien d'aperçu**. Il ouvre le talk dans le [playground](https://slidesk.link/playground), sans rien installer. Les fichiers voyagent dans le lien lui-même et ne sont pas stockés sur slidesk.link. Conséquence : toute personne qui a le lien a le contenu, notes comprises.

## Rester prudent

- **Vérifiez** chaque chiffre, citation et commande. C'est vous qui répondrez aux questions.
- **Relisez avec Git.** Un commit avant chaque demande, un `git diff` après : vous voyez ce qui a changé et pouvez revenir en arrière.
- **Triez ce que vous partagez.** Un post-mortem interne ou un nom de client n'a pas forcément sa place chez votre fournisseur d'IA. Suivez les règles de votre entreprise.

## Le test final

Lisez vos notes à voix haute. Dès qu'une phrase sonne comme une plaquette, remplacez-la par ce que vous diriez à un collègue. Le public n'est pas venu écouter un résumé, il est venu écouter quelqu'un.

---

Pour aller plus loin : [écrire un talk avec Claude](https://slidesk.github.io/slidesk/how-to/write-with-claude/), dans la documentation.
