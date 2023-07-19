### Beim NPM Install Befehl kommt dieser Fehler:
```
npm ERR! Could not resolve dependency:
npm ERR! peer react@"^16.8.0 || ^17.0.0" from @material-ui/core@4.12.4
npm ERR! node_modules/@material-ui/core
npm ERR!   @material-ui/core@"*" from the root project
```
#### Lösung:
```
npm config set legacy-peer-deps true
```