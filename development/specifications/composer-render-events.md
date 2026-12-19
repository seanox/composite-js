# Sollvertrag: Renderzyklus und Render-Events

## 1. Geltungsbereich

Dieser Sollvertrag definiert die Grenzen eines Renderzyklus und die Bedeutung
von `EVENT_RENDER_START`, `EVENT_RENDER_NEXT`, `EVENT_RENDER_ERROR`,
`EVENT_RENDER_END` und `EVENT_RENDER_BREAK`. Er betrifft `Composer.render`, die
asynchrone Queue, den Renderer `_render`, sein rekursives Traversal und das
automatische Mounting.

`composer-render-error.md` beschreibt ergänzend Fehlerdarstellung, Logging und
Wiederherstellung.

## 2. Rahmen

- Ein Renderzyklus ist die Verarbeitung eines Batches (Batch-Prozess) und das
  anschließende Mounting. Jeder Aufruf von `Composer.render` erzeugt einen
  eigenen Batch.
- Die Schritte der Batch-Verarbeitung sind je Kandidat: Vorfilter, Rendering
  und, falls ein Fehler auftritt, die Fehlerausgabe.
- Die Schritte eines Renderzyklus sind: Batch-Verarbeitung, danach Mounting.
- Ein Renderzyklus beginnt mit `EVENT_RENDER_START` und endet mit
  `EVENT_RENDER_END` oder `EVENT_RENDER_BREAK`. Dazwischen können
  `EVENT_RENDER_NEXT` und `EVENT_RENDER_ERROR` auftreten.
- Es gibt zwei Fehlerklassen:
  - Ein gewöhnlicher Kandidatenfehler betrifft genau einen Kandidaten. Er wird
    über `EVENT_RENDER_ERROR` gemeldet und beendet weder den Batch noch den
    Zyklus noch ausstehende Batches.
  - Ein Abbruchfehler beendet den Batch und den Zyklus; er wird über
    `EVENT_RENDER_BREAK` gemeldet (siehe Abschnitt 5).
- Abbruchfehler sind: jeder Fehler, den `_render` nicht anderweitig behandelt
  (Runtime-Fehler, also Bugs), und Fehler beim Zugriff auf den DOM während der
  Fehlerausgabe. Eine weitere Klassifikation gibt es nicht: Was nicht behandelt
  wurde, wird geworfen und erreicht den Catch von `_render`. Fehler bei der
  Fehlerformatierung (Stringifizierung) sind keine Abbruchfehler; sie werden
  durch einen Default-Text kompensiert.

## 3. Auftrag und Zyklus

- `Composer.render` bereitet einen Auftrag vor und reiht ihn zur asynchronen
  Bearbeitung ein. Die Methode gibt kein Ergebnis des Renderings zurück.
- CSS-Selektoren werden synchron aufgelöst. Typ- und CSS-Selektorfehler werden
  direkt geworfen. Fehlende oder leere Argumente und Selektoren ohne Treffer
  planen keinen Auftrag.
- Beim Einreihen werden Knoten außerhalb von `document.body` gefiltert; sie
  werden nicht eingereiht. Bereits wartende Knoten werden dedupliziert;
  Batches sind FIFO-geordnet und asynchron. Ein Batch, der durch die Filterung
  keine Kandidaten enthält, wird nicht geplant.
- Ein Zyklus beginnt, wenn `_render` den ersten Kandidaten eines Batches
  entnimmt. Rekursive Aufrufe und weitere Batchkandidaten gehören zum selben
  Zyklus. Ein Batch ohne Kandidaten erzeugt keinen Zyklus und keine
  Render-Events.
- Der Renderer prüft bei der Bearbeitung erneut, ob ein Kandidat gerendert
  wird: Knoten, die nach dem Einreihen den Body verlassen haben, bereits
  behandelte und anderweitig ignorierte Knoten werden nicht gerendert. Sie
  bleiben Teilnehmer des Zyklus; ihre Registrierung begründet weder
  Render-Metadaten noch einen Mountanspruch.
- Es gibt keinen Render-Lock. Zyklen werden nicht durch einen Lock, sondern
  durch die asynchrone Batch-Verarbeitung getrennt: Ein Aufruf von
  `Composer.render` während eines laufenden Zyklus kann dessen Batch weder
  erweitern noch einen verschachtelten Zyklus starten.

## 4. Ereignisvertrag

1. `EVENT_RENDER_START` registriert den ersten entnommenen Kandidaten vor
   Filterung, Restore und Verarbeitung. Es wird einmal pro begonnenem Zyklus
   ausgelöst.
2. `EVENT_RENDER_NEXT` registriert weitere entnommene Kandidaten vor ihrer
   Filterung. Wird ein Platzhalter erfolgreich durch eine neue Instanz
   wiederhergestellt, registriert ein zusätzliches `NEXT` diese Instanz vor
   ihrer Verarbeitung. Beide Knoten gehören zum selben Zyklus.
3. `EVENT_RENDER_ERROR` meldet gewöhnliche Fehler eines Kandidaten innerhalb
   des begonnenen Zyklus, also Fehler bei Filterung, Restore und
   Renderverarbeitung. Das Ereignis übergibt den unveränderten Fehlerwert und,
   falls vorhanden, den Anzeigeknoten. Ohne Anzeigeknoten wird der Listener mit
   genau `(event, error)` aufgerufen, sonst mit `(event, error, errorNode)`.
   Bei einem gewöhnlichen Fehler bereitet die Runtime nach Möglichkeit eine
   Fehlerdarstellung an Stelle des Kandidaten vor; kann keine erstellt werden,
   wird kein Anzeigeknoten übergeben.
4. `EVENT_RENDER_END` schließt den begonnenen Zyklus nach der
   Batch-Verarbeitung und dem gegebenenfalls ausgeführten automatischen
   Mounting einmal ab. Der ursprüngliche Aufruf ist dafür verantwortlich. `END`
   bestätigt den Abschluss, nicht den Erfolg.
5. `EVENT_RENDER_BREAK` schließt einen abgebrochenen Zyklus anstelle von
   `EVENT_RENDER_END` ab (Abschnitt 5). Jeder begonnene Zyklus endet mit genau
   einem der beiden Ereignisse; ein abgebrochener Zyklus endet immer mit
   `EVENT_RENDER_BREAK`.

Fehler vor Beginn eines Zyklus sind keine Render-Ereignisse und erzeugen weder
`EVENT_RENDER_END` noch `EVENT_RENDER_BREAK`. Dazu gehören synchrone Argument-
und Selektorfehler bei `Composer.render`.

Ein gewöhnlicher Fehler beendet nur den fehlgeschlagenen Verarbeitungsschritt
des betroffenen Kandidaten. Der Schritt wird nicht automatisch wiederholt;
anschließend werden die übrigen Kandidaten bearbeitet. Der behandelte Fehler
wird nicht zusätzlich nach außen weitergeworfen.

## 5. Abbruch (`EVENT_RENDER_BREAK`)

Der initiale `_render`-Aufruf ist der Aufruf ohne übergebenen Zyklus-Kontext; er
besitzt den Zyklus. Da das Rendering bei einem Abbruchfehler nicht fehlerfrei
läuft und die Runtime die Betriebsfähigkeit der View nicht beurteilen kann, wird
der Batch sofort, aber kontrolliert beendet:

1. Der Catch, der den Fehler als Erster erreicht, speichert den ursprünglichen
   Fehlerwert im Kontext des Zyklus (`context.abort`) und wirft ihn
   unverändert weiter. Das Signal ist die Anwesenheit des Eintrags, nicht die
   Truthiness des Werts: Auch `null`, `undefined` und andere Werte sind gültige
   Abbruchursachen. Bei einem DOM-Fehler der Fehlerausgabe ist dieser Fehler
   die Abbruchursache, nicht der Fehler, der die Fehlerausgabe ausgelöst hat.
2. Rekursive `_render`-Aufrufe und deren übergeordnete Catch-Blöcke erkennen
   den Abbruch am Eintrag `abort` und werfen den Fehler nur weiter. Die
   Metadaten des Bodys werden dafür nicht herangezogen. Es entsteht kein
   `EVENT_RENDER_ERROR`.
3. Der initiale `_render`-Aufruf fängt den Fehler als Letzter, beendet den
   Zyklus und verlässt `_render`, ohne den Fehler nach außen zu werfen. Es
   findet kein Mounting statt und es gibt kein `EVENT_RENDER_END`.
4. Der Body wird wie bei einem Renderfehler des Bodys selbst behandelt: Er wird
   geleert und erhält ein `<error>`-Element mit dem ursprünglichen Fehler als
   Text (Darstellung nach `composer-render-error.md`, Abschnitt 6.4). Ein
   bereits vorhandener Fehlerzustand des Bodys im DOM wird überschrieben. Das
   gilt auch, wenn der Zyklus nur Kandidaten außerhalb des Bodys enthält; solche
   Kandidaten werden ignoriert und beeinflussen den Abbruch nicht.
5. Das Metadatenobjekt des Bodys wird nur dann auf `error` gesetzt, wenn es
   vorhanden und nicht `null` ist. Der Metadateneintrag `null` bleibt `null`.
6. Danach wird genau einmal `EVENT_RENDER_BREAK` ausgelöst. Der Listener erhält
   nur den Fehler und die Fehlerausgabe des Bodys: `(event, error, errorNode)`,
   oder `(event, error)`, wenn die Fehlerausgabe nicht erstellt werden konnte.
   Es wird kein Array von Teilnehmern gemeldet.
7. `EVENT_RENDER_BREAK` nutzt dasselbe Logging wie `EVENT_RENDER_ERROR`: Der
   Fehler wird danach immer über `EVENT_ERROR` gemeldet; ohne
   `EVENT_ERROR`-Listener erfolgt das Default-Logging mit `console.error`.
   Ein `BREAK`-Listener gestaltet nur die Darstellung.
8. Folgefehler bei der Fehlerausgabe im DOM oder bei der Veröffentlichung von
   `EVENT_RENDER_BREAK` werden über `EVENT_ERROR` gemeldet. Es gibt keinen
   weiteren Versuch, den Fehler im DOM darzustellen, und keinen weiteren
   Abbruch. Der ursprüngliche Fehler bleibt der unveränderte Wert, der
   `EVENT_RENDER_BREAK` übergeben wird.
9. Mit dem Listener geht die Verantwortung für die Darstellung auf ihn über
   (allgemeiner Grundsatz für Events, siehe `manuals/events.md`); das Logging
   bleibt bei `EVENT_ERROR`. Listenerfehler folgen dem
   bestehenden `Composer.emit`-Vertrag; darüber hinaus kennt die Runtime keinen
   Fallback.
10. Noch ausstehende Batches der Queue werden nicht verarbeitet und nicht
    zurückgeschrieben; ihre Kandidaten erzeugen weder Zyklen noch Events.
    Spätere Aufrufe von `Composer.render` werden danach normal eingereiht und
    verarbeitet.

## 6. Teilnehmer und `EVENT_RENDER_END`

`EVENT_RENDER_END` erhält ein neues Array mit der vollständigen Liste aller
Knoten, die der Renderzyklus angefasst hat: in Reihenfolge ihrer ersten
Berührung und ohne Duplikate nach Knotenidentität. Dazu gehören:

- jeder erreichte Kandidat, der vor Filterung oder Verarbeitung durch `START`
  oder `NEXT` gemeldet wurde, auch Condition-Marker und aufgeteilte
  Text-Nodes sowie Kandidaten, die beim Filter ausscheiden oder deren
  Bearbeitung fehlschlägt;
- die vom Renderer erzeugten Fehlerausgaben, also `<error>`-Platzhalter, und der
  als Anzeigeknoten genutzte Text-Node;
- beim erfolgreichen Restore der erreichte Platzhalter und die zur
  Verarbeitung erreichte neue Instanz; scheitert der Restore vorher, wird keine
  nicht erreichte neue Instanz aufgenommen.

Mehrfache Berührungen desselben Knotens erzeugen keinen weiteren Eintrag. Das
Array dokumentiert Teilnahme, nicht erfolgreiches Rendern oder Mounting. Die
Mount-Events beschreiben den eigenen Mount-Lifecycle; die Renderteilnahme
allein macht einen Knoten nicht zum Mountkandidaten.

Nach einem Abbruch gibt es kein `EVENT_RENDER_END` und damit keine Liste.

## 7. Mounting

Das automatische Mounting ist ein Unter- beziehungsweise Folgeprozess des
Renderings und der zweite Schritt eines Renderzyklus. Am Ende des initialen
`_render`-Aufrufs wird es für den begonnenen Zyklus als Batch gestartet. Die
Renderteilnahme allein begründet keinen Mountanspruch; ein Batch ohne geeignete
Elemente erzeugt keinen Mount-Lifecycle. Es gibt keinen Mount-Lock.

Nach einem Abbruch findet kein Mounting statt.

Mounting behandelt seine Fehler eigenständig über seine Mount-Events und
propagiert sie nicht an den Renderprozess. Ein so behandelter Mountfehler löst
deshalb weder `EVENT_RENDER_ERROR` noch `EVENT_RENDER_BREAK` aus. Fehlerausgabe
und Logging folgen dem Mount-Fehlervertrag.

## 8. Abnahme

- Ein einzelner zulässiger Kandidat erzeugt genau ein `START` und ein `END`;
  weitere Kandidaten und rekursiv erreichte Knoten erzeugen `NEXT` vor ihrer
  jeweiligen Filterung.
- Ein von Anfang an außerhalb des Bodys liegender Knoten wird beim Einreihen
  gefiltert und erzeugt weder Auftrag noch Zyklus. Ein nach dem Einreihen
  entfernter Knoten erzeugt einen Zyklus und erscheint in `END`, wird aber
  nicht gerendert oder allein aufgrund seiner Teilnahme gemountet.
- Auch bei ausschließlich ignorierten Kandidaten folgt auf `START` genau ein
  `END`. Ohne Kandidaten entstehen keine Render-Events.
- Ein Filter- oder Restore-Fehler folgt auf die Registrierung seines
  Kandidaten; der Kandidat erscheint in `END`, und weitere Kandidaten werden
  bearbeitet.
- Der Listener von `EVENT_RENDER_ERROR` erhält genau zwei Argumente ohne
  Anzeigeknoten und drei mit Anzeigeknoten; der Fehlerwert bleibt unverändert.
- `END` enthält jeden angefassten Knoten, einschließlich erzeugter
  Fehlerausgaben, genau einmal in Reihenfolge der ersten Berührung.
- Beim erfolgreichen Restore stehen Platzhalter und zur Verarbeitung erreichte
  neue Instanz in `END`; beim fehlgeschlagenen Restore erscheint keine nicht
  erreichte Instanz.
- Mount-Events liegen innerhalb des Renderzyklus, sofern Mounting stattfindet;
  `END` folgt nach dem Mounting.
- Das automatische Batch-Mounting wird für den begonnenen Zyklus gestartet.
  Ein Batch ohne geeignete Elemente erzeugt keinen Mount-Lifecycle. Scheitert
  der erste Kandidat mit einem gewöhnlichen Renderfehler und wird ein weiterer
  Kandidat erfolgreich gerendert, wird gemountet.
- Ein im Mounting behandelter Mountfehler wird weder als `RENDER_ERROR` noch
  als `BREAK` gemeldet und nicht an den Renderprozess propagiert.
- Ein Runtime-Fehler beendet den Batch sofort: Der erste Catch speichert den
  Fehlerwert in `context.abort`; rekursive Aufrufe werfen nur weiter. Es gibt
  genau ein `BREAK` je abgebrochenem Zyklus, kein `END`, kein `RENDER_ERROR` für
  den Abbruch und kein Mounting. Der initiale Aufruf wirft den Fehler nicht
  nach außen.
- Auch `null`, `undefined` und andere Werte sind gültige Abbruchursachen; das
  Signal ist die Anwesenheit von `abort`, nicht seine Truthiness.
- Ein DOM-Fehler bei der Fehlerausgabe führt zu `BREAK` mit dem DOM-Fehler als
  Ursache.
- Beim Abbruch wird der Body immer geleert und mit einem `<error>`-Element
  überschrieben, auch bei vorhandenem Fehlerzustand und auch bei einem Zyklus mit
  ausschließlich Kandidaten außerhalb des Bodys. Das Metadatenobjekt des Bodys
  wird nur auf `error` gesetzt, wenn es nicht `null` ist.
- `BREAK` erhält nur Fehler und Fehlerausgabe des Bodys; das Logging
  entspricht dem von `RENDER_ERROR`: danach immer `EVENT_ERROR`.
- Folgefehler bei Fehlerausgabe oder Veröffentlichung von `BREAK` werden über
  `EVENT_ERROR` gemeldet, ohne weiteren DOM-Versuch.
- Ein werfender `EVENT_RENDER_BREAK`-Listener folgt dem `Composer.emit`-Vertrag
  und löst keinen weiteren Fallback der Runtime aus.
- Nach einem Abbruch werden ausstehende Batches weder verarbeitet noch in die
  Queue zurückgeschrieben und erzeugen keine Render-Events. Spätere
  `Composer.render`-Aufrufe werden normal eingereiht. Bei gewöhnlichen Fehlern
  bleiben ausstehende Batches unberührt.
- Ein `Composer.render`-Aufruf während eines laufenden Zyklus erweitert dessen
  Batch nicht und startet keinen verschachtelten Zyklus.
- Synchrone Argument- und Selektorfehler, Queue-Deduplizierung, FIFO-Reihenfolge,
  Fehleridentität und Fortsetzung des Batches bei gewöhnlichen Renderfehlern
  gelten wie beschrieben.

## 9. Nicht-Ziele

- Keine eigenen Restore-Regeln; sie stehen in `composer-render-error.md`.
- Keine Ausweitung des tatsächlichen Renderings auf Knoten außerhalb des Bodys.
- Kein Mounting allein aufgrund der Renderteilnahme. Der Mount-Fehlervertrag ist
  eigenständig und nicht Teil dieses Vertrags.
