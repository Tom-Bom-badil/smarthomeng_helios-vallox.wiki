# Installation von sHNG, RS485, smartVISU

Bitte hab Verständnis dafür, dass hier nicht weiter auf Installation, Konfiguration und Inbetriebnahme des Grundsystems eingegangen wird. Diese Doku setzt voraus, dass SmartHomeNG, RS485-Schnittstelle und smartVISU fertig installiert und konfiguriert sind und bereits „laufen“. Individuellen Support gibt die Community in den jeweiligen Foren.

# Download von Plugin und Widget für Helios

Beide befinden sich in einer .zip-Datei. Der letzte „öffentliche“ Stand ist immer [hier](www.kramkiste.net/helios.zip) zu finden.

# Installation und Inbetriebnahme des Plugins (SmartHomeNG)

## Hinweise
* Ich empfehle dringend die Einrichtung von Samba auf dem System, wo SmartHomeNG läuft (Bestandteil der Komplettanleitung und des fertigen Images, siehe [hier](https://github.com/smarthomeNG/smarthome/wiki/Komplettanleitung#samba-einrichten)). Dann kann mit dem Windows Explorer direkt auf den Pi oder das NAS zugegriffen werden, bei mir z.B. über die Eingabe des Rasberry-Pi Rechnernamens \\kwlpi, oder über Durchklicken von der Netzwerkumgebung aus.
* Weiterhin wird ein Programm benötigt , umd vom PC eine Kommandozeile auf dem System öffnen zu können, auf dem SmartHomeNG installiert ist. Putty ist hier der Quasi-Standard.
* Und last but not least – auch ein guter Editor sollte auf dem PC installiert sein, da das Standardprogramm „Notepad“ Unix-Dateien nicht vernünftig bearbeiten kann. Hier empfiehlt sich Notepad++ (zur Benutzung: Datei anklick, rechte Maustaste, Öffnen mit ...).

# Vorbereitende Arbeiten

(Nur für Update einer bestehenden Installation: Es wird empfohlen, das Verzeichnis /usr/local/smarthome/plugins/helios vor der Installation manuell zu leeren, da sich hier auch ein Cache-Verzeichnis des vorhandenen Plugins befindet.)

Vor der Installation sollte das Betriebssystem und seine Komponenten per Kommandozeile auf den letzten Stand gebracht werden (Achtung - dies kann manchmal eine ziemliche Weile dauern):
sudo apt-get update
sudo apt-get upgrade
Nun muss noch die Unterstützung für serielle Schnittstellen installiert werden:
sudo apt-get install python-serial
5.3 Installation
Das Unterverzeichnis „smarthome“ in der heruntergeladenen helios.zip enthält bereits die notwendige Ordnerstruktur. Im Normalfall müssen diese Dateien unter /usr/local/smarthome kopiert werden (oder halt dort, wo SmartHomeNG alternativ installiert wurde).
Abschließend sind noch einige Einträge in drei Konfigurationsdateien vorzunehmen.
5.4 /usr/local/smarthome/etc/plugin.conf
[helios]
    class_name = helios
    class_path = plugins.helios
    tty = /dev/ttyUSB0               # put your serial port here (usually /dev/ttyUSB0 or /dev/ttyAMA0)
    cycle = 60                               # update interval in seconds; ex-default: 300

Bitte den Eintrag tty= auf die tatsächlich verwendete serielle Schnittstelle anpassen. Die serielle Schnittstelle kann vom Betriebssystem in den meisten Fällen über /devttyUSB0 oder /dev/ttyAMA0 angesprochen werden. Befinden sich mehrere serielle Schnittstellen im System, kann der Port auch ein anderer sein.

5.5 /usr/local/smarthome/etc/logic.conf
[fanspeed_uzsu_logic]
    filename = helios_logics.py
    watch_item = ventilation.fanspeed.fanspeed_uzsu
[booster_logic]
    filename = helios_logics.py	
    watch_item = ventilation.booster_mode.logics.switch

5.6 /usr/local/smarthome/items/helios.conf

Um korrekte Werte anzeigen zu können, benötigt das Plugin einige Angaben zu Deinem Haus und Deiner Anlage. Hierzu die Datei öffnen und folgende Werte bearbeiten:

[[my_houses_volume]] 	Welches Volumen durchströmt die Luft der KWL in Deinem Haus? (Hauspläne)
[[aNE]]			Welche Fläche durchströmt die Luft der KWL in Deinem Haus? (Hauspläne)
[[preheating_power]]	Stromverbrauch des Vor-/Nachheizregisters ( Handbuch)
[[max_airflow]]		Wie hoch ist der maximale Volumenstrom Deiner KWL? ( Handbuch)
[[fanspeed_levels]]	Wieviele Stufen hat die KWL (meist von 1…8, also 8) ( Handbuch)
[[airflow_per_mode]]	fanspeed_levels + 1 (also 9) Werte für den jeweiligen Volumenstrom  ( Handbuch)
[[consumption_per_mode]]	fanspeed_levels + 1 (also 9) Werte für den jeweiligen Stromverbrauch ( Handbuch)

Hinweis: Die letzten beiden Werte und die daraus resultierenden Ergebnisse von einigen Berechnungen können immer nur Schätzungen sein. Sie werden u.a. auch vom Druckverlust der Anlage („Ventilatorkurve“, siehe Handbuch und frag Google), dem Zustand der Filter (z.B. Verschmutzung) und der Verwendung von Staub-/Hütchenfiltern auf den Abluftventilen beeinflußt.

5.7 Neustart und Ablesen erster Werte
Wenn SmartHome NG als Dienst läuft, diesen bitte in der Kommandozeile mit
service smarthome stop
service smarthome start
neu starten. Wer sich nicht sicher ist - ein ‚reboot‘ startet das komplette System neu.
Ist das Backend-Plugin installiert (was in der Regel der Fall ist), erscheinen in diesem nach dem Neustart die sogenannten „Items“ in einer Baustruktur. Wenn alles auf Anhieb geklappt hat, kann man dort z.B. unter „ventilation > RS485 > _fanspeed“ die aktuelle Lüfterstufe der KWL ablesen.
5.8 Troubleshooting
Die meisten Supportfälle im Forum hatten bisher drei Ursachen:
Problem: Keine Daten
Lösung: Bitte nochmal die Anschlusskabel prüfen und ggf. mal „A“ und „B“ bzw. „+“ und „-“ vertauschen (sollte eigentlich keine Rolle spielen; tut es aber manchmal trotzdem). Wenn es das war, erscheinen nach spätestens 60s ohne Neustart die Werte im Backend.
Problem: Immer noch keine Daten, trotz 100% korrekter Verkabelung
Lösung: Es wurde vergessen, die Datei plugin.conf zu bearbeiten, oder der Port ist dort falsch angegeben. Ob auf dem Port etwas ankommt, ermittelt man z.B. mit cat /dev/ttyUSB0 (oder wie auch immer Dein Port heisst; Befehl ggf. mehrfach ausführen, es sollte Datenmüll auf dem Bildschirm erscheinen, da Binärdaten ausgegeben werden).
Achtung: Änderungen an der plugin.conf erfordern einen Neustart von SmartHomeNG.
Problem: Immer noch keine oder fehlerhafte Daten
Lösung: Auf einigen Systemen machen die Standardeinstellungen des USB-Ports Probleme. Dies kommt kurioserweise nur auf einigen wenigen Systemen vor und hängt vermutlich mit dem verwendeten Seriell-USB-Konverter zusammen.
Hilfestellung bietet die kurze 4-Punkte-Checkliste hier: https://knx-user-forum.de/forum/supportforen/smarthome-py/40092-erweiterung-helios-vallox-plugin?p=650305#post650305. 
Ansonsten bitte mal diesen (https://knx-user-forum.de/forum/supportforen/smarthome-py/37489-helios-kwl-200-pro-per-usb-rs485-adapter-steuern?p=609365#post609365) und diesen (http://www.netzmafia.de/skripten/hardware/RasPi/RasPi_Serial.html) Beitrag durcharbeiten, dort werden weitere Hinweise gegeben, wie man die USB-Schnittstelle mit dem Adapter zum Laufen bekommt.
6. Installation und Inbetriebnahme des Widgets (smartVISU)
6.1 Vorbereitende Arbeiten
Grundsätzlich empfiehlt es sich, vor Installation des Helios-Widgets die UZSU (Universelle Zeitschaltuhr) betriebsfertig zu haben. Weitere Informationen dazu sind hier zu finden: https://github.com/mworion/uzsu_widget.
6.2 Installation
Das Unterverzeichnis „smartVISU“ in der heruntergeladenen helios.zip enthält bereits die notwendige Ordnerstruktur (Achtung - Unix unterscheidet Groß-Kleinschreibung!). Im Normalfall müssen diese Dateien unter /var/www/smartVISU kopiert werden (oder halt dort, wo die smartVISU alternativ installiert wurde; meist liegt sie im www-root des installierten Webservers).
Weitere Anpassungen sind nicht erforderlich
6.3 Einbindung des Widgets in Deine Webseite
Die Webseiten liegen üblicherweise unter /var/www/smartVISU/pages/<name>. Durch Aufruf der Visu und Auswahl des Settings-Icons im Menü oben lassen sich diese umschalten.
Um  das widget in einer beliebigen HTML-Seite einzubinden, bitte folgende Zeilen an der gewünschten Stelle in den HTML-Code setzen:
{% import "widget_uzsu.html" as uzsu %}
{% import "helios.html" as helios %}
{{ helios.show_widget('EC300Pro', true, 'Kontrollierte Wohnraumlüftung') }}
Die ersten beiden Zeilen binden die Widgets für UZSU und Helios/Vallox zur Benutzung in den HTML-Code ein. Der eigentliche Aufruf erfolgt in der dritten Zeile. Folgende Parameter können beim Aufruf angegeben werden:
{{ helios.show_widget(id, use_uzsu, title) }}

id		Eine in dieser HTML-Datei *eindeutige* Bezeichnung für dieses „Objekt“
		(keine Leerzeichen verwenden!).
use_uzsu	True / False (UZSU benutzen oder nicht?
title		(Optionaler) Titel für das Fenster.
6.4 Interne Schalter
In der Datei /var/www/smartVISU/widgets/helios.html können im Kopf noch folgende Einstellungen vorgenommen werden:
{% set debug_mode = false %}	True = Anzeige von Zusatzinformationen (für Entwickler gedacht).
{% set documentation_mode = false %}	True = Anzeige aller Icons (für Entwickler gedacht).
Diese Einstellungen sind eigentlich nur für die Entwickler interessant, um schnell Zugriff auf bestimmte Informationen zu haben und diese Dokumentation erstellen zu können. Bitte ändere diese Punkte nur, wenn Du weißt, was Du tust - sie verändern / verfälschen die Anzeige des Widgets.
Da aber schon häufiger Fragen zu diesen Einträgen kamen, habe ich dies in die Doku mit aufgenommen.
