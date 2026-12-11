# RH - Attrition des salariés (Excel)

Analyse du départ des salariés d'une entreprise, en deux versions : un classeur **Excel** (Power Query, tableaux croisés dynamiques, formules dynamiques, tableau de bord interactif) et un rapport **Power BI** de trois pages (modèle de données, mesures DAX, filtres croisés).

> **Données fictives** : jeu de données « IBM HR Analytics Employee Attrition & Performance » (Kaggle), créé par IBM. Les conclusions valent pour ce jeu de données et ne décrivent pas une vraie entreprise.

## Problématique

L'entreprise perd **16,1 % de ses salariés** (237 départs sur 1 470). **Qui part, pourquoi, et où le DRH doit-il agir en priorité ?**

## Conclusion

Trois profils concentrent le risque de départ :

1. **Les heures supplémentaires** : 30,5 % de départs chez les salariés qui en font, contre 10,4 % chez les autres, soit presque 3 fois plus.
2. **Les premiers mois et les jeunes** : 34,9 % de départs la première année (contre 8,1 % au-delà de 10 ans), et 39,2 % chez les 18-24 ans.
3. **Certains postes** : 39,8 % de départs chez les représentants commerciaux, et 23,9 % chez les techniciens de laboratoire, qui représentent le plus grand nombre de départs (62).

Pistes : encadrer les heures supplémentaires, soigner l'intégration et le suivi de la première année, et ouvrir une enquête sur les postes les plus touchés. Ce sont des associations à valider (voir les limites), pas des causes démontrées.

## Contenu du dépôt

| Fichier | Rôle |
|---|---|
| `Attrition_RH.xlsx` | Classeur Excel : données nettoyées, calculs, analyses, tableau de bord, méthodologie |
| `PowerBI/Attrition RH.pbix` | Rapport Power BI de trois pages |
| `images/` | Captures du tableau de bord Excel et des trois pages Power BI |

## Version Excel : tableau de bord

![Tableau de bord Excel : quatre indicateurs, cinq graphiques et trois segments](images/dashboard.png)

Le tableau de bord combine quatre cartes (effectif, départs, taux d'attrition, revenu mensuel moyen), cinq graphiques et trois segments (département, genre, tranche d'âge) connectés à tout le classeur, cartes comprises. La carte du taux passe au rouge quand elle dépasse le taux global.

## Version Power BI : rapport en trois pages

**Vue d'ensemble** : cinq indicateurs (salariés, départs, taux d'attrition, revenu mensuel moyen, ancienneté moyenne), six graphiques et trois filtres (département, genre, tranche d'âge). Les barres rouges signalent un taux supérieur à la moyenne de la sélection.

![Power BI, page Vue d'ensemble](images/powerbi_vue_ensemble.png)

**Facteurs de départ** : le taux d'attrition selon la satisfaction (travail, environnement), l'équilibre vie professionnelle et personnelle, l'implication, les déplacements, la situation familiale, le niveau de poste et les stock-options.

![Power BI, page Facteurs de départ](images/powerbi_facteurs.png)

**Postes & profils** : un tableau par poste (effectif, départs, taux, écart au taux moyen, âge, ancienneté, revenu), un profil moyen des salariés partis et restés, et des taux par genre, niveau et domaine d'études.

![Power BI, page Postes & profils](images/powerbi_postes.png)

Ce que le rapport Power BI ajoute à la version Excel : des mesures DAX (taux d'attrition, écart au taux moyen en points, couleur conditionnelle selon la sélection), davantage de critères analysés, et la comparaison des salariés partis et restés :

| Profil moyen | Restés (1 233) | Partis (237) |
|---|---|---|
| Âge | 37,6 ans | 33,6 ans |
| Ancienneté | 7,4 ans | 5,1 ans |
| Revenu mensuel | 6 833 | 4 787 |
| Part en heures supplémentaires | 23,4 % | 53,6 % |
| Distance domicile-travail | 8,9 | 10,6 |
| Satisfaction au travail (1 à 4) | 2,78 | 2,47 |

Autres constats de cette version : 25,5 % de départs chez les célibataires (contre 10,1 % chez les divorcés et 12,5 % chez les mariés), 26,3 % au niveau de poste 1 (contre 4,7 % au niveau 4), 31,3 % quand l'équilibre vie professionnelle et personnelle est jugé mauvais, et 33,7 % quand l'implication est faible.

## Contenu du classeur

| Feuille | Rôle |
|---|---|
| `Data` | Les 1 470 salariés, après nettoyage (Power Query) |
| `Calculs` | Indicateurs clés et tableaux croisés dynamiques (taux d'attrition = moyenne de la colonne `Départ`) |
| `Analyses` | Formules dynamiques : classement des départements et des postes, fiche salarié recherchable par numéro |
| `Dashboard` | Tableau de bord interactif |
| `Méthodo` | Contexte, source, nettoyage et construction du classeur |
| `Mappings` | Tables de correspondance (libellés des niveaux de satisfaction, seuils des quartiles de revenu) |

## Méthode

- **Nettoyage (Power Query) :** suppression de `EmployeeCount`, `Over18` et `StandardHours`, qui ont la même valeur pour tous les salariés. Recodage des échelles de 1 à 4 (satisfaction, implication, équilibre vie professionnelle, éducation) par fusion avec une table de correspondance, en gardant les codes à côté des libellés pour conserver l'ordre dans les graphiques.
- **Colonnes créées :** `Départ` (1 si `Attrition` = Yes, sinon 0), tranches d'âge, tranches d'ancienneté et quartiles de revenu mensuel (calculés avec `QUARTILE.INC` ; les seuils sont saisis en dur dans la requête et ne se recalculent pas si les données changent).
- **Formules :** `UNIQUE`, `MOYENNE.SI.ENS`, `TRIER`, `ASSEMB.H`, `LET` pour les classements, `RECHERCHEX` pour la fiche salarié.

## Constats

| Critère | Taux d'attrition |
|---|---|
| Heures supplémentaires : oui (416 salariés) / non (1 054) | 30,5 % / 10,4 % |
| Ancienneté : 0-1 an / 2-5 ans / 6-10 ans / plus de 10 ans | 34,9 % / 15,5 % / 12,3 % / 8,1 % |
| Âge : 18-24 / 25-34 / 35-44 / 45 et plus | 39,2 % / 20,2 % / 10,1 % / 11,5 % |
| Revenu mensuel : quartile bas (Q1) / Q2 / Q3 / quartile haut (Q4) | 29,3 % / 14,2 % / 10,6 % / 10,3 % |
| Déplacements : aucun / fréquents / rares | 8,0 % / 24,9 % / 15,0 % |
| Satisfaction au travail : 1 (faible) / 2 / 3 / 4 (très élevée) | 22,8 % / 16,4 % / 16,5 % / 11,3 % |
| Département : Sales / Human Resources / Research & Development | 20,6 % / 19,0 % / 13,8 % |

Taux par poste :

| Poste | Salariés | Départs | Taux |
|---|---|---|---|
| Sales Representative | 83 | 33 | 39,8 % |
| Laboratory Technician | 259 | 62 | 23,9 % |
| Human Resources | 52 | 12 | 23,1 % |
| Sales Executive | 326 | 57 | 17,5 % |
| Research Scientist | 292 | 47 | 16,1 % |
| Manufacturing Director | 145 | 10 | 6,9 % |
| Healthcare Representative | 131 | 9 | 6,9 % |
| Manager | 102 | 5 | 4,9 % |
| Research Director | 80 | 2 | 2,5 % |

## Limites

- Données fictives : les conclusions illustrent une méthode.
- **Petits effectifs.** Certains taux reposent sur peu de salariés : 83 représentants commerciaux, 97 salariés de 18 à 24 ans, 63 salariés aux ressources humaines (12 départs). Un taux élevé sur un petit groupe est moins fiable.
- **Les critères se chevauchent.** Les jeunes, les bas revenus et les représentants commerciaux ne sont pas des groupes séparés : le classeur compare un critère à la fois, sans isoler l'effet de chacun.
- Ce sont des associations, pas des causes : seule une enquête interne ou un test peut dire pourquoi les salariés partent.
- Le revenu est exprimé dans l'unité du jeu de données, sans devise précisée.

## Utiliser le classeur

- **Excel 365 requis** pour les formules dynamiques (`UNIQUE`, `LET`, `RECHERCHEX`, `TRIER`, `ASSEMB.H`) et les segments connectés. Elles peuvent ne pas fonctionner dans les anciennes versions d'Excel, dans LibreOffice ou dans Google Sheets.
- GitHub n'affiche ni les graphiques ni les segments d'un fichier Excel ou d'un rapport Power BI : télécharge `Attrition_RH.xlsx` ou `PowerBI/Attrition RH.pbix` (bouton « Download raw file ») et ouvre-les dans Excel ou dans Power BI Desktop (Windows).
- Pour changer le filtre du tableau de bord, clique sur les segments (département, genre, tranche d'âge) : tous les graphiques et les cartes se mettent à jour.
