# Beschreibung der Komponenten

## Client
* GUI App für Betreiber und Kunden
* Login für Betreiber über `Auth` bzw. Passwordless Login für Kunden
* Speichert Auth Token

## Auth
* Verwaltet Token für Betreiber-Login
* Passwordless Login für Kunden (Abgleich der Email mit `Customer`, Versenden von Email an Kunden)