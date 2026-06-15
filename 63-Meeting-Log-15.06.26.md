## Schummelfunktion

Einführung einer Funktion zum Melden von schummelnden Spielern.
* Wird ein schummelnder Spieler korrekt gemeldet:
    * Der gemeldete Spieler erhält in seiner nächsten Verstärkungsphase 0 Truppen.
    * Der meldende Spieler erhält als Belohnung +3 Truppen in seiner nächsten Verstärkungsphase.
* Wird ein Spieler fälschlicherweise gemeldet:
    * Der meldende Spieler erhält in seiner nächsten Verstärkungsphase −3 Truppen.


## Kartendeck

Die Größe des Kartendecks soll abhängig von der Anzahl der Spieler angepasst werden.


## Bugs im Main-Branch

UI

* Der Info-Screen von Martin bleibt dauerhaft eingeblendet. Dieser soll nach spätestens 3–4 Sekunden automatisch verschwinden.
* Der Bildschirm ist fehlerhaft formatiert, wenn das Tastaturfeld zur Namenseingabe geöffnet wird.

Reconnect

* Fehler beim erneuten Verbinden über den „Reconnect“-Button.
* Befindet sich ein Spieler im Reconnect-Screen, soll automatisch ein Reconnect-Versuch durchgeführt werden.

Gameplay

* Verlässt ein Spieler die Lobby, kann der nächste Spieler teilweise keine Verstärkungen durchführen.

Lobby

* Fehler bei der Lobby-Namensvergabe (z. B. Emojis oder Sonderzeichen).
* Es sollen ausschließlich maximal 8 lateinische Zeichen erlaubt sein.


## Bugs im Branch von Martin

* Branch wirkt insgesamt noch zu wenig ausgereift.
* Robin unterstützt bei der Nachbearbeitung und Fehlerbehebung.
* Problem beim Auto-Angriff:
    * Der Ergebnis-Screen bleibt geöffnet, bis er manuell geschlossen wird.
    * Verhalten soll an den Main-Branch angepasst werden, wo der Screen automatisch verschwindet.


## Benötigte Assets und Animationen

* Animation für Verstärkungen
* Animation für Truppenverschiebungen
* Animation für das Ziehen einer Karte


## Präsentation am Donnerstag

Hervorzuhebende Features:

* Vollautomatischer Phasenwechsel
* Charakterauswahl
* Auto-Angriff
* Vollständig integrierte Spielphasen mit automatischem Phasenwechsel
* Eigenentwickeltes Netzwerk-Framework

**Ablauf**
Zuerst kurze Powerpoint (Gabumon, das Spiel, KPI, Key-Features).  
Danach gleoch Handy zu Manuel und Marcos Laptop an den Beamer für Gameplay.