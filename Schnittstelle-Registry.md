
## API

Die folgenden zwei Funktionen sind eingentlich trivial. Die Doku soll nur zur Vollständigkeit dienen.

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
