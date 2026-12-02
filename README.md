# skill-work

Skill `work` von AIbex AIBOS, Version 0.1.0: Mit „work in X“, „arbeite in X“ oder `/work X` arbeitest du in einem anderen Projekt des Vaults weiter. Der Skill vervollständigt eine bruchstückhafte Angabe wie `AA` zum Projekt, startet dort eine Subsession mit Modell und Berechtigungsmodus der aktuellen Session, bietet archivierte Chats des Projekts zum Zurückholen an, weist auf eine schon laufende Session hin und bietet an, ein fehlendes Projekt mit `/aibos-init` anzulegen.

Subsessions und das Archiv gibt es nur in der Desktop-App von Claude. Anderswo nennt der Skill den Projektpfad und den Befehl für eine neue Session.

## Holen

Voraussetzung: AIBOS 0.7 und ein an 0.7 gebundener Vault (A/W). Im Projekt:

```bash
~/.aibos/bin/aibos --fetch skill-work
```

Aufruf ab dem nächsten Chat mit `/work <Projekt>` oder einem Satz wie „work in AA“ bzw. „arbeite in AA“.

## Lizenz

Apache License 2.0 (`LICENSE`), Rechteinhaber AIbex KG (`NOTICE`). Die Marken „AIbex“ und „AIbex AIBOS“ sind nicht mitlizenziert.
