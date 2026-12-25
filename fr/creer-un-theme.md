# Créer un thème SliDesk, des couleurs aux mises en page

*Pour aller plus loin. Prérequis : [votre premier talk](02-premier-talk.md) et quelques bases de CSS.*

`slidesk design` génère un thème à partir d'un site web. C'est un bon départ, mais vous voudrez tôt ou tard une slide de chapitre, une mise en page pour les citations, ou simplement comprendre ce que contient ce dossier. Construisons un thème à la main : trois fichiers suffisent.

```
mon-talk/
└── themes/
    └── marque/
        ├── theme.json
        ├── theme.css
        └── templates/
            └── quote.sdt
```

Un thème placé dans `themes/` est chargé automatiquement, rien n'est à déclarer. `theme.json` contient seulement `{}` : il servira le jour où vous partagerez le thème par Git.

## 1. Les couleurs et les tailles

SliDesk expose ses réglages sous forme de variables CSS. Dans `theme.css`, redéfinissez celles qui vous intéressent :

```css
:root {
  --sd-background-color: #ffffff;
  --sd-heading-color: #14213d;
  --sd-text-color: #22223b;
  --sd-primary-color: #b5179e;
  --sd-heading2-size: 4vw;
  --sd-text-size: 2vw;
}
```

`--sd-primary-color` colore les liens et le texte en gras. Les tailles sont en `vw`, donc proportionnelles à la largeur de l'écran : gardez cette unité, et vos slides auront les mêmes proportions sur votre portable et sur le projecteur.

Lancez `slidesk` et gardez le navigateur à côté de l'éditeur : chaque sauvegarde se voit aussitôt.

## 2. Une slide de chapitre

Une classe ajoutée au titre se retrouve sur la slide :

```markdown
## Première partie .[chapter]
```

Il reste à la styler :

```css
.sd-slide.chapter {
  background: var(--sd-primary-color);
}

.sd-slide.chapter h2 {
  color: #ffffff;
  font-size: 7vw;
}
```

La plupart des besoins s'arrêtent là. Tant qu'il s'agit d'apparence, une classe suffit.

## 3. Une mise en page pour les citations

Quand il faut changer la structure de la slide, et pas seulement ses couleurs, on passe au template. C'est un fichier HTML avec des emplacements à remplir. Voici `templates/quote.sdt` :

```html
<div class="quote">
  <sd-title />
  <div class="quote-text"><sd-content /></div>
  <div class="quote-author"><sd-author /></div>
</div>
```

`<sd-title />` reçoit le titre et `<sd-content />` le texte. `<sd-author />` est un emplacement que nous venons d'inventer : il reçoit le bloc du même nom.

```markdown
## Ce qu'ils en disent .[#quote]

On a trouvé la panne en cinq minutes.

[[author]]

Une personne d'astreinte

[[/author]]
```

Le `#` fait la différence : `.[chapter]` ajoute une classe, `.[#quote]` applique un template. Pensez aux lignes vides autour des balises de bloc.

Et le CSS qui va avec :

```css
.quote {
  max-width: 70vw;
  margin: 0 auto;
}

.quote-text {
  font-size: 3.5vw;
  font-style: italic;
}

.quote-author {
  color: var(--sd-primary-color);
}
```

## 4. Vérifier avant la salle

Un thème réussi sur votre écran peut décevoir au projecteur. Trois vérifications utiles :

- **Le contraste.** Les projecteurs délavent les couleurs. Un gris clair sur fond blanc disparaît.
- **Le hors ligne.** Une police chargée depuis le web ne s'affichera pas sans Wi-Fi. Placez-la dans le thème et déclarez-la avec `@font-face`.
- **L'ensemble.** `slidesk export -t png -o captures` donne une image par slide. Vous repérez vite celle qui déborde.

## 5. Un thème clair, un thème sombre

Si `themes/` contient plusieurs thèmes, ils sont **tous** chargés et leurs styles se mélangent. Choisissez-en un au lancement :

```sh
slidesk -T sombre mon-talk
slidesk export -T clair mon-talk
```

De quoi présenter en sombre et envoyer un PDF clair, plus agréable à imprimer.

## 6. Le réutiliser

Mettez le contenu de `themes/marque/` à la racine d'un dépôt Git, posez un tag, puis déclarez-le dans le `slidesk.toml` de chaque talk :

```toml
[addons]
themes = ["https://github.com/mon-equipe/marque.git#v1.0.0"]
```

Pour en faire profiter tout le monde, publiez-le sur [slidesk.link](https://slidesk.link) :

```sh
slidesk link login
cd themes
slidesk theme push marque
```

Un thème sait habiller les slides. Pour leur ajouter un comportement, il faut [écrire un plugin](ecrire-un-plugin.md).

---

Toutes les variables et classes sont dans la [documentation des thèmes](https://slidesk.github.io/slidesk/how-to/create-themes/).
