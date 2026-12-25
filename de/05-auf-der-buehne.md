# Auf der Bühne mit SliDesk: Sprecheransicht, Timer und ein verbundenes Publikum

*SliDesk-Serie, Teil 5 von 6. Zurück: [Git und CI](04-git-und-ci.md). Weiter: [migrieren und im Team einführen](06-migrieren-und-im-team-einfuehren.md).*

Ein Folienwerkzeug bewährt sich am Tag selbst, vor einem Saal, wenn noch fünf Minuten und zehn Folien übrig sind. Das bietet dir SliDesk in diesem Moment.

## Die Sprecheransicht auf deinem Handy

```sh
slidesk mein-talk -n
```

Das Terminal zeigt die Adresse der Sprecheransicht und einen QR-Code. Scanne ihn mit einem Handy im selben Netz: Du hast nun die aktuelle Folie, die nächste, deine Notizen und die Stoppuhr in der Hand und steuerst den Talk von dort aus.

Der Link enthält ein Token, das die Kontrolle über den Talk gibt. Projiziere diesen QR-Code also nicht: Er ist nur für dich.

## Timer, die dich warnen

Zwei Annotationen gehören in die Folie, außerhalb der Notizen:

```markdown
## Demo

//@ [] 02:00

//@ < 15:00

/*
Das Terminal starten, bevor ich rede.
*/
```

- `//@ [] 02:00` gibt dieser Folie zwei Minuten. Danach wird der Timer rot.
- `//@ < 15:00` ist ein Kontrollpunkt: Kommst du erst nach fünfzehn Minuten dort an, wird die Uhr rot.

Mit drei oder vier Kontrollpunkten weißt du schon zur Halbzeit, ob du schneller werden musst, statt es am Ende zu merken.

## Das Publikum folgt auf dem eigenen Bildschirm

Während du präsentierst, wird der Talk live ausgeliefert. Wer die Adresse öffnet, folgt deinen Folien auf dem eigenen Gerät.

In der letzten Reihe kann man heranzoomen. Links sind anklickbar, und Code wird kopiert statt abfotografiert. Alle können zurückblättern, um eine Folie noch einmal zu sehen, und dein nächster Folienwechsel holt sie wieder zu dir. Niemand außer dir kann den Talk weiterschalten.

**Im Saal** genügt es, im selben Netz zu sein und die Adresse aus dem Terminal zu öffnen. Manche Konferenz-WLANs verhindern, dass Geräte miteinander kommunizieren: Teste das vorher.

**Aus der Ferne**, oder wenn das Netz nicht mitspielt, hostest du den Talk 72 Stunden lang auf slidesk.link:

```sh
slidesk link login
slidesk link host mein-talk
```

Der Befehl gibt dir eine Adresse für das Publikum und zwei, die du für dich behältst: die zum Präsentieren und die der Sprecheransicht.

## Ein QR-Code für den Saal

Um die öffentliche Adresse zu teilen, zeige sie auf deiner ersten Folie:

```sh
slidesk plugin install @gouz/qrcode
```

```markdown
## Folge dem Talk

<div class="sd-qrcode" data-url="https://deine-oeffentliche-adresse" style="width: 300px"></div>
```

## Nützliche Tasten

| Taste | Wirkung |
| --- | --- |
| `→`, `Leertaste`, `Bild ab` | nächste Folie |
| `←`, `Bild auf` | vorherige Folie |
| `b` | schwarzer Bildschirm, um die Aufmerksamkeit zurückzuholen |
| `o` | Übersicht, um bei Fragen eine Folie wiederzufinden |
| `f` | Vollbild |

## Und aus dem Terminal

```sh
slidesk mein-talk -t
telnet localhost 2323
```

Deine Folien als Text in einem Terminal. Ist das unverzichtbar? Nein. Kommt es bei einem Meetup gut an? Ja.

## Die Checkliste vor dem Auftritt

1. Einmal mit ausgeschaltetem WLAN proben.
2. Die Sprecheransicht auf dem Handy im Netz des Veranstaltungsorts testen.
3. Ein PDF auf einem USB-Stick dabeihaben: `slidesk export mein-talk`.

Letzter Teil: [bestehende Decks übernehmen und dein Team mitnehmen](06-migrieren-und-im-team-einfuehren.md).
