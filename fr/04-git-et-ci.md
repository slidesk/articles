# Traiter ses slides comme du code : Git, revue et publication

*Série SliDesk, épisode 4 sur 6. Précédent : [un talk, plusieurs langues](03-un-talk-plusieurs-langues.md). À suivre : [sur scène](05-sur-scene.md).*

`talk_v3_final_VRAIMENT_final.pptx` : tout le monde a déjà croisé ce fichier. On sait pourtant gérer des versions, relire à plusieurs et publier automatiquement. On le fait tous les jours avec le code.

Un talk SliDesk est un dossier de texte. Tous ces outils s'y appliquent donc tels quels.

## Un chapitre, un fichier

Une ligne suffit dans `main.md` :

```markdown
# Mon talk

!include(slides)
```

SliDesk parcourt le dossier et ses sous-dossiers par ordre alphabétique :

```
slides/
├── 01-intro.md
├── 02-demo/
│   ├── 01-installation.md
│   └── 02-premier-lancement.md
└── 99-questions.md
```

Ce découpage a trois effets concrets :

- à deux sur un talk, chacun travaille dans son fichier et les conflits Git deviennent rares ;
- une pull request montre précisément quelle phrase a changé ;
- pour déplacer un chapitre, on renomme un fichier.

Une relecture de talk devient une revue classique : commentaires ligne à ligne, suggestions, historique.

## Publier à chaque push

```sh
cd mon-talk
slidesk deploy -t github
```

La commande écrit `.github/workflows/slidesk.yml`. Dans les réglages du dépôt, choisissez **GitHub Actions** comme source de **Pages**. Ensuite, chaque push sur `main` installe les addons du talk, met le site à jour et publie le PDF à côté, dans `talk.pdf`. Pour GitLab Pages, utilisez `-t gitlab`.

Si le talk a plusieurs langues, chacune est publiée avec son PDF dans son sous-dossier, `/fr/` et `/en/`, et la langue par défaut à la racine.

## Partir d'un modèle

Vous préférez ne rien configurer ? Le [dépôt modèle](https://github.com/slidesk/talk-template) est déjà prêt. Cliquez sur **Use this template**, activez Pages avec GitHub Actions, poussez vos slides. Voici [le résultat](https://slidesk.github.io/talk-template/).

## Exporter dans votre propre job

Vous avez déjà une CI ? L'export ne demande qu'un navigateur en plus :

```yaml
- run: bunx playwright install --with-deps chromium-headless-shell
- run: bunx slidesk export -o talk.pdf
```

Remplacez par `-t pptx` pour obtenir un PowerPoint, ou `-t png` pour une image par slide, pratique pour illustrer un article.

## Ne pas committer les dépendances

Les plugins et thèmes du talk se déclarent dans `slidesk.toml` :

```toml
[addons]
plugins = ["@gouz/steps"]
themes = ["https://github.com/mon-equipe/mon-theme.git#v1.2.0"]
```

`slidesk install` installe ceux qui manquent, après un clone ou dans un job. Lancer ou exporter le talk le fait aussi. Pour un thème pris dans un dépôt Git, le `#v1.2.0` fige la version : pas de surprise la veille de la conférence.

## Attention à vos notes

Le site publié contient la vue speaker, donc **vos notes**. Elles ne s'affichent pas sur les slides, mais n'importe qui peut les lire en cherchant un peu. N'y mettez rien de confidentiel si le talk est en ligne, ou diffusez plutôt le PDF, qui ne contient pas les notes par défaut.

Le talk est écrit, relu et publié. Il reste à le donner : [sur scène avec SliDesk](05-sur-scene.md).
