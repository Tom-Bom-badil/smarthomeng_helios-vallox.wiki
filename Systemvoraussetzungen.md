# SmartHomeNG

Um Daten lesen und schreiben zu können, und um Drittsysteme wie z.B. KNX anzubinden, wird ein fertig installiertes SmartHomeNG benötigt (z.B. auf einem Raspberry Pi oder einem vorhandenen NAS).

SmartHomeNG ist das sozusagen das Hauptsystem, das vom Helios/Vallox Plugin um eine spezifische Schnittstelle zur KWL erweitert wird.

SmartHomeNG ist ‚Open Source‘, wird von einer aktiven Entwicklergemeinde gepflegt und kostet hauptsächlich zwei Dinge: Zeit und Willen zum Lernen. [Hier](https://github.com/smarthomeNG/smarthome/wiki) sind Quellcode, Installationsanleitung und Dokumentation zu finden, [hier](https://knx-user-forum.de/forum/supportforen/smarthome-py) das Support-Forum der Entwicklergemeinde.

Tip: Es gibt auch ein Abbild („Image“) eines bereits fertig installierten Systems für den Raspberry Pi, das auf eine SD-Karte kopiert und mit einigen wenigen Änderungen betriebsbereit gemacht werden kann. Weitere Informationen dazu findest Du [hier](https://knx-user-forum.de/forum/supportforen/smarthome-py/979095-smarthomeng-image-file). Das Image enthält übrigens neben vielen nderen Dingen auch bereits die weiter unten genannte smartVISU.
 
# RS485-Schnittstelle

Weiterhin wird eine RS485-Schnittstelle benötigt. In den meisten Fällen wird dafür ein Seriell-zu-USB Adapter für RS485 verwendet. Ich selbst verwende z.B. einen 2014 auf Amazon erstandenen „Digitus DA-70157“, aber auch jeder andere RS485-Adapter sollte seinen Dienst tun.

Die Kommunikation über RS485 geschieht grundsätzlich über 2 Drähte; der Anschluß an den Klemmkasten ist z.B. [hier](http://www.tagol.de/blog/anschluss-raspberry-pi-kwl-helios-pro---rs485) beschrieben.

Mit einem fertig installierten und konfigurierten SmartHomeNG und der RS485-Schnittstelle können bereits Daten gelesen, geschrieben und an Drittsysteme wie z.B. KNX weitergegeben werden.

# smartVISU

Wer die Daten zusätzlich in einem beliebigen Browser anzeigen möchte, benötigt eine fertig installierte smartVISU.

Auch diese ist Open Source, kostenlos und wird von einer aktiven Entwicklergemeinde gepflegt. Für die smartVISU wurde ebenfalls eine Erweiterung („Widget“) geschrieben, das die Darstellung der KWL-Daten aus smarthome.py im Browser übernimmt.

Ähnlich wie bei SmartHomeNG ist das Projekt hier auf [hier](https://github.com/Martin-Gleiss/smartvisu/wiki) zu finden, der Support erfolgt ebenfalls im [KNX User Forum](https://knx-user-forum.de/forum/supportforen/smartvisu). 