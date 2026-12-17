# Peak Rush für CC:Tweaked 1.89

Ein englischsprachiges Turmspiel für den 6 × 4 Advanced Monitor. Es nutzt die virtuelle Währung deines Minecraft-Bankservers. Die Grafiken, Animationen, Töne und der Ranglistenclient sind in `peakrush.lua` enthalten.

## Installation

1. Verbinde 24 Advanced-Monitor-Blöcke zu einer Fläche mit **6 Blöcken Breite und 4 Blöcken Höhe**. Der Spielcomputer sitzt direkt darunter. Die Monitorseite ist `top`.
2. Schließe **links das Wireless Modem** für Bank und Rangliste an. Schließe **rechts das Wired Modem** an. Verbinde es über Networking Cable mit je einem Wired Modem an Disk Drive und Speaker. Aktiviere die Gerätemodems per Rechtsklick.
3. Sichere vorhandene Startprogramme. Entpacke die ZIP-Datei. Kopiere die Dateien entsprechend der Tabelle in das jeweilige Hauptverzeichnis. Übernimm auf dem Ranglistencomputer bei Bedarf die bisherigen Einstellungen für `monitor` und `trustedComputers`. Behalte `leaderboard_data` und die Sicherungen.
4. Starte beide Computer erstmals **ohne eingelegte Diskette** mit `startup`. Die beiden Startprogramme deaktivieren den Disketten-Autostart dauerhaft. Für einen späteren Rückbau lässt sich die Einstellung mit `set shell.allow_disk_startup true` wieder einschalten.

| Computer | Dateien aus dem ZIP | Verwendung |
|---|---|---|
| Spielcomputer | `peakrush.lua` und `startup.lua` | Spiel, Bank und integrierte Rangliste |
| Vorhandener Ranglistencomputer | `Leaderboard/leaderboard.lua` und `Leaderboard/startup.lua` | Gesamtwertung und Einzelwertungen auf dem bisherigen Ranglistenmonitor |

Der Bankserver bleibt unverändert. Wie im Book-of-Ra-Projekt sind Bank-ID **6829**, ATM-Kennung `casino_1`, Protokoll `banking`, fünfstellige PIN und acht Sekunden Wartezeit eingestellt. Öffne Rednet am Spielcomputer ausschließlich links. Falls mehrere Laufwerke oder Speaker am rechten Kabelnetz hängen, trage in `cfg` oben in `peakrush.lua` die passenden Namen ein, etwa `drive="drive_0"` und `speaker="speaker_1"`. Bei fehlendem Speaker bleibt das Spiel bedienbar.

## Spielen

- Lege die Bankdiskette ein. Gib die fünfstellige PIN auf dem Monitor oder der Tastatur ein. **<** korrigiert die letzte Ziffer. **OK** bestätigt. Zum Abmelden die Diskette aus dem Laufwerk nehmen. Solange die freigeschaltete Karte steckt, kann jeder vor dem Monitor weiterspielen.
- **− / +** wählt den Gesamteinsatz. Die neun Standardlinien des Book-of-Ra-Projekts ergeben mit dessen Einsatzstufen hier 9, 18, 45, 90, 180, 450 und maximal 900 Spiel-Dollar. Der Einsatz bleibt gesperrt, solange der Topf offen ist.
- **Start** dreht die Walze nach der bestätigten Abbuchung einmal. Es zählt nur das eine sichtbare Symbol. Es gibt keine Gewinnlinien. **Info → Pay** zeigt die Beträge beim aktuellen Einsatz. **Symbols** erklärt die Symbole und ihre Häufigkeit. **Rules** zeigt die Regeln.
- **Auto** startet sofort fortlaufende bezahlte Drehungen. Auto sammelt weiter, auch wenn bereits Geld im Topf liegt. **Stop** beendet weitere bezahlte Drehungen. Eine bereits angeforderte Drehung und verdiente Freispiele laufen zu Ende. Auto stoppt bei zu wenig Guthaben, Bankproblemen oder Kartenentnahme. Das Lautsprechersymbol schaltet die Töne ein und aus.

| Symbol | Häufigkeit | Bezahlter Dreh | Im Freispiel bei 9 $ Einsatz |
|---|---:|---|---:|
| Ruby | 27 % | Roter Turm steigt | 4 $ |
| Coin | 27 % | Goldener Turm steigt | 8 $ |
| Clover | 27 % | Grüner Turm steigt | 12 $ |
| Star | 8 % | Alle drei Türme steigen | 30 $ |
| Storm | 11 % | Offener Topf und Türme fallen auf null | 0 $ |

Bei 9 $ Einsatz sind die fünf Stufen jedes Turms **8, 17, 27, 39 und 54 $** wert. Für den Cashpot zählt pro Turm nur die aktuell hell markierte Stufe. Bei höherem Einsatz steigen alle Beträge proportional. Ein Treffer, der einen Turm auf Stufe fünf bringt oder ihn dort erneut trifft, zahlt zusätzlich den doppelten Einsatz pro getroffenem Turm. Diese Direktgewinne werden automatisch gutgeschrieben. Ein Sturm kann bereits gebuchte Beträge nicht löschen.

**Collect** zahlt den offenen Topf aus und leert die Türme. **Start** setzt den Topf dem Sturmrisiko aus und kostet einen weiteren Einsatz. **Ladder** öffnet die Leiter ohne sofortiges Risiko. Die goldene Stufe zeigt den aktuellen Gewinn. Die Markierung springt mit hohen und tiefen Tönen zwischen Verdopplung und **$0**. Der Takt hat keinen Einfluss auf die Gewinnchance.

Erst **Risk** löst die Entscheidung aus. Bei jedem Versuch besteht eine Chance von 50 % auf Verdopplung und 50 % auf Verlust des offenen Topfs. Mit **Collect** lässt sich der erreichte Betrag nehmen. Nach fünf erfolgreichen Schritten zahlt das Spiel automatisch den 32-fachen Betrag aus.

**Drei volle Türme** sichern den Cashpot und die Direktgewinne des letzten Treffers. Es folgen **sieben automatische Freispiele** ohne Abbuchung und ohne Leiter. Ein Sturm zahlt dabei null und lässt den bisherigen Bonus stehen. Die grünen Felder zeigen die übrigen Freispiele. Am Ende geht die Summe automatisch auf das Bankkonto.

## Rangliste

**Leaderboard** auf der Startseite und **Info → Ranks** im Spiel öffnen das vorhandene Casino-Leaderboard. **Casino** zeigt die Gesamtwertung, **Peak Rush** nur dieses Spiel. **Prev / Next** blättern. Tippe den aktiven Reiter erneut an, um die Daten neu zu laden. Bei aktivem Filter muss die ID des Spielcomputers unter `trustedComputers` stehen. Optional lässt sich die separate ID des Ranglistencomputers als `cfg.leaderboard` eintragen.

Pro bezahltem Dreh zählt ein Ergebnis. Wer mit offenem Topf weiterspielt, schließt den vorigen Dreh bei der nächsten bestätigten Abbuchung ab. Der letzte Dreh erhält den ausgezahlten Topf oder Leitergewinn und gegebenenfalls den Bonus. Gebuchte Direktgewinne zählen für ihren jeweiligen Dreh. Der Nettogewinn ist die Summe der Auszahlungen abzüglich der Einsätze. Bei Kartenentnahme bleibt ein offener Topf auf diesem Spielcomputer der ursprünglichen Karte zugeordnet.

Die Programme verwenden `casino_leaderboard_v1` und `casino_leaderboard_query_v1` mit dem Modus `peakrush`. Unbestätigte Meldungen bleiben in `/leaderboard_outbox`. Wiederholungen mit derselben ID erkennt die Rangliste. Ein Stromausfall genau zwischen dem Journalabschluss und dem Speichern der Ranglistenmeldung kann einen Statistikeintrag kosten.

## Admin und Wiederanlauf

**Strg+T** öffnet die Passwortabfrage am Computer. Gib das vereinbarte Adminpasswort mit korrekter Großschreibung ein und bestätige mit **Enter**. **Tab** oder 30 Sekunden Wartezeit brechen die Abfrage ab. Ein kurzes **Strg+R** fragt vor einem Neustart nach dem Passwort, sofern das Tastaturereignis ankommt. Das Spiel wartet bei einem autorisierten Ausstieg auf die Bankantwort oder die Zeitüberschreitung.

[Strg+T lässt sich in Lua abfangen](https://tweaked.cc/event/terminate.html). [Langes Strg+R erzwingt dagegen einen Neustart](https://www.computercraft.info/wiki/Hardcoded_Events). Die jeweilige `startup.lua` lädt danach das geschützte Programm erneut. Am Spielcomputer muss die Karte erneut per PIN freigeschaltet werden. Physischer Zugriff auf die Blöcke und Dateien bleibt außerhalb des Passwortschutzes.

Die Bank erhält die PIN über das vorhandene unverschlüsselte Rednet-Protokoll. Verwende nur eine Spiel-PIN. Das lokale Journal `/.peakrush` enthält Disketten-ID und Spielstand. Die PIN wird weder dort noch in der Rangliste gespeichert. Das Spiel schreibt nichts auf die Diskette.

Bei einer ausgebliebenen Antwort wartet der Automat nach acht Sekunden gesperrt auf eine verspätete Antwort. Eine Abbuchung oder Gutschrift wird nie blind wiederholt. Falls die Antwort ausbleibt, prüfe als Betreiber die Verbindung und das Bankprotokoll. Beende das Spiel am Computer über die Admin-Abfrage.

1. Zeige den Vorgang mit `peakrush check 123` an. Ersetze 123 durch die angezeigte Disketten-ID. `wit` ist ein Einsatz, `dep` ist eine Auszahlung. Eine reine Kontostandsanfrage lässt sich nach dem Neustart wiederholen.
2. **Erst nach eindeutigem Abgleich mit der Bank** mit `peakrush check 123 booked` oder `peakrush check 123 declined` bestätigen. Dies ändert ausschließlich den lokalen Stand. Bei einer abgelehnten Abbuchung wird der vorige Topf wiederhergestellt. Eine abgelehnte Gutschrift bleibt offen. Bei unklarem Status keine Entscheidung raten.
3. Starte `startup` und melde dieselbe Diskette erneut an. Gesicherte Freispiele laufen automatisch weiter. Lösche den Journalordner nicht, solange Vorgänge offen sind.

## Spielidee und Teststand

Die [MERKUR-Spielbeschreibung](https://merkur.com/spiele/beitraege/alles-spitze.html) und die [Spielübersicht](https://merkur-spielewelt.de/spiele/alle-spiele/alles-spitze.html) beschreiben eine Walze mit einem sichtbaren Symbol, drei Sammeltürme und ein Negativsymbol. Peak Rush nutzt dieses Grundprinzip mit eigenen Pixelgrafiken, eigenem Aufbau, eigener Gewinntabelle und eigenem Freispielmodus. Die fünfstufige Leiter stammt aus dem vorhandenen Book-of-Ra-Projekt.

Das Spiel nutzt Textgröße 0,5 und 2 × 3 Grafikzeichen für 242 × 156 Bildpunkte bei 121 × 52 Zeichen. Der Speaker spielt neun Notenblock-Instrumente über [playNote](https://tweaked.cc/peripheral/speaker.html). Das Programm benötigt kein HTTP und keine neuere Audio-API.

Geprüft mit Cobalt und der Tabellenserialisierung aus CC:Tweaked 1.89.2 für Minecraft 1.12.2. Die Tests simulieren Monitor, Laufwerk, Speaker, Bank und Rednet. Sie prüfen 7.525 Stufenübergänge und gleichen die Ergebnisse von 121 bezahlten Drehungen mit der Rangliste ab. Die Vorschau entsteht aus den tatsächlich gesendeten Monitorzeichen. Ein Live-Test in Minecraft mit der echten Bank steht noch aus.

Im Quellprojekt baut `node src/build.cjs` die eigenständige Spieldatei. Für die Tests mit Java 17 oder neuer den Ordner `.check` anlegen und das Adminpasswort als lokale Umgebungsvariable `PEAKRUSH_TEST_PASSWORD` setzen. Ersetze den Platzhalter durch den Pfad zur lokalen Mod-Datei.

```text
java -cp "<Pfad zum CC-Tweaked-JAR>" tests/CobaltCheck.java tests/check.lua .check/frames.txt
java -cp "<Pfad zum CC-Tweaked-JAR>" tests/CobaltCheck.java tests/startup.lua
java -cp "<Pfad zum CC-Tweaked-JAR>" tests/CobaltCheck.java tests/recovery.lua
node tests/preview.cjs
```
