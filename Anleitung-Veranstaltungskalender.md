## Manuelle Aktualisierung des Veranstaltungskalenders
Workaround bis vollständig automatisiert (Stand Mai 2018):
- Öffne [create_events.py](https://raw.githubusercontent.com/hsh4you/hsh4you.github.io/master/calendar/create_events.py) und kopiere Script mittels `CTRL-A` `CTRL-C` in die Zwischenablage
- Öffne [online-python-code-runner](https://pynative.com/online-python-code-editor-to-execute-python-code/)
- Füge mittels `CTRL-C` kopiertes Script in Tab `main.py` ein
- Drücke auf `>` Button, um das Script auszuführen
- Warte bis `weeklyevents.js` Tab erscheint und wechsel zu diesem Tab
- Kopiere den Text mittels `CTRL-A` `CTRL-C` in die Zwischenablage
- Öffne [weeklyevents.js](https://github.com/hsh4you/hsh4you.github.io/edit/master/calendar/weeklyevents.js)
- Ersetze den gesamten Text mittels `CTRL-A` `CTRL-V` durch Inhalt in der Zwischenablage
- Scrolle runter und drücke auf `Commit Changes`

`CTRL-A` ... Alles auswählen<br>
`CTRL-C` ... Kopieren<br>
`CTRL-V` ... Einfügen