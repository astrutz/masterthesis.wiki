## Themen V2

### ~~Automatisiertes Tracking~~

System, welches nicht getrackte Zeiten mit Aktivitäten des Nutzers abgleicht (Telefonate, Mails, offene IDE, offener Browser) und diese automatisch Projekten zuordnet.

* **Lösungsansatz**: Überwachung von verschiedenen Anwendungen und Zuordnung zu Kunden
* **Kontra**: Datenschutz, indirekte Überwachung von Mitarbeitern

### ~~Monitoring von Sustainability~~

System, welches die (ökologische oder ökonomische) Nachhaltigkeit von Anwendungen analysiert und Optimierungen vorschlägt.

* **Lösungsansatz**: ?
* **Kontra**: Sehr vage, müsste eingegrenzt werden

### Communication Hub

System zur Zentralisierung und Ordnung aller Kommunikationen im Unternehmen (Mail, Chat, GitLab Issues, Telefonate, eigene Mitschriften)

* **Lösungsansatz**: Inhalte verschiedener Kommunikationswege sammeln, kategorisieren und nutzerspezifisch darstellen
* **Kontra**: Datenschutz

### Generierung von schematischen Netzplänen

System, welches anhand eines Liniennetzes einen schematischen Plan erstellt, der möglichst "schön" ist

* **Lösungsansatz**: Definition von "Schönheit" in Transportkarten. Implementation eines Lösungsalgorithmus mit angeschlossener Visualisierung
* **Kontra**: ggf. bereits ein solcher Ansatz vorhanden, hohe Komplexität beim Lösungsalgorithmus
* Links:
  * [Datenmodell für Liniennetze](https://www.researchgate.net/profile/Silvania-Avelar/publication/233756503_Modeling_a_Public_Transport_Network_for_Generation_of_Schematic_Maps_and_Location_Queries/links/00b7d5373330f9bc8d000000/Modeling-a-Public-Transport-Network-for-Generation-of-Schematic-Maps-and-Location-Queries.pdf)
  * [Generierung von Nutzerzentrierten Spider maps](http://eprints.eudl.eu/id/eprint/2574/)
  * [Visueller Guide für Liniennetzpläne](https://www.tandfonline.com/doi/abs/10.4113/jom.2008.1007)

## Themen V1

### Bei appsoluts

#### Informationen-Dashboard

Anzeige von TODOs/relevanten Informationen aus allen Systemen (Mails, Mattermost, Trello, Kalender etc..)

* **Lösungsansatz**: Definition einer zentralen Schnittstelle, an die verschiedene Systeme berichten via pubsub oder REST-Jobs
* **Kontra**: Abhängig von Schnittstellen der Tools

#### Sammelpunkt für Mails aka Ticket-System

* Clearingstelle und Delegation von Mails
* Zentrale Übersicht

### Außerhalb von appsoluts

#### Wahlomat für Auswanderer

Wahlomat-ähnliches System zur Bestimmung von Ländern, in die Auswandern interessant wäre

* **Lösungsansatz**: "Human Centered Design"-Ansatz mit entsprechenden Stakeholdern
* **Kontra**: Kaum technologischer Anspruch außerhalb der Datenbeschaffung

#### Generierung von schematischen Netzplänen

System, welches anhand eines Liniennetzes einen schematischen Plan erstellt, der möglichst "schön" ist

* **Lösungsansatz**: Definition von "Schönheit" in Transportkarten. Implementation eines Lösungsalgorithmus mit angeschlossener Visualisierung
* **Kontra**: ggf. bereits ein solcher Ansatz vorhanden, hohe Komplexität beim Lösungsalgorithmus
* Links:
  * [Datenmodell für Liniennetze](https://www.researchgate.net/profile/Silvania-Avelar/publication/233756503_Modeling_a_Public_Transport_Network_for_Generation_of_Schematic_Maps_and_Location_Queries/links/00b7d5373330f9bc8d000000/Modeling-a-Public-Transport-Network-for-Generation-of-Schematic-Maps-and-Location-Queries.pdf)
  * [Generierung von Nutzerzentrierten Spider maps](http://eprints.eudl.eu/id/eprint/2574/)
  * [Visueller Guide für Liniennetzpläne](https://www.tandfonline.com/doi/abs/10.4113/jom.2008.1007)

### weitere Themen

* Kommunikationswege via Mail/Telefon/Chat modularisieren
  * Mails an einzelne Personen sind mit Risiko verbunden (nicht erreichbar, nicht addressiert etc.)
  * Einsicht von "fremden" Mail-Threads, CC und Forwarding nötig
  * Erzeugung von Entitäten (Todos etc) aus Mails
  * Lösung: Enterprise-Mail (Office 265 etc)
* Projektübersicht schaffen
  * Verknüpfung mit GitLab, BMS (Tracking),Code Coverage etc
  * Bereits in Arbeit von Liesa und Martin
* Übersicht über Releases und Releasezyklen
  * Kein Überblick bei welchem Kunden welche Releasetyklen/Maintainances anstehen
  * Überwachung welche Releases anstehen (Releaseplans ?)
  * Bei Android: Zwei Releases (Staging und Produktion) je GitLab-Release
  * GitLab Environments - Releases nur über Backend einsehbar
* Tracking
  * Tracking-Mechanismus vereinfachen
  * Tracking in IDE?
  * Kein Tracking-Tool mit generischer Schnittstelle vorhanden
  * Möglicht automatisiert
  * Tracking mit Kalendereinträgen, Telefonaten
  * Labeling von bestimmten Websites
  * Ungetrackte Arbeit automatisiert identifizieren
* Workflowautomatisierung
  * Analoge Workflows automatisieren