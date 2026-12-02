---
name: work
version: 0.1.0
description: >
  Wechselt in ein anderes Projekt des AIbex-AIBOS-Vaults: vervollständigt eine bruchstückhafte
  Angabe (z. B. "AA" → AA-AIbex-AIBOS), weist auf eine dort laufende Session hin, bietet
  archivierte Chats des Projekts zum Zurückholen an, startet sonst eine Subsession mit Modell
  und Berechtigungsmodus der aktuellen Session und bietet bei einem fehlenden Projekt
  /aibos-init an. Verwenden bei "/work X", "work in X", "arbeite in X".
---

# In einem anderen Projekt arbeiten

Der Skill bringt den User mit einem Satz in ein anderes Projekt desselben Vaults: in eine laufende Session, einen archivierten Chat oder eine neue Subsession. `X` ist der Projektname oder ein Bruchstück davon.

**Arbeitsweise:** absolute Pfade, nie `cd`; jeder Bash-Befehl einzeln, ohne `;`, `&&` oder `|`. Rufe `aibos` über den Weiterleiter auf: mit dem absoluten Pfad aus dem Block `<aibos-kernel-skills>` deines Master-Kontexts, als einzelnen Befehl ohne `cd`, `;`, `&&`, `|` oder Umleitung. Dateien und Ordner unter Pfaden mit `§` suchst du mit `find` oder `ls` über den vollen Pfad, nicht mit Glob.

**Fragen:** Jede Frage mit Optionen stellst du mit dem Auswahlwerkzeug, nie als Liste im Text, je Dialog eine Frage, die Empfehlung zuerst mit „(Empfohlen)“. In Claude Code lädst du es zu Beginn mit `ToolSearch` und `select:AskUserQuestion`, noch bevor du die erste Frage stellst. Eine nummerierte Liste derselben Form gibt es nur, nachdem ein Aufruf abgelehnt wurde (etwa headless).

## 1. Host prüfen

Lade mit `ToolSearch` die Werkzeuge `select:mcp__ccd_session__start_session,mcp__ccd_session_mgmt__list_sessions,mcp__ccd_session_mgmt__unarchive_session`.

- **Gefunden:** Desktop-App, weiter mit Schritt 2.
- **Nicht gefunden:** Löse `X` trotzdem auf (Schritte 2 und 3) und nenne dann den vollen Projektpfad und den Befehl für eine neue Session dort (in einem Terminal `claude` im Projektordner). Starte nichts selbst und ende.

## 2. Vault und Projekte finden

- **Vault-Root:** vom Arbeitsverzeichnis aufwärts der nächste Ordner, dessen `.aibos/config.yaml` eine Zeile beginnt mit `aibos:` enthält (`grep -l "^aibos:" <ordner>/.aibos/config.yaml`).
- **Projekte:** jeder Ordner mit `@/` unter der Vault-Root, außer der Vault-Root selbst:

  ```bash
  find "<vault-root>" -maxdepth 6 -type d -name "@" -not -path "*/.git/*" -not -path "*/@Package/*" -not -path "*/@/*"
  ```

  Das Projekt ist der Ordner über dem gefundenen `@`. Gesucht wird nur in diesem Vault.

## 3. `X` auflösen

Vergleiche `X` ohne Groß-/Kleinschreibung mit dem Ordnernamen jedes Projekts, in Stufen; die erste Stufe mit Treffern gilt:

| Stufe | Treffer, wenn |
|---|---|
| 1 | der Ordnername gleich `X` ist |
| 2 | das Kürzel (Teil vor dem ersten `-`) gleich `X` ist |
| 3 | der Ordnername mit `X` beginnt |
| 4 | der Ordnername `X` enthält |

- **Ein Treffer:** gilt ohne Nachfrage. Nenne ihn in einem Satz („`AA` → `A-AIBOS/AA-AIbex-AIBOS`“).
- **Mehrere Treffer:** Auswahl mit Ordnername und Pfad relativ zur Vault-Root.
- **Kein Treffer:** Schritt 4.

„Ohne Nachfrage“ gilt nur für den Namen; die Fragen in den Schritten 5 und 6 kommen trotzdem.

## 4. Projekt fehlt

Schlag Ort und vollen Namen nach der Namensregel des Vaults vor (Kürzel des Elternprojekts plus ein Buchstabe, dann `-` und der Name, z. B. `MSX-Name` unter `M-Module/MS-Skills`). Das Kürzel muss unter den Projekten aus Schritt 2 noch frei sein; ist der naheliegende Buchstabe vergeben, nimm den nächsten freien und sag das. Dann frag, ob du das Projekt anlegen sollst. Bei Nein: nichts anlegen, ende. Bei Ja: Ordner anlegen und `/aibos-init` für ihn ausführen (Kernel-Skill `aibos-init`, nach seinen Regeln mit Plan und Ja), danach weiter mit Schritt 7.

## 5. Laufende Session im Projekt

Hol mit `list_sessions` (`limit: 200`) die Sessions. Gibt es eine mit `isArchived: false` und `cwd` gleich dem Projektpfad, nenne sie als Link `[<title>](#<sessionId>)` mit dem Hinweis, dass es dort schon eine Session gibt, und frag: „Zusätzlich eine Subsession in <Projekt> starten?“ (Ja → Schritt 7, Nein → ende).

## 6. Archivierte Chats im Projekt

Hol mit `list_sessions` (`include_archived: true`, `limit: 200`) die Sessions und nimm die mit `isArchived: true` und `cwd` gleich dem Projektpfad, die neueste zuerst (`lastActivityAt`). Gibt es keine, weiter mit Schritt 7. Sonst frag mit diesen Optionen:

1. **Letzten Chat holen (Empfohlen):** nenne Titel und Datum.
2. **Neue Subsession:** weiter mit Schritt 7.
3. **Älteren Chat wählen:** nur, wenn es mehr als einen gibt; danach eine Auswahl mit den nächsten bis zu 4 (Titel, Datum); mehr fasst das Auswahlwerkzeug nicht.

Holen: `unarchive_session` mit der `sessionId` und im Feld `session` einer kurzen Beschreibung aus Titel und Projekt (z. B. „- AA-AIbex-AIBOS 0.7.2 in AA-AIbex-AIBOS“); ohne sie kann der Auto-Modus den Aufruf nicht prüfen. Die App fragt dabei unter Umständen selbst nach. Danach nenne den Chat als Link `[<title>](#<sessionId>)` und ende. Du schreibst nichts in den geholten Chat.

## 7. Neue Subsession

Ruf `start_session` auf mit:

| Feld | Wert |
|---|---|
| `initiation` | `user_asked` |
| `context` | `fresh` |
| `cwd` | der absolute Projektpfad |
| `title` | `- ` gefolgt vom Ordnernamen des Projekts, z. B. `- AA-AIbex-AIBOS` |
| `prompt` | „Mach den Startup nach deinen Regeln. Danach frag kurz, was zu tun ist, und warte.“ |
| `background` | ein bis zwei Sätze: Der User hat mit „work in <X>“ in dieses Projekt gewechselt; die Session arbeitet im Projekt `<Ordnername>` des Vaults `<Vault-Root>`. |

`model` und `permission_mode` lässt du weg; so übernimmt die Subsession Modell und Berechtigungsmodus der aktuellen Session. Danach nenne die Subsession als Link `[<title>](#<sessionId>)`.

## Grenzen

- Du schreibst nichts in Projekte, außer über `/aibos-init` nach Ja.
- Du archivierst, löschst und stoppst keine Session.
- Du suchst nur im Vault der aktuellen Session und gibst der Subsession keinen Auftrag und keinen Chatverlauf mit.
