# Changelog

## [0.2.2] - 2026-12-06

Sicherheits- und Wartungsupdate, an der App selbst ändert sich nichts.

- Server: nginx von 1.27 (ausgelaufener Zweig, keine Sicherheitsupdates mehr) auf 1.30 (stable) aktualisiert; Build-Image `node:22-alpine` auf den aktuellen Stand gebracht. Beide weiterhin per Digest gepinnt.
- Abhängigkeiten im Rahmen der bestehenden Versionen aktualisiert (u. a. Vite 8.4.1, Vitest 4.1.12, React 19.3.1, lucide-react 1.87). Damit sind die von `npm audit` gemeldeten Lücken in Vite, cross-spawn, fast-uri, terser und serialize-javascript behoben. Alle betrafen nur Entwicklung und Build, nicht die ausgelieferte App.
- Bekannt und offen: `npm audit` meldet weiterhin glob/minimatch über `vite-plugin-pwa → workbox-build` (workbox-build 7.4.1 setzt glob 11 voraus). Das betrifft nur den Build mit festen, eigenen Mustern; `npm audit fix --force` würde vite-plugin-pwa herabstufen und wird deshalb nicht verwendet.

## [0.2.1] - 2026-10-31

- „Fertig“ bzw. „Weiter zu …“ ist ausgegraut („Erst Karten oder Zahl wählen“), bis eine Karte, eine Zahl oder „Verzockt“ eingegeben ist. So entsteht kein versehentlicher Eintrag mit 0 Punkten. Die Karte 0 und eine eingetippte 0 zählen als Eingabe.
- Mehr freier Platz über den Knöpfen unten, damit ein knapp danebengehender Tipp nicht auf den Bonuskarten landet. Auch zwischen „Runde speichern“ und „Später weiter“ ist jetzt mehr Abstand. Unter den Knöpfen ist ebenfalls mehr Platz, damit man im Vollbild nicht auf die Taskleiste tippt. Auf dem Spielstand hat der große lila Knopf mehr Abstand zu den Spielern und zu „Letzte Runde zurück“.
- Auf dem Spielstand steht „Diese Runde: 💥 verzockt“ jetzt in Rot statt in Grün (Grün bleibt für eingetragene Punkte).
- Der Rechenweg (z. B. „21 ×2 = 42 + 10 = 52“) steht jetzt oben unter dem Namen und ist auch auf kleinen Bildschirmen ohne Scrollen sichtbar.
- Neues Spiel: Auch die beiden vorgegebenen Spieler lassen sich entfernen; bei einem schon eingetragenen Namen fragt die App vorher nach. „Spiel starten“ bleibt ausgegraut, bis wieder mindestens 2 Spieler mit Namen dabei sind.
- Tier und Farbe werden jetzt in einem Auswahlfenster gewählt statt durchgeklickt. Unter jedem Tier steht sein Name; Tiere, die schon jemand hat, sind ausgegraut und zeigen sichtbar, bei wem sie sind („bei Anna“). Das Fenster ist mit Tastatur und Screenreader bedienbar (Namen für jedes Tier und jede Farbe, Escape schließt, der Fokus kehrt zum Knopf zurück).

## [0.2.0] - 2026-10-03

- Ergebnisse schon während der Runde eintragen: Auf dem Spielstand einfach auf den Namen tippen, sobald jemand fertig ist (Stopp, Freeze oder verzockt). Die Punkte stehen dort als „Diese Runde: +45 ✓“, die Summe zählt erst nach dem Speichern der Runde.
- Der Rundenknopf führt nur noch durch die Spieler, die fehlen („Rest eintragen (2 von 4 fertig)“), und schließt die Runde ab.
- Eine offene Runde bleibt gespeichert (auch nach Neuladen) und lässt sich in der Übersicht später fortsetzen oder verwerfen. „Doch noch im Spiel“ nimmt einen versehentlichen Eintrag zurück.
- Rückgängig öffnet die letzte Runde wieder, statt sie zu löschen — die eingetragenen Punkte bleiben erhalten.

## [0.1.0] - 2026-10-02

Erste Version.

- Punktezähler für Flip 7 mit echten Karten: Spieler mit Tier und Farbe, Ziel wählbar (Standard 200).
- Runde eintragen per Kartenwahl (Zahlen 0–12, Bonuskarten, ×2) mit Live-Rechnung, Flip-7-Bonus und „Verzockt“ – oder die Punkte direkt eintippen.
- Geber-Anzeige, Fortschritt bis zum Ziel, Runden korrigieren und letzte Runde rückgängig machen.
- Spielende mit Siegerehrung, Gleichstand an der Spitze führt zu einer weiteren Runde.
- Verlauf und Statistik beendeter Spiele, Spielregeln im Menü.
- Hell/Dunkel, große Schrift, Bildschirm wachhalten, installierbare PWA (offline).
