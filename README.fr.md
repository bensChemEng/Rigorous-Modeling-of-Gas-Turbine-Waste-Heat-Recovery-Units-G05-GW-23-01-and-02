[English](README.md) | [Deutsch](README.de.md) | [Français](README.fr.md)

# Modélisation rigoureuse des unités de récupération de chaleur (WHRU) G05-GW-23-01 et 02 des compresseurs de gaz booster (Excel), Centre de traitement du gaz naturel de Rhourde-Nouss, sud-est de l'Algérie

**Centre de traitement du gaz naturel de Rhourde-Nouss, sud-est de l'Algérie**

<p align="center">
  <img src="Images/figure1_whru_schematic.png" alt="Vue schématique des unités de récupération de chaleur G05-GW-23-01 et 02" width="900">
  <br>
  <em>Figure 1 : Unités de récupération de chaleur G05-GW-23-01 et 02 des compresseurs de gaz booster, vue schématique (hors échelle).</em>
</p>

## Table des matières

- [Aperçu](#aperçu)
- [Contexte du procédé](#contexte-du-procédé)
- [Description du modèle](#description-du-modèle)
  - [1 - Côté gaz](#côté-gaz)
  - [2 - Côté huile](#côté-huile)
  - [3 - Modèle thermique](#modèle-thermique)
- [Validation par rapport aux données de conception du fournisseur](#validation-par-rapport-aux-données-de-conception-du-fournisseur)
- [Comparaison de la charge thermique cédée par le gaz et de celle reçue par l'huile avec les données de conception du fournisseur](#comparaison-de-la-charge-thermique-cédée-par-le-gaz-et-de-celle-reçue-par-lhuile-avec-les-données-de-conception-du-fournisseur)
- [Résultats](#résultats)
- [Outils](#outils)
- [Compétences](#compétences)
- [Remarques](#remarques)

## Aperçu
Modèle thermique ε-NTU, fondé sur les lois physiques fondamentales, d'une unité industrielle de récupération de chaleur (WHRU) à 16 rangées. L'unité utilise les gaz d'échappement des turbines des compresseurs de gaz booster pour chauffer l'huile caloporteuse TORADA TC 32 (Therminol 55®), qui alimente la zone de convection du four de chauffe d'huile chaude cylindrique vertical 480-FA-41-01, lequel alimente les rebouilleurs de la colonne de régénération de l'unité de décarbonatation (AGRU).

Le modèle combine les corrélations de Weierman/ESCOA pour ailettes dentelées côté gaz et les coefficients de film interne de Gnielinski côté huile ; il a servi à auditer le comportement de l'unité en transfert de chaleur par rapport aux données de conception du fournisseur.

## Contexte du procédé
- **Source de chaleur :** gaz d'échappement des turbines des compresseurs de gaz booster.
- **Fluide chauffé :** huile caloporteuse TORADA TC 32 (Therminol 55®), circulant à l'intérieur des tubes.
- **Destination :** zone de convection du four de chauffe 480-FA-41-01, puis les rebouilleurs des régénérateurs d'amine de l'AGRU.

## Description du modèle

### Côté gaz
- Estimation des propriétés des gaz d'échappement.
- Coefficient de transfert de chaleur côté gaz modélisé pour chaque section géométrique de la surface d'échange, à l'aide des **corrélations de Weierman/ESCOA pour ailettes dentelées**.

### Côté huile
- Coefficient de transfert de chaleur du film interne pour l'huile circulant à l'intérieur des tubes, estimé avec la **corrélation de Gnielinski**.

### Modèle thermique
- **Méthode ε-NTU** appliquée rangée par rangée à l'unité de 16 rangées.
- Surface d'échange étendue (à ailettes) globale calculée à partir de la géométrie des tubes et des ailettes.
- Charge thermique totale, température de sortie des gaz d'échappement, température de retour de l'huile et rendement thermique global (η<sub>Th</sub>) prédits par le modèle.
- Deux cas de profil de température comparés : une **répartition de UA** avec UA propre à chaque rangée, et un **profil de température linéaire**.

## Validation par rapport aux données de conception du fournisseur
| Paramètre | Modèle | Conception du fournisseur | Écart (%) |
|---|---|---|---|
| Surface totale à ailettes (étendue) (m²) | 3241,75 | 3240 | 0,05 |
| Charge thermique totale (MW) | 12,436 | 12,5 | 0,512 |
| Température de sortie des gaz d'échappement (°C) | 176,051 | 183 | 3,947 |
| Température de retour de l'huile (°C) | 166,731 | 167 | 0,161 |

## Comparaison de la charge thermique cédée par le gaz et de celle reçue par l'huile avec les données de conception du fournisseur
### La charge thermique cédée côté gaz a été calculée avec l'équation :
$$Q_{\text{gas}} = \dot{m}_{\text{gas}} \times C_{p,\text{gas}} \times \left(T_{\text{gas,In}} - T_{\text{gas,Out}}\right)$$
### La charge thermique reçue côté huile a été calculée avec l'équation :
$$Q_{\text{oil}} = \dot{m}_{\text{oil}} \times C_{p,\text{oil}} \times \left(T_{\text{oil,Out}} - T_{\text{oil,In}}\right)$$

### Variables
- $Q_{\text{gas}}, Q_{\text{oil}}$ : flux thermique du gaz et de l'huile
- $`\dot{m}_{\mathrm{gas}}, \dot{m}_{\mathrm{oil}}`$ : débit massique du gaz et de l'huile
- $C_{p,\text{gas}}, C_{p,\text{oil}}$ : chaleur massique à pression constante du gaz et de l'huile
- $T_{\text{gas,In}}, T_{\text{gas,Out}}$ : températures d'entrée et de sortie du gaz
- $T_{\text{oil,In}}, T_{\text{oil,Out}}$ : températures d'entrée et de sortie de l'huile

| Paramètre | Modèle | Conception du fournisseur | Écart (%) |
|---|---|---|---|
| Charge thermique cédée par les gaz d'échappement (MW) | 12,43623035 | 12,5 | 0,5101 |
| Charge thermique reçue par l'huile caloporteuse (MW) | 12,43632836 | 12,5 | 0,5093 |


**Résultat du modèle :** rendement thermique global **η<sub>Th</sub> = 72,284 %**.

## Résultats

<p align="center">
  <img src="Images/figure2_temperature_profiles.png" alt="Profils de température du modèle des unités de récupération de chaleur G05-GW-23-01 et 02" width="700">
  <br>
  <em>Figure 2 : Unités de récupération de chaleur G05-GW-23-01 et 02, profils de température du modèle.</em>
</p>

<p align="center">
  <img src="Images/figure3_cumulative_thermal_efficiency.png" alt="Rendement thermique cumulé rangée par rangée pour les cas de répartition de UA et de profil de température linéaire" width="700">
  <br>
  <em>Figure 3 : Rendement thermique η<sub>Th</sub> cumulé rangée par rangée pour les cas de répartition de UA et de profil de température linéaire.</em>
</p>

Le graphique de la figure 3 montre comment le rendement thermique cumulé se construit rangée après rangée jusqu'à atteindre le rendement thermique global **η<sub>Th</sub> = 72,284 %**.

## Outils
Microsoft Excel : calculs du modèle

Veusz : graphiques scientifiques

## Compétences
Unité de récupération de chaleur - Modélisation d'échangeurs de chaleur et conception thermique - Analyse des procédés et analyse thermodynamique - Traitement du gaz naturel - Validation des données

## Remarques

Les données d'entrée sont anonymisées ; aucune donnée confidentielle de l'installation ou du fournisseur n'est incluse.

*Ce dépôt n'est qu'un aperçu de quelques résultats du modèle développé sous Excel (aucun classeur n'est joint).*
