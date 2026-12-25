# SliDesk : écrire ses slides en Markdown, sans projet front-end

*Série SliDesk, épisode 1 sur 6. À suivre : [votre premier talk](02-premier-talk.md).*

Vous donnez un talk à Lille en français, puis on vous invite à le refaire à Berlin en anglais. Vous dupliquez le deck. Trois semaines plus tard, vous corrigez une capture d'écran dans une version, vous oubliez l'autre, et vous vous en apercevez sur scène.

SliDesk évite ce genre de situation. C'est un outil open source qui transforme un dossier de fichiers Markdown en présentation web. Il se compose d'un seul binaire : pas de `node_modules`, pas d'application front-end à maintenir.

## À quoi ça ressemble

```markdown
# Mon talk

## Bonjour

Chaque `##` commence une slide.

/*
Ces notes n'apparaissent que dans la vue speaker.
*/

!include(slides)
```

```sh
slidesk mon-talk
```

La présentation est servie sur `http://localhost:1337` et se recharge à chaque sauvegarde.

## Ce que SliDesk apporte

**Une seule source pour plusieurs langues.** Les slides contiennent des variables, les textes vivent dans `fr.lang.json` et `en.lang.json`, et une option choisit la langue. La mise en page n'est écrite qu'une fois. ([Épisode 3](03-un-talk-plusieurs-langues.md))

**Un talk découpé en fichiers.** `!include(slides)` assemble un dossier entier, sous-dossiers compris, par ordre alphabétique. Pour déplacer un chapitre, on renomme un fichier. ([Épisode 4](04-git-et-ci.md))

**Un public qui suit sur son téléphone.** Pendant que vous présentez, la salle ouvre l'adresse du talk et voit défiler vos slides, avec des liens cliquables et du code à copier. ([Épisode 5](05-sur-scene.md))

**Une porte d'entrée et une porte de sortie.** SliDesk importe du PowerPoint, du Google Slides, du Slidev et du reveal.js. Il exporte en PDF, PPTX, PNG et site statique. ([Épisode 6](06-migrer-et-adopter-en-equipe.md))

## Et face à Marp ou Slidev ?

Ce sont deux excellents outils, avec des communautés bien plus grandes. Le bon choix dépend de votre usage :

| | Marp | Slidev | SliDesk |
| --- | --- | --- | --- |
| Format | Markdown | Markdown + Vue | Markdown |
| Installation | Node / CLI | projet Node | un binaire |
| Plusieurs langues depuis une source | non | non | oui |
| Includes | non, sauf plugin | fichier par fichier | fichier ou dossier |
| Le public suit sur son appareil | non | sur le réseau local | réseau local ou hébergé |
| Aperçu dans l'éditeur | oui | oui | non, rechargement dans le navigateur |
| Dessin sur les slides en direct | non | oui | non |
| Écosystème | large | large | petit |

- **Prenez Marp** pour un deck simple, écrit et prévisualisé dans VS Code.
- **Prenez Slidev** si vous voulez des composants Vue interactifs ou dessiner en direct, et qu'un projet Node ne vous dérange pas.
- **Prenez SliDesk** si vous redonnez vos talks, dans plusieurs langues, et que vous les rangez dans Git.

SliDesk n'est pas fait pour tout le monde : si vous composez vos slides à la souris, au pixel près, Keynote ou PowerPoint vous iront mieux.

## Essayer sans rien installer

Le [playground](https://slidesk.link/playground) fait tourner SliDesk dans votre navigateur : modifiez le Markdown, regardez les slides changer. Pour voir un résultat fini, ouvrez la [démo](https://slidesk.github.io/slidesk/demo/).

Dans le prochain épisode, on installe SliDesk et on construit un premier talk : [votre premier talk avec SliDesk](02-premier-talk.md).

---

SliDesk est open source, sous licence MIT : [code](https://github.com/slidesk/slidesk), [documentation](https://slidesk.github.io/slidesk/).
