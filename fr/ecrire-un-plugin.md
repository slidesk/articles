# Écrire un plugin SliDesk en trois fichiers

*Pour aller plus loin. Prérequis : [votre premier talk](02-premier-talk.md) et un peu de JavaScript.*

« Il reste combien de slides ? » Ajoutons un compteur en bas de l'écran. C'est un bon prétexte pour voir comment SliDesk s'étend, sans étape de build ni dépendance.

## Avant d'écrire, chercher

Quelqu'un l'a peut-être déjà fait :

```sh
slidesk plugin search progress
```

Le hub [slidesk.link](https://slidesk.link) propose entre autres des listes révélées pas à pas, des diagrammes Mermaid et une barre de progression. Si rien ne convient, continuons.

## Plugin ou component ?

SliDesk a deux mécanismes, à ne pas confondre :

- un **component** transforme le Markdown **avant** l'affichage. Il sert à inventer une syntaxe ;
- un **plugin** agit **pendant** la présentation. Il sert à ajouter un comportement.

Notre compteur change à chaque slide : c'est un plugin.

## Le plugin

```
mon-talk/
└── plugins/
    └── counter/
        ├── plugin.json
        ├── counter.js
        └── counter.css
```

`plugin.json` indique à SliDesk quoi charger, et quand :

```json
{
  "addHTML": "<div id=\"sd-counter\" aria-hidden=\"true\"></div>",
  "addStyles": ["./plugins/counter/counter.css"],
  "addScripts": ["./plugins/counter/counter.js"],
  "onSlideChange": "window.slidesk.updateCounter();",
  "tags": ["counter", "presentation"]
}
```

Les chemins partent de la racine du talk, pas du dossier du plugin. C'est l'erreur classique quand « rien ne se passe ».

`counter.js` définit la fonction appelée à chaque changement de slide :

```js
window.slidesk.updateCounter = () => {
  const { currentSlide, slides } = window.slidesk;
  document.querySelector("#sd-counter").textContent =
    `${currentSlide + 1} / ${slides.length}`;
};
```

`currentSlide` commence à zéro, d'où le `+ 1`. La slide de titre compte dans le total.

Et `counter.css` place le tout :

```css
#sd-counter {
  position: fixed;
  right: 2vw;
  bottom: 2vh;
  z-index: 10;
  color: var(--sd-text-color);
  font-size: 1.2vw;
}
```

En réutilisant `--sd-text-color`, le compteur suit le thème du talk. Lancez `slidesk` : il est là, et il apparaît aussi dans l'export.

## Ce que `window.slidesk` vous donne

L'objet `window.slidesk` est votre point d'entrée. Les plus utiles :

| | |
| --- | --- |
| `next()`, `previous()`, `goto(n)` | naviguer |
| `slides`, `currentSlide` | savoir où on en est |
| `env` | lire les valeurs de `slidesk.toml` |
| `lang` | connaître la langue du talk |

Avec `env`, un plugin devient configurable : ajoutez `COUNTER_LABEL="Slide"` sous `[slidesk]`, puis lisez `window.slidesk.env.COUNTER_LABEL`. N'y mettez pas de secret : ces valeurs arrivent dans le navigateur, donc chez le public.

## Et un component

Pour comparer, voici `components/kbd.mjs`, qui balise une touche de clavier :

```js
export default (data) =>
  data.replace(/!kbd\(([^)]*)\)/g, (_, key) => `<kbd>${key}</kbd>`);
```

Dans une slide :

```markdown
Quittez avec !kbd(Ctrl) + !kbd(C).
```

Une fonction reçoit le Markdown de tout le talk et le renvoie modifié. Tout le talk, donc aussi les blocs de code : choisissez un nom qui n'y apparaît pas.

## Côté serveur

Un plugin peut aussi ajouter des routes HTTP (`addRoutes`) et répondre à des messages WebSocket (`addWS`), par exemple pour lancer une commande en pleine démo. Deux précautions :

- cette partie a besoin du serveur SliDesk, elle ne marchera pas sur un site exporté ;
- n'importe quel spectateur peut envoyer un message WebSocket. Vérifiez `canSend`, qui distingue le speaker, avant toute action sensible :

```js
export default async (message, server, { canSend }) => {
  if (!canSend) return { error: "réservé au speaker" };
  // …
};
```

Pour la même raison, lisez le code d'un plugin avant de l'installer : sa partie serveur s'exécute sur votre machine.

## Le partager

Ajoutez un `README.md` avec un exemple, puis publiez :

```sh
slidesk link login
cd plugins
slidesk plugin push counter
```

Vous pouvez aussi le laisser dans un dépôt Git, avec `plugin.json` à la racine : `slidesk plugin install` accepte son URL.

---

Pour aller plus loin : [tous les hooks](https://slidesk.github.io/slidesk/reference/plugin-hooks/), [l'API `window.slidesk`](https://slidesk.github.io/slidesk/reference/slidesk-api/) et les [plugins existants](https://github.com/slidesk/extras), qui font de bons modèles.
