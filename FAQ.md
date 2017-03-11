# Regelmäßig gestellte Fragen

## Fernbedienung bleibt aus

Effekt: Wird die KWL über smartHomeNG aus- und dann wieder eingeschaltet, so kehrt sie zwar zur zuletzt eigestellten Stufe zurück, aber die Fernbedienung bleibt dunkel. Sobald die Fernbedienung nachträglich von Hand eingeschaltet wird, wird die KWL unabhängig von der aktuellen Stufe ebenfalls auf den "Einschaltzustand" (=niedrigste erlaubte Stufe) zurückgestellt.

Dies ist der einzige Wermutstropfen im smartHomeNG-Plugin. Die Steuerung der KWL wurde vom Hersteller so konzipiert, dass die Bedienung ausschließlich über die Fernbedienung erfolgt. Andere Bedienungsmöglichkeiten 'kennt' die Anlage nicht, und nimmt somit auch darauf keine Rücksicht. Weiterhin ist in die Firmware der Fernbedienung fest einprogrammiert, dass die KWL nach dem Einschalten erst einmal auf unterster Stufe läuft.

Somit geht die Fernbedienung beim Einschalten immer davon aus, dass die Anlage noch nicht läuft, und sendet einen zusätzlichen 'Einschalten'-Befehl, gefolgt vom 'Niedrigste Stufe'-Befehl.

Eine Möglichkeit, dieses Verhalten zu umgehen, wurde bis dato nicht gefunden. Vermutlich gibt es aber eine - denn es sind auch mehrere Original-Fernbedienungen am Bus möglich, die sicherlich nicht alle von Hand einzeln eingeschaltet werden müssen. Sollte jemand über 2 FB's verfügen - bitte melden, ich wäre sehr an einem Log des RS485 interessiert!

## Volumenströme

(Verschmutzte Filter)

## Differenzen in Effizienz und Wärmebilanz

> **Ganz wichtig in diesem Zusammenhang:** Man sollte auf keinen Fall thermische Energie mit elektrischer Energie gleichsetzen. 300 W Verlustwärme entsprechen nicht einem elektrischen 300W Heizkörper, mit dem ich draußen die freie Natur heize. Im Allgemeinen wird von einem Faktor 4:1 ... 3:1 zwischen thermischer und elektrischer Energie ausgegangen.<br/><br/>
> Dazu gibt es viele Artikel, einfach mal Googlen, z.B. [diesen hier](http://blog.paradigma.de/kilowattstunde-ist-nicht-gleich-kilowattstunde/), in dem errechnet wird, dass 1½ Tafeln Schokolade ~1kWh entsprechen (wie viele Tafeln Schokolade müsstest Du also kaufen, um nicht mehr heizen zu müssen? ;-) )? Oder viele andere wie [diesen hier](http://www.biosensor-physik.de/energie/kilowattstunde.htm).<br/><br/>
> Ansonsten einfach mal die eigene letzte Strom- mit der letzten Heizkostenabrechnung vergleichen - auch dort sieht man den Unterschied von kWh zu kWh ...

Gewonnene Energie + Verlorene Energie = zugeführte Energie<br/>(oder in anderen, vereinfachenden Worten: Zuluft + Fortluft = Abluft).<br/> Gewonnene Energie geteilt durch zugeführte Energie = Wirkungsgrad.

Soweit die Theorie.

Die Praxis hat gezeigt, dass in den vom Plugin berechneten Zahlen durchaus Differenzen auftreten können. Es wird dabei nicht die geltende Physik außer Kraft gesetzt, sondern dem Prinzip '$hit in, $hit out' gefolgt (Toleranzen und Messungenauigkeiten). Die Ursachen dafür sind vielfältiger Natur, z.B.:

* Toleranzen der Sensoren von jeweils ± 1°C,
* Verfälschung durch Raumwärme um das Gerät herum,
* falsche Annahme von Volumenströmen (Filter! (siehe dort)),
* langsames Aufheizen/Abkühlen von einzelnen Anlagenteilen (besonders bei Frost),
* nicht 100% schließende Bypassklappe,
* nicht 100% dichte Anlage (z.B. Deckel).

Die für die Energiemengen verwendeten Formeln berücksichtigen weiterhin nicht den Effekt der Enthalpie der einzelnen Luftströme (vereinfacht gesagt: die zusätzliche Energie der Luftfeuchtigkeit). Es wird von trockener Luft an allen Meßpunkten bei einem Luftdruck auf Höhe des Meeresspiegels ausgegangen.

Wer das etwas mehr in 'Physiksprech' lesen möchte:

* Die Energiemengen werden verallgemeinert nach folgender physikalischen Formel berechnet: Q = V • ρ • c • ΔT.
* Die tatsächlichen Volumina V ergeben sich aus der Einmessung der Anlage oder entsprechenden Hochrechnungen (beides ungenau und von Anlage zu Anlage verschieden) und werden stark (!) vom Verschmutzungsgrad der Filter beeinflusst.
* Abweichungen in ΔT ergeben sich u.a. aus den Sensorgenauigkeiten.
* Die isobare spezifische Wärmekapazität c der Luft  wird derzeit mit 1,005 angenommen (Luft bei tNORM=0°C und ρNORM=1013,25 mbar). Eine ensprechende Umrechungsformel t-->c habe ich natürlich, und die tatsächliche Luftdichte ρ kann man sicherlich durch den aktuellen Luftdruck auch irgendwie von Wetterdiensten ermitteln und im Haus selbst messen, so etwas muss aber noch eingearbeitet werden.

Ergo: Bitte alle Energiewerte als ca.-Werte (AKA Schätzeisen) verstehen - eine 100% genaue Angabe ist praktisch nicht möglich.