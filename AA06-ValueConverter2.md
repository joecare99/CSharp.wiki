# AA06 - ValueConverter2

Beispiel-App zur Demonstration von Custom Value-Convertern in Avalonia.

Folgt auf [[AA05-CommandPropCalc]] und vertieft die Bindungsthemen von [[Avalonia-App02]].

## Inhalte
- Custom `IValueConverter`: `DoubleValueConverter` (mit `FixedFactor`-Property und Format-`ConverterParameter`, inkl. `ConvertBack`-Rückwandlung) und `DateTimeToStringConverter`
- Live-Binding via `UpdateSourceTrigger=PropertyChanged`
- MVVM mit CommunityToolkit.MVVM (`[ObservableProperty]`, `[RelayCommand]`) und Dependency Injection über `Microsoft.Extensions.DependencyInjection`
- Lokalisierung über `.resx` (`de`, `en`, `fr`) sowie `DynamicResource`-Styles
- Testbarkeit über eigenen `AvaloniaTestMethodAttribute` (Headless-Tests von ViewModels, Convertern und Views)

## Mitgeliefert: AA06_Converters4
AGV-Simulation (Automated Guided Vehicle) als Port aus WPF (`MVVM_06_Converters_4`):
- Fahrzeug- und Wheel-Dynamics-Visualisierung auf einem Custom `Canvas` (`DynamicPlotCanvas`)
- Einheiten-Converters und Polynome-Daten
- DI mit Konstruktor-Injection und CommunityToolkit.MVVM

## Themen
- Ressourcen-Instanzen von Convertern (z. B. mit `FixedFactor`) vs. statische Ressourcen
- Verfügen des Converters über `CultureInfo` und `ConverterParameter`
- Stateless Konverter statt ViewState

## Build
- .NET 8, Avalonia 12 (Fluent), CommunityToolkit.MVVM, MS.Extensions.DependencyInjection
