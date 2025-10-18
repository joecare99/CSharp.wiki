# Calc64

64-Bit Taschenrechner mit größerem Wertebereich.

## Überblick
- Ziel: präzise Berechnungen mit 64-Bit Ganzzahlen oder `decimal`

## Features
- Grundrechenarten, Wurzel, Potenzen (optional)
- Kettenrechnungen und Operator-Priorität

## Architektur
- Entkoppelte Engine (pure logic) + UI-Schicht
- Strategie für Zahlentyp (`long` vs. `decimal`)

## Tests
- Präzisionstests und Overflow-Szenarien

## Siehe auch
- [Calc32](CSharpBible-Calc-Calc32)
- [Calc Übersicht](CSharpBible-Calc)