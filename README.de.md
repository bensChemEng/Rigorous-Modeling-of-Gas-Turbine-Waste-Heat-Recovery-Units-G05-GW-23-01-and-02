[English](README.md) | [Deutsch](README.de.md) | [Français](README.fr.md)

# Rigorose Modellierung der Abhitzerückgewinnungsanlagen (WHRU) G05-GW-23-01 und 02 der Booster-Gasverdichter (Excel), Zentrale Erdgasaufbereitungsanlage Rhourde-Nouss, Südostalgerien

**Zentrale Erdgasaufbereitungsanlage Rhourde-Nouss, Südostalgerien**

<p align="center">
  <img src="Images/figure1_whru_schematic.png" alt="Schematische Darstellung der Abhitzerückgewinnungsanlagen G05-GW-23-01 und 02" width="900">
  <br>
  <em>Abbildung 1: Abhitzerückgewinnungsanlagen G05-GW-23-01 und 02 der Booster-Gasverdichter, schematische Darstellung (nicht maßstäblich).</em>
</p>

## Inhaltsverzeichnis

- [Überblick](#überblick)
- [Prozesskontext](#prozesskontext)
- [Modellbeschreibung](#modellbeschreibung)
  - [1 - Gasseite](#gasseite)
  - [2 - Ölseite](#ölseite)
  - [3 - Thermisches Modell](#thermisches-modell)
- [Validierung anhand der Herstellerauslegungsdaten](#validierung-anhand-der-herstellerauslegungsdaten)
- [Vergleich der vom Gas abgegebenen und der vom Öl aufgenommenen Wärmeleistung mit den Herstellerauslegungsdaten](#vergleich-der-vom-gas-abgegebenen-und-der-vom-öl-aufgenommenen-wärmeleistung-mit-den-herstellerauslegungsdaten)
- [Ergebnisse](#ergebnisse)
- [Werkzeuge](#werkzeuge)
- [Kompetenzen](#kompetenzen)
- [Hinweise](#hinweise)

## Überblick
Physikalisch fundiertes ε-NTU-Wärmemodell (First Principles) einer industriellen, 16-reihigen Abhitzerückgewinnungsanlage (WHRU). Die Anlage nutzt das Abgas der Turbinen der Booster-Gasverdichter, um das Wärmeträgeröl TORADA TC 32 (Therminol 55®) zu erwärmen, das die Konvektionszone des vertikal-zylindrischen, befeuerten Heißölerhitzers 480-FA-41-01 speist, der die Aufkocher der Regenerationskolonne der Sauergasentfernungsanlage (AGRU) versorgt.

Das Modell kombiniert gasseitig die Weierman/ESCOA-Korrelationen für gezackte Rippen mit den inneren Filmkoeffizienten nach Gnielinski auf der Ölseite und wurde eingesetzt, um das wärmetechnische Verhalten der Anlage anhand der Herstellerauslegungsdaten zu überprüfen.

## Prozesskontext
- **Wärmequelle:** Abgas der Turbinen der Booster-Gasverdichter.
- **Erwärmtes Fluid:** Wärmeträgeröl TORADA TC 32 (Therminol 55®), das in den Rohren strömt.
- **Bestimmungsort:** Konvektionszone des befeuerten Erhitzers 480-FA-41-01, anschließend die Aufkocher der Aminregeneratoren der AGRU.

## Modellbeschreibung

### Gasseite
- Abschätzung der Stoffeigenschaften des Abgases.
- Gasseitiger Wärmeübergangskoeffizient, für jeden geometrischen Abschnitt der Austauschfläche modelliert mit den **Weierman/ESCOA-Korrelationen für gezackte Rippen**.

### Ölseite
- Innerer Filmwärmeübergangskoeffizient für das in den Rohren strömende Öl, abgeschätzt mit der **Gnielinski-Korrelation**.

### Thermisches Modell
- **ε-NTU-Methode**, reihenweise auf die 16-reihige Anlage angewendet.
- Gesamte erweiterte (berippte) Austauschfläche, berechnet aus der Rohr- und Rippengeometrie.
- Vom Modell vorhergesagt: gesamte Wärmeleistung, Abgasaustrittstemperatur, Ölrücklauftemperatur und thermischer Gesamtwirkungsgrad (η<sub>Th</sub>).
- Zwei Temperaturprofilfälle im Vergleich: eine **UA-Aufteilung** mit reihenspezifischem UA und ein **linearer Temperaturverlauf**.

## Validierung anhand der Herstellerauslegungsdaten
| Parameter | Modell | Herstellerauslegung | Abweichung (%) |
|---|---|---|---|
| Gesamte berippte (erweiterte) Fläche (m²) | 3241,75 | 3240 | 0,05 |
| Gesamte Wärmeleistung (MW) | 12,436 | 12,5 | 0,512 |
| Abgasaustrittstemperatur (°C) | 176,051 | 183 | 3,947 |
| Ölrücklauftemperatur (°C) | 166,731 | 167 | 0,161 |

## Vergleich der vom Gas abgegebenen und der vom Öl aufgenommenen Wärmeleistung mit den Herstellerauslegungsdaten
### Die gasseitig abgegebene Wärmeleistung wurde mit folgender Gleichung berechnet:
$$Q_{\text{gas}} = \dot{m}_{\text{gas}} \times C_{p,\text{gas}} \times \left(T_{\text{gas,In}} - T_{\text{gas,Out}}\right)$$
### Die ölseitig aufgenommene Wärmeleistung wurde mit folgender Gleichung berechnet:
$$Q_{\text{oil}} = \dot{m}_{\text{oil}} \times C_{p,\text{oil}} \times \left(T_{\text{oil,Out}} - T_{\text{oil,In}}\right)$$

### Variablen
- $Q_{\text{gas}}, Q_{\text{oil}}$: Wärmestrom von Gas und Öl
- $`\dot{m}_{\mathrm{gas}}, \dot{m}_{\mathrm{oil}}`$: Massenstrom von Gas und Öl
- $C_{p,\text{gas}}, C_{p,\text{oil}}$: Spezifische Wärmekapazität bei konstantem Druck von Gas und Öl
- $T_{\text{gas,In}}, T_{\text{gas,Out}}$: Ein- und Austrittstemperatur des Gases
- $T_{\text{oil,In}}, T_{\text{oil,Out}}$: Ein- und Austrittstemperatur des Öls

| Parameter | Modell | Herstellerauslegung | Abweichung (%) |
|---|---|---|---|
| Vom Abgas abgegebene Wärmeleistung (MW) | 12,43623035 | 12,5 | 0,5101 |
| Vom Wärmeträgeröl aufgenommene Wärmeleistung (MW) | 12,43632836 | 12,5 | 0,5093 |


**Modellergebnis:** thermischer Gesamtwirkungsgrad **η<sub>Th</sub> = 72,284 %**.

## Ergebnisse

<p align="center">
  <img src="Images/figure2_temperature_profiles.png" alt="Temperaturprofile des Modells der Abhitzerückgewinnungsanlagen G05-GW-23-01 und 02" width="700">
  <br>
  <em>Abbildung 2: Abhitzerückgewinnungsanlagen G05-GW-23-01 und 02, Temperaturprofile des Modells.</em>
</p>

<p align="center">
  <img src="Images/figure3_cumulative_thermal_efficiency.png" alt="Kumulierter reihenweiser thermischer Wirkungsgrad für die Fälle UA-Aufteilung und linearer Temperaturverlauf" width="700">
  <br>
  <em>Abbildung 3: Kumulierter reihenweiser thermischer Wirkungsgrad η<sub>Th</sub> für die Fälle UA-Aufteilung und linearer Temperaturverlauf.</em>
</p>

Das Diagramm in Abbildung 3 zeigt, wie sich der kumulierte thermische Wirkungsgrad über die einzelnen Reihen aufbaut, bis er den thermischen Gesamtwirkungsgrad von **η<sub>Th</sub> = 72,284 %** erreicht.

## Werkzeuge
Microsoft Excel: Modellberechnungen

Veusz: Wissenschaftliche Diagramme

## Kompetenzen
Abhitzerückgewinnungsanlage - Wärmeübertrager-Modellierung und thermische Auslegung - Prozess- und thermodynamische Analyse - Erdgasaufbereitung - Datenvalidierung

## Hinweise

Die Eingangsdaten sind bereinigt; es sind keine vertraulichen Anlagen- oder Herstellerdaten enthalten.
*Dieses Repository ist lediglich eine Vorschau einiger Ergebnisse des in Excel entwickelten Modells (es ist keine Arbeitsmappe beigefügt).*
