# Le marché de l'emploi wallon vu par les offres du Forem – R

Projet d'analyse de données réalisé en **R de base** (sans package) et rédigé avec **Quarto**, sur les offres d'emploi publiées par **le Forem**, le service public de l'emploi en Wallonie.

L'objectif : décrire le marché à partir d'une photo des offres du 1er novembre 2026, puis faire un **zoom sur les offres data**, pour répondre à une question concrète : **où et comment un junior data francophone a-t-il le plus de chances de trouver un emploi ?**

---

## Données

- **Source :** jeu de données [Offres d'emploi Forem](https://www.odwb.be/explore/dataset/offres-d-emploi-forem/) sur la plateforme Open Data Wallonie-Bruxelles (ODWB), licence **CC BY-SA 4.0**.
- **Export du 1er novembre 2026 :** 25 066 offres et 26 colonnes (`data/offres_forem_2026-11-01.csv`). Les offres changent chaque jour : ce fichier daté rend l'analyse reproductible.
- **Une ligne = une offre.** Une offre peut concerner plusieurs postes (27 453 postes au total) : tous les résultats sont donc exprimés en **offres**, et pas en emplois.

## Nettoyage

- **Cases vides :** le fichier code les valeurs manquantes par un texte vide (`""`). Je les ai remplacées par `NA`, sans quoi R les comptait comme des valeurs renseignées.
- **Qualité des colonnes :** 16 % des cases du tableau sont vides. L'expérience demandée est vide à **96,6 %** : je l'ai retirée de l'analyse.
- **Doublons :** aucun doublon exact, mais **249 offres** identiques sur toutes les colonnes sauf les identifiants (même contenu publié deux fois). Je les ai retirées. Une offre republiée à une autre date a été conservée, car elle peut correspondre à un nouveau recrutement.
- **Résultat :** **24 817 offres** analysées.
- **Valeurs manquantes conservées :** supprimer toutes les lignes incomplètes aurait laissé 0 offre. Chaque question est donc calculée sur les offres où l'information est renseignée, et la base de calcul est indiquée.

---

## Questions et résultats

### Q1 – Où recrute-t-on ?

- **79,7 %** des offres concernent la Wallonie, 14,2 % la Flandre et 5,9 % Bruxelles. C'est logique : le Forem est le service de l'emploi wallon, et la Flandre et Bruxelles ont leurs propres services (VDAB, Actiris).
- Par province : **Hainaut 28,0 %**, Liège 23,7 %, Namur 11,2 %, Luxembourg 9,4 %, Brabant wallon 8,0 %. Le Hainaut et Liège concentrent à eux seuls plus de la moitié des offres.

### Q2 – Quels contrats ?

- L'**intérim** domine : **64,1 %** des offres, contre 26,2 % de CDI, 7,2 % de CDD et 2,5 % d'autres contrats.
- Ce chiffre reflète la source : une grande partie des offres est diffusée par des agences d'intérim partenaires du Forem. Il ne veut pas dire que 64 % des emplois wallons sont en intérim.
- 7 offres d'intérim sur 10 proposent une option vers un CDI.

### Q3 – Quels métiers recrutent le plus ?

- 11,7 % des offres n'ont pas de métier renseigné.
- Le **transport routier** domine : il apparaît sous deux intitulés (conduite longue distance et conducteur de poids-lourd), qui totalisent 1 364 offres.
- Le reste du top 15 est dominé par des **métiers techniques et manuels** : mécanique, maintenance, électricité, soudage, usinage.

### Q4 – Quelles exigences ?

- **Niveau d'études** (7 513 offres renseignées) : secondaire 47,5 %, primaire 32,8 %, bachelier 18,0 %, master ou plus 3,0 %.
- **Langues** (16 263 offres renseignées) : français 91,4 %, néerlandais 13,7 %, anglais 6,8 %, allemand 1,5 %.
- **Permis de conduire** (32 % des offres en demandent un) : permis B dans 85,3 % de ces offres, permis poids lourd (C) dans 14,8 %.

### Q5 – Zoom sur les offres data

- Les offres data sont **très rares** : **39 offres sur 24 817** (0,16 %), repérées par mots-clés dans le titre, après avoir exclu les faux amis (« data center », « data protection »).
- **30 sur 39** sont à Bruxelles, 5 en Flandre et 3 en Wallonie.
- Elles sont presque toutes en **CDI (89,7 %)**, contre 26,2 % sur l'ensemble du marché, et l'intérim n'y représente que 7,7 %.
- Le **néerlandais** est demandé dans la moitié des offres data où la langue est renseignée, l'anglais dans 21 %.
- Un seul employeur, Smals, publie au moins 14 des 39 offres.

---

## Conclusion et recommandations

Pour un junior data francophone :

- **Chercher à Bruxelles**, qui concentre la grande majorité des offres data.
- **Ne pas compter sur le Forem** comme canal principal : les offres data y sont rares. L'intérim, porte d'entrée des métiers techniques et du transport, ne l'est pas pour la data : les entreprises recrutent leurs data analysts directement, en CDI. Il vaut mieux viser directement les entreprises (LinkedIn, sites carrière, candidatures spontanées), notamment les employeurs publics comme Smals.
- **Apprendre le néerlandais** : c'est la compétence qui ouvrirait le plus de portes, devant l'anglais.

## Limites

- **Une photo d'un seul jour** (1er novembre 2026) : les résultats peuvent varier selon la saison.
- **Une seule source** : les offres non diffusées par le Forem sont absentes, et l'intérim y est surreprésenté.
- **Colonnes souvent vides** : niveau d'études (70 % de vides dans la colonne codée), langues, permis. Pour le niveau d'études, j'ai utilisé la colonne codée : les 1 586 offres décrites avec le vocabulaire belge (CESS, type court, type long) n'ont pas de code et ne sont pas comptées.
- **Comptages multiples** : une offre peut citer plusieurs provinces, plusieurs langues ou plusieurs niveaux d'études ; elle est alors comptée dans chacun. Certains totaux dépassent donc 100 %.
- **Repérage des offres data par mots-clés** : la méthode est imparfaite, et la classification officielle des métiers du Forem ne contient pas de métier « data analyst ».

## Méthode et utilisation de l'IA

J'ai utilisé **Claude** comme tuteur :
- **Code** : Claude me donnait l'objectif et des indices ; j'écrivais le code, puis Claude corrigeait mes erreurs. Quand j'étais bloqué, il m'a donné la solution, que j'ai ensuite expliquée et adaptée.
- **Rédaction** : Claude a remis en forme mes interprétations et ce README à partir de mes idées.

**Vérification des résultats :**
- contrôle du nombre d'offres et de colonnes à chaque étape (`dim()`), et comparaison avec les comptages de l'API ODWB ;
- contrôle de la somme des pourcentages, et repérage des résultats suspects (par exemple un 0 dû à une faute d'accent, ou une colonne inexistante) ;
- vérification du sens des codes de niveau d'études en croisant les deux colonnes : les codes du Forem sont décalés d'un cran par rapport à la classification internationale CITE 2011.

Les choix d'analyse (colonnes, regroupements, définition d'un doublon) et les conclusions sont les miens.

## Fichiers

- `analyse_marche_forem.qmd` : le document Quarto (code R et texte)
- `analyse_marche_forem.html` : le rapport généré, avec les graphiques
- `data/offres_forem_2026-11-01.csv` : l'export des offres du 1er novembre 2026
- `README.md` : ce document

## Reproduire l'analyse

1. Installer [R](https://cran.r-project.org/) (version 4.5.2 utilisée) et [Quarto](https://quarto.org/) (ou RStudio, qui l'inclut). Aucun package n'est nécessaire.
2. Ouvrir `analyse_marche_forem.qmd` dans RStudio et cliquer sur **Render**.

## Compétences mobilisées

R de base (`read.csv2`, `table`, `grepl`, `sort`, `barplot`, indexation logique), nettoyage de données (valeurs manquantes, doublons, regroupement de catégories), Quarto, interprétation critique d'une source de données.

## Auteur

**Christian Nguemewe** – Junior Data & Business Analyst
[LinkedIn](https://www.linkedin.com/in/christian-nguemewe) · [GitHub](https://github.com/christiannguemewe4-creator)
