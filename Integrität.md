# Integrität

Bei der Integrität handelt es sich in der Operativen Sicherheit um die
Eigenschaft, dass Informationen unverändert und vertrauenswürdig sind.
Dies ist vor allem beim Austausch über das Internet relevant, da das
Gegenüber schlecht Authentifiziert werden kann. Vor allem bei Downloads
aus dem Internet oder E-Mails ist dies eine wichtige Eigenschaft.

## Signierung

Um dies zu gewährleisten wird eine Signierung gefertigt. Mithilfe dieser
kann überprüft werden, ob es sich bei den erhaltenen Daten auch um die
richtigen handelt. Man beachte jedoch, dass zum Integritätsschutz auch
die Übermittlung der Signierung auf Legitimation beruhen sollte, da
diese genauso verändert werden könnte.

### Hash-Check

Beim Hashen wird eine Hashfunktion auf Daten angewandt und liefert
anschließend einen meist kleineren Hashwert. Die Hashfunktion ist nicht
injektivm, wodurch mehrere Daten auf den gleichen Hash abgebildet werden
könnten. Die Chance dafür ist jedoch durch große Hash-Größen sehr
gering. Ebenso ist es ohne enormen Aufwand nicht möglich, Dateien unter
Instandhaltung ihrer Struktur zu verändern, um einen gewünschten Hash zu
erhalten.

Internetseiten bieten beispielsweise neben dem Download von Daten den
Hashwert zur Überprüfung an. Der Hashwert der heruntergeladenen Daten
wird lokal generiert und anschließend mit dem gegebenen Hashwert
verglichen. Beliebte Hash-Funktionen sind unter anderem: MD5, SHA-1,
SHA-2, SHA3 und WHIRLPOOL
