# Ausfallprobe

**Spiel den Ausfall durch, bevor er passiert, und finde die Lücken in deinem Notfallhandbuch.**

Ausfallprobe ist ein Katastrophen-Simulator als Web-App. Er liest dein Notfallhandbuch, spielt einen dazu passenden Ausfall durch und zeigt dir am Ende, was im Handbuch fehlt, veraltet ist oder sich widerspricht.

> **Status: Konzeptphase.** Es gibt noch keine lauffähige Version. Diese README beschreibt, was entstehen soll. Ideen und Kritik sind als Issue willkommen.

## Warum?

Viele Notfallhandbücher werden geschrieben, abgelegt und erst im Ernstfall wieder geöffnet. Dann zeigt sich, dass der Wiederherstellungsschlüssel im Passwortmanager liegt, der gerade selbst nicht erreichbar ist.

Übungen decken so etwas auf, kosten aber Vorbereitung und brauchen jemanden, der sie leitet. Ausfallprobe übernimmt die Spielleitung. Geübt wird spielerisch, verbessert wird das echte Dokument.

## So soll es sich anfühlen

Du öffnest Ausfallprobe im Browser, lädst dein Handbuch oder das Beispiel der Musterfirma und wählst ein Szenario. Dann geht es los:

> **Montag, 07:42 Uhr**
> Die Anmeldung am ERP-System schlägt für alle fehl. Drei Standorte rufen gleichzeitig an.
>
> *Was tust du?*

**Du:** Ich schaue im Handbuch nach, wer für das ERP zuständig ist.

> Im Handbuch steht Frau Beispiel. Sie ist bis Freitag im Urlaub. Eine Vertretung ist nicht eingetragen.
>
> *Was tust du?*

Neben dem Spielverlauf siehst du die simulierte Uhr, den Zustand der Systeme und dein Handbuch zum Nachschlagen.

Nach dem Spiel folgt der Lückenbericht:

| Priorität | Lücke | Fundstelle |
| --- | --- | --- |
| hoch | Keine Vertretung für das ERP-System | `kontakte.md`, "Zuständigkeiten" |
| hoch | Der Wiederherstellungsschlüssel liegt nur im Passwortmanager | `backup.md`, "Schlüssel" |
| mittel | Keine Reihenfolge für den Wiederanlauf festgelegt | `systeme.md` |

## Geplanter Ablauf

1. **Einlesen:** Ausfallprobe liest Handbuch und Systemliste als Markdown.
2. **Spielen:** Ein Sprachmodell leitet das Szenario und reagiert auf deine Entscheidungen.
3. **Auswerten:** Du bekommst einen Bericht mit den Lücken im Handbuch, jeweils mit Fundstelle.
4. **Verbessern:** Später sollen daraus auf Wunsch Issues oder ein Pull Request entstehen.

## Umfang der ersten Version

- [ ] Web-App für eine Person, nutzbar am Rechner und am Tablet
- [ ] Lokaler Start mit einem Befehl, ohne Benutzerkonto
- [ ] Erfundenes Beispielhandbuch der "Musterfirma"
- [ ] Szenario 1: Das zentrale Geschäftssystem fällt aus
- [ ] Szenario 2: Der Passwortmanager ist nicht erreichbar
- [ ] Szenario 3: Das Backup lässt sich nicht wiederherstellen
- [ ] Lückenbericht im Browser, mit Download als Markdown-Datei
- [ ] Betrieb mit einem lokalen Sprachmodell

**Später denkbar**

- Öffentliche Demo, nur mit der Musterfirma
- Teammodus: mehrere Personen spielen gemeinsam mit verteilten Rollen
- Issues und Pull Requests aus dem Lückenbericht
- Szenarien aus der Community
- Vergleich mit früheren Durchläufen
- Englische Version

**Nicht geplant**

- Zugriff auf echte Systeme: Ausfallprobe simuliert nur und schaltet nichts ab.
- Bewertung einzelner Personen: Geprüft wird das Handbuch, nicht der Mensch.
- Ein Nachweis für Audits oder Zertifizierungen.

## Vertraulichkeit

Notfallhandbücher enthalten sensible Informationen. Deshalb gelten diese Grundsätze:

- Die Web-App läuft auf deinem eigenen Rechner oder Server. Einen zentralen Dienst, der Handbücher speichert, gibt es nicht.
- Der Betrieb mit einem lokalen Modell ist von Anfang an vorgesehen.
- Bevor Inhalte an einen Cloud-Anbieter gehen, fragt Ausfallprobe ausdrücklich nach.
- Ausfallprobe sammelt keine Nutzungsdaten.
- Passwörter und Schlüssel gehören nicht ins Handbuch. Notiere nur, wo sie liegen.

**Bitte lade niemals echte Handbücher in Issues oder Pull Requests hoch.** Verwende für Beispiele immer die Musterfirma.

## Grenzen

Sprachmodelle machen Fehler. Der Bericht kann Lücken übersehen oder welche melden, die keine sind. Deshalb soll jeder Fund eine Fundstelle nennen, die du selbst prüfen kannst.

Ausfallprobe ersetzt weder einen echten Wiederherstellungstest noch eine fachliche Beratung.

## Geplante Struktur

```text
.
├── examples/
│   └── musterfirma/      # erfundenes Beispielhandbuch
│       ├── kontakte.md
│       ├── systeme.md
│       └── backup.md
├── scenarios/            # Szenarien als Textdateien
├── src/                  # Web-App und Spiellogik
└── README.md
```

Szenarien sollen reine Textdateien sein, damit man auch ohne Programmierkenntnisse welche beitragen kann.

## Mitmachen

Besonders hilfreich sind gerade:

- **Szenarien:** Welchen Ausfall hast du erlebt, mit dem niemand gerechnet hat? Bitte anonymisiert.
- **Typische Lücken:** Was fehlt in Notfallhandbüchern fast immer?
- **Rückmeldung zum Konzept:** Würdest du das einsetzen, und was hält dich davon ab?

Eröffne dafür einfach ein Issue.

## Lizenz

Noch nicht festgelegt. Die Lizenz wird vor der ersten Veröffentlichung von Code ergänzt.
