## Features

* Kalenderanzeige für Studierende und Verwaltung (evtl. im Anschluss Dozenten), Tages- Wochen- & Monatsanzeige
* Studierende können nur lesen, Verwaltung kann Ereignisse erstellen, bearbeiten, löschen (viewer, editor)
* Benutzeranmeldung mit Hochschul-Mail und Passwort (eigen erstellt, für Tests nicht echte Mails)
* Benutzerverwaltung nicht so relevant, da Konto vorhanden
* Kalendereintrag enthält:
  - Titel (Vorlesungsname)
  - Beginn Vorlesung
  - Ende Vorlesung
  - Serie (von bis)
  - Raum/online
  - Kommentar
  - Dozent/Organisator (Kontakt / Mail)


## Verteiltes System: Zu beachten

* Konfliktvermeidung (zwei Verwalter bearbeiten gleichzeitig ein Ereignis)
* (Offline-Nutzung)
* Skalierbarkeit (was ist wenn 1000 Studierende gleichzeitig zugreifen?)
* Health-Checks 
* Redundanzen? (was ist wenn ein Container abstürzt?)
* Logging (Nachvollziehbarkeit, Change history)
* Session Handling (an- abmelden, was wenn was nicht mehr funktioniert?)


## Verwendete Technologien

* Frontend: 
  - React mit Typescript
  - MaterialUI als Framework
  - prettier für Codeformatierung

* Backend: C# und ASP .NET 7

* Kalenderformat: iCal

* Datenbanken:
  - Kalendereinträge: non-sql (MongoDB)
  - Benutzer, Kurse, Rolle: sql (mariaDB)

* Authentifizierung: JWT


## Komponentendiagramm



