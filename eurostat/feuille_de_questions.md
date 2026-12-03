# Projet Eurostat : feuille de questions (SQL, R, Power BI)

Fichier source : `EurostatIndicators.xlsx`, feuille `EurostatIndicators`.
11 542 lignes, 7 colonnes : `key`, `ind`, `unit`, `source`, `geo`, `time`, `values`.
15 indicateurs, 29 zones (27 pays + `EU27_2020` + `EA`), années 2009 à 2020.

## Règles de travail

1. On fait **tout le projet en SQL d'abord** (Q0 à Q12), **puis tout en R**, **puis tout en Power BI**.
2. Dans chaque outil, on traite les questions dans l'ordre. Pas de question suivante tant que la question en cours n'est pas terminée.
3. Christian écrit d'abord. Le prof corrige. Un indice seulement si Christian bloque, la solution seulement si l'indice ne suffit pas.
4. Une question est **terminée** dans un outil quand le résultat est juste, vérifié (nombre de lignes, valeur connue) et commenté par Christian (2 ou 3 phrases dans le script).
5. En R puis en Power BI, chaque résultat doit être **identique au résultat SQL**. Si ce n'est pas le cas, on cherche pourquoi avant d'avancer.
6. Les décisions de nettoyage prises en SQL (Q1, Q2) sont notées dans la section « Décisions de nettoyage » ci-dessous, pour les appliquer à l'identique en R et en Power BI.

## Suivi

| Étape | Sujet | SQL | R | Power BI | Commentaire écrit |
|---|---|---|---|---|---|
| 0 | Import et découverte | terminé | à faire | à faire | fait (SQL) |
| 1 | Qualité : la clé et les doublons | terminé | à faire | à faire | fait (SQL) |
| 2 | Qualité : unités et valeurs aberrantes | en cours | à faire | à faire | à faire |
| 3 | Fiche Belgique 2019 | à faire | à faire | à faire | à faire |
| 4 | Belgique face à l'UE | à faire | à faire | à faire | à faire |
| 5 | Classement des pays | à faire | à faire | à faire | à faire |
| 6 | Évolution d'une année à l'autre | à faire | à faire | à faire | à faire |
| 7 | Moyennes sur la période | à faire | à faire | à faire | à faire |
| 8 | Format long vers format large | à faire | à faire | à faire | à faire |
| 9 | Le choc de 2020 | à faire | à faire | à faire | à faire |
| 10 | Contrôle de cohérence d'un indicateur calculé | à faire | à faire | à faire | à faire |
| 11 | Relation entre deux indicateurs | à faire | à faire | à faire | à faire |
| 12 | Synthèse et tableau de bord | à faire | à faire | à faire | à faire |

Statuts possibles : `à faire`, `en cours`, `terminé`.

## Décisions de nettoyage

(À remplir pendant Q1 et Q2 en SQL.)

| Indicateur | Constat | Décision | Raison |
|---|---|---|---|
| `gdprate` | 696 lignes pour 348 clés : 2 lignes par clé, même unité (`percent`) et même source (`tec00115`), valeurs différentes dans 335 cas sur 348 (ex. BE 2015 : 1,75 et 1,5) | **exclu** de l'analyse | Valeurs contradictoires pour une même observation, aucune colonne ne permet de savoir laquelle est correcte |
| `popcruderate` | 406 lignes pour 348 clés : 58 clés en double (2 lignes, 2 valeurs différentes), uniquement en 2009 et 2020 (29 zones x 2 années) ; 2010 à 2019 propres (29 lignes pour 29 clés) | **2009 et 2020 exclus pour cet indicateur seulement** ; 2010 à 2019 gardés | Valeurs contradictoires limitées à 2 années : on retire seulement ce qui pose problème |
| `unempl` | 6 264 lignes pour 348 clés : 18 lignes par clé, toutes les années, même unité (`percent`) et même source (`une_rt_a`), 18 valeurs différentes, dont certaines impossibles pour un pourcentage (ex. BE 2015 : 422, 408, 334, 297, probablement des milliers de personnes) | **exclu** de l'analyse | 18 mesures différentes mélangées sous le même nom, aucune colonne ne permet d'identifier le taux de chômage total |

### Anomalies repérées en Q2.2 (décisions à prendre en Q2.3, prochaine séance)

| Indicateur | Anomalie | Piste de décision |
|---|---|---|
| `unempl` | maximum 23 925 « percent » | déjà exclu en Q1 |
| `govdebt` | valeurs identiques à `budgetbalance` sur les 348 lignes (ex. BE 2019 : -1,9) : ce n'est pas la dette en % du PIB | exclure, ou recalculer à partir de `gov_10dd_edpt1` et `gdpcur` (attention : Q4 et Q5 utilisent `govdebt`) |
| `deprived` | 1 valeur négative (LU 2020 : -1,67), impossible pour une part de population | exclure cette ligne |
| `govdebthab` | maximum 1 638 063 « KEUR » (EA 2015) ; BE 2019 = 40 985 « KEUR », soit 41 millions d'euros par habitant : l'unité annoncée est fausse | à traiter en lien avec Q10 |

Négatifs normaux (pas des anomalies) : `budgetbalance` (déficit), `infrate` (baisse des prix), `gdprate` (récession), `popcruderate` (population en baisse).

## Résultats de référence (SQL)

| Question | Résultat SQL |
|---|---|
| Q0 | 11 542 lignes, 15 indicateurs, 29 zones, 12 années, 2009 à 2020 (5 220 lignes attendues si une ligne par indicateur, zone et année) |
| Q1.1 | 5 220 clés distinctes pour 11 542 lignes : 6 322 lignes en trop |
| Q1.2 | Indicateurs avec plusieurs lignes par clé : `unempl` 6 264 / 348, `gdprate` 696 / 348, `popcruderate` 406 / 348 |
| Q1.3 | `gdprate` : 2 valeurs par clé, toutes les années (335 couples sur 348 différents). `popcruderate` : 58 clés en double, uniquement 2009 et 2020. `unempl` : 18 valeurs par clé, toutes les années |
| Q2.1 | 15 lignes (ind, unit, source, min, max). Voir les anomalies ci-dessous |
| Q1 (bilan) | Après exclusion : 12 indicateurs complets x 348 + `popcruderate` 2010-2019 (290) = 4 466 lignes attendues (à vérifier avec la vue de Q12) |

---

## Étape 0 : Import et découverte

- **SQL** : créer la base `eurostat` et la table `indicateurs_brut` (types adaptés à chaque colonne). Importer le fichier.
- **R** : lire le fichier dans un data frame `ind`.
- **Power BI** : importer le fichier avec Power Query, vérifier le type de chaque colonne.

Questions à répondre dans les trois outils :
1. Combien de lignes ? (contrôle : 11 542)
2. Combien d'indicateurs différents, de zones différentes, d'années différentes ?
3. Quelle est la première et la dernière année ?

## Étape 1 : Qualité, la clé et les doublons

La colonne `key` semble être un identifiant unique (indicateur + pays + année).
1. Est-ce vrai ? Combien de valeurs de `key` apparaissent plus d'une fois ?
2. Pour quels indicateurs trouve-t-on plusieurs lignes pour un même pays et une même année ? Combien de lignes par pays et par année, au maximum ?
3. Décision à écrire : que fait-on de ces indicateurs pour la suite de l'analyse, et pourquoi ?

## Étape 2 : Qualité, unités et valeurs aberrantes

1. Lister chaque indicateur avec son unité, sa source, sa valeur minimale et sa valeur maximale.
2. Repérer les valeurs impossibles pour l'unité annoncée (par exemple un pourcentage supérieur à 100).
3. Décision à écrire : quelles lignes ou quels indicateurs garde-t-on pour la suite ?

## Étape 3 : Fiche Belgique 2019

Afficher, pour la Belgique (`BE`) et l'année 2019, la valeur de chaque indicateur jugé fiable à l'étape 1 et 2, avec son unité.

## Étape 4 : La Belgique face à l'UE

Pour le taux d'emploi (`employ`), l'inflation (`infrate`), la dette publique (`govdebt`) et l'espérance de vie (`lifeexp`) :
1. Comparer chaque année la Belgique et l'UE (`EU27_2020`).
2. Calculer l'écart Belgique moins UE.
3. Sur quels indicateurs la Belgique est-elle au-dessus de l'UE pendant toute la période ?

## Étape 5 : Classement des pays

Pour l'année 2019, sans `EU27_2020` ni `EA` (ce ne sont pas des pays) :
1. Classer les 27 pays selon la dette publique (`govdebt`), du plus endetté au moins endetté.
2. Afficher le top 5 et le bas du classement (5 derniers).
3. Quelle est la place de la Belgique ?

## Étape 6 : Évolution d'une année à l'autre

Pour le taux d'emploi (`employ`) de la Belgique :
1. Calculer la variation par rapport à l'année précédente (en points de pourcentage).
2. Quelle année a la plus forte hausse ? La plus forte baisse ?
3. Même question pour tous les pays : quel pays a la plus forte hausse sur une seule année, et quelle année ?

## Étape 7 : Moyennes sur la période

Pour le PIB par habitant en standard de pouvoir d'achat (`gdppps`) :
1. Calculer la moyenne 2009-2020 de chaque pays.
2. Quels pays sont au-dessus de la moyenne de l'UE (`EU27_2020`) sur la même période ?
3. Combien de pays sont au-dessus ? La Belgique en fait-elle partie ?

## Étape 8 : Format long vers format large

Pour 2019 et pour la Belgique et ses voisins (`BE`, `FR`, `NL`, `DE`, `LU`) :
construire un tableau avec **une ligne par pays** et **une colonne par indicateur** (au moins `pop`, `employ`, `infrate`, `govdebt`, `lifeexp`, `gdppps`).

## Étape 9 : Le choc de 2020

1. Pour chaque pays, calculer la variation 2019 → 2020 du PIB courant (`gdpcur`, en %) et du taux d'emploi (`employ`, en points).
2. Quels sont les 3 pays les plus touchés sur le PIB ? Sur l'emploi ?
3. Les pays les plus touchés sur le PIB sont-ils aussi les plus touchés sur l'emploi ?

## Étape 10 : Contrôle de cohérence d'un indicateur calculé

L'indicateur `govdebthab` (dette publique par habitant, en milliers d'euros) a une source `custom` : il a été calculé.
1. Le recalculer à partir de la dette en millions d'euros (`gov_10dd_edpt1`) et de la population (`pop`, en millions de personnes).
2. Comparer le résultat recalculé avec `govdebthab`. Les deux sont-ils égaux ? Si non, pour quels pays et quelles années, et de combien ?

## Étape 11 : Relation entre deux indicateurs

Pour l'année 2019, sur les 27 pays :
1. Mettre côte à côte le taux d'emploi (`employ`) et le taux de risque de pauvreté (`atriskpov`).
2. Calculer le coefficient de corrélation entre les deux.
   - SQL : avec la formule (moyennes, sommes de produits).
   - R : `cor()`, puis `cor.test()`, puis une régression `lm()`.
   - Power BI : nuage de points avec une ligne de tendance.
3. Interpréter : sens de la relation, force, significativité (R), limites (corrélation n'est pas causalité, 27 points seulement).

## Étape 12 : Synthèse et tableau de bord

- **SQL** : créer une vue propre (`v_indicateurs_propres`) avec uniquement les données gardées après les étapes 1 et 2.
- **R** : un document Quarto avec les résultats principaux et 3 graphiques.
- **Power BI** : un tableau de bord d'une page (filtre par pays et par année, carte ou classement, évolution dans le temps, comparaison avec l'UE).
- **Conclusion écrite** : 5 phrases maximum, comme pour un recruteur.
