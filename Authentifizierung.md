# Authentifizierung

Bei der Authentifizierung handelt es sich um die Identitätsfeststellung
eines Nutzers.

## Methoden

Im Folgenden werden zwei Authentifizierungs-Methoden aufgezeigt:
Passwort und Zwei-Faktor-Authentifizierung. Bei der Methode
"Zwei-Faktor-Authentifizierung" handelt es sich um eine Gruppe aus
mehreren Methoden.

### Passwort

Das Passwort ist die einfachste Form der Authentifizierung. Ein geheimes
Passwort wird von der zu authentifizierenden Person erstellt, welches
nur sie kennt. In den meisten Fällen können sich mehrere Personen
authentifizieren. Dann werden die Passwörter mit Benutzernamen oder
Kennzeichnungen (Beispielsweise der E-Mailadresse) verknüpft, sodass
gleiche Passwörter von mehreren Nutzern ohne Sicherheitsmängel genutzt
werden können.

Folgende Probleme können hierbei entstehen:

1.  Das Passwort ist zu leicht und kann somit entweder durch öffentliche
    Informationen zusammengesetzt werden (Beispielsweise ein Passwort
    aus dem Geburtsdatum und dem Haustier) oder durch die Kürze einfach
    durch Bruteforce geknackt werden.

2.  Das Passwort ist zu kompliziert und wird vergessen

3.  Gleiche Passwörter werden auf mehreren Logins genutzt. (Ein
    gestohlenes Passwort einer Seite kann somit direkt auf anderen
    Seiten genutzt werden)

Diese Methoden können dabei helfen:

Leichte Varianz

:   Hier wird das gleiche Passwort mehrfach genutzt, jedoch werden den
    Seiten entsprechend Anhängsel gebildet, die an das Passwort
    angehangen werden. Damit wird vor *Credential-Stuffing*[^1]
    geschützt.

Eselsbrücken

:   Hierbei wird ein Passwort aus einer Eselsbrücke gebildet. Also ein
    Satz, welcher heruntergebrochen wird. Beispielsweise, indem nur die
    ersten Buchstaben der Wörter genutzt werden. Dies soll helfen,
    Passwörter nicht zu vergessen.

    Eselsbrücken können mit *Leichter Varianz* verbunden werden, indem
    das Anhängsel aus einem Satz besteht, welches zu der jeweiligen
    Branche oder Firma passt.

Passwortmanager

:   Passwortmanager speichern alle Passwörter an einem Ort. Dies
    erleichtert die Passwortnutzung enorm und erlaubt somit auch
    zufällig-generierte Passwörter zu nutzen.

    Da es sich hierbei aber um eine zentrale Ablage aller Login-Daten
    handelt, sind diese von großem Wert für Kriminelle. Daher werden
    diese meist mit einem Master-Passwort und weiteren Schutzmaßnahmen
    versehen.

    Ebenso können Passwortmanager statt in der Cloud lokal genutzt
    werden. Dies schützt vor Angriffen aus dem Internet, verringert
    jedoch den Komfort durch fehlende Synchronisation auf Geräten.

#### Anwendungsmöglichkeiten

Hierbei folgt eine Liste aus bekannten Passwortmanagern mit der
Kennzeichnung, ob diese lokal oder in der Cloud operieren.

-   Bitwarden (cloud, lokal)

-   Dashlane (cloud)

-   Lastpass (cloud)

-   Keypass (lokal)

### Zwei-Faktor-Authentifizierung

Diese bildet eine zusätzliche Nutzer-Bestätigung zum Passwort. Es
handelt sich hierbei um einen Sammelbegriff mehrerer
Umsetzungsmöglichkeiten. Diese lassen sich meist in die folgenden drei
Punkte einteilen:

Wissen

:   Informationen, die nur die authentifizierte Person kennen soll. Dies
    stellt durch das Passwort die meistgenutzte Anwendungsart dar.

Besitz

:   Gegenstände, die man besitzt. Sie bilden eine wichtige Schnittstelle
    zwischen digitaler und physikalischer Welt und eignen sich somit
    ideal für einen komfortablen zweiten Faktor. Vor allem, wenn nur die
    digitale Sicherheit im Vordergrund steht.

Biometrie

:   Hierbei handelt es sich um Eigenschaften wie zum Beispiel den
    Fingerabdruck, der Iris oder dem Gesicht.

Wichtig zu wissen ist, dass die beiden letzten Punkte sehr anfällig für
physikalische Attacken sind. So haben die Beispiele der
Anforderungsanalyse gezeigt, dass Behörden Hab und Gut beschlagnahmen
können und in Härtefällen Biologische Merkmale unter Zwang nutzen können
(zum Beispiel den Daumen gezwungen auf einen Sensor legen). Dem entgegen
kann Wissen nicht so einfach ohne Zustimmung des Besitzers erlangt
werden.

#### Anwendungsmöglichkeiten

Folglich eine Unterteilung von Anwendungsmöglichkeiten in die drei oben
erläuterten Bereiche

##### Wissen

-   Kennwörter\
    Wie in [1.1.1](###password) erklärt.

-   Verstecke\
    Hierbei können Passwörter, Tokens oder ähnliches aufgeschrieben und
    an einem verstecken Ort aufbewahrt werden.\
    Man sollte hierbei beachten, dass öffentliche Orte keine Sicherheit
    gewährleisten, da diese von Jederman gefunden werden können. Es
    sollte bei der Anwendung dieser Methode entsprechend zusätzlich
    darauf geachtet werden, dass keine Rückschlüsse auf Nutzbarkeit der
    Daten an den jeweiligen Orten zu finden sind.

##### Besitz

-   Smartphone\
    Die meistbekannte Anwendungsart für Smartphones ist der "Time-based
    One-time Password-Algorithm" (zu deutsch:
    Zeitbasierter-Einmalpasswort-Algorithmus). Dabei werden kurze
    Passwörter auf dem Smartphone generiert, welche anschließend manuell
    zur Authentifizierung eingegeben werden. Es wurde jedoch auch ein
    neuer einheitlicher Standard von großen Technikfirmen namens
    "Passkey" vorgestellt. Damit können Nutzer ihr Smartphone (inklusive
    Biometrie-Sicherung) einfach als Sicherheitsschlüssel nutzen.

-   Sicherheitsschlüssel\
    Hierbei handelt es sich um Geräte, meist in der Größe eine
    Schlüssels, die mittels eines Datenspeichers und etablierten
    Protokollen wie "WebAuthn" als Token zur Authentifizierung genutzt
    werden können.

    -   Yubikey

    -   Google Titan

    -   Kensington

##### Biometrie

Wichtig in dieser Kategorie ist, dass diese Informationen durch ihre
Natur leicht einsehbar sind. Somit kann dieses Sicherheitsmerkmal leicht
erbeutet werden und es hängt an der jeweiligen Umsetzung, Nachahmungen
auszuschließen.

-   Fingerabdruck

-   Augen

-   Gesicht

[^1]: Credential-Stuffing ist das Ausnutzen von gleichen Passwörtern bei
    mehreren Webseiten. Werden Passwörter einer Webseite geknackt, so
    können diese auf ähnlichen oder beliebten Seiten mit dem gleichen
    Nutzernamen getestet werden.
