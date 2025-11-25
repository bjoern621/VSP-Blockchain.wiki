# Hinweise

> [!CAUTION]
> Dokument ist ggf. veraltet, siehe [Protofiles](https://github.com/bjoern621/VSP-Blockchain/tree/main/p2p-blockchain/proto/) für die aktuelle Version.


# Schnittstellendefinition

## Referenzen

[Bitcoin protocol documentation](https://en.bitcoin.it/wiki/Protocol_documentation#Message_types)

## Begriffe

### Name der Funktion

Dies gibt an, wie die Funktion genannt wird und welche Funktion sie ausführt.

### Beschreibung

Textuelle Beschreibung, Zusammenfassung.

### Parameter der Funktion

Dies beschreibt, welche Eingabe die Funktion erwartet und welche Bedeutung die einzelnen Parameter haben.

### Rückgabewert der Funktion

Dies beschreibt, welche Ausgabe die Funktion liefert und welche Bedeutung der Rückgabewert hat.

### Bedingungen und Einschränkungen

Dies beschreibt, welche Bedingungen erfüllt sein müssen, damit die Funktion korrekt ausgeführt wird, und welche Einschränkungen es bei der Verwendung der Funktion gibt.

### Ausführungslogik

Dies beschreibt, wie die Funktion ausgeführt wird, welche Schritte dabei durchlaufen werden und welche Algorithmen verwendet werden. (angemessene Tiefe/Genauigkeit!)

### Fehlerbehandlung

Dies beschreibt, wie die Funktion mit Fehlern und Ausnahmen umgeht und welche Ausnahmen auftreten können.

## API

### Allgemeines

Grundsätzlich asynchrone API, d.h. der Rückgabewert entfällt meistens.

Nicht aufgeführte Begriffe sind nicht relevant oder es gibt keine entsprechenden Parameter / Rückgabewerte etc.

Alle Funktioenn außer getpeers, updatepeers, version, verack und ack, setzen eine aktive Verbindung voraus. Besteht keine Verbindung wird die Nachricht ignoriert.

**Beschreibung**
**Parameter**
**Rückgabewert**
**Bedingungen**
**Ausführungslogik**
**Fehlerbehandlung**

### getpeers

**Beschreibung** Initiale Anfrage, um IPs von Peers im Netzwerk zu bekommen.

**Rückgabewert** Liste von IP Adressen + Port ([4]byte + uint16)

**Ausführungslogik**

1. Lese die aktuelle Liste der bekannten Peers.
2. Gebe die Liste zurück.

### updatepeers

**Beschreibung** IPs von getpeers aktualisieren.

**Parameter** Liste von IP Adressen + Port ([4]byte + uint16)

**Rückgabewert** Bestätigung oder Fehlernachricht

**Ausführungslogik**

1. Liste der IPs wird aktualisiert.

**Fehlerbehandlung**
- Nicht gültige IP: Fehlermeldung.

### version

**Beschreibung** Verbindungsaufbau.

**Parameter**
- eigene Version (string)

**Bedingungen**
- es besteht noch keine Verbindung zu dem Peer

**Ausführungslogik**
1. Prüfen ob Version kompatibel ist
2. Speichern des Peers als aktive Verbindung
3. Senden verack Nachricht

**Fehlerbehandlung**
- Nicht kompatibel: Abbruch, keine Antwort senden.

### verack

**Beschreibung** Bestätigt eine version Nachricht.

**Parameter**
- eigene Version (string)

**Bedingungen**
- vorherige version Nachricht

**Ausführungslogik**
1. Prüfen ob Version kompatibel ist
2. Speichern des Peers als aktive Verbindung
3. Senden ack Nachricht

**Fehlerbehandlung**
- Nicht kompatibel: Abbruch, keine Antwort senden.

### ack

**Beschreibung** Bestätigt eine verack Nachricht. Schließt Verbindungsaufbau ab.

**Bedingungen**
- vorherige verack Nachricht

### getaddr

**Beschreibung** Wird von einem Peer gesendet, um Adressen anderer Peers zu erhalten.

**Ausführungslogik**

1. Lese die aktuelle Liste der bekannten Peers.
2. Schicke die Liste in einer addr Nachricht an den Sender.

### addr

**Beschreibung** Teilt Adressen von bekannten Peers mit.

**Parameter** IP Adressen + Port + Letzte Aktivität Timestamp ([4]byte + uint16 + int32)

**Ausführungslogik**

1. Adressen als bekannter Peer speichern.
2. Ist Antwort auf getaddr?

    2.1 Nein: Nicht bekannte Adressen an kleine Auswahl Nachbarn mit gewisser Wahrscheinlichkeit weitersenden. (Im Durchschnitt wird jede Adresse an zwei Peers weitergeleitet)

**Fehlerbehandlung**

-   Adresse bereits vorhanden: Überspringen der Adresse.

### heartbeat

**Beschreibung** Periodische Keepalive Nachricht bei längerer Inaktivität.

**Ausführungslogik**

1. Aktualisiere Timestamp in bekannte Peers Liste.

**Fehlerbehandlung**

-   Peer nicht bekannt: Ignorieren.

### getblocks

**Beschreibung** Austausch BestHeight Block Hash.

**Ausführungslogik**

1. Prüfe, ob Hash X bereits bekannt.

    1.1 Ja: Sende inv Nachricht an Sender mit Block Hashes X+1 bis lokale BestHeight.

### inv

**Beschreibung** Inventar Nachricht mit verfügbaren Block Hashes.

**Parameter** Liste Block-Hashes ([32]byte)

**Bedingungen**

-   Maximal 100 Block-Hashes
-   Nur als Antwort auf getblock

**Ausführungslogik**

1. Prüfe welche Blöcke angefordert werden müssen.
2. getdata Nachricht an Sender für fehlende Blöcke.

### getdata

**Beschreibung** Blöcke anfragen.

**Parameter** Liste Block-Hashes ([32]byte)

**Bedingungen**

-   Maximal 100 Block-Hashes

**Ausführungslogik**

Für jeden Block-Hash:

1. Blockdaten für Block-Hash abrufen
2. block Nachricht mit Block-Hash und Blockdaten an Sender senden.

**Fehlerbehandlung**

-   Block-Hash nicht bekannt: Überspringen.

### block

**Parameter** Block-Hash ([32]byte) und Blockdaten (variabel)

**Bedingungen**

-   Nur als Antwort auf getdata

**Ausführungslogik**

1. Block verifizieren
2. Block in der Blocktabelle ablegen

**Fehlerbehandlung**

-   Block bereits vorhanden: Ignorieren.
-   Block nicht korrekt: Ignorieren.

### getUTXOs

**Beschreibung** Fragt alle einem Wallet zu stehende Zahlungsmittel (UTXOs) ab

**Parameter** SHA-256 Public key Hash

**Ausführungslogik**

Filtert Liste alle verfügbaren UTXOs nach dem übergebenem Public Key Hash

**Fehlerbehandlung**
- unbekannter Public Key Hash: leere Ausgabe

### sentUTXOs

**Beschreibung** Teilt einem Miner alle einem Wallet zu stehende Zahlungsmittel (UTXOs) mit

**Bedingungen** 
- Antwort auf getUTXOs

**Ausführungslogik**

sendet die in getUTXOs angefragten UTXOs an den Miner der diese erfragt

### addTransaction
**Beschreibung** Fügt die übergebene Transaction dem Transaktionspool des Miners hinzu

**Parameters** JSON, der Transaktion

**Bedingungen**
- Transaktion muss gülitg sein, validateTransaction liefert true
- Transaktion noch nicht im eigen Pool vorhanden

**Ausführungslogik**
1. Prüft mit validateTransaction auf Gülitigkeit
2. Prüft ob im eigen Pool enthalten
3. Fügt dem Transaktionspool hinzu
4. Sendet an alle bekannten Miner mit addTransaction weiter

**Fehlerbehandlung**
- ungültig -> ignorieren
- im Pool enthalten -> ignorieren

### addNewBlock
**Beschreibung** Informiert über einen neuen Block und wird aufgerufen, wenn ein Miner einen neuen Block gemined hat

**Parameter** Der neue Block

**Rückgabewert** void

**Bedingungen**
- Block muss valide sein

**Ausführungslogik**
1. Prüft, ob Block Valide
2. Mining des aktuellen Block stoppen und neuen Block beginnen
3. Wird an die entsprechende Kette angehangen, oder in den Waisen-Block-Pool verschoben
4. Neuer Block wird bei Gültigkeit an das Netz weiterpropagiert

**Fehlerbehanlung**
Ist der Block ungültig, wird dieser ignoriert und nicht weitergeleitet

### reject
**Beschreibung** Informiert über eine fehlerhafte empfangene Nachricht.

**Parameter** Ein Byte aus: 0x1 REJECT_MALFORMED, 0x2 REJECT_INVALID (z. B. Inv Nachricht ohne Aufforderung).

**Ausführungslogik**
1. Verschieden, z. B. Logging & Ignorieren
