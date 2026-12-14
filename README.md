# Logik-Labor – Boolesche Algebra

Lernaktivität zur Booleschen Algebra für die HTL (1. Jahrgang), erstellt für die LV „Didaktik und Methodik der Informatik“ (PHDL).

**Online:** https://christophschwa.github.io/lernaktivitaet/

## Aufbau

| Level | Thema | bearbeitete Fehlvorstellungen (Nr. laut Liste) |
|---|---|---|
| 1 | Lampe an – Lampe aus: 0 und 1 als Wahrheitswerte, NICHT | 7, 8, 20 |
| 2 | UND – beide müssen: Reihenschaltung, Alltagssprache | 2, 19 |
| 3 | ODER und Exklusiv-ODER, Schreibweise + und · | 1, 9, 17, 19 |
| 4 | Schaltnetze: Gatter verbinden, Ausgang berechnen | 15, 20 |
| 5 | Wahrheitstabellen: 2ⁿ Zeilen, systematisch ausfüllen | 16 |
| 6 | Klammern und Rangfolge | 14, 15 |
| 7 | Fehlerjagd: Idempotenz, De Morgan, Absorption, Distributivgesetz | 10, 11, 12, 13 |
| Zusatzlevel | Wenn … dann: Implikation und Äquivalenz (freiwillig) | 3, 4, 5, 6 |
| Abschlusstest | 10 zufällig zusammengestellte Aufgaben aus allen Levels, bestanden bei höchstens 2 Fehlern | – |

Didaktisches Prinzip: Vorhersagen – Testen – Erklären (Labor mit Schaltern und Lampe), Wahrheitstabelle als Prüfwerkzeug, Fehlerbeispiele, Feedback je falscher Antwort mit Hinweis auf die Denkfalle.

Gamification: XP, Lernstufen (1 – Einstieg bis 5 – Sicher beherrscht), Sterne je Level, Übersicht der abgeschlossenen Themen, freischaltbare Level, Abschlusscode nach bestandenem Abschlusstest.

## Technik

Eine einzige Datei `index.html`, ohne externe Abhängigkeiten. Der Fortschritt wird im Browser gespeichert (`localStorage`).
