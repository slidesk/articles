# Einen Talk mit einem KI-Assistenten vorbereiten und trotzdem nach dir klingen

*Zum Vertiefen. Du brauchst: [deinen ersten Talk](02-erster-talk.md).*

Ein Coding-Assistent kommt mit Textdateien gut zurecht, und ein SliDesk-Talk ist nichts anderes. Er kann also Dateien anlegen, Kapitel aufteilen und übersetzen. Was er nicht weiß: was du erlebt hast und was du davon hältst. So teilst du die Arbeit auf.

## Ihm SliDesk beibringen

Mit Claude Code installierst du das Plugin:

```
/plugin marketplace add slidesk/slidesk
/plugin install slidesk@slidesk
```

Es bringt die Syntax und die Befehle von SliDesk mit, dazu Zugriff auf den Hub, um Plugins und Themes zu finden. Soll es nur in einem Projekt aktiv sein, führe stattdessen `slidesk skills` in dessen Ordner aus.

Du nutzt einen anderen Assistenten? Gib ihm [llms.txt](https://slidesk.github.io/slidesk/llms.txt). Unterstützt er MCP-Server, füge auch `https://slidesk.link/mcp` hinzu.

## Mit der Gliederung anfangen, nicht mit den Folien

„Mach mir einen Talk über Kubernetes“ ergibt einen Talk, den alle schon gesehen haben. Liefere das Material:

> Ich bereite einen 20-minütigen Talk über unsere Migration zu Kubernetes vor, für Entwicklerinnen und Entwickler, die es noch nie benutzt haben.
> Kernbotschaft: Wir hätten mit dem Monitoring anfangen sollen.
> Zu erzählen: der Ausfall am ersten Wochenende, der Rollback, was wir danach geändert haben.
> Schlag eine Gliederung in fünf Teilen vor, mit einer Dauer für jeden Teil. Schreib noch keine Folien.

Korrigiere die Gliederung an diesem Punkt. Eine Zeile zu verschieben kostet weniger, als zehn Folien neu zu schreiben.

## Kapitel für Kapitel schreiben

Wenn die Gliederung steht:

> Schreib den ersten Teil in `slides/01-kontext.md`. Eine Idee pro Folie, höchstens zehn Wörter pro Punkt. Details kommen in die Notizen. Erfinde weder Zahlen noch Anekdoten: Schreib `ZU ERGÄNZEN`, wenn dir eine Information fehlt.

Der letzte Satz ist der wichtigste. Ohne ihn entdeckst du womöglich eine Prozentzahl aus dem Nichts, vielleicht erst auf der Bühne.

Lass `slidesk` nebenher laufen: Die Folien erscheinen, während sie entstehen. Such zum Schluss, was noch offen ist:

```sh
grep -rn "ZU ERGÄNZEN" .
```

## Was er gut kann

- **Übersetzen.** „Zieh die Texte in `de.lang.json` heraus und erstelle `en.lang.json`.“ Von Hand dauert das lange, gegenlesen lässt es sich leicht. ([So funktioniert es](03-ein-talk-viele-sprachen.md))
- **Zeit planen.** „Setz Kontrollpunkte, damit ich in 20 Minuten durchkomme.“ Passe sie nach einer echten Probe an.
- **Kritisieren.** „Spiel eine skeptische Person im Publikum: Was sind deine fünf Fragen?“ Oft nützlicher, als ihn Folien schreiben zu lassen.
- **Kürzen.** „Ich bekomme 10 Minuten statt 20. Was soll ich streichen?“
- **Basteln.** Ein Theme, ein Template, ein [kleines Plugin](plugin-schreiben.md).

## Den Entwurf gegenlesen lassen

Mit dem Plugin oder dem MCP-Server kannst du um einen **Vorschaulink** bitten. Er öffnet den Talk im [Playground](https://slidesk.link/playground), ganz ohne Installation. Die Dateien stecken im Link selbst und werden nicht auf slidesk.link gespeichert. Das heißt aber auch: Wer den Link hat, hat den Inhalt, einschließlich der Notizen.

## Vorsichtig bleiben

- **Prüfe** jede Zahl, jedes Zitat und jeden Befehl. Die Fragen beantwortest am Ende du.
- **Lies mit Git gegen.** Ein Commit vor jeder Anfrage, ein `git diff` danach: Du siehst, was sich geändert hat, und kannst zurück.
- **Wähle aus, was du teilst.** Ein internes Post-mortem oder ein Kundenname gehört nicht unbedingt zu deinem KI-Anbieter. Halte dich an die Regeln deiner Firma.

## Der letzte Test

Lies deine Notizen laut vor. Sobald ein Satz nach Werbebroschüre klingt, ersetze ihn durch das, was du im Team sagen würdest. Das Publikum ist nicht gekommen, um eine Zusammenfassung zu hören, sondern um einen Menschen zu hören.

---

Zum Weiterlesen: [einen Talk mit Claude schreiben](https://slidesk.github.io/slidesk/how-to/write-with-claude/), in der Dokumentation.
