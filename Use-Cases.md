## Use Case 1: Priorisierung einer E-Mail
**Akteur(e)**: Absender einer E-Mail
**Vorbedingung(en)**: Der Empfänger hat Pay2Mail konfiguriert und nutzt es aktiv.  
**Auslöser**: Nutzer muss eine E-Mail versenden, die priorisiert bearbeitet werden soll.  
**Endzustand im Erfolgsfall**: Nutzer hat seine E-Mail mit einem Gegenwert versehen und versendet.  
**Endzustand im Fehlerfall**: Nutzer konnte keinen Gegenwert an die E-Mail anhängen und hat sie unpriorisiert versendet.  

### Normaler Ablauf:
1. Nutzer öffnet einen Mailclient seiner Wahl.
2. Nutzer trägt den Empfänger der E-Mail ein.
3. Nutzer erhält die Information zur möglichen Priorisierung.
4. Nutzer öffnet die Oberfläche zur Priorisierung und zahlt Geld oder setzt einen Token.
5. Nutzer erhält E-Mail Header zur Bestätigung der Zahlung.
6. Nutzer setzt E-Mail Header und füllt die restlichen Felder aus.
7. Nutzer versendet die E-Mail.

### Erweiterungen:
4a. Nutzer sieht sich vor der Zahlung das E-Mail Aufkommen an, um eine Entscheidung über die Höhe des Gegenwerts zu treffen.  

### Variationen:
6'. Nutzer setzt den Header nicht selbst, stattdessen wird er automatisch ausgefüllt.

***

## Use Case 2: Einsicht in das E-Mail Aufkommen eines Empfängers
**Akteur(e)**: Absender einer E-Mail  
**Vorbedingung(en)**: Der Empfänger hat Pay2Mail konfiguriert und nutzt es aktiv. 
**Auslöser**: Nutzer ist interessiert daran, wie lange er auf eine Antwort warten muss.
**Endzustand im Erfolgsfall**: Nutzer kennt das E-Mail Aufkommen des Empfängers und kennt die potenzielle Bearbeitungszeit.  
**Endzustand im Fehlerfall**: Nutzer kann die potentielle Bearbeitungszeit nicht ermitteln.  

### Normaler Ablauf:
1. Nutzer öffnet einen Mailclient seiner Wahl.
2. Nutzer trägt den Empfänger der E-Mail ein.
3. Nutzer erhält die Information zur möglichen Priorisierung.
4. Nutzer öffnet die Oberfläche zur Priorisierung.
5. Nutzer wählt die Auflistung des Aufkommens mit Bearbeitungszeit aus.
6. Nutzer kann die Bearbeitungszeit je nach Gegenwert ablesen.
7. Nutzer schließt die Oberfläche und den Mailclient.

### Erweiterungen:
6a. Nutzer zahlt Geld oder setzt einen Token, siehe ab Schritt 5 von Use Case 1. 

### Variationen:
5'. Nutzer sieht nicht die Bearbeitungszeit, sondern die Bearbeitungsleistung des Empfängers.


***

## Use Case 3: Automatische Triage des Posteingangs
**Akteur(e)**: Empfänger von E-Mails  
**Vorbedingung(en)**: Der Empfänger hat Pay2Mail konfiguriert.  
**Auslöser**: Nutzer will/muss seine E-Mails bearbeiten und sein Postfach kontrollieren.  
**Endzustand im Erfolgsfall**: Der Posteingang ist sortiert und der Nutzer weiß unmittelbar welche E-Mails er wann bearbeiten muss.  
**Endzustand im Fehlerfall**: Der Posteingang ist unsortiert und der Nutzer muss die Triage selbst durchführen.  

### Normaler Ablauf:
1. Nutzer öffnet die Anwendung.
2. Nutzer sieht die zu bearbeitenden E-Mails in sortierter Form.
3. Nutzer bearbeitet E-Mails entsprechend seiner Bearbeitungsleistung.
4. Nutzer schließt die Anwendung.

### Erweiterungen:
3a. Nutzer entscheidet sich weniger priorisierte E-Mails zu bearbeiten, die nicht zur Bearbeitungsleistung gezählt werden, aber für ihn relevant sind.  

### Variationen:
-
