# Sollvertrag: Renderfehler, Fehlerplatzhalter und Wiederherstellung

## 1. Geltungsbereich

Dieser Vertrag beschreibt das Verhalten von `Composer.render` und dem
automatischen Renderpfad für fehlgeschlagene Rendering-Arbeit.

Verbindlich gelten:

- `Composer.render` rendert ausschließlich Knoten, die zu Beginn der
  Verarbeitung innerhalb von `document.body` enthalten sind. Knoten außerhalb
  des Bodys werden beim Einreihen gefiltert.
- CSS-Selektoren werden gegen das Dokument aufgelöst.
- Der Head, getrennte Knoten, noch nicht eingefügte Teilbäume und
  `DocumentFragment`-Inhalte bilden keinen besonderen Direkt- oder Fehlerpfad.
  Sie werden beim Einreihen gefiltert und nicht gerendert.
- Knoten, die nach dem Einreihen und vor der asynchronen Verarbeitung den Body
  verlassen, werden nach ihrer Ereignisregistrierung übersprungen und bleiben
  Teilnehmer des Zyklus.
- Mountfehler erhalten eine eigene Fehlerbehandlung und Fehlerausgabe durch den
  Mountprozess; siehe `composer-mount.md`. Direkte Compose-Aufrufe und sonstige
  Anwendungsfehler erhalten keinen neuen Renderfehlerplatzhalter-Vertrag.
- Bestehende Ressourcen-Caches, Named Application Modules, Object Publication,
  View-/Application-Scope und Composite-Skripte werden nicht durch einen
  Wiederversuch zurückgesetzt.
- Die Darstellung bleibt ES2015-kompatibel, nutzt kein Framework, keinen
  Transpiler und keine Custom-Elements-Registrierung.

Niemals eingefügte Knoten werden nicht gerendert und erzeugen keine
Render-Metadaten. Es gibt keinen synchronen Direktpfad für nicht verbundene
Knoten.

## 2. Öffentliche Argumentregeln

`Composer.render(selector)` akzeptiert:

- einen unterstützten DOM-Knoten; oder
- einen CSS-Selektorstring.

Weitere Regeln:

- Andere Argumenttypen werfen direkt `TypeError`.
- Ungültige CSS-Selektoren werfen direkt `SyntaxError`.
- `undefined`, ausgelassene Argumente und leere Strings planen keinen Auftrag.
- Selektoren ohne Treffer erzeugen keinen Renderzyklus. Knoten außerhalb des
  Bodys werden beim Einreihen gefiltert und erzeugen ebenfalls keinen Zyklus.
- Öffentliche Node-Arrays sind nicht zulässig.
- Batches bleiben FIFO-geordnet, dedupliziert und asynchron.
- Fehler während der Verarbeitung folgen den Fehlerklassen in Abschnitt 4.
  Ein behandelter Fehler wird nicht automatisch wiederholt und nicht
  zusätzlich nach außen weitergeworfen. Synchrone Argument- und Selektorfehler
  vor dem Einreihen sind davon unberührt.

## 3. Begriffe

| Begriff | Bedeutung |
| --- | --- |
| Origin | Bei der normalen Kandidatenverarbeitung der Knoten, in dessen Verarbeitungskontext der Fehler auftritt; nie der spätere Platzhalter oder ein Elternknoten. |
| Fehlerplatzhalter | Vom Renderer erzeugtes `<error>`-Element mit literalem Fehlertext und gegebenenfalls der ursprünglichen ID. |
| Nicht wiederherstellbare Fehlerdarstellung | Statische Fehlerausgabe für einen Fehler, bei dem die Runtime kein zuverlässiges Wiederherstellungs-Metadatenobjekt einrichten konnte. Sie löst keinen Retry aus. |
| Anzeigeknoten | Der für die Fehlerdarstellung vorbereitete Knoten: das erzeugte `<error>`-Element oder bei einem Textfehler der ursprüngliche Text-Node. |
| Template | Vollständige deklarative Vorlage des Originalelements vor zerstörerischen Änderungen: Attribute und Teilbaum. |
| Wiederherstellung | Ersetzen eines Platzhalters durch eine neue Elementinstanz aus dem Template und normaler Erst-Render; beim Body Wiederherstellung aus dem Template unter Beibehaltung seiner Identität. |
| Auswertungskontext | Bereits gespeicherte äußere Variablen, insbesondere Iterationsvariablen. |

Ein normales Anwendungs-`<error>` wird nicht allein durch seinen Tag-Namen als
Runtime-Platzhalter erkannt. Eine Wiederherstellung setzt passende interne
Runtime-Metadaten voraus.

Kombinationen mit Metadaten haben folgende Bedeutung:

| Kombination | Bedeutung |
| --- | --- |
| `<error>` mit Platzhaltermetadaten | Wiederherstellbarer generierter Fehlerknoten |
| `<error>` mit Metadateneintrag `null` | Statische, nicht wiederherstellbare Fehlerdarstellung |
| `document.body` mit Metadateneintrag `null` | Initial fehlgeschlagener, ignorierter Body; auch seine Nachfahren werden nicht gerendert |
| `document.body` mit truthy `object.error` | Fehlgeschlagener, bereits initialisierter Body; Wiederherstellung aus seinem Template bei einem späteren Renderauftrag |
| `document.body` nach Abbruch | Im DOM immer überschrieben; Metadaten nur bei vorhandenem, nicht-`null`-Objekt mit `object.error` markiert (Abschnitt 6.4) |
| Text-Node mit truthy `object.error` | Fehlgeschlagener Textausdruck, am Original wieder auswertbar |
| Text-Node mit Metadateneintrag `null` | Statische, nicht wiederherstellbare Fehlerdarstellung |
| Sonstiges Element mit truthy `object.error` | Fehlgeschlagener, nicht ersetzter Knoten |
| Metadateneintrag `null` | Explizit ignorierter Knoten oder statische, nicht wiederherstellbare Fehlerdarstellung |

Die Fehlerursache selbst wird nicht in den Metadaten gespeichert.
Der Wert von `object.error` kennzeichnet den Fehlerzustand durch Truthiness;
ein Objekt darf zusätzlich interne Daten für dessen Wiederherstellung tragen.

## 4. Fehlergrenzen und Originalwerte

Ein abgefangener Renderfehler bleibt der unveränderte geworfene Wert:

- `Error` wird nicht künstlich in ein anderes `Error`-Objekt verpackt.
- `null`, `undefined`, primitive Werte und Objektwerte bleiben identisch.
- Fehler eines Textausdrucks werden nicht auf das Elternelement ausgeweitet.
- Fehler zwischen Textausdrücken und Render-/Mounting bleiben getrennt.
- Ein normal zurückgegebenes `Error`-Objekt ist kein geworfener Fehler.

Ein Kandidat wird vor Filterung, Wiederherstellung und Verarbeitung durch
`EVENT_RENDER_START` oder `EVENT_RENDER_NEXT` gemeldet. Anschließende Fehler,
auch im Vor-Filter, werden über `EVENT_RENDER_ERROR` gemeldet. Das Fehlerereignis
übergibt den Anzeigeknoten, nicht den Origin. Ein für die Fehlerausgabe
erzeugter Platzhalter gehört als vom Renderzyklus angefasster Knoten zu
`EVENT_RENDER_END` (Abschnitt 10.1); ein fehlgeschlagener
Text-Node bleibt selbst Origin.

Die Fehlergrenze liegt im Catch von `_render`: Der Renderer übergibt den
unveränderten Fehler und den Origin zur Fehlerausgabe an das Logging- und
Event-Management der Runtime. Diese Komponenten erfüllen ihren Auftrag
eigenständig; ihre Fehler sind keine neuen Renderfehler. Ein Stringifizierungsfehler
auf dem Weg zur Fehlerausgabe wird zuerst gemeldet und anschließend der
ursprüngliche Renderfehler. Die Fehlerbehandlung startet keinen rekursiven
Renderfallback.

Es gibt zwei Fehlerklassen mit je eigenem Meldungspfad (Abschnitt 5):

- Ein gewöhnlicher Kandidatenfehler wird dem Kandidaten zugeordnet, in dessen
  Verarbeitung er auftritt, über `EVENT_RENDER_ERROR` gemeldet und bricht den
  Batch nicht ab; die übrigen Kandidaten werden weiterverarbeitet.
- Ein Abbruchfehler beendet den Batch und den Zyklus und wird über
  `EVENT_RENDER_BREAK` gemeldet. Dazu gehören jeder Fehler, den `_render` nicht
  anderweitig behandelt, und Fehler beim Zugriff auf den DOM während der
  Fehlerausgabe (Abschnitt 11). Der Origin der Fehlerausgabe ist dann der Body.
  Der Ablauf (`context.abort`, Rethrow, Mounting, Queue) steht in
  `composer-render-events.md`, Abschnitt 5.

Das automatische Batch-Mounting wird am Ende des initialen Renderaufrufs eines
nicht abgebrochenen Zyklus gestartet; ein Mountfehler macht das Rendering nicht
rückgängig.

## 5. Listener und Verantwortlichkeit

### 5.1 `EVENT_RENDER_ERROR`

Das Ereignis meldet:

```javascript
Composer.listen(Composer.EVENT_RENDER_ERROR, function(event, error, errorNode) {
    // error ist der unveränderte ursprüngliche Fehler
    // errorNode ist der Anzeigeknoten, falls übergeben
});
```

Der Renderer übernimmt die grundlegende Fehlerdarstellung bei Fehlern während
der Kandidatenverarbeitung und erstellt sie nach Möglichkeit vor dem Ereignis.
Ein registrierter Listener kann auf dieser Darstellung aufbauen und sie nach
eigenen Anforderungen gestalten. Das dritte
Argument ist das erzeugte `<error>`-Element oder bei Textfehlern der
beschriebene Text-Node. Konnte keine Darstellung erstellt werden, wird es
nicht übergeben: Der Listener wird dann mit genau zwei Argumenten
`(event, error)` statt mit drei Argumenten `(event, error, errorNode)` aufgerufen.
Ein deklariertes drittes Funktionsargument hat zwar den Wert `undefined`,
`arguments.length` ist jedoch `2`, nicht `3`. Der tatsächliche Origin bleibt
für Fehlergrenze und Render-Endteilnahme relevant, ist aber kein Argument
dieses Ereignisses.

Der Listener ist nur für die Darstellung zuständig, nicht für das Logging. Die
Protokollierung des ursprünglichen Fehlers erfolgt unabhängig von seiner
Registrierung über `EVENT_ERROR` (Abschnitt 5.3).

Der Rückgabewert des Listeners ist irrelevant. Listenerfehler folgen dem
bestehenden `Composer.emit`-Vertrag.

### 5.2 `EVENT_RENDER_BREAK`

Das Ereignis meldet den Abbruch eines Renderzyklus durch einen Abbruchfehler
(Abschnitt 4) und ersetzt in diesem Fall `EVENT_RENDER_END`:

```javascript
Composer.listen(Composer.EVENT_RENDER_BREAK, function(event, error, errorNode) {
    // error ist der unveränderte Fehler, der den Abbruch verursacht hat
    // errorNode ist das <error>-Element im Body, falls es erstellt wurde
});
```

Es meldet nur den Fehler und die Fehlerausgabe des Bodys, keine Teilnehmer. Ist
keine Fehlerausgabe entstanden, wird der Listener mit genau `(event, error)`
aufgerufen. Für den Abbruch gibt es kein `EVENT_RENDER_ERROR`. Ein registrierter
Listener kann die Darstellung wie bei `EVENT_RENDER_ERROR` gestalten; das
Logging erfolgt wie dort nach Abschnitt 5.3 über `EVENT_ERROR`. Folgefehler bei der Fehlerausgabe im DOM
oder bei der Veröffentlichung werden über `EVENT_ERROR` gemeldet, ohne weiteren
Darstellungsversuch (Abschnitt 5.4). Der Rückgabewert des Listeners ist
irrelevant; Listenerfehler folgen dem bestehenden `Composer.emit`-Vertrag.

### 5.3 `EVENT_ERROR` und Logging

Darstellung und Protokollierung sind getrennt: `EVENT_RENDER_ERROR` gestaltet
die Fehlerdarstellung, `EVENT_ERROR` meldet Fehlerwerte zur Protokollierung.

Für Fehler während der Kandidatenverarbeitung wird die grundlegende
Fehlerdarstellung unabhängig von der Listenerregistrierung nach Möglichkeit
vorbereitet. Anschließend gilt:

1. `EVENT_RENDER_ERROR` wird ausgelöst; ein registrierter Listener kann die
   Darstellung anpassen. Seine Existenz hat keinen Einfluss auf die
   Protokollierung.
2. Der ursprüngliche Fehler wird immer über `EVENT_ERROR` gemeldet.
3. Nur wenn kein `EVENT_ERROR`-Listener registriert ist, übernimmt das interne
   Default-Logging mit `console.error(error)`.

Ein Stringifizierungsfehler wird nach Abschnitt 5.4 gemeldet.

Beim Abbruch (`EVENT_RENDER_BREAK`) gilt dasselbe mit dem `BREAK`-Listener an
Stelle des `EVENT_RENDER_ERROR`-Listeners; das Fehlerereignis und die
Fehlerausgabe beziehen sich auf den Body.

```text
Renderfehler
    |
    v
Grundlegende Fehlerdarstellung vorbereiten
    |
    +-- Stringifizierungsfehler? --> EVENT_ERROR(Stringifizierungsfehler)
    |                       |
    |                       +-- kein EVENT_ERROR-Listener
    |                               --> console.error(Stringifizierungsfehler)
    |                   Darstellung mit "Unknown error" weiter vorbereiten.
    |
    +-- DOM-Fehler bei der Ausgabe? --> Abbruch (EVENT_RENDER_BREAK, Abschnitt 11)
    v
EVENT_RENDER_ERROR(ursprünglicher Fehler[, errorNode])
    |
    v
EVENT_ERROR(ursprünglicher Fehler)
    |
    +-- EVENT_ERROR-Listener vorhanden?
            |
            +-- ja --> Listener übernimmt die Protokollierung
            |
            +-- nein --> console.error(ursprünglicher Fehler)
```

| Situation | Verhalten |
| --- | --- |
| Kein `EVENT_ERROR`-Listener | Grundlegende Fehlerdarstellung; `EVENT_RENDER_ERROR` (Listener optional); `EVENT_ERROR`; Standard-`console.error(error)` |
| `EVENT_ERROR`-Listener vorhanden | Grundlegende Fehlerdarstellung; `EVENT_RENDER_ERROR` (Listener optional); `EVENT_ERROR`; kein `console.error` |
| Abbruch, kein `EVENT_ERROR`-Listener | Body-Fehlerdarstellung; `EVENT_RENDER_BREAK` (Listener optional); `EVENT_ERROR`; Standard-`console.error(error)` |
| Abbruch, `EVENT_ERROR`-Listener vorhanden | Body-Fehlerdarstellung; `EVENT_RENDER_BREAK` (Listener optional); `EVENT_ERROR`; kein `console.error` |

Nur die Existenz eines `EVENT_ERROR`-Listeners unterdrückt das Default-Logging.
Ein `EVENT_RENDER_ERROR`- oder `EVENT_RENDER_BREAK`-Listener unterdrückt weder
`EVENT_ERROR` noch `console.error`. Wer in einem solchen Listener zusätzlich
selbst protokolliert, verantwortet die Doppelmeldung. Eine Listenerfunktion kann den Erfolg des
laufenden Renderzyklus nicht beeinflussen.

### 5.4 Folgefehler und Sichtbarkeitsreihenfolge

Ein Stringifizierungsfehler auf dem Weg zur Fehlerausgabe wird als primär
sichtbarer Fehler über `EVENT_ERROR` gemeldet. Danach wird der ursprüngliche
Renderfehler über `EVENT_RENDER_ERROR` gemeldet:

```text
EVENT_ERROR(Stringifizierungsfehler)
EVENT_RENDER_ERROR(ursprünglicher Fehler[, errorNode])
```

`EVENT_RENDER_ERROR` wird je Fehlerbehandlung höchstens einmal für den
ursprünglichen Renderfehler ausgelöst. Die anschließende Meldung des
ursprünglichen Fehlers über `EVENT_ERROR` ist ein separater Logging-Schritt
nach Abschnitt 5.3, keine Meldung eines Folgefehlers. Fehler von Listenern
folgen dem bestehenden `Composer.emit`-Vertrag.

Beim Abbruch werden Folgefehler bei der Fehlerausgabe im DOM und bei der
Veröffentlichung von `EVENT_RENDER_BREAK` über `EVENT_ERROR` gemeldet, ohne
weiteren Darstellungsversuch im DOM und ohne weiteren Abbruch.

## 6. Fehlerdarstellung

### 6.1 Vorbereitung

Bei Fehlern während der Kandidatenverarbeitung bereitet die Runtime unabhängig
von registrierten Renderfehler-Listenern nach Möglichkeit eine Fehlerdarstellung
vor:

| Origin | Vorbereitung |
| --- | --- |
| Element | Neues `<error>` mit vorhandener Original-ID |
| Condition-Marker oder dessen Ausgabe | Sichtbares Condition-Element zuerst entfernen; `<error>` an Stelle des Markers |
| Text-Node | Originaler Text-Node mit literalem Fehlertext |
| `document.body` | Body und vorhandene ID behalten, alle anderen Attribute und Kinder entfernen; neues `<error>` mit Fehlertext als Kind einfügen |
| Nicht mehr im Body enthaltener Knoten | Kein Fehlerknoten |
| Fehlgeschlagener DOM-Austausch | Kein Fehlerknoten; Abbruch (Abschnitt 11) |

Der Fehlertext wird immer mit `textContent` erzeugt. HTML, `{{...}}` und Script-
Fragmente bleiben wörtlich und werden nicht ausgewertet oder ausgeführt.

Vor der Darstellung wird der Fehlertext mit `String(error)` bestimmt. Falls das
fehlschlägt, wird der genaue Fallbacktext `"Unknown error"` verwendet; der
Stringifizierungsfehler wird nach Abschnitt 5.4 gemeldet. Scheitert die
Ausgabe im DOM, ist das ein Abbruchfehler (Abschnitt 11).

### 6.2 Elemente

Für ein verbundenes Element mit austauschbarem Elternknoten und zuverlässigen
Wiederherstellungsdaten gilt:

1. Den Originalwert für den Fehlertext bestimmen.
2. Ein neues `<error>`-Element erzeugen.
3. Nur eine vorhandene ID mit ihrem Wert übernehmen.
4. Das Originalelement an seiner Position ersetzen.
5. Wiederherstellungsmetadaten am Platzhalter registrieren. Scheitert der
   Austausch, werden keine Metadaten angelegt (Abschnitt 11.1).
6. `EVENT_RENDER_ERROR(originaler Fehler, Fehlerplatzhalter)` auslösen.
7. Den ursprünglichen Fehler über `EVENT_ERROR` melden (Abschnitt 5.3).

Schlägt ein Schritt der Fehlerausgabe im DOM fehl, gilt Abschnitt 11 (Abbruch).

Eine Ersatz-ID oder andere Originalattribute werden nicht erzeugt bzw.
übernommen. Insbesondere werden `composite`, `condition`, `iterate`, `events`,
`render`, `import`, `output` und andere ausführbare Deklarationen nicht auf den
Platzhalter übertragen. Die vollständige Deklaration bleibt nur im Template.

Das Originalelement und seine Nachfahren werden entfernt und nicht gemountet.
Bereits erfolgreich gerenderte Nachfahren behalten durch diesen Fehler keinen
Mountanspruch.

Kann bei einem Fehler während des initialen Renderns kein zuverlässiges
Metadatenobjekt einschließlich vollständigem Template und erforderlichem
Auswertungskontext eingerichtet werden, ist das erzeugte `<error>` eine
nicht wiederherstellbare Fehlerdarstellung. Es erhält keine
Platzhaltermetadaten, wird nicht gemountet und bei späteren Renderaufträgen
nicht wiederhergestellt. Das gilt auch dann, wenn ein Template vor dem Fehler
vorläufig geklont werden konnte: Ein Template allein begründet keinen Retry.

### 6.3 Text-Nodes

Ein Text-Node wird nicht ersetzt:

- Das Elternelement bleibt erhalten.
- Fehlertext wird über `textContent` gesetzt.
- Bei zuverlässig eingerichteten Metadaten bleiben Expression-/Condition-
  Informationen für spätere Auswertung erhalten.
- Fehlerhafte Deklarationsausdrücke übernehmen den Fehler nicht als Wert.
- Spätere Ausdrücke desselben verbundenen Batches werden weiter verarbeitet.
- Bei einer später erfolgreichen Condition-Auswertung bleibt der bestehende
  Fehler-/Markermechanismus erhalten.

Ist bei einem Fehler während des initialen Renderns kein zuverlässiges
Metadatenobjekt für den Text-Node eingerichtet, bleibt dessen Fehlertext
literal und nicht wiederherstellbar. Der Node wird nicht erneut ausgewertet
oder gemountet. Ein späterer Renderauftrag für einen Text-Node mit
Metadateneintrag `null` löst keinen Retry aus. Diese Regel ändert nicht das
Verhalten eines Textausdrucks, dessen reguläre Metadaten bereits zuverlässig
eingerichtet wurden und dessen spätere Auswertung fehlschlägt.

### 6.4 `document.body`

Die Fehlerdarstellung erfolgt unabhängig von registrierten Renderfehler-Listenern
innerhalb des Bodys:

- Der Body wird durch Setzen von `body.textContent` auf einen leeren String
  geleert.
- Ein vorhandenes `id`-Attribut bleibt mit seinem zum Fehlerzeitpunkt aktuellen
  Wert am Body erhalten, auch wenn dieser leer ist. Ist kein `id`-Attribut
  vorhanden, wird keines angelegt. Alle anderen Body-Attribute werden entfernt,
  da sie den Fehler ausgelöst haben können.
- Ein neues `<error>`-Element wird als Kind des Bodys eingefügt und enthält
  den Fehlertext als `textContent`. Es erhält keine Kopie der Body-ID.
- Das `<error>`-Element ist kein Wiederherstellungsplatzhalter.
- Der Body behält seine Identität und seinen MutationObserver. Bei vorhandenem
  Metadatenobjekt überwacht dieser im Fehlerzustand die bereinigten Referenzen:
  die zum Fehlerzeitpunkt vorhandene ID und die Abwesenheit aller übrigen
  statischen Attribute. Der Observer stellt entfernte Originalattribute nicht
  wieder her. Ohne Metadatenobjekt erfolgt keine Attributkorrektur.
- Entfernte Kinder durchlaufen normalen Cleanup.
- Schlägt das initiale Rendern des Bodys fehl, erfolgt keine Wiederherstellung
  der entfernten Attribute und Inhalte. Der Body erhält den Metadateneintrag
  `null` und wird einschließlich seiner Nachfahren ignoriert. Auch später
  eingefügte Kinder werden weder durch Observer-Meldungen noch durch direkte
  oder übergeordnete Renderaufträge verarbeitet.
- Schlägt ein späteres Rendern des bereits initialisierten Bodys fehl, wird
  sein reguläres Metadatenobjekt mit einem truthy `object.error` markiert. Die
  ursprünglichen Referenzen für Attribute und statische Attribute bleiben für
  den Retry erhalten. Im Fehlerzustand neu registrierte statische Attribute
  werden beim erfolgreichen Retry anhand des wiederhergestellten und
  gerenderten Bodys erfasst. Ein späterer Renderauftrag für den Body stellt
  ihn aus seinem ursprünglichen
  Template wieder her und rendert ihn erneut. Dabei werden die ursprünglichen
  Attribute des Templates wiederhergestellt und zwischenzeitlich hinzugefügte
  Attribute entfernt. Entfernte Kinder werden als neue DOM-Instanzen angelegt;
  der Body selbst bleibt erhalten.
- Die Behebung der Fehlerursache oder eine Observer-Meldung allein löst keine
  Wiederherstellung aus. Nach einem späteren Fehler des bereits initialisierten
  Bodys können neu eingefügte Kinder unabhängig davon gerendert werden.
- Bei einem Abbruch (`EVENT_RENDER_BREAK`) wird der Body nach derselben
  Darstellung behandelt, mit dem Abbruchfehler als Fehlertext. Er wird immer
  überschrieben, auch wenn der Body bereits einen Fehlerzustand im DOM hat. Das
  Metadatenobjekt wird nur dann mit einem truthy `object.error` markiert, wenn
  es vorhanden und nicht `null` ist; der Eintrag `null` bleibt `null`. Der
  Body erhält beim Abbruch kein `EVENT_RENDER_ERROR`.

## 7. Platzhalter-Metadaten und Observer

Ein Platzhalter besitzt eine eindeutige Serial und eigene Metadaten. Er kann
mindestens folgende Informationen tragen:

- Erkennung als Runtime-Platzhalter;
- Platzhalterreferenz und Serial;
- vollständiges Originaltemplate;
- vorhandenen äußeren Auswertungskontext;
- erzeugenden Renderzyklus.

Nicht wiederherstellbare Fehlerdarstellungen besitzen keine
Platzhaltermetadaten. Ihr Metadateneintrag `null` hält sie von weiterer
Runtime-Auswertung und Wiederherstellung ausgeschlossen; sie bleiben dennoch
als statische Fehlerausgabe sichtbar.

Der Platzhalter ist inert:

- Seine Einfügung löst keinen Wiederanlauf aus.
- Sein Text wird nicht als Expression ausgewertet.
- Seine Textkinder werden nicht gemountet oder normal gebunden.
- Änderungen seines Literaltexts lösen keinen Observer-Retry aus.
- Die üblichen Added-/Removed-/Moved-Meldungen für andere Knoten bleiben erhalten.
- Platzhaltermetadaten dürfen nicht mit `null` markiert werden.

Wird ein Platzhalter entfernt, werden Metadaten, Template und Kontext über den
üblichen Cleanup freigegeben. Verschiebungen innerhalb des Bodys sind keine
Entfernung und dürfen die Wiederherstellungsdaten nicht löschen.

## 8. Wiederherstellung

### 8.1 Auslöser

Eine Wiederherstellung erfolgt nur in einem späteren normalen Renderzyklus:

- über die erhaltene Platzhalter-ID;
- über die direkte Platzhalterreferenz;
- über das Rendern eines übergeordneten Bereichs.

Für den bereits initialisierten Body nach einem späteren Renderfehler erfolgt
die Wiederherstellung bei einem späteren Renderauftrag für den Body selbst;
sein `<error>`-Kind ist kein Wiederherstellungsplatzhalter. Ein Fehler beim
initialen Body-Rendern begründet keine Wiederherstellung.

Die Behebung der Fehlerursache selbst und Observer-Meldungen lösen keinen
Wiederanlauf aus.

Ein Tag-, Klassen-, Attribut- oder anderer Originalselektor trifft den
Platzhalter nicht, wenn er nicht zu `<error>` passt. `section#sample` trifft
`<error id="sample">` nicht.

Eine alte Referenz auf das entfernte Originalelement wird nicht umgeleitet.
Sie wird als losgelöst oder nicht zum Body gehörend behandelt und
im Body-Pfad ignoriert.

Tritt während des initialen Renderns ein Fehler auf, bevor ein zuverlässiges
Metadatenobjekt mit vollständigem Template und erforderlichem Kontext
eingerichtet ist, wird keine Wiederherstellung angeboten. Die Fehlerausgabe
bleibt als statische `<error>`-Darstellung beziehungsweise als wörtlicher
Text-Node bestehen, wird nicht gemountet und bei späteren Renderaufträgen
ignoriert. Ein vorläufiges Template allein reicht nicht aus.

### 8.2 Reihenfolge

Ein Platzhalter wird bei seiner Entnahme vor der Filterung durch
`EVENT_RENDER_START` oder `EVENT_RENDER_NEXT` registriert. Die Wiederherstellung
erfolgt vor Customizing und Attributinitialisierung:

1. Prüfen, dass der Platzhalter nicht im erzeugenden Renderzyklus entstand.
2. Eine neue Elementinstanz aus dem vollständigen Template klonen.
3. Den gespeicherten äußeren Auswertungskontext aktivieren.
4. Den Platzhalter an seiner DOM-Position ersetzen.
5. Platzhaltermetadaten entfernen.
6. Serial und Metadaten auf die neue Instanz umstellen.
7. Die neue Instanz durch `EVENT_RENDER_NEXT` registrieren und normal
   initialisieren und weiterverarbeiten.

Beim wiederherstellbaren Body wird stattdessen der bestehende Body vor seiner
weiteren Renderverarbeitung einschließlich seiner Attribute und seines
Teilbaums aus seinem ursprünglichen Template wiederhergestellt. Der Body und
sein MutationObserver behalten ihre Identität; die Wiederherstellung registriert
keine neue Elementinstanz.

Es entsteht kein zusätzlicher öffentlicher Renderauftrag.
Wiederherstellung und bestehender Renderlauf teilen Traversal und Ereignisse.

### 8.3 Neuer DOM-Zustand

Die neue Instanz erhält erneut:

- Attribute und Expressions;
- Customizing;
- Conditions und Iterationen;
- Imports, Outputs und Elementskripte;
- DOM-Bindungen und Mounting.

Nicht übernommen werden:

- alte DOM-Listener;
- Mount-Markierungen;
- Restore-/Fehlerzustände;
- Timer und andere elementbezogene Laufzeitzustände;
- alte DOM-Instanzen oder ihre Referenzen.

Der Auswertungskontext bleibt erhalten. Scope-Workspaces werden nach Erfolg oder
Fehler vollständig auf den vorherigen Zustand zurückgesetzt. Geschwister,
verschachtelte Iterationen und andere Batches übernehmen keinen fremden Kontext.

Scheitert die neue Instanz erneut, erhält sie einen neuen Platzhalter. Es gibt
keinen Retry in derselben Transaktion, keine verschachtelte `<error>`-Kette und
keine automatische Retry-Schleife.

### 8.4 Template-Invariante

Die vollständige Vorlage muss vor zerstörerischen Runtime-Änderungen erfasst
werden. Das gilt auch für frühe Fehler bei:

- ID-Auswertung;
- Customizing;
- Attributvorbereitung;
- Composite-/Ressourcenverarbeitung;
- Condition-Initialisierung.

Ein Klon des erst nach dem Fehler beschädigten Elements ist kein gültiges
Template. Ein fehlendes Template ist eine Invariantenverletzung in composite-js.
Die frühe Erfassung garantiert jedoch nicht automatisch Wiederherstellbarkeit:
Scheitert die Einrichtung zuverlässiger Metadaten oder des zugehörigen
Kontexts, bleibt die Fehlerdarstellung nicht wiederherstellbar.

## 9. DOM-Lifecycle und Mounting

- Das Austauschen ist tatsächliches Entfernen, nicht Verstecken.
- Entfernte Originale werden bereinigt und gegebenenfalls undockt.
- Neue Instanzen werden normal gedockt, gemountet und gebunden.
- Named Application Modules behalten ihre Objektidentität; das alte DOM-Element
  erhält keine neue Bindung auf die neue Instanz.
- Condition-Ausgaben werden neu aufgebaut. Alte Ausgabereferenzen werden nicht
  wiederverwendet.
- Ein früher Observer-Cleanup darf keine wartende neue Instanz undocken oder
  deren Metadaten löschen.
- Fehlerknoten werden nicht gemountet.
- Weitere zulässige Batchteilnehmer werden bei gewöhnlichen Renderfehlern
  verarbeitet.
- Der initiale Renderaufruf startet am Ende das automatische Mounting als
  Batch. Ein Batch ohne geeignete Elemente erzeugt keinen Mount-Lifecycle.
- Das automatische Mounting behandelt seine Fehler eigenständig über seine
  Mount-Events und propagiert sie nicht an den Renderprozess. Ein behandelter
  Mountfehler löst weder `EVENT_RENDER_ERROR` noch `EVENT_RENDER_BREAK` aus. Die
  sichtbare Fehlerausgabe und das Logging folgen dem Mount-Fehlervertrag.
- Mounting ist der zweite Schritt eines nicht abgebrochenen Renderzyklus und
  folgt `composer-render-events.md`, Abschnitt 7; es gibt keinen Mount-Lock.
  Bei einem Abbruch (`EVENT_RENDER_BREAK`) findet kein Mounting statt.

## 10. Ereignisse

### 10.1 Teilnehmer und `EVENT_RENDER_END`

Der Ereignisvertrag und die vollständige Teilnehmerliste von
`EVENT_RENDER_END` stehen in `composer-render-events.md` (Abschnitte 4 und 6).
Für die Fehlerdarstellung gilt:

- Ein Kandidat wird vor Filterung, Restore und Verarbeitung durch `START` oder
  `NEXT` gemeldet; Fehler danach werden dem Kandidaten zugeordnet.
- Der Renderer erzeugte Fehlerausgaben (`<error>`-Platzhalter und der als
  Anzeigeknoten genutzte Text-Node) erscheinen zusätzlich zum fehlgeschlagenen
  Kandidaten in `EVENT_RENDER_END`: Die Liste enthält alles, was der Renderzyklus
  angefasst hat.
- Beim Wiederanlauf gehören der erreichte Platzhalter und nach erfolgreichem
  Restore die zur Verarbeitung erreichte neue Instanz zum Zyklus.
- Die Teilnahme belegt weder erfolgreiches Rendern noch einen Mountanspruch.
- Ein abgebrochener Zyklus endet mit `EVENT_RENDER_BREAK` ohne Teilnehmerliste.

### 10.2 Filterfehler

Der Vor-Filter entscheidet nach der Ereignisregistrierung, ob ein Kandidat
verarbeitet wird. Ein abgelehnter oder durch einen Filterfehler ausgeschiedener
Kandidat bleibt Teilnehmer und erscheint in `EVENT_RENDER_END`. Der Filterfehler
wird nach seiner Registrierung über `EVENT_RENDER_ERROR` gemeldet.

Filterfehler stoppen nicht die Bearbeitung der übrigen Kandidaten. Auch wenn
alle Kandidaten aussortiert werden, wird der begonnene Zyklus abgeschlossen.
Der vollständige Ereignisvertrag steht in `composer-render-events.md`.

## 11. Fehler im Fallback

### 11.1 DOM-Austausch oder Textzugriff

Scheitert bei der Fehlerausgabe der Zugriff auf den DOM, also die tatsächliche
Fallback-Ausgabe oder der DOM-Austausch, ist das ein Abbruchfehler. Der
DOM-Fehler ist die Abbruchursache und wird über `EVENT_RENDER_BREAK` gemeldet
(Abschnitte 4 und 5.2; Ablauf in `composer-render-events.md`, Abschnitt 5):

```text
Abbruch mit DOM-Fehler als Ursache
Body-Fehlerdarstellung
EVENT_RENDER_BREAK(DOM-Fehler[, errorNode])
```

Für den ursprünglichen Kandidatenfehler, dessen Ausgabe gescheitert ist, gibt
es dabei kein `EVENT_RENDER_ERROR`. Nicht eingefügte Platzhalter erhalten keine
verwaisten Metadaten. Der Fehler startet keinen rekursiven Fallback.

### 11.2 Entfernen eines Condition-Elements

Bei einem Fehler des Condition-Markers oder seiner Ausgabe wird das sichtbare
Condition-Element vor der Fehlerdarstellung entfernt. Scheitert das Entfernen,
ist das ein DOM-Fehler und damit ein Abbruchfehler nach Abschnitt 11.1:

- Das Entfernen wird nicht wiederholt.
- Der Zyklus wird mit `EVENT_RENDER_BREAK` beendet.
- Mounting wird nicht ausgeführt.

## 12. Abnahmekriterien

Neue oder bestehende Tests müssen mindestens folgende Bereiche abdecken:

| Bereich | Nachzuweisendes Verhalten |
| --- | --- |
| Elementaustausch | Original entfernt; genau ein `<error>` an derselben Position; nur vorhandene ID übernommen; keine ausführbaren Originalattribute übernommen |
| Wörtlicher Text | HTML, Expressions und Script-Fragmente werden nicht ausgewertet |
| Listener | Runtime erstellt die grundlegende Fehlerdarstellung vor dem Ereignis; der erreichte Renderfehler-Listener kann sie gestalten; der Originalfehler wird unabhängig davon über `EVENT_ERROR` gemeldet; `console.error` nur ohne `EVENT_ERROR`-Listener |
| Fehleridentität | Der ursprüngliche geworfene Wert bleibt unverändert; der tatsächliche Origin bleibt von der Ereignisargument-Auswahl getrennt |
| Anzeigeknoten | `<error>` für Element-, Condition- und Body-Fehler, ursprünglicher Text-Node bei Textfehlern; ohne Darstellung genau zwei Listenerargumente `(event, error)`, sonst drei |
| Observer | Platzhaltereinfügung/-textänderung löst keinen Retry, kein Mounting und keine Expression-Auswertung aus |
| Wiederanlauf | ID, Platzhalterreferenz und Elternbereich erzeugen eine neue Instanz |
| Selektoren | Originaltag-/Klassen-/Attributselektoren treffen den Platzhalter nicht |
| Neuer Zyklus | Keine Wiederholung im erzeugenden Zyklus; erneuter Fehler erzeugt stabilen neuen Platzhalter |
| Vorlage | Vollständige Vorlage auch bei frühen ID-, Customizing- oder Initialisierungsfehlern |
| Frühe Metadatenfehler | Wenn bei initialem Element- oder Text-Rendering kein zuverlässiges Metadatenobjekt samt erforderlichem Template/Kontext eingerichtet werden kann, bleibt die Fehlerausgabe statisch, wird nicht gemountet und spätere Renderaufträge lösen keinen Retry aus |
| Kontext | Äußere Iterationsvariablen bleiben erhalten, Sibling-/Batch-Lecks treten nicht auf |
| Lifecycle | Cleanup/Undock der Originale; neues Dock/Mount/Binding; Anwendungsobjektidentität erhalten |
| Mountfehler | Mount behandelt den Fehler über seine eigenen Events und propagiert ihn nicht; kein zusätzliches `EVENT_RENDER_ERROR`. Die Fehlerausgabe folgt dem Mount-Fehlervertrag |
| Ressourcen | JS-/CSS-Caches und Composite-Skripte folgen bestehenden Regeln |
| Conditions | Condition-Ausgaben werden neu aufgebaut; Marker-/Textfehler behalten die bestehenden Grenzen |
| Render-End | Teilnehmerliste und Meldung der Kandidaten nach `composer-render-events.md` (Abschnitte 4, 6, 8), einschließlich erzeugter Fehlerausgaben; beim erfolgreichen Retry Platzhalter und neue Instanz |
| Vor-Filter | Registrierung vor Filterung; abgelehnte und durch Fehler ausgeschiedene Kandidaten bleiben in `EVENT_RENDER_END`; Filterfehler folgen auf ihre Registrierung; auch bei ausschließlich aussortierten Kandidaten folgt `END` |
| Automatisches Mounting | Der initiale Aufruf startet das Batch-Mounting am Ende des Zyklus. Ein Batch ohne geeignete Elemente erzeugt keinen Mount-Lifecycle. Scheitert der erste Kandidat und wird ein weiterer erfolgreich gerendert, wird ebenfalls gemountet |
| Abbruch | Ablauf nach `composer-render-events.md` (Abschnitte 5 und 8); Body-Darstellung nach Abschnitt 6.4; Logging nach Abschnitt 5.3; Folgefehler nach Abschnitt 5.4 |
| Stringifizierung | Reihenfolge nach Abschnitt 5.4; Darstellung mit `Unknown error` |
| DOM-Fehler der Fehlerausgabe | Abbruch mit dem DOM-Fehler als Ursache (Abschnitt 11); kein `EVENT_RENDER_ERROR` für den ursprünglichen Fehler |
| Body | Body und vorhandene ID mit aktuellem Wert bleiben erhalten; alle anderen Attribute und Kinder werden entfernt, ein `<error>`-Kind ohne Kopie der Body-ID enthält den Fehlertext. Vorhandene, leere und fehlende ID bei initialem und späterem Fehler prüfen. Ohne Metadatenobjekt erfolgt keine Attributkorrektur; andernfalls schützt der Observer im Fehlerzustand die aktuelle ID und die Abwesenheit übriger statischer Attribute. Beim initialen Renderfehler keine Wiederherstellung und kein Rendern später eingefügter Kinder; beim späteren Renderfehler können neue Kinder unabhängig gerendert werden. Ein späterer Renderauftrag für den Body stellt die Template-Attribute und den Teilbaum mit neuen Kindinstanzen wieder her. Im Fehlerzustand neu registrierte statische Attribute erhalten beim erfolgreichen Retry Referenzen des wiederhergestellten Bodys |
| Argumente | Direkte Typ-/Selectorfehler und fehlende Treffer folgen den öffentlichen Regeln; außerhalb des Bodys liegende Kandidaten werden beim Einreihen gefiltert; nach dem Einreihen entfernte Knoten werden registriert, aber nicht gerendert |

Für Timing-Aussagen sind zusätzlich Ereignisreihenfolge, Zahl der Renderzyklen,
Queue-Verhalten, Objektidentität und synchrone Vorgänge zu prüfen.
Ein erfolgreicher END-Callback ist kein Beweis, dass alle Elemente erfolgreich
gerendert wurden.

## 13. Umsetzung und Dokumentation

Primär zu ändern:

- `Composer.render`, `_render` und `_render_error`;
- `_render_error_restore`, `_render_metadata`, Template- und Ignore-Filter;
- Scope-/Context-Verwaltung und Render-Traversal;
- Text-, Condition-, Iterations-, Import-/Output- und Skriptverarbeitung;
- `_render_mount`, `_mount`, Bindings und Named Application Modules;
- MutationObserver, Cleanup, Dock/Undock und Metadatenfreigabe.

Betroffene Manuals:

- `../../manuals/markup.md`: Platzhalter, Wiederanlauf, Body und Selektorgrenzen;
- `../../manuals/events.md`: Listener, Fehlerreihenfolge und Render-Endteilnahme;
- `../../manuals/architecture.md`: neue DOM-Instanz bei bestehender Anwendungslogik;
- `../../manuals/composite.md` und `manuals/composite-binding.md`: Lifecycle und erneute Bindung;
- `CHANGES`: öffentliche Verhaltensänderung dokumentieren.

Die Einstiegsmanuals müssen mit den Detailangaben konsistent bleiben.

Auflage: Die Dokumentation (`../../manuals/events.md`, `../../manuals/markup.md`
und `CHANGES`) muss `EVENT_RENDER_BREAK` mit Auslösebedingung, Argumenten,
Abgrenzung zu `EVENT_RENDER_ERROR` und `EVENT_RENDER_END` sowie dem Verhalten
beim Abbruch (Body-Fehleransicht, kein Mounting, kein Weiterwurf nach außen)
aufnehmen. Sie muss außerdem die Teilnehmerliste von
`EVENT_RENDER_END` (einschließlich erzeugter Fehlerausgaben) und die Behandlung
von DOM-Fehlern der Fehlerausgabe als Abbruch beschreiben.

Tests zu den Teilnehmern von `EVENT_RENDER_END` und zur Behandlung von
DOM-Fehlern der Fehlerausgabe müssen diesem Vertrag entsprechen; bestehende
Tests dürfen nur mit ausdrücklicher Zustimmung geändert werden.

## 14. Nicht-Ziele

- Keine automatische Fehlerkorrektur oder zeitgesteuerte Wiederholung.
- Keine Wiederherstellung im erzeugenden Renderzyklus.
- Keine Alias-/Referenzverwaltung für entfernte Originalelemente.
- Keine neue öffentliche Restore-, Fehlerstatus- oder Direct-Render-API.
- Kein Transfer alter DOM-Bindungen oder elementbezogener Zustände.
- Kein Zurücksetzen von Named Application Modules oder Ressourcen-Caches.
- Keine Renderfehlerdarstellung für Mountfehler oder direkte Compose-Aufrufe;
  Mountfehler erhalten eine eigene Fehlerausgabe durch den Mountprozess.
- Keine globale Änderung der Listener-/Browserfehlerbehandlung.
- Keine Änderungen bestehender Tests ohne ausdrückliche Zustimmung.
- Keine unrelated Refactorings oder bedeutenden neuen Abhängigkeiten.

## 15. Architektonische Leitlinie

Bestehende Template-, Metadata-, Scope- und Traversalmechanismen sollen wieder-
verwendet werden. Keine zweite Rendering-Engine, keine Alias-Verwaltung und keine
zusätzliche öffentliche Recovery-API. Zusätzliche Zustände sind nur dann
zulässig, wenn sie mit dieser Darstellung oder Wiederherstellung funktional
notwendig sind.

## 16. Validierung

Nach Source-Änderungen wird ein isolierter Build ausgeführt:

```text
ant -f development compose
```

Die relevanten Browserläufe erfolgen aus `../../test/playwright` mit Node.js 24+
und den benötigten Engines:

```text
node runner.js -p 8001 -e blink -d .. -f "composer_render_error.html"
node runner.js -p 8002 -e gecko -d .. -f "composer_render_error.html"
node runner.js -p 8003 -e webkit -d .. -f "composer_render_error.html"
```

Zusätzlich werden die tatsächlich betroffenen Bestandsseiten in Chromium,
Firefox und WebKit geprüft. LibWeb und Goanna werden gesondert auf
ES2015-Syntax, `document.body.contains` und Observer-/Microtaskverhalten
bewertet.

Generierte Bundles werden aus den Quellen erzeugt, nicht manuell repariert.
Vor Buildausführung sind bestehende Änderungen und parallele Nutzung zu prüfen.
Keine Veröffentlichung, kein Commit oder Push ohne gesonderte Autorisierung.
