# Beim NPM Install Befehl kommt dieser Fehler:
```
npm ERR! Could not resolve dependency:
npm ERR! peer react@"^16.8.0 || ^17.0.0" from @material-ui/core@4.12.4
npm ERR! node_modules/@material-ui/core
npm ERR!   @material-ui/core@"*" from the root project
```
**Lösung:**
```
npm config set legacy-peer-deps true
```

# Wie starte ich das Backend um damit mit Frontend in der Entwicklung zu arbeiten?

1. Im Hauptverzeichnis den Befehl ```docker compose up mongodb -d``` in der Konsole ausführen. Das startet die MongoDB. INFO: Passwort zur MongoDB steht in der .env Datei (MASTER_PW). Dieses Passwort wird in der docker-compose.override.yml bei dem mongodb Container als Passwort gesetzt.
2. calender-backend Solution in Visual Studio öffnen. INFO: In der launchSettings.json steht der MONGO_SERVER. Dieser wird als Default verwendet. Wenn von außen (Docker-compose) noch Umgebungsvariablen übergeben werden, wird dieser Wert überschrieben. Es werden aber keine Umgebungsvariablen aktuell von außen übergeben, deswegen wird dieser verwendet. Das ist eigtl. der Connection String. Also Benamung ist nicht perfekt.
![image](https://github.com/mhummel-artiso/lecture-calendar/assets/97592367/831316a7-e8c1-4746-81b7-77623ee59c18)

3. http starten: 
![image](https://github.com/mhummel-artiso/lecture-calendar/assets/97592367/41471676-0eb4-4933-9f48-9addd772a42f)
4. Jetzt öffnet sich die Internetseite ```http://localhost:5057/swagger/index.html```. Dort kannst du Testdaten einfügen, updaten, entfernen. Du kannst auch bevor du die API startest noch Breakpoints setzten und dann z.B. bei einem Insert alles genau debuggen wenn du nicht genau weißt, was in der API vor sich geht.
5. Willst du die Testdaten auf MongoDB auf 0 zurücksetzten, dann machst du im Hauptverzeichnis ```docker compose down -v```. Danach wieder ```docker compose up mongodb -d``` um MongoDB wieder neu zu erzeugen. Wofür das -d und -v steht, kann ich dir mal wann anderes erklären.
