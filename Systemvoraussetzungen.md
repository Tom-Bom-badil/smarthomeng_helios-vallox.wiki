# SmartHomeNG

Dies ist das sozusagen das "Hauptsystem", das vom Helios/Vallox Plugin um eine spezifische Schnittstelle zur KWL erweitert wird.

Um Daten lesen und schreiben zu können, und um Drittsysteme wie z.B. KNX anzubinden, wird ein fertig installiertes und konfiguriertes SmartHomeNG benötigt (z.B. auf einem Raspberry Pi, einem bereits vorhandenen NAS oder einem Intel NUC - [Details siehe Doku von SmartHomeNG](https://github.com/smarthomeNG/smarthome/wiki/Installation)).

SmartHomeNG ist Open Source Software, wird von einer aktiven Entwicklergemeinde gepflegt und kostet hauptsächlich zwei Dinge: Zeit und Willen zum Lernen. [Hier](https://github.com/smarthomeNG/smarthome/wiki) sind Quellcode, Anleitung und Dokumentation zu finden, [hier](https://knx-user-forum.de/forum/supportforen/smarthome-py) das Supportforum der Entwicklergemeinde.

> Tip: Es gibt auch ein Abbild („Image“) eines bereits fertig installierten Systems für den Raspberry Pi, das auf eine SD-Karte kopiert und mit einigen wenigen Änderungen sehr schnell betriebsbereit gemacht werden kann.<br/><br/>Weitere Informationen dazu findest Du [hier](https://knx-user-forum.de/forum/supportforen/smarthome-py/979095-smarthomeng-image-file). Das Image enthält übrigens neben vielen anderen Dingen auch bereits die weiter unten genannte smartVISU.
 
# RS485-Schnittstelle

Um den Bus "anzapfen" zu können, wird eine RS485-Schnittstelle benötigt. In den meisten Fällen nimmt man dafür einen Seriell-zu-USB Adapter (ich selbst habe z.B. einen 2014 auf Amazon erstandenen [„Digitus DA-70157“](https://www.amazon.de/Digitus-DA-70157-Seriell-Adapter-USB/dp/B007VZY4CW/ref=sr_1_1?ie=UTF8&qid=1489219049&sr=8-1&keywords=Digitus+DA+70157), aber auch jeder andere RS485-Adapter sollte seinen Dienst tun).

Die Kommunikation über RS485 geschieht grundsätzlich über 2 Drähte; der Anschluß an den Klemmkasten ist z.B. [hier](http://www.tagol.de/blog/anschluss-raspberry-pi-kwl-helios-pro---rs485) beschrieben.

Mit einem installierten und konfigurierten SmartHomeNG und der RS485-Schnittstelle können bereits Daten gelesen, geschrieben und an Drittsysteme wie z.B. KNX weitergegeben werden.

> **Nachtrag - RS485 über LAN:** Mittlerweile wurde auch der erste [RS485-LAN-Adapter](https://www.amazon.de/USR-TCP232-310-serielle-RS485-zu-Ethernet-TCP-IP-Server-Built/dp/B01B7HG9XG/ref=pd_sbs_23_2?_encoding=UTF8&psc=1&refRID=ZTYP37V47N1704921MFD) getestet. Hierfür muß mittels des Befehls "socat" eine virtuelle Schnittstelle für smartHomeNG erstellt werden. Weitere Details dazu und die notwendigen Parameter für socat sind [hier](https://knx-user-forum.de/forum/supportforen/smarthome-py/40092-erweiterung-helios-vallox-plugin?p=1052802#post1052802) zu finden.<br/><br/>
> Ich persönlich finde diese Variante sehr praktisch - man benötigt keinen USB-Adapter mehr, der Rechner muss nicht mehr direkt an der KWL verbaut sein (evtl. wird sogar ein 'extra' Pi für die KWL eingespart), und man bekommt seine Daten überallhin per Netzwerk geliefert.

# smartVISU

Wer die Daten zusätzlich in einem beliebigen Browser anzeigen und die KWL im Browser bedienen möchte, benötigt die smartVISU. Für die smartVISU wurde eine KWL-spezifische Erweiterung („Widget“) geschrieben, die die Darstellung der Daten übernimmt.

In den meisten Fällen wird die Visu auf dem gleichen System wie SmartHomeNG installiert.

Auch die smartVISU ist Open Source, kostenlos und wird von einer aktiven Entwicklergemeinde gepflegt (überwiegend den gleichen Leuten wie bei SmartHomeNG). Das Projekt ist [hier](https://github.com/Martin-Gleiss/smartvisu/wiki) zu finden, der Support erfolgt wie bei SmartHomeNG im [KNX User Forum](https://knx-user-forum.de/forum/supportforen/smartvisu).