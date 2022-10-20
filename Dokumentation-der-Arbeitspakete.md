### 1. Einsicht in das Aufkommen

Branchnamen in Github erwähnen/ggf. verlinken
1. Übersichtsseite auf `/` zur Trennung von Absender und Empfänger 
1. Erstellung des gesamten Datenbankschemas
1. Abweichungen der `schema.db` von eigentlichem Datenmodell (im Text erklären)
1. Validierungen bei User und Verschlüsselung des Passworts erklären
1. Aufkommen anhand der E-Mails in der Datenbank anzeigen statt Demodaten
1. 404 Seite anzeigen, wenn Empfänger nicht gefunden
1. DB-Schema um IMAP Credentials erweitern, encrpyt nutzen für Nutzerdaten
1. Job implementieren, der ungelesene E-Mails lädt und alte löscht (Header Fields wird verworfen)
1. Header Fields aus Datenbank löschen
1. Value in Message zu Text ändern und Verknüpfung auflösen, danach in Job speichern
1. Job wird bei `/capacities` für jeden Empfänger einzeln aufgerufen
1. Ausblick auf Job Scheduling geben, um performanter zu sein (falls nötig)

### 2. Priorisierung von E-Mails

1. `Message.with_value` zum Befüllen des Amounts
1. Sortieren der Nachrichten nach Amount, gruppiert in "Tagespakete"
1. Rendern der Tagespakete im Frontend
1. Formular zur Erstellung im Frontend
1. Erstellung der Message in DB
1. Rückgabe des Gegenwert-Headers im Frontend

### 3. Automatische Triage

1. Landingpage für Login/Registrierung
1. Frontend für Registrierung
1. Registrierung von User in der Datenbank inkl. Credentials und erster Jobausführung
----
1. Frontend für Login
1. Login-Mechanismus (siehe Rails Guide)
----
1. Liste der E-Mails (nur bei erfolgreichem Login)
1. Sortierung der E-Mails nach Priorität
----
1. Detailseite für E-Mails
1. Erledigung von E-Mails mit #destroy Action
1. Auslagerung von Mail Calls in eigenes Service Object, Mail auf gelesen stellen und aus DB löschen
1. Speicherung der bisherigen Tagesleistung in der Datenbank (o.ä.)
----
1. Berechnung und Anzeige des Fälligkeitsdatums in der Liste
1. Anpassung der Triage um Special Rules (in separater Liste anzeigen) als eigener Scope
1. Bearbeitungsleistung und Sonderregeln setzen lassen durch Empfänger mit CRUD

