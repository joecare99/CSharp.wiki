# ConsoleLib

Abstraktion der `System.Console` über `IConsole` für testbare Konsolen-Apps.

## Inhalte
- `IConsole`, `StandardConsole`
- Writer/Reader-Wrapper

## Vorteile
- Mockbares IO in Tests

## Beispiele
- Inject `IConsole` in Business-Logik und verwenden statt statischer Calls