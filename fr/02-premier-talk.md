# Votre premier talk avec SliDesk

*Série SliDesk, épisode 2 sur 6. Précédent : [pourquoi SliDesk](01-pourquoi-slidesk.md). À suivre : [un talk, plusieurs langues](03-un-talk-plusieurs-langues.md).*

À la fin de cet article, vous aurez un talk qui tourne en local, avec du code coloré, une mise en page en colonnes, un thème à vos couleurs et un PDF à envoyer.

## 1. Installer

Sur macOS ou Linux, au choix :

```sh
curl -fsSL https://slidesk.link/install.sh | sh
brew install gouz/tools/slidesk
```

Si vous avez déjà Bun, `bunx slidesk` suffit. Pour Windows, Debian et Docker, suivez le [guide d'installation](https://slidesk.github.io/slidesk/tutorials/01-installation/).

## 2. Créer le talk

```sh
slidesk create mon-talk
cd mon-talk
slidesk
```

Ouvrez `http://localhost:1337`. Le talk généré contient déjà quelques slides d'exemple :

```
mon-talk/
├── main.md         # le point d'entrée
├── slides/         # un fichier par partie
├── slidesk.toml    # la configuration
├── plugins/        # coloration du code et formules
├── templates/      # mises en page
└── themes/
```

Laissez la commande tourner, modifiez un fichier et sauvegardez : le navigateur se met à jour.

## 3. Écrire

Presque tout est du Markdown ordinaire. Trois règles à retenir :

- `#` donne le titre du talk, affiché sur la première slide ;
- `##` commence une nouvelle slide ;
- le texte entre `/*` et `*/` est réservé à la vue speaker.

````markdown
## Le problème

- Les builds prennent **12 minutes**
- Personne ne lit les logs

/*
Demander à la salle qui attend sa CI en ce moment.
*/

## La solution

```js
const cache = new Map();
```
````

Pour une image, seul le chemin est obligatoire. Le texte alternatif et la largeur suivent :

```markdown
!image(assets/schema.png, Schéma de l'architecture, 800)
```

## 4. Mettre en page

Une classe CSS s'ajoute à côté du titre avec `.[ma-classe]`, un template avec `.[#nom]`. Le template `split`, installé d'office, donne deux colonnes :

```markdown
## Avant / après .[#split]

[[left]]

12 minutes

[[/left]]

[[right]]

90 secondes

[[/right]]
```

Gardez une ligne vide autour des balises de bloc.

Pour révéler une liste élément par élément, installez un plugin :

```sh
slidesk plugin install @gouz/steps
```

```markdown
## Le plan .[steps]

- Mesurer
- Mettre en cache
- Mesurer encore
```

## 5. Mettre à vos couleurs

```sh
slidesk design https://votre-entreprise.com --name marque
slidesk -T marque
```

SliDesk lit le site, puis écrit un thème avec ses couleurs, ses polices et son logo. Voyez-le comme un point de départ : tout est dans `themes/marque/theme.css`, à ajuster en CSS.

## 6. Présenter et partager

Naviguez avec les flèches. `f` passe en plein écran, `o` affiche toutes les slides, `b` éteint l'écran.

Et quand on vous demandera « tu peux m'envoyer les slides ? » :

```sh
slidesk export -T marque            # PDF
slidesk export -T marque -t pptx    # PowerPoint, notes comprises
```

L'export utilise un navigateur Chromium déjà présent sur votre machine (Chrome, Edge, Brave…).

## Avant la conférence

Pensez au Wi-Fi capricieux. Le plugin de coloration installé par défaut charge sa bibliothèque depuis le web, et un thème généré peut faire de même avec ses polices. Pour ces dernières, `slidesk design … --local` les télécharge dans le thème. Dans tous les cas, faites une répétition Wi-Fi coupé et gardez un PDF sous la main.

La suite : [donner le même talk en plusieurs langues](03-un-talk-plusieurs-langues.md), sans dupliquer une seule slide.
