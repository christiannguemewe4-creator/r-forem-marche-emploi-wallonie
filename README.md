# Le marché de l'emploi wallon vu par les offres du Forem (R)

Analyse en R de base (sans package), rédigée avec Quarto, des offres d'emploi publiées par le Forem, le service public de l'emploi en Wallonie.

Je suis parti d'une photo des offres au 1er novembre 2026. J'ai d'abord décrit le marché dans son ensemble, puis j'ai regardé de plus près les offres data, avec une question en tête : où et comment un junior data francophone a-t-il le plus de chances de trouver un emploi ?

---

## Données

- Source : le jeu de données [Offres d'emploi Forem](https://www.odwb.be/explore/dataset/offres-d-emploi-forem/) sur Open Data Wallonie-Bruxelles (ODWB), sous licence CC BY-SA 4.0.
- Export du 1er novembre 2026 : 25 066 offres et 26 colonnes (`data/offres_forem_2026-11-01.csv`). Les offres changent tous les jours, j'ai donc gardé ce fichier daté pour que l'analyse reste reproductible.
- Une ligne correspond à une offre, et une offre peut porter sur plusieurs postes (27 453 postes au total). Tous les résultats sont donc exprimés en offres, pas en emplois.

## Nettoyage

- Cases vides : le fichier code les valeurs manquantes par un texte vide (`""`). R les comptait comme des valeurs renseignées, je les ai donc remplacées par `NA`.
- Qualité des colonnes : 16 % des cases du tableau sont vides. La colonne de l'expérience demandée l'est à 96,6 %, je l'ai laissée de côté.
- Doublons : pas de doublon exact, mais 249 offres identiques sur toutes les colonnes sauf les identifiants (le même contenu publié deux fois). Je les ai retirées. J'ai en revanche gardé les offres republiées à une autre date, qui peuvent correspondre à un nouveau recrutement.
- Il reste 24 817 offres à analyser.
- Valeurs manquantes : si j'avais supprimé toutes les lignes incomplètes, il ne serait resté aucune offre. Chaque question est donc calculée sur les offres où l'information existe, et j'indique à chaque fois la base de calcul.

---

## Questions et résultats

### Q1. Où recrute-t-on ?

79,7 % des offres concernent la Wallonie, 14,2 % la Flandre et 5,9 % Bruxelles. Rien d'étonnant : le Forem est le service de l'emploi wallon, et la Flandre et Bruxelles ont le leur (VDAB, Actiris).

Par province, le Hainaut arrive en tête (28,0 %), devant Liège (23,7 %), Namur (11,2 %), le Luxembourg (9,4 %) et le Brabant wallon (8,0 %). Le Hainaut et Liège font à eux deux plus de la moitié des offres.

### Q2. Quels contrats ?

L'intérim représente 64,1 % des offres, contre 26,2 % pour le CDI, 7,2 % pour le CDD et 2,5 % pour les autres contrats.

Ce chiffre dit surtout quelque chose de la source : beaucoup d'offres sont diffusées par des agences d'intérim partenaires du Forem. Il ne faut pas en conclure que 64 % des emplois wallons sont en intérim. Par ailleurs, 7 offres d'intérim sur 10 prévoient une possibilité de passage en CDI.

### Q3. Quels métiers recrutent le plus ?

11,7 % des offres n'ont pas de métier renseigné. Parmi les autres, le transport routier vient en premier. Il apparaît sous deux intitulés (conduite longue distance et conducteur de poids-lourd) qui font 1 364 offres à eux deux. Le reste du top 15, ce sont surtout des métiers techniques et manuels : mécanique, maintenance, électricité, soudage, usinage.

### Q4. Quelles exigences ?

- Niveau d'études (7 513 offres renseignées) : secondaire 47,5 %, primaire 32,8 %, bachelier 18,0 %, master ou plus 3,0 %.
- Langues (16 263 offres renseignées) : français 91,4 %, néerlandais 13,7 %, anglais 6,8 %, allemand 1,5 %.
- Permis de conduire (32 % des offres en demandent un) : permis B dans 85,3 % de ces offres, permis poids lourd (C) dans 14,8 %.

### Q5. Zoom sur les offres data

Les offres data sont très rares : 39 sur 24 817 (0,16 %). Je les ai repérées par mots-clés dans le titre, en écartant les faux amis comme « data center » ou « data protection ».

- 30 sont à Bruxelles, 5 en Flandre et 3 en Wallonie.
- 89,7 % sont des CDI, contre 26,2 % sur l'ensemble du marché. L'intérim n'en représente que 7,7 %.
- Quand la langue est renseignée, le néerlandais est demandé une fois sur deux, l'anglais dans 21 % des cas.
- Smals publie à lui seul au moins 14 des 39 offres.

---

## Conclusion

Pour un junior data francophone, voici ce que j'en retiens.

Chercher à Bruxelles d'abord, puisque c'est là que se trouve la grande majorité des offres data.

Ne pas compter sur le Forem comme canal principal. Les offres data y sont rares. L'intérim, qui sert de porte d'entrée pour les métiers techniques et le transport, ne joue pas ce rôle pour la data : les entreprises recrutent leurs data analysts elles-mêmes, en CDI. Mieux vaut s'adresser directement à elles (LinkedIn, sites carrière, candidatures spontanées), y compris aux employeurs publics comme Smals.

Apprendre le néerlandais. Dans ces offres, c'est la langue qui ouvre le plus de portes, plus que l'anglais.

## Limites

- Une photo d'un seul jour (le 1er novembre 2026). Les résultats peuvent bouger selon la saison.
- Une seule source. Les offres qui ne passent pas par le Forem n'y sont pas, et l'intérim y pèse plus lourd qu'ailleurs.
- Des colonnes souvent vides : niveau d'études (70 % de vides dans la colonne codée), langues, permis. Pour le niveau d'études, j'ai utilisé la colonne codée. Les 1 586 offres rédigées avec le vocabulaire belge (CESS, type court, type long) n'ont pas de code et ne sont donc pas comptées.
- Des comptages multiples : une offre qui cite plusieurs provinces, plusieurs langues ou plusieurs niveaux d'études est comptée dans chacun. Certains totaux dépassent donc 100 %.
- Un repérage des offres data par mots-clés, forcément imparfait. La classification officielle des métiers du Forem n'a d'ailleurs pas de métier « data analyst ».

## Méthode et utilisation de l'IA

Je me suis servi de Claude comme tuteur.

Pour le code, Claude me donnait l'objectif et des pistes, j'écrivais le code, puis il corrigeait mes erreurs. Quand je bloquais, il m'a donné la solution, que j'ai ensuite expliquée et adaptée.

Pour la rédaction, Claude a remis en forme mes interprétations et ce README à partir de mes idées.

Pour vérifier les résultats, j'ai :
- contrôlé le nombre d'offres et de colonnes à chaque étape (`dim()`) et comparé avec les comptages de l'API ODWB ;
- vérifié la somme des pourcentages et traqué les résultats suspects (un 0 dû à une faute d'accent, une colonne qui n'existait pas…) ;
- vérifié le sens des codes de niveau d'études en croisant les deux colonnes. Les codes du Forem sont décalés d'un cran par rapport à la classification internationale CITE 2011.

Les choix d'analyse (colonnes retenues, regroupements, définition d'un doublon) et les conclusions sont les miens.

## Fichiers

- `analyse_marche_forem.qmd` : le document Quarto (code R et texte)
- `analyse_marche_forem.html` : le rapport généré, avec les graphiques
- `data/offres_forem_2026-11-01.csv` : l'export des offres du 1er novembre 2026
- `README.md` : ce document

## Reproduire l'analyse

1. Installer [R](https://cran.r-project.org/) (j'ai utilisé la version 4.5.2) et [Quarto](https://quarto.org/), ou RStudio qui l'inclut. Aucun package n'est nécessaire.
2. Ouvrir `analyse_marche_forem.qmd` dans RStudio et cliquer sur Render.

## Compétences mobilisées

R de base (`read.csv2`, `table`, `grepl`, `sort`, `barplot`, indexation logique), nettoyage de données (valeurs manquantes, doublons, regroupement de catégories), Quarto, lecture critique d'une source de données.

## Auteur

Christian Nguemewe, Junior Data & Business Analyst
[LinkedIn](https://www.linkedin.com/in/christian-nguemewe) · [GitHub](https://github.com/christiannguemewe4-creator)
