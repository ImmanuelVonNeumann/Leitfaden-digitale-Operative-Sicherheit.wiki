# Physikalische Sicherheit

Die physikalische Sicherheit ist ein ebenso wichtiger und unterschätzter
Aspekt der digitalen operativen Sicherheit. Alle Geräte und Personen
sind physikalisch erreichbar und können somit physikalisch erreicht und
beeinflusst werden.

## Ansässigkeit

Die Ansässigkeit ist ein wichtiger Aspekt. Man sollte eigene Maßnahmen
der operativen Sicherheit auch nach den Anforderungen des eigenen Landes
richten. Es gibt Länder, in welchen digitale Gefahren, unter anderem
durch die eigene Regierung, öfter vertreten sind. Dementsprechend müssen
härtere Schutzmaßnahmen getroffen werden.

Ebenso sollte die Ansässigkeit von genutzten Diensten überprüft werden.
Je nach Ansässigkeit dieser, können Ermittlungsbehörden heimlich
umfänglich Daten einsehen. Bei VPN-Anbietern ist dies ein beliebtes
Thema. Es wird beispielsweise darauf geachtet, dass die Anbieter ihren
Sitz nicht in Ländern haben, die solche Gesetze aufweisen oder sogar
solche Informationen mit anderen Ländern teilen. Eine solche Allianz
nennt sich, die “Fünf Augen”[^1].

## Serverbetrieb

Ein weiterer wichtiger Aspekt der physikalischen Sicherheit findet beim
eigenen Serverbetrieb statt. Die im Folgenden genannten Tipps können für
Hosting bei Unternehmen, aber auch einzeln für das Selbst-Hosting
genutzt werden.

### Länderauswahl

Die Länderauswahl wurde bereits in
<a href="#sec:05-ansaessigkeit" data-reference-type="ref"
data-reference="sec:05-ansaessigkeit">1.1</a> besprochen. Die gleichen
Aspekte sollten auch bei der Serverwahl beachtet werden.

### Datenverschlüsselung

Ebenso sollten Server mit kritischen Daten, egal ob zuhause oder bei
einem Hoster, verschlüsselt werden. Es greifen dabei die Informationen
aus <a href="#sec:datei-und-festplatten-verschluesselung"
data-reference-type="ref"
data-reference="sec:datei-und-festplatten-verschluesselung">[sec:datei-und-festplatten-verschluesselung]</a>.

## Eavesdropping

“Eavesdropping” (zu deutsch: Lauschen) beschreibt das Mithören auf
verschiedenen Wegen. Diese werden nachfolgend unterteilt und erläutert.

### Öffentlichkeit

In der Öffentlichkeit kann immer unbemerkt Einsicht genommen werden.
Beispielsweise bei der Nutzung von technischen Geräten.

Ebenso können Geräte angezapft werden. Momentane WiFi-Standards schützen
nicht vor Mithörern im selben Netz. Somit sind öffentliche Netze
anfällig für Abhör-Angriffe.

### Zuhause

Das eigene Zuhause bildet einen sicheren Rückzugsort. Doch selbst dieses
ist nicht vollkommen sicher. Wie in Abschnitt
<a href="#sec:03-ueberwachung-der-wohnung" data-reference-type="ref"
data-reference="sec:03-ueberwachung-der-wohnung">[sec:03-ueberwachung-der-wohnung]</a>
kann die Wohnung über Fenster von außen eingesehen werden, sowie das
Ein- und Austreten aus dieser überwacht werden. Ebenso kann diese
während der Abwesenheit verwanzt werden. Dies war in Abschnitt
<a href="#sec:03-unvorbereitet-in-feindliche-autokratie-begeben"
data-reference-type="ref"
data-reference="sec:03-unvorbereitet-in-feindliche-autokratie-begeben">[sec:03-unvorbereitet-in-feindliche-autokratie-begeben]</a>
der Fall.

#### Anwendungsmöglichkeiten

Zum Schutz in der Öffentlichkeit können sogenannte “Privacy-Screens”
helfen. Diese sorgen dafür, dass bei einem indirekten Betrachtungswinkel
der Inhalt Schwarz erscheint. Ebenso helfen VPNs den Datenverkehr
zusätzlich zu verschlüsseln. So kann ein Angreifer vor Ort,
beziehungsweise im Netz, nicht erfahren, mit welchen IP-Adressen
kommuniziert wird und auch unsichere Protokolle, wie “HTTP” und “DNS”
sind verschlüsselt.

Das Zuhause kann zum erhöhten Schutz mit konventioneller
Sicherheitstechnik wie Kameras und Bewegunsmeldern ausgestattet werden.
Diese Kameras, sowie Facecams auf Geräten und verstecke Kameras können
jedoch die Konfidentialität beeinträchtigen. Daher sollte beachtet
werden, dass sensible Bereiche, wie der Computerbildschirm nicht von
bekannten Kameras eingesehen wird und unbekannte Kameras schwer
versteckt werden können. Ebenso können die Geräte so platziert werden,
dass versteckte Kameras schwierig zu installieren sind (Beispielsweise
an Ecken oder gegenüber von Wänden ohne Dekor). Auch sollte die
Einsichtsmöglichkeit durch Fenster beachtet werden.

[^1]: <https://en.wikipedia.org/wiki/Five_Eyes>
