# Sur scène avec SliDesk : vue speaker, minuteurs et public connecté

*Série SliDesk, épisode 5 sur 6. Précédent : [Git et CI](04-git-et-ci.md). À suivre : [migrer et adopter en équipe](06-migrer-et-adopter-en-equipe.md).*

Un outil de slides se juge le jour J, devant une salle, quand il reste cinq minutes et dix slides. Voici ce que SliDesk propose à ce moment-là.

## La vue speaker, sur votre téléphone

```sh
slidesk mon-talk -n
```

Le terminal affiche l'adresse de la vue speaker et un QR code. Scannez-le avec un téléphone connecté au même réseau : vous avez en main la slide courante, la suivante, vos notes et le chronomètre, et vous pilotez le talk depuis là.

Le lien contient un jeton qui donne le contrôle du talk. Ne projetez donc pas ce QR code : il est pour vous seul.

## Des minuteurs qui vous préviennent

Deux annotations se placent dans la slide, en dehors des notes :

```markdown
## Démo

//@ [] 02:00

//@ < 15:00

/*
Lancer le terminal avant de parler.
*/
```

- `//@ [] 02:00` accorde deux minutes à cette slide. Passé ce délai, le minuteur devient rouge.
- `//@ < 15:00` est un point d'étape : si vous y arrivez après quinze minutes, l'horloge devient rouge.

Avec trois ou quatre points d'étape, vous savez dès le milieu du talk s'il faut accélérer, au lieu de le découvrir à la fin.

## Le public suit sur son écran

Pendant que vous présentez, le talk est servi en direct. Toute personne qui ouvre son adresse suit vos slides sur son propre appareil.

Au fond de la salle, on peut zoomer. Les liens sont cliquables, et le code se copie au lieu de se photographier. Chacun peut revenir en arrière pour revoir une slide, et votre prochain changement le ramène avec vous. Personne d'autre que vous ne peut faire avancer le talk.

**Dans la salle**, il suffit d'être sur le même réseau et d'ouvrir l'adresse affichée dans le terminal. Certains Wi-Fi de conférence empêchent les appareils de communiquer entre eux : testez avant.

**À distance**, ou si le réseau ne s'y prête pas, hébergez le talk sur slidesk.link pendant 72 heures :

```sh
slidesk link login
slidesk link host mon-talk
```

La commande donne une adresse à partager avec le public, et deux à garder pour vous : celle d'où présenter et celle de la vue speaker.

## Un QR code pour la salle

Pour partager l'adresse publique, affichez-la sur votre première slide :

```sh
slidesk plugin install @gouz/qrcode
```

```markdown
## Suivez le talk

<div class="sd-qrcode" data-url="https://votre-adresse-publique" style="width: 300px"></div>
```

## Les touches utiles

| Touche | Effet |
| --- | --- |
| `→`, `Espace`, `Page suivante` | slide suivante |
| `←`, `Page précédente` | slide précédente |
| `b` | écran noir, pour ramener l'attention sur vous |
| `o` | vue d'ensemble, pour retrouver une slide pendant les questions |
| `f` | plein écran |

## Et depuis un terminal

```sh
slidesk mon-talk -t
telnet localhost 2323
```

Vos slides en mode texte, dans un terminal. Est-ce indispensable ? Non. Est-ce que ça fait son effet dans un meetup ? Oui.

## La check-list avant de monter

1. Répéter une fois avec le Wi-Fi coupé.
2. Tester la vue speaker sur le téléphone, avec le réseau de la salle.
3. Avoir un PDF sur une clé USB : `slidesk export mon-talk`.

Dernier épisode : [reprendre vos decks existants et embarquer votre équipe](06-migrer-et-adopter-en-equipe.md).
