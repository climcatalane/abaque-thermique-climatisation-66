# Abaque Thermique Climatisation & PAC Air-Air — Pyrénées-Orientales (66)

Modèle open-source de pré-dimensionnement frigorifique et calorifique (kW / BTU) adapté aux micro-climats des Pyrénées-Orientales (Zone climatique H3 méditerranéenne et montagne Cerdagne/Capcir), développé pour les simulateurs gratuits de [Clim Catalane](https://clim-catalane.fr/).

## 1. Formule de calcul volumétrique pondérée (Spécial 66)

La règle nationale simplifiée (`100 W/m²`) sous-dimensionne généralement les installations lors des épisodes caniculaires de la plaine du Roussillon (> 38 °C) ou des gels en Cerdagne (-15 °C).

Formule appliquée :
`Puissance (W) = Surface (m²) × Hauteur_sous_plafond (m) × Charge_Isolation (W/m³) × Coeff_MicroZone_66`

### Coefficients d'isolation (`Charge_Isolation`)
| Typologie du bâti | Charge volumique de base |
| :--- | :--- |
| Récent (RT2012 / RE2020) | `32 W/m³` |
| Standard (1990 – 2011) | `42 W/m³` |
| Ancien ou combles sous tuiles canal plein Sud | `52 W/m³` |

### Pondération par micro-zone climatique des Pyrénées-Orientales (`Coeff_MicroZone_66`)
| Micro-zone du 66 | Communes types | Coeff. | Contrainte technique majeure |
| :--- | :--- | :--- | :--- |
| **Plaine du Roussillon** | Perpignan, Saint-Estève, Cabestany, Saleilles, Elne, Rivesaltes | `× 1.12` | Pics estivaux > 38 °C, combles fermettes idéaux en gainable |
| **Littoral Catalan (< 5 km mer)** | Canet-en-Roussillon, Argelès-sur-Mer, Saint-Cyprien, Le Barcarès, Collioure | `× 1.06` | Air marin salin (traitement Blue Fin / Gold Fin + visserie Inox A4) & règles copropriété |
| **Piémont (Aspres, Vallespir, Conflent)** | Thuir, Céret, Le Boulou, Prades, Ille-sur-Têt | `× 1.08` | Amplitude thermique jour/nuit marquée (privilégier SCOP ≥ 4,4) |
| **Montagne (Cerdagne & Capcir)** | Font-Romeu, Bolquère, Les Angles | `× 1.25` | Maintien de puissance chauffage requis jusqu'à -15 °C (gammes Grand Froid) |

## 2. Simulateurs interactifs & Ressources locales (66)

* [Calculateur interactif de puissance kW / BTU par commune du 66](https://clim-catalane.fr/prix-guides/calcul-puissance-clim-m2/)
* [Simulateur de consommation électrique (€) & économies PAC Air-Air](https://clim-catalane.fr/prix-guides/consommation-electrique-economies/)
* [Vérificateur Mairie (Cerfa / ABF) & Copropriété dans le 66](https://clim-catalane.fr/prix-guides/appartement-copropriete-mairie/)
* [Guide Climatisation Gainable sous combles (Plaine du Roussillon)](https://clim-catalane.fr/installation/climatisation-gainable/)
