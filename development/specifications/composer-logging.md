# Sollvertrag: Logging

# Notizen
- composite-js unterstützt intern nur zwei Logging-Kanäle: error und warn
- console.error / console.warn wird aber nicht direkt verwendet, die Test-API (test.js) darf abweichen
- Error und Warning werden über Composer.emit veröffentlicht
- Logging in die Konsolte (console.log/console.warn) ist ein Fallback für die Fälle wenn für EVENT_ERROR, EVENT_WARNING keine Listener registriert sind
