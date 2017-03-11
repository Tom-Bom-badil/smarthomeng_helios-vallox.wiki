# Wozu dieses Projekt? (Seite noch im Aufbau)

Ziel ist das Lesen, Schreiben und Visualisieren von Daten von Wohnraumlüftungen (KWL's) der Firmen Helios und Vallox im Browser sowie die Einstellung und Schaltung von deren Parametern.

Im Gegensatz zu den neueren Modellen gibt es für die hier unterstützten Geräte keine App und kein Web-Interface; dafür sind sie nie gebaut worden. Sie sind sozusagen ziemlich 'un-smart'.

Welcher Browser zur Visualisierung der KWL verwendet wird, ist dabei egal; so kann z.B. auch ein iPad oder Android-Handy die KWL über WLAN steuern.

Weiterhin wird die Anbindung dieser Anlagen an Bussysteme wie z.B. KNX ermöglicht, ohne dass dafür die mehrere hundert Euro teuren, anlagenspezifischen KNX-Module erforderlich wären:

<p align="center"><img src="https://cloud.githubusercontent.com/assets/20954551/22860947/aafef214-f10c-11e6-833a-57e4836718fe.png"></p>

Das folgende Bild zeigt einige der Statusanzeigen, die die Software im Einsatz zusätzlich liefert:

<p align="center"><img src="https://cloud.githubusercontent.com/assets/20954551/22860976/6984aa08-f10d-11e6-887f-9e6898c1b31f.png"></p>

Die roten Icons werden natürlich nur angezeigt, wenn auch tatsächlich eine Warnung vorliegt, z.B. Filterwechsel, Abschaltung des Lüftermotors zum Frostschutz oder Anlagenfehler.

Ebenfalls ist eine Aufzeichnung und Darstellung der Betriebsdaten möglich:

![scrfeenshot3](https://cloud.githubusercontent.com/assets/20954551/21944689/d25506ba-d9d7-11e6-8cc4-66316f7ea409.png)

Auch eine neue "Wochenschaltuhr" wurde integriert, da das Original auf dem Bedienteil einfach nur 'grausam' und umständlich zu bedienen ist:

![screenshot4](https://cloud.githubusercontent.com/assets/20954551/21944947/f85f9c2a-d9d8-11e6-80a9-56ad65142278.png)

... und vieles mehr, wie Effizienz- und DIN-Berechnungen, Stromverbräuche, Vergleich der aktuellen Luftaustauschrate mit den DIN-Anforderungen usw.

Plugin und Widget sind keine kommerziellen Produkte, sondern ein Hobbyprojekt - Benutzung somit immer auf eigene Gefahr, es wird keine Gewährleistung übernommen!

# Wie funktioniert das?

Das Projekt besteht aus 2 Teilen:

* einer Erweiterung [SmartHomeNG](https://github.com/smarthomeNG/smarthome/wiki) zum Lesen und Schreiben von Daten („Plugin“),
* einer Erweiterung für die [smartVISU](https://github.com/Martin-Gleiss/smartvisu/wiki) zum Anzeigen der Daten („Widget“).

Die KWL ist mit ihrer vom Hersteller gelieferten Fernbedienung über ein RS485-Kabel verbunden und wird darüber gesteuert. Dieses standardisierte, serielle 2-Draht-Bussystem wird „angezapft“.

Das Plugin simuliert eine zusätzliche Fernbedienung und kann mittels vordefinierter Befehle KWL-Daten anfordern und senden. Die Daten werden in SmartHomeNG in sogenannten „Items“ (vergleichbar mit Variablen) gespeichert und können jederzeit abgerufen, modifiziert, ausgewertet und für Berechnungen und Speicherung in Datenbanken verwendet werden.

Über eine standardisierte Schnittstelle übergibt SmartHomeNG Daten an die smartVISU zur Anzeige.

Diese wird um ein zusätzliches "Widget" (vordefinierter Code und Layout) erweitert. Somit lässt sich mit einer einzigen HTML-Zeile die komplette KWL-Visualisierung an beliebiger Stelle in Deine Visu integrieren.

Zusätzlich zur Auslieferung der HTML-Seiten an den Browser stellt die smartVISU eine Echtzeit-Verbindung zum Endgerät her, so dass die angezeigten Werte auch ohne Refresh („F5“) im Browser jederzeit aktuell sind.

<Bild>

# Unterstützte KWL-Typen

Die folgenden Anlagen wurden erfolgreich getestet:

* Helios EC x00 Pro („altes“ Modell vor 2014; z.B. EC300Pro)
* Vallox xx SE (getestet: 90SE, 910SE, ValloPlus 510SE)

Erkennbar sind die unterstützten Geräte meist an der Fernbedienung; diese sieht wie [hier abgebildet](https://shop.strato.de/WebRoot/Store11/Shops/219750/47C5/A3C6/79BF/8402/7A17/C0A8/28B9/AED0/KWL300Fernbedienung.jpg) aus.

Die Helios Eco-Modelle (bzw. Vallox SC-Modelle) können leider nicht unterstützt werden, da diesen die notwendige Steuerelektronik, Sensorik und der RS485-Bus fehlen (erkennbar am 4-Stufen-Schalter, der die Lüftungsstufe über verschiedene Widerstandswerte regelt). Hier gibt es aber einige Bastelprojekte im Internet, um diese Geräte zumindest rudimentär über zusätzliche Elektronik am 0-10V-Eingang schalten zu können.

Ebenfalls nicht unterstützt werden die W-Modelle von Helios ab 2014, da diese zwar weiterhin RS485 haben, aber ein völlig anderes Protokoll verwenden (sie „sprechen“ sozusagen eine andere Sprache). Es gibt immer wieder Bestrebungen, für diese ein extra Plugin auf Basis des hier vorliegenden Materials zu programmieren - bis jetzt ist aber leider noch keines der Projekte fertig geworden.

# Kann ich das Plugin/Widget erweitern?

Sofern Du bereits ein System für Dein 'Smarthome' einsetzt, kannst Du die Daten der KWL natürlich auch von smartHomeNG an Dein bestehendes System liefern lassen (z.B. KNX) und mit dem bereits vorhandenen System visualisieren.

smartHomeNG ist in der Programmiersprache Python geschrieben. Die smartVISU verwendet HTML, php (erweitert durch die Template-Engine TWIG) und jQuery.

Auch Erweiterungen und Anpassungen sind natürlich jederzeit möglich - Kenntnis der genannten Programmiersprachen vorausgesetzt. In diesem Fall würde ich mich über eine Rückmeldung freuen - vielleicht sind die Änderungen ja auch für andere Nutzer interessant ...