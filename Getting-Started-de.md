[English](Getting-Started) · **Deutsch** · [Español (España)](Getting-Started-es) · [Español (Latinoamérica)](Getting-Started-la) · [Français](Getting-Started-fr) · [Italiano](Getting-Started-it) · [Polski](Getting-Started-pl) · [Português (Brasil)](Primeiros-Passos) · [Русский](Getting-Started-ru) · [日本語](Getting-Started-ja) · [简体中文](Getting-Started-zhs) · [繁體中文](Getting-Started-zht)

# Erste Schritte

## Download

Hol dir die neueste **WOTH2-Toybox-<version>-windows-x86_64.zip** von der [Releases-Seite](https://github.com/mistersprinkles1/woth2-toybox/releases/latest). Sie ist etwa 160 MB groß und kostenlos. Sie läuft unter Windows 10 und 11. Für Linux holst du dir **WOTH2-Toybox-<version>-linux-x86_64.tar.gz** von derselben Seite.

Kein PC, oder du spielst auf Konsole? Nimm die Website: [woth2toybox.com](https://woth2toybox.com). Siehe [Website und Konsolen](Website-and-Consoles-de).

## Installieren

1. Rechtsklick auf die ZIP › **Alle extrahieren**.
2. Öffne den Ordner und doppelklicke auf **WOTH2 Toybox**.
3. Ein Fenster fragt **Die Toybox installieren?**
   - **INSTALLIEREN** legt sie ins Startmenü und auf den Desktop, wie jedes andere Programm. Das dauert ein paar Sekunden, dann öffnet sich die Toybox wieder. Danach kannst du den heruntergeladenen Ordner löschen.
   - **NICHT JETZT** startet sie diesmal aus dem Ordner und fragt beim nächsten Mal wieder.
   - **HIER BEHALTEN** startet sie aus dem Ordner und fragt nie wieder.

Deinstallieren kannst du sie jederzeit unter **Windows-Einstellungen › Apps › Installierte Apps**. Deine Notizen und Einstellungen bleiben so oder so erhalten.

Sie läuft auch mit eingeschalteter intelligenter App-Steuerung (Smart App Control) von Windows 11. Die einzigen Programme in der ZIP sind die offiziellen Dateien von Godot und Node.js, beide von ihren Herstellern signiert. Alles andere sind Daten.

**Linux:** Entpack die Datei und starte **WOTH2 Toybox**. Es wird nichts installiert. Sie läuft aus dem Ordner, in den du sie entpackt hast.

## Erster Start

**1. Der Hinweis.** Ein großer Hinweis sagt dir, dass die Toybox ein inoffizielles Fan-Tool ist. Drück **VERSTANDEN**. Er kommt bei jedem Start, bis du **Nicht mehr anzeigen** ankreuzt. Zurückholen kannst du ihn mit **Einstellungen › HINWEIS WIEDER ZEIGEN**. **DEM DISCORD BEITRETEN** im Hinweis öffnet den Toybox-Discord im Browser. Der Hinweis bleibt offen.

![Hinweis beim Start](images/notice.png)

**2. Deinen Spielstand finden.** Die Toybox findet deinen Spielstand von Way of the Hunter 2 von selbst, hier:

```
%LOCALAPPDATA%\WOTH2\Saved\SaveGames\Account_<number>\SaveData.nrgs
```

Spielen mehrere Steam-Konten auf dem PC, nimmt sie den Spielstand des Kontos, das gerade bei Steam angemeldet ist.

Findet sie keinen Spielstand, kommt **Keine Spielstanddatei gefunden** mit drei Buttons:
- **MEINE SPIELSTANDDATEI WÄHLEN…** such dir einen Spielstand von woanders aus (.nrgs oder .bak).
- **ICH SPIELE AUF KONSOLE** nutze sie ohne Spielstand: die ganze Karte, jede Herde und Bedürfniszone, deine Notizen und die Enzyklopädie.
- **NOCH MAL VERSUCHEN** noch mal suchen.

**3. Das Spiel finden.** Die Toybox liest die Karten und die Enzyklopädie aus den Dateien des Spiels, deshalb sucht sie das Spiel in deinen Steam-Bibliotheken. Findet sie es nicht, kommt **Wo ist das Spiel?** Drück **SPIELORDNER FINDEN** und wähl den Ordner „Way of the Hunter 2“. Wo der liegt, siehst du so: in Steam Rechtsklick auf das Spiel › Verwalten › Lokale Dateien durchsuchen.

**4. Zum ersten Mal auf jeder Karte.** Wenn du eine Karte zum ersten Mal öffnest, steht da *Zum ersten Mal auf New Laurentia: Spieldateien werden gelesen* mit einem Ladebalken. Das passiert nur einmal. Nach einem Spiel-Update kann es noch mal kommen.

**5. Einmalige Fenster.** Vielleicht siehst du ein Fenster mit den Neuigkeiten und eins namens **Hilf mit, die Trophäenpunkte zu verbessern**, das fragt, ob du deine Abschüsse teilen willst. Siehe [Einstellungen](Settings-de#hilf-mit-die-trophäenpunkte-zu-verbessern).

## Der Bildschirm

Die obere Leiste ist auf jeder Seite:

| Button | Was er macht |
|---|---|
| **KARTE** | Die Jagdkarte. Siehe [Karte](Map-de). |
| **STATISTIK** | Dein Jagdprotokoll in Zahlen und Diagrammen. Siehe [Statistik](Stats-de). |
| **ENZYKLOPÄDIE** | Das Lexikon des Spiels, dazu wie Trophäen, Herden und mehr funktionieren. Siehe [Enzyklopädie](Encyclopedia-de). |
| **SPIELSTÄNDE** | Backups und Kopien deiner Spielstände. Siehe [Spielstände](Saves-de). |
| **HERAUSFORDERUNGEN** | Tages- und Wochenherausforderungen und deine Belohnungen. Siehe [Herausforderungen](Challenges-de). |
| **BESTENLISTE** | Vergleich deine Jagd mit anderen Toybox-Jägern. Siehe [Bestenliste](Leaderboard-de). |
| **EINSTELLUNGEN** | Jede Option. Siehe [Einstellungen](Settings-de). |
| **AKTUALISIEREN** | Liest den Spielstand neu ein (F5). Geht auch, während das Spiel läuft. |
| **NEUIGKEITEN · v1.3.1** | Was sich geändert hat, Version für Version. Die Nummer ist die Version, die du hast. |
| **MOD IM SPIEL** | Toybox Stats, die Mod, die dein Jagdbuch ins Spiel bringt: Lade sie herunter und sieh nach, wie du sie einbaust, für Windows und für Steam Deck / Linux. |
| **WIKI** | Öffnet dieses Wiki. |
| **DISCORD** | Öffnet den Toybox-Discord im Browser. |
| **FEEDBACK** | Schick einen Bug, eine Korrektur, einen Wunsch oder deine Meinung. |
| **?** | Tasten und Maus (F1). |
| **☕** (kleine Tasse, ganz rechts) | Unterstütz die Toybox. Das schaltet nichts frei und kauft nichts. |

Solange das Spiel läuft, zeigt die obere Leiste in Rot **SPIEL LÄUFT · NUR ANSEHEN**. Alles geht trotzdem. Nur LADEN, SPIELSTAND IMPORTIEREN und NEU ANFANGEN auf der Seite Spielstände warten, bis das Spiel zu ist.

## Mit dem Spiel mithalten

Wenn das Spiel speichert, sieht die Toybox den neuen Spielstand und liest ihn von selbst ein (*Das Spiel hat gespeichert. Der neue Spielstand wird gezeigt.*). Du kannst mit der Toybox auf einem zweiten Bildschirm spielen. Willst du lieber selbst klicken, stell **Einstellungen › Neue Spielstände** auf **Ich klicke AKTUALISIEREN**: Der Button AKTUALISIEREN wird golden, wenn ein neuer Spielstand da ist.

Das Spiel schreibt nur beim Speichern in den Spielstand, also tauchen neue Erlegungen erst nach dem nächsten Speichern im Spiel auf.

## Updates

Wenn eine neue Version raus ist, sagt ein Fenster **Neue Version: X**:
- **JETZT AKTUALISIEREN** lädt sie herunter (etwa 160 MB), setzt sie ein und öffnet die Toybox wieder. Deine Notizen, Einstellungen und Spielstände bleiben.
- **SPÄTER** fragt beim nächsten Start wieder.

Unter Linux hat das Fenster stattdessen **HERUNTERLADEN**: Hol dir die neue Datei und entpack sie über die alte. Deine Notizen, Einstellungen und Spielstände bleiben.

Du willst nicht bis zum nächsten Start warten? **Einstellungen › Updates › NACH UPDATES SUCHEN** schaut sofort nach.

Nach dem Update kommt die Meldung *Auf X aktualisiert.* Ist etwas schiefgegangen, steht da warum, und du kannst die neue ZIP selbst von [Releases](https://github.com/mistersprinkles1/woth2-toybox/releases/latest) holen.

Drück **NEUIGKEITEN** in der oberen Leiste, um zu sehen, was sich geändert hat.

## Wo alles liegt

- Deine Notizen, Pins und Einstellungen bleiben auf deinem PC im eigenen Ordner der Toybox. Sie kommen nie in deinen Spielstand.
- Kopien von der Seite Spielstände landen in `%LOCALAPPDATA%\woth2-toybox\backups`.
- Willst du deine Notizen auch auf einem anderen PC oder Handy? Schalte den [Cloud-Speicher](Settings-de#cloud-speicher) ein.
