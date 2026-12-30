# Ideenliste

Ideen für später – noch nicht umgesetzt.

## Erinnerung an die Sicherung

Das Tool weist darauf hin, wenn es Änderungen gibt und die letzte Sicherung als
Datei („Speichern“) zu lange her ist.

- **Warum:** Projekte liegen nur im `localStorage` des Browsers. Werden die
  Websitedaten gelöscht, ist das Projekt weg – auch bei der installierten App
  am PC und auf Android.
- **Wo:** alle Browser, auch am Handy.
- **Offen:** Ab wann erinnern? Wie auffällig soll der Hinweis sein?

## Automatisch in eine Datei speichern

Einmal einen Speicherort wählen, danach schreibt das Tool jede Änderung von
selbst in diese JSON-Datei.

- **Warum:** Die Datei bleibt erhalten, auch wenn die Browserdaten gelöscht werden.
- **Wo:** nur Chrome und Edge am PC (File System Access API). In den anderen
  Browsern bleibt es beim Speichern von Hand plus Erinnerung.
- **Zu beachten:** Nach einem Neustart fragt der Browser eventuell erneut nach
  der Schreiberlaubnis. Nach dem Löschen der Browserdaten muss die Datei einmal
  neu geöffnet werden.
