# Vertraulichkeit

Ziel der Vertraulichkeit ist es, Informationen unter Verschluss zu
halten und nur für ausgewählte Empfänger verfügbar zu machen.

## Anonymität bewahren

Einer der Vertraulichkeits-Ziele ist es, digital anonym zu bleiben.

### Bezahlung

So ist die Bezahlung ein wichtiges Thema, um anonym zu bleiben. Viele
Dienstleistungen müssen bezahlt werden, wodurch dieser Punkt oft
gebraucht wird. Eine Bezahlung über beispielsweise das Bankkonto kann
zurückverfolgt werden, wohingegen das bei einer Barzahlung schwieriger
zu bewerkstelligen ist.

Bei der anonymen Zahlungsart ist es ebenso wichtig, Käufe auseinander zu
halten. Lässt sich ein Kauf über den Verkäufer der Person zuordnen, so
kann dies auf das Konto und somit alle zugehörigen Transaktionen
übergreifen.

Ebenso ist es wichtig, dass die Quelle des aufgeladenen Geldes
zurückverfolgt werden kann. Bei einem Barkauf kann dies über die
physikalische Zuordnung (Festnahme, Körper-Merkmale, DNA) passieren. Dem
gegenüber kann bei einem digitalen Aufladen aus einem persönlichen
Zahlungsweg das Konto, ähnlich wie bei Zuordnung über Verkäufer,
zurückverfolgt werden.

Der Aspekt der schweren Rückverfolgung kann aber ebenso ein
Negativ-Argument sein. Denn bei Diebstahl oder Betrug kann die
Transaktion nur schwer bestätigt werden und der Verkäufer ermittelt
werden.

#### Anwendungsmöglichkeiten {#sec:vertraulichkeit_anonymitaet_anwendungsmoeglichkeiten}

Folgende Dienste erlauben anonyme Bezahlung. Jedoch sollten restliche
Maßnahmen der operativen Sicherheit genutzt werden, um eine Verknüpfung
zur persönlichen Identität zu erschweren.

-   Kryptowährung\
    Kryptowährungen wie Bitcoin, Ethereum oder Monero erlauben eine
    dezentrale und anonyme Verwaltung von Währung. Generell schwanken
    die Kurse von Kryptowährung oft stark, was ein zusätzliches Risiko
    ist. Durch die Dezentralisierung und Anonymität können Käufe nur
    schwer nachgewiesen werden, weshalb man meist keinen Rechtsschutz
    dabei hat.

-   Paysafe-Karten\
    Bei einer Paysafe-Karte handelt es sich um einen PIN-Code mit einem
    gewissen Gegenwert. Dieser kann bei teilnehmenden Verkäufern
    eingegeben werden. Anschließend wird der jeweilige Betrag von der
    Karte abgezogen und dem Verkäufer gutgeschrieben.

-   Geschenkkarten\
    Geschenkkarten werden ähnlich wie Paysafe-Karten genutzt und können
    traditionell nur bei dem jeweiligen Anbieter genutzt werden.
    Unautorisierte Verkäufer nehmen dies aber dennoch entgegen, da sie
    die Geschenkkarte anschließend über das eigene Konto bei dem
    jeweiligen Anbieter nutzen können.

## Datenschutz

Bei dem Aspekt des Datenschutzes steht die Konfidentialität der eigenen
Daten im Vordergrund. Wichtige Aspekte für die digitale Operative
Sicherheit sind hierbei der Datenverkehr und die
Festplatten-Verschlüsselung.

### HTTPS-Verschlüsselung {#sec:https-verschluesselung}

Das "Hypertext Transfer Protocol" (HTTP) ist das Protokoll, welches beim
Zugriff auf Internetseiten von Browsern genutzt wird. "Hypertext
Transfer Protocol Secure" (HTTPS) ist eine Erweiterung dieses Protokolls
um ein weiteres Protokoll namens "Transport Layer Security" (TLS),
welches ein Verschlüsselungsprotokoll ist.

Dabei findet ein Schlüsselaustausch bei Aufruf statt, um den
Datenverkehr zu verschlüsseln. Ohne diesen Schlüssel kann der
Datenverkehr nicht entziffert werden. Ebenso eingebaut bei dem
HTTPS-Protokoll ist die Authentifizierung der Internetseite durch
vertrauenswürdige "Certificate Authoritys" (CA, zu deutsch:
Zertifikats-Autorität). Bei Zertifikats-Autoritäten handelt es sich um
vertraute Firmen, die eine Zertifizierung über die Echtheit der
Zusammengehörigkeit zwischen Anbieter und Domain ausstellen.

### Datei- und Festplatten-Verschlüsselung {#sec:datei-und-festplatten-verschluesselung}

Bei der Datei- und Festplatten-Verschlüsselung werden Daten oder die
gesamte Festplatte verschlüsselt. Ziel ist es, dass Daten bei Entwendung
oder Eindringung nur in verschlüsselter Form vorliegen.

#### Anwendungsmöglichkeiten {#anwendungsmöglichkeiten}

Zu den verschiedenen Verschlüsselungs-Arten werden unterschiedliche
Lösungen angeboten. Einige werden bereits vom Betriebssystem angeboten,
während es sich bei anderen um Software handelt.

VeraCrypt ist dabei ein All-Rounder, welcher für beide
Anwendungsbereiche und viele Betriebssysteme genutzt werden kann. Dabei
handelt es sich um den Nachfolger von TrueCrypt, welcher 2013 erstmals
veröffentlicht wurde. Die Software gilt als sicher und wurde unter
anderem durch das BSI analysiert[^1]

-   Festplattenverschlüsselung

    -   Bitlocker (Windows)

    -   FileVault (Apple)

    -   LUKS (Linux)

    -   VeraCrypt (Windows, Linux, macOS)

-   Dateiverschlüsselung

    -   VeraCrypt

## Sozialer Austausch / Messenger

Soziale Medien und Messenger sind sehr beliebt und werden von einer
breiten Masse an demographischen Gruppen genutzt. Durch die Natur der
Sache werden in diesen viele persönliche Informationen ausgetauscht,
womit sie ein beliebtes Ziel für Datenklau, vor allem für Werbezwecke,
sind.

### Ende-Zu-Ende-Verschlüsselung

Bei der Ende-Zu-Ende-Verschlüsselung wird die Kommunikation, ähnlich wie
in [1.2.1](#sec:https-verschluesselung){reference-type="ref"
reference="sec:https-verschluesselung"}, verschlüsselt, sodass in der
Theorie nur beide Teilnehmer den Inhalt entschlüsseln können. Hierbei
ist zu beachten, dass der Schlüssel auf einem anderen Weg vor der
Instandsetzung der Verschlüsselung ausgetauscht werden muss. Passiert
dies über den Messenger direkt, können diese Informationen natürlich
auch bei diesem gespeichert und genutzt werden.

### Metadaten entfernen

Ein weiterer wichtiger Punkt in den sozialen Netzwerken sind Metadaten.
Diese speichern Informationen wie Ortsposition, Gerät, Datum und
Uhrzeit. Die meisten sozialen Medien entfernen diese Informationen beim
Upload. Dennoch sollte sich vorher darüber informiert werden. Dienste
zum Hochladen von Dateien erhalten diese Informationen jedoch aufrecht,
weshalb auf diese Informationen geachtet werden sollte.

### Bildverschleierung

Ein Thema der Privatsphäre, das immer mehr Aufmerksamkeit erhält, ist
Gesichtserkennung, vor allem in öffentlichen Bereichen. Diese kann
ebenso benutzt werden, um über ein Bild weitere Informationen und Konten
zu Personen zu finden. Eine Webseite, die dies anbietet, ist unter
<https://facecheck.id/> erreichbar. Um dem entgegenzuwirken, kann
Bildverschleierung genutzt werden. Sie verändert Bilder so, dass
Künstliche Intelligenz diese nicht mehr zuordnen können, jedoch minimale
Änderungen am Bild für Menschen erkennbar sind.

### Anwendungsmöglichkeiten {#anwendungsmöglichkeiten-1}

Um sich gegen diese Methoden zu schützen, kann man Maßnahmen ergreifen,
wie auf sicherere Messenger zu wechseln oder Bilder für Künstliche
Intelligenz unkenntlich zu machen.

##### Messenger {#sec:sozialer-austusch-messenger_anwendungsmoeglichkeiten_messenger}

Im Folgenden werden zwei Messenger vorgestellt, die für ihr Einhalten
der Privatsphäre und Anonymität bekannt sind. Signal ist dabei ein
zentraler Messenger, wohingegen Matrix dezentral ist. Das bedeutet, dass
Infrastruktur selbst gehostet werden kann. Dies erlaubt erweiterte
Sicherheit und Abschottung der Daten.

-   Signal

-   Matrix

##### Bildverschleierung

Eines der Programme zur Gesichtsverschleierung entstand durch ein Paper
an der Universität Chicago und entwickelte ein Programm namens "Fawkes".
Dieses ist unter <https://sandlab.cs.uchicago.edu/fawkes/> erreichbar.

[^1]: <https://www.bsi.bund.de/DE/Service-Navi/Publikationen/Studien/VeraCrypt/veracrypt.html>
