# ENERGY SHIFT : les énergies propres remplacent-elles le fossile, ou s'y ajoutent-elles ?

*Cours : Principes de design et visualisation (UE-INF2353M), Université Lyon 1, M2, 2026-2027*

*Groupe : Mohamed Nour Ben Salah, Nour Ben Mansour, Wissal Oueslati  (n° de groupe : 14)*

*Dépôt : https://github.com/nourbenmansour/Projet-DataViz-Energy-Transition*

---

## 1. Problème abordé et besoin

On lit partout que les énergies propres progressent à toute vitesse, mais cela ne dit pas si elles **remplacent** le fossile ou **s'y ajoutent** pour une demande qui continue de croître. Dans les données d'Our World in Data (OWID), la consommation fossile mondiale a augmenté de 12 855 TWh entre 2015 et 2024, contre 6 139 TWh pour le bas-carbone (nucléaire et renouvelables) : le bas-carbone n'a couvert qu'environ un tiers de la hausse. Sa part dans l'énergie mondiale est passée de 9,7 % en 1990 à 13,4 % en 2024. Les graphiques courants (parts du mix, capacités installées) masquent cette nuance, parce qu'une part qui monte peut coexister avec un volume fossile qui monte aussi. Notre projet répond au besoin de rendre cette distinction visible, d'abord pour le monde, puis pays par pays, sans manipuler de fichiers.

*Précaution : ces données sont des statistiques de consommation, pas des expériences. Nos graphiques montrent des évolutions et des écarts entre pays ; ils ne démontrent pas pourquoi un pays réduit ou non son fossile. Par ailleurs, OWID calcule l'énergie primaire par la méthode de substitution (voir section 3).*

### Sujet et problématique

Le sujet du projet est : **« Transition énergétique : le monde est-il réellement en train de passer aux énergies propres ? »**. Son objectif est d'analyser et de visualiser l'évolution du secteur énergétique mondial : consommation et production, dépendance des pays aux fossiles et aux renouvelables, pays qui progressent le plus, liens entre énergie, développement économique et CO₂, évolution du mix.

**Problématique :** *Comment évoluent la production et la consommation d'énergie dans le monde, et dans quelle mesure les pays progressent-ils vers une transition énergétique bas carbone ?*

Notre question d'atelier (« remplacement ou ajout ? ») est la façon dont nous répondons concrètement à cette problématique. Elle couvre les questions du sujet de la manière suivante :

| Question du sujet | Où elle est traitée |
|---|---|
| 1. Comment la consommation mondiale a-t-elle évolué ? | Vue A (variations annuelles, monde) |
| 2. Quelle place pour les renouvelables face aux fossiles dans le mix ? | Vue A (parts et volumes, bascule %/TWh) et encadré sur la méthode |
| 3. Quels pays sont les plus avancés ? | Vue B (évolution de chaque grand consommateur) et vue C (pic fossile) |
| 4. Lien entre développement économique, consommation et CO₂ ? | Fiche pays (PIB et CO₂ par habitant à côté du fossile) ; vue dédiée seulement si le temps le permet |
| 5. La hausse des renouvelables s'accompagne-t-elle d'une baisse du CO₂ ? | Fiche pays : évolution du CO₂ à côté de celle du fossile |

Le sujet annonce des dashboards sur quatre axes : vue globale, mix énergétique, comparaison des pays, transition bas carbone. Notre page correspond à ces axes : la vue A (globale et mix), la vue B (comparaison des pays), la vue C (transition bas carbone par pays) et, en extension, une vue sur la chaîne d'approvisionnement des technologies propres (qui extrait, raffine et exporte les minerais de la transition). *Note : le descriptif du sujet mentionne Tableau ; les consignes de l'UE imposent D3.js, que nous utilisons.*

## 2. Public cible et tâches

- **Public principal :** grand public averti (étudiants, citoyens curieux, journalistes non spécialistes) qui connaît les mots « renouvelable » et « CO₂ » mais pas la différence entre part (%) et volume (TWh).
- **Public secondaire :** enseignants qui cherchent un support pour parler de transition énergétique.

Trois tâches que la visualisation permet d'effectuer :

1. **Mesurer quelle part de la hausse de la demande mondiale d'énergie est couverte par le bas-carbone, et quelle part par le fossile, pour une année ou une période.** *Exemple : « Entre 2015 et 2024, le bas-carbone a-t-il couvert toute la hausse de la demande, ou seulement une partie ? »*
2. **Repérer, parmi les 30 plus gros consommateurs, les pays en remplacement (fossile en baisse) et ceux en ajout (fossile encore en hausse) entre 2015 et 2024.** *Exemple : « La Chine et l'Inde réduisent-elles leur fossile, ou en ajoutent-elles ? Qui fait le contraire ? »*
3. **Identifier quels grands pays ont déjà passé leur pic de consommation fossile, et en quelle année.** *Exemple : « Les États-Unis ont-ils passé leur pic ? En quelle année ? »*

Ces tâches correspondent aux trois questions qu'un lecteur se pose naturellement : qu'est-ce qui se passe dans le monde ? chez qui ? depuis quand ? Elles suivent une progression du général au particulier (monde, comparaison entre pays, trajectoire d'un pays) et appellent trois vues différentes. La première corrige l'idée « les renouvelables explosent, donc le fossile recule » ; la deuxième compare les pays sur leur évolution plutôt que sur leur niveau (ce qui évite de toujours mettre en tête ceux qui ont de l'hydraulique ou du nucléaire depuis longtemps) ; la troisième donne une réponse datée qui se retient.

## 3. Sources de données

*Fichiers et pages vérifiés le 13 décembre 2026 ; la qualité sera contrôlée lors du nettoyage. Les sources S7 à S11 sont des ajouts recommandés : S7 et S8 sont les plus utiles, S9 à S11 sont optionnelles.*

| Source | Contenu | Intérêt principal | Limites |
|---|---|---|---|
| **S1. Our World in Data, Energy dataset** (xlsx, 19 494 lignes × 130 colonnes, séries jusqu'en 2025) *(principale)* | Consommation par source (TWh), parts, **variations annuelles**, population, PIB. Compile le *Statistical Review of World Energy* (Energy Institute) et Ember. Colonnes utilisées : `fossil_fuels_energy_twh`, `low_carbon_energy_twh`, `*_annual_change_twh`. | Données harmonisées et documentées (codebook) ; les variations annuelles sont déjà calculées, ce qui rend les tâches 1 à 3 directes. | **Méthode de substitution** : l'électricité bas-carbone est comptée comme l'énergie fossile qu'il faudrait brûler pour la produire, ce qui gonfle sa part. Détail disponible pour environ 75 à 80 pays. PIB jusqu'en 2022. Les agrégats (Monde, continents) sont mélangés aux pays. |
| **S2. Tables dérivées du groupe** (dossier Drive `datasets` : pays-année, mix long, régions, classement 2010-2024) | Mêmes données OWID remises en forme (formats long et large, noms en français). | Prêtes pour D3. | Calculent le mix avec une autre convention que S1 (13 % de bas-carbone en 2024 dans S1, plus de 18 % dans ces tables). **Jamais mélangées avec S1 dans une même vue.** |
| **S3. Atlas of Economic Complexity** (Harvard Growth Lab, `atlas.hks.harvard.edu`) *(extension)* | Commerce international bilatéral par produit : HS 1992 (depuis 1995), HS 2012, HS 2022 en codes à 6 chiffres, SITC depuis 1962 ; données nettoyées par une méthode propre au Growth Lab. | Permet d'étudier les importations et la dépendance des pays (question votée à l'atelier), et de suivre des produits de la transition (batteries, panneaux solaires, minerais) ; ressource libre, citation obligatoire. | Le tableau de téléchargement est dynamique ; fichiers volumineux ; il faut choisir des codes HS précis ; c'est du commerce, pas de la consommation d'énergie. |
| **S4. Growth Lab, travaux sur la transition verte** (`growthlab.hks.harvard.edu` ; indice Greenplexity, working paper *Mapping Economic Opportunities in Global Clean Energy Supply Chains*, 2026) | Cadre sur 12 chaînes d'approvisionnement de l'énergie propre. | Fournit la grille conceptuelle (extraction, transformation, fabrication, commerce, déploiement) pour l'extension. | Publication de recherche, pas un jeu de données directement exploitable pour toutes les vues. |
| **S5. IEA, Critical Minerals** *(extension)* | Extraction et raffinage des minerais critiques. | Sépare qui extrait de qui raffine. | Compte gratuit nécessaire, peu de séries longues. |
| **S6. Banque mondiale (WDI)** *(complément)* | PIB par habitant (PPA) après 2022. | Comble le manque de S1 sur le PIB, pour la fiche pays. | À joindre par code ISO3 ; conventions de PIB différentes de celles de S1 (à ne pas mélanger dans une même courbe). |
| **S7. OWID, CO₂ and Greenhouse Gas Emissions** (CSV / XLSX, une ligne par pays et par année ; [github.com/owid/co2-data](https://github.com/owid/co2-data)) *(recommandée)* | Émissions de CO₂ annuelles, par habitant, cumulées, avec trade ; CO₂ pour la plupart des pays depuis 1950 ; mêmes clés pays / année que S1 ; codebook fourni. | **Source la plus facile à ajouter** : elle répond aux questions 4 et 5 du sujet (lien entre énergie, économie et CO₂) sans nouveau format de jointure. Maintenue par OWID (mise à jour le 10/11/2026). | Cadre méthodologique différent de S1 (Global Carbon Budget) ; population 2024 et après issue de projections de l'ONU. |
| **S8. Ember, Yearly Electricity Data** (CSV ; plus de 200 pays ; production, capacité, émissions, demande) *(recommandée)* | Production d'électricité par source, part du propre, intensité carbone de l'électricité ; mise à jour deux fois par mois. | Permet de comparer électricité et énergie totale (idée 3 de l'atelier) et d'expliquer pourquoi le propre paraît plus important dans l'électricité. Citable (« Ember, 2026 »). | Électricité seulement ; le format de téléchargement a changé en juillet 2026 : relire la documentation avant le script de nettoyage. |
| **S9. IRENA, Renewable Energy Statistics 2026** (capacités installées par pays et technologie, 2000-2025) *(optionnelle)* | Capacités solaire, éolien, hydraulique, etc. par pays, en GW ; reprises sous licence CC BY par OWID. | Montre le rythme d'installation (la cause) à côté de la consommation (l'effet) ; répond à l'idée « vitesse de croissance par source ». | Une capacité installée n'est pas de l'énergie produite ; la production est publiée sur une période plus courte (jusqu'en 2024). |
| **S10. USGS, Mineral Commodity Summaries 2026** (data release en CSV, production minière mondiale par pays pour plus de 90 minéraux, 2021-2025) et sa reprise par **OWID** (USGS et British Geological Survey, plus de 150 pays) *(extension)* | Lithium, cobalt, nickel, cuivre, terres rares : qui extrait quoi. Accès libre et sans compte. | **Alternative gratuite à l'IEA** pour la vue « chaîne d'approvisionnement » : l'extraction par pays est directement exploitable. | Peu d'années dans le data release USGS ; le raffinage (plus concentré que l'extraction) n'y figure pas : il faut l'IEA (S5) ou les graphiques publiés de l'IEA. |
| **S11. UN Comtrade** *(extension, accès direct)* | Commerce par pays à l'échelle HS 6 chiffres. C'est la source que l'Atlas (S3) nettoie. | Utile seulement si l'Atlas ne couvre pas un produit précis. | API limitée sans abonnement ; données brutes avec incohérences entre déclarants : préférer l'Atlas. |

**Fusion des sources.** S1 est la base unique des vues A, B et C (clé : code ISO3 + année, agrégats exclus). S7 (CO₂), S8 (Ember) et S6 (PIB) se joignent à S1 par code ISO3 et année pour la fiche pays ; S9 aussi si nous l'utilisons. S3, S4, S5, S10 et S11 restent séparées et n'alimentent que l'extension « ressources critiques ». S2 n'est utilisée que pour des tests.

**Nos recommandations, par ordre de priorité.** (1) S1 pour A, B et C ; (2) **S7 (CO₂)** pour la fiche pays, c'est le meilleur gain pour le moins d'effort ; (3) S8 (Ember) pour l'encadré électricité vs énergie totale ; (4) S6 pour le PIB ; (5) S9 si le temps le permet ; (6) pour l'extension : S3 (Atlas) pour le commerce et S10 (USGS) pour l'extraction.

**Où sont les données.** Les jeux de données et les fichiers de travail sont centralisés dans un **dossier Google Drive partagé du groupe** ([lien](https://drive.google.com/drive/folders/1PBPNhiST2X0UAqm8P-OXBfdZylMbGUjT)). Le dépôt GitHub contient le code, les JSON légers de chaque vue et la documentation.

**Préparation des données.** Script Python (pandas) hors ligne, qui lit le fichier OWID, filtre les pays par code ISO, calcule les parts de la hausse et les années de pic, et exporte un fichier JSON léger par vue.

**Plan de secours :**
- si les variations annuelles manquent pour un pays : les recalculer (niveau de l'année N moins niveau de N-1) ;
- si un pays n'a pas de données détaillées : l'exclure des vues B et C et le lister dans une note, sans l'ignorer en silence ;
- si la série d'un pays démarre tard et que son pic précède les données : calculer le pic sur toute la série disponible (dès 1965) et signaler ces cas ;
- si 2025 est partielle : s'arrêter à 2024 ;
- si le CO₂ (S7) ne se joint pas proprement à S1 : afficher seulement le fossile dans la fiche pays, sans la courbe de CO₂ ;
- si l'extension (commerce, minerais) est inexploitable dans les délais : l'abandonner ; le cœur du projet (S1) répond seul à la question.

## 4. Travaux connexes et inspirations

1. **[Our World in Data, Energy](https://ourworldindata.org/energy).** *Points forts :* sources tracées, indicateurs comparables, bascule graphique / carte. *À améliorer :* un indicateur à la fois ; rien ne répond directement à « remplacement ou ajout ? ». C'est notre source, et notre manque à combler.
2. **[Ember, Electricity Data Explorer](https://ember-energy.org/data/electricity-data-explorer/).** *Points forts :* récit clair, graphiques annotés, données récentes. *À améliorer :* limité à l'électricité, où le bas-carbone pèse bien plus que dans l'énergie totale, ce qui donne une image trop optimiste.
3. **[Atlas of Economic Complexity](https://atlas.hks.harvard.edu/) et [Growth Lab](https://growthlab.hks.harvard.edu/) (Harvard).** *Points forts :* données de commerce nettoyées sur plus de 50 ans, vues par pays et par produit, travaux sur les chaînes de valeur de l'énergie propre. *À améliorer :* concepts difficiles pour le grand public (complexité économique), pas de lien direct avec la consommation d'énergie ; nous les utilisons pour la dépendance aux importations.
4. **[Gapminder](https://www.gapminder.org/tools/) (Hans Rosling).** *Points forts :* l'animation rend une évolution lisible et marquante. *À améliorer :* le mouvement seul empêche une lecture précise ; nous gardons l'année visible et un curseur manuel.
5. **Shneiderman (1996), *The Eyes Have It*.** *Points forts :* le principe « vue d'ensemble, puis zoom et filtre, puis détails à la demande » structure notre parcours (A, puis B, puis C). *À améliorer :* principe général, à adapter avec des vues liées.

## 5. Organisation du groupe

*Organisation confirmée par les trois membres du groupe.*

**Communication :**
- **Discord** pour les échanges quotidiens et les réunions (partage d'écran) ;
- **GitHub** pour le code : Issues pour suivre les tâches, pull requests relues par un autre membre, Wiki pour la documentation ;
- **Google Drive partagé** pour les jeux de données et les fichiers de travail (photos des esquisses, exports).

**Sessions de travail hors séances :**
- **deux sessions par semaine**, le **mardi et le jeudi de 20 h à 22 h** sur Discord (partage d'écran), plus une session longue le **dimanche de 14 h à 17 h** avant chaque jalon ;
- sessions supplémentaires les 7 et 11 janvier pour la répétition de la soutenance (12/01).

**Rôles.** Ils ne sont pas exclusifs : chaque membre code une vue, contribue à la conception, et relit le code d'un autre. Le tableau indique qui pilote chaque domaine (**P** = pilote, **A** = appui).

| Domaine | Mohamed Nour | Wissal | Nour |
|---|---|---|---|
| Nettoyage des données, pipeline | **P** | A | |
| Développement D3 | Vue A | Vue B | Vue C |
| Design (maquettes, palette, mise en page) | A | **P** | A |
| Documentation (Wiki, README, avancement) | A | | **P** |
| Tests utilisateurs | | A | **P** |
| Touche IA | **P** | A | A |

**Calendrier :**

| Période | Tâches | Responsable |
|---|---|---|
| 13-14 déc. | Publication du cadrage sur le Wiki, lien dans la feuille de suivi | Documentation |
| **15 déc.** | **Séance banalisée : peer-review et retours** | Tous |
| 16-20 déc. | Intégration des retours, nettoyage, JSON par vue | Données |
| 21 déc. - 3 janv. | Prototypes D3 : vue A (Mohamed Nour), vue B (Wissal), vue C (Nour), phrase-réponse | Chacun sa vue |
| **6 janv.** | **Séance banalisée : retours sur les prototypes** | Tous |
| 7-8 janv. | Intégration des trois vues, tests utilisateurs (3 personnes, *think aloud*) | Tests |
| 9-11 janv. | Corrections, répétition de la démo, support de soutenance | Tous |
| **12 janv.** | **Soutenance** | Tous |
| 13-23 janv. | Corrections après la soutenance, documentation finale ; **rendu final le 23/01 à 23 h 59** | Documentation, tous |

**Risques :** pic fossile mal défini quand la série démarre tard (plan B ci-dessus) ; méthode de substitution mal comprise du public (encadré explicatif, maquette 9) ; extension commerce trop lourde (abandonnée si besoin).

**Choix techniques :** Python + pandas pour la préparation hors ligne ; **D3.js v7** pour la visualisation (exigé par l'UE ; le descriptif du sujet parlait de Tableau) car il permet les vues liées, les transitions et le contrôle fin des encodages ; Bootstrap ou Pico pour la grille ; `d3-scale-chromatic` (palette ColorBrewer, adaptée au daltonisme) ; GitHub Pages pour la démo. Séparer la préparation de l'affichage garde les pages légères.

## 6. Esquisses initiales

*Cliquer sur une image pour l'agrandir. Les valeurs des esquisses sont données à titre d'exemple, sauf pour les trois idées retenues (étape 5) et les huit idées complémentaires (étape 2), calculées sur les données réelles d'Our World in Data.*

### Étape 1 : questions et vote

Nous avons écrit douze questions « Comment pourrait-on… ? » en précisant le public (QUI) et la tâche (QUOI), puis chacun a voté (trois votes par personne). La question « Comment pourrait-on permettre au grand public de voir si les énergies propres remplacent les énergies fossiles ou s'y ajoutent seulement ? » a reçu 3 votes sur 9, un de chaque membre. Celle sur la part de la nouvelle demande couverte par le propre et celle sur la dépendance aux importations en ont reçu 2 chacune.

<a href="https://github.com/user-attachments/assets/97d14f48-a26e-486c-8392-75f567e32e2f"><img src="https://github.com/user-attachments/assets/97d14f48-a26e-486c-8392-75f567e32e2f" alt="Étape 1 : questions et vote" width="900"></a>

### Étape 2 : brainstorming (10 idées)

Pour répondre à la question retenue, nous avons esquissé dix idées de visualisations, une par feuille :

1. Aires empilées 1965-2024 du mix mondial, avec bascule TWh / %.
2. « Qui couvre la nouvelle demande ? » : barres divergentes par année, le propre au-dessus de l'axe et le fossile en dessous.
3. Deux courbes : part bas-carbone dans l'électricité et dans l'énergie totale.
4. Carte du monde de la part bas-carbone par pays, avec curseur temporel.
5. Small multiples des plus gros consommateurs, avec le pic fossile marqué.
6. Slope chart 2015 → 2024 de la consommation fossile par pays.
7. Nuage de points : variation du bas-carbone et variation du fossile, avec une zone « remplacement » et une zone « ajout ».
8. Carte de la dépendance aux importations fossiles.
9. Nuage part bas-carbone et CO₂ par habitant, avec la trajectoire de chaque pays.
10. Fiche pays : une phrase-réponse et un mini-graphique.

<a href="https://github.com/user-attachments/assets/4d1a9045-54c0-4495-9d1f-7a9de99f7e2b"><img src="https://github.com/user-attachments/assets/4d1a9045-54c0-4495-9d1f-7a9de99f7e2b" alt="Étape 2 : les dix idées" width="900"></a>

**Huit idées complémentaires.** En regardant nos données, nous avons ajouté huit visualisations qui répondent aux mêmes tâches. Pour chacune, la feuille donne le but et les données que nous avons, que nous souhaiterions et que nous pouvons calculer. Les valeurs dessinées viennent des données d'Our World in Data (variations 2015-2024 et 2024, parts bas-carbone, PIB 2022).

1. **Heatmap pays x année** du fossile : une case par pays et par année, vert si le fossile baisse, brun s'il monte (tâche 2).
2. **100 carrés** : 32 carrés pour la part de la hausse 2015-2024 couverte par le bas-carbone (+6 139 TWh), 68 pour le fossile (+12 855 TWh) (tâche 1).
3. **Haltères** : part du bas-carbone en 2015 et en 2024 pour dix grands pays (tâche 2).
4. **Courbes cumulées depuis 2001** : +48 100 TWh pour le fossile contre +10 400 TWh pour le bas-carbone (tâche 1).
5. **Cascade 2024** : la hausse de +3 500 TWh décomposée par source, charbon, pétrole, gaz, nucléaire, hydro, solaire, éolien et autres (tâche 1).
6. **Classement** (bump chart) de huit grands pays par part de bas-carbone en 2000, 2010 et 2024 : le Japon passe du 3e au 6e rang, le Royaume-Uni du 6e au 3e (tâches 2 et 3).
7. **Nuage richesse et fossile par habitant** : PIB par habitant et énergie fossile par habitant en 2022, pour répondre à la question 4 du sujet.
8. **Jauges** : part de la hausse couverte par le bas-carbone, 32 % sur 2015-2024, 36 % en 2024, 21 % en 2018 (tâche 1).

<a href="https://github.com/user-attachments/assets/6b8df49a-d405-488a-84f0-bed6bf380790"><img src="https://github.com/user-attachments/assets/6b8df49a-d405-488a-84f0-bed6bf380790" alt="Idées complémentaires 1 à 4" width="900"></a>

<a href="https://github.com/user-attachments/assets/0ecb7c06-221d-4b9a-bbbc-e0e0b1bef521"><img src="https://github.com/user-attachments/assets/0ecb7c06-221d-4b9a-bbbc-e0e0b1bef521" alt="Idées complémentaires 5 à 8" width="900"></a>

Elles ne remplacent pas l'idée n° 2 choisie pour les Crazy 8s. Nous les gardons comme options : 2, 4, 5 et 8 pour la vue A, 1, 3 et 6 pour la vue B, 7 pour la fiche pays.

### Étape 3 : esquisser les données

Pour chaque esquisse, nous avons listé les données que nous avons, celles que nous aimerions avoir et celles que nous pouvons calculer.

<a href="https://github.com/user-attachments/assets/d2e9ed1e-0f23-4119-9fc4-d3a045172900"><img src="https://github.com/user-attachments/assets/d2e9ed1e-0f23-4119-9fc4-d3a045172900" alt="Étape 3 : esquisser les données" width="900"></a>

| Données que nous avons | Données que nous souhaiterions | Données que nous pouvons calculer ou simuler |
|---|---|---|
| Pays, code ISO, année (1965-2024) | Importations et exportations de charbon, pétrole et gaz par pays | Variation annuelle fossile et bas-carbone (remplacement ou ajout) |
| Consommation par source : charbon, pétrole, gaz, nucléaire, hydro, solaire, éolien (TWh) | Flux bilatéraux : qui vend de l'énergie à qui | Dépendance nette aux importations : (consommation − production) / consommation |
| Parts de chaque source dans l'énergie et dans l'électricité (%) | Émissions de CO₂ par pays et par habitant | Année du pic de consommation fossile par pays |
| Production d'électricité par source (TWh, jusqu'en 2025) | Énergie finale par usage (transport, chauffage, industrie) | Part du monde de chaque pays producteur |
| Production de charbon, pétrole et gaz (TWh, 34 à 50 pays) | Minerais critiques (lithium, cobalt, terres rares) et composants | Taux de croissance moyen sur 5 et 10 ans par source |
| Importations nettes d'électricité (TWh) | PIB après 2022 | Groupes de pays (continent, niveau de revenu) |
| Population, PIB (jusqu'en 2022), consommation par habitant | Investissements dans les énergies propres par pays | Intensité carbone de l'énergie (CO₂ / TWh) après jointure |

Les données disponibles viennent du jeu de données énergie d'Our World in Data. Les données souhaitées les plus faciles à obtenir sont les émissions de CO₂, dans le jeu de données CO₂ d'OWID qui a les mêmes clés pays et année (source S7, section 3).

### Étape 4 : Crazy 8s

Nous avons choisi l'idée n° 2, « Qui couvre la nouvelle demande ? », parce que ses données existent déjà dans OWID. Chaque membre a dessiné huit variantes de cette idée, soit 24 esquisses.

<table>
<tr>
<td align="center"><a href="https://github.com/user-attachments/assets/2718beae-481f-4869-8ce5-92f7dac37018"><img src="https://github.com/user-attachments/assets/2718beae-481f-4869-8ce5-92f7dac37018" alt="Crazy 8s de Mohamed Nour" width="320"></a><br>Mohamed Nour</td>
<td align="center"><a href="https://github.com/user-attachments/assets/66e0e610-2f3f-44cd-9944-ced176a4471f"><img src="https://github.com/user-attachments/assets/66e0e610-2f3f-44cd-9944-ced176a4471f" alt="Crazy 8s de Nour" width="320"></a><br>Nour</td>
<td align="center"><a href="https://github.com/user-attachments/assets/83570359-b65a-4fff-9c80-af156197eae5"><img src="https://github.com/user-attachments/assets/83570359-b65a-4fff-9c80-af156197eae5" alt="Crazy 8s de Wissal" width="320"></a><br>Wissal</td>
</tr>
</table>

| # | Mohamed Nour | Nour | Wissal |
|---|---|---|---|
| 1 | Barres divergentes annuelles, monde | Barres empilées positives et négatives par source | Ligne cumulée fossile et bas-carbone depuis 2000 |
| 2 | Moyenne glissante sur 3 ans | Une barre par décennie | Aires cumulées depuis 1990 |
| 3 | Sélecteur de pays | Small multiples : 6 régions | Comparaison de 2 pays côte à côte |
| 4 | Électricité seule | Énergie totale seule | Électricité et énergie totale superposées |
| 5 | Nuage Δ bas-carbone / Δ fossile, un point par année | Même nuage, un point par pays | Même nuage animé dans le temps |
| 6 | Heatmap pays × année (vert = remplacement, brun = ajout) | Calendrier type « GitHub » par pays | Carte : dernière année en remplacement ou en ajout |
| 7 | Phrase-titre et mini-graphique | KPI « X % de la nouvelle demande couverte » | Jauge annuelle 0-100 % |
| 8 | Barres animées « course » année par année | Waterfall de la variation d'une année par source | Pictogrammes : 1 carré = 100 TWh |

### Étape 5 : les 3 idées retenues

Nous avons confronté les 24 esquisses aux données disponibles et retenu trois idées, qui répondent aux trois tâches du public (section 2).

* **A, qui couvre la nouvelle demande ?** Barres groupées par année (propre en vert, fossile en brun), moyenne sur 3 ans, titre-réponse en haut (tâche 1). Le fossile ajoute plus de TWh que le bas-carbone dans 33 des 35 années ; les deux exceptions, 2019 et 2020, sont celles du Covid.
* **B, remplacement ou ajout, pays par pays :** nuage des 30 plus gros consommateurs, une zone « remplacement » et une zone « ajout », taille = population (tâche 2). 16 pays sont en remplacement et 14 en ajout entre 2015 et 2024 ; la Chine, l'Inde, l'Indonésie et le Vietnam sont en ajout, le Royaume-Uni, l'Allemagne, la France et le Japon en remplacement.
* **C, quels pays ont passé leur pic fossile ?** Une courbe par pays pour les 12 plus gros consommateurs, point noir au maximum, vert si le pic est franchi avant 2022 (tâche 3). Cinq pays ont franchi leur pic entre 2007 et 2018 (États-Unis 2007, Japon 2012, Brésil 2014, Corée du Sud et Canada 2018) ; la Chine, l'Inde, l'Iran, l'Arabie saoudite et l'Indonésie sont encore à leur maximum en 2024. Pour la Russie (1989) et l'Allemagne (1979), le pic précède 1990 : le point est placé en début de courbe.

Un clic sur un pays dans B ouvre sa fiche (maquette 7) et met en évidence sa courbe dans C.

Maquettes A, B et C :

<a href="https://github.com/user-attachments/assets/8dcb9753-c4b2-45d3-8d62-1edbd859deb0"><img src="https://github.com/user-attachments/assets/8dcb9753-c4b2-45d3-8d62-1edbd859deb0" alt="Idée A : qui couvre la nouvelle demande ?" width="900"></a>

<a href="https://github.com/user-attachments/assets/87c15beb-08fd-4116-8c64-5afaf9b23826"><img src="https://github.com/user-attachments/assets/87c15beb-08fd-4116-8c64-5afaf9b23826" alt="Idée B : remplacement ou ajout, pays par pays" width="900"></a>

<a href="https://github.com/user-attachments/assets/524d9a93-1210-4b01-90d3-d86c239d9d2e"><img src="https://github.com/user-attachments/assets/524d9a93-1210-4b01-90d3-d86c239d9d2e" alt="Idée C : quels pays ont passé leur pic fossile ?" width="900"></a>

### Maquettes de l'interface

À partir des trois idées, nous avons esquissé les écrans de la page : l'accueil, les trois vues, la fiche d'un pays, le comparateur, l'encadré de méthode et l'extension.

<a href="https://github.com/user-attachments/assets/5c9991f8-bc06-41e0-9ca3-b5d025c451b9"><img src="https://github.com/user-attachments/assets/5c9991f8-bc06-41e0-9ca3-b5d025c451b9" alt="Planche de maquettes 1 : maquettes 1 à 8" width="900"></a>

<a href="https://github.com/user-attachments/assets/f5e21a04-75d3-4586-a372-236925477ceb"><img src="https://github.com/user-attachments/assets/f5e21a04-75d3-4586-a372-236925477ceb" alt="Planche de maquettes 2 : maquettes 9 et 10" width="900"></a>

| N° | Maquette |
|---|---|
| 1 | Page d'accueil : la question, puis les trois vues |
| 2 | Vue A : barres par année, bascule 1 an / 3 ans, choix du pays |
| 3 | Vue A : survol d'une année (infobulle avec la part de la hausse couverte) |
| 4 | Vue B : remplacement ou ajout, pays par pays |
| 5 | Vue B : clic sur un pays |
| 6 | Vue C : pic de consommation fossile |
| 7 | Fiche d'un pays : phrase-réponse et chiffres clés |
| 8 | Comparateur de deux pays, à la même échelle |
| 9 | Encadré : méthode de substitution |
| 10 | Extension : ressources critiques (extraction et raffinage) |

### Approche de conception envisagée

Le parcours tient sur une seule page, du général au particulier :

```
┌──────────────────────────────────────────────────────┐
│  Le propre remplace-t-il le fossile ... ou s'y ajoute ?│  <- phrase-réponse
├───────────────────────────────────┬──────────────────┤
│ A  barres par année               │ chiffres de      │
│    propre (haut) / fossile (bas)  │ l'année survolée │
│    [ 1 an | moyenne 3 ans ] [monde|pays]             │
├───────────────────────┬───────────┴──────────────────┤
│ B  nuage                │ C  small multiples         │
│  remplacement / ajout   │  pic fossile par pays      │
├─────────────────────────┴────────────────────────────┤
│ filtre d'année · continent · méthode et sources       │
└──────────────────────────────────────────────────────┘
```

Encodages prévus :
- **Vue A (barres divergentes) :** variation annuelle en TWh ; bas-carbone au-dessus de l'axe (vert-bleu), fossile en dessous (brun) ; bascule 1 an / moyenne sur 3 ans pour lisser le Covid ; survol = chiffres et part de la hausse couverte.
- **Vue B (nuage) :** axe x = évolution de la part bas-carbone (points de %), axe y = évolution de la consommation fossile (%), 2015 à 2024 ; zone brune « ajout » au-dessus de zéro, zone verte « remplacement » en dessous ; taille = population ; clic = fiche du pays.
- **Vue C (small multiples) :** une courbe fossile par grand pays, point noir au maximum, couleur selon que le pic est franchi ou non, même échelle relative.
- **Liens entre vues :** sélectionner un pays en B met en évidence sa courbe en C ; le filtre d'année met à jour la phrase-réponse.

**Touche IA** (après le cœur du projet, vue B en priorité) :
- **Typologie automatique des trajectoires :** un regroupement (k-means) des pays selon l'évolution de leur part bas-carbone et de leur fossile, pour faire apparaître quelques profils (« remplacement net », « ajout », « stagnation ») colorés dans la vue B. Le résultat est vérifié à la main avant d'être affiché.
- **Commentaires de pays générés par un LLM, hors ligne :** une phrase-réponse par pays (maquette 7), produite à partir des chiffres du JSON, **relue et corrigée par nous**, puis stockée dans le fichier de données. Le site reste statique : aucun appel à un modèle dans le navigateur, donc aucune clé exposée et aucune phrase non vérifiée.
- **Transparence :** une mention sur la page indique quelles parties ont été produites avec de l'IA et vérifiées par le groupe.

**Priorités :** la vue A et la phrase-réponse d'abord (cœur du projet), puis B, puis C, puis la touche IA ; l'extension « ressources critiques » (maquette 10, données S3 et S5) seulement si le cœur est terminé.

**Couleurs :** 6 couleurs au maximum, lisible en noir et blanc ; vert-bleu = bas-carbone, brun = fossile, gris = reste.

## Questions pour le peer-review

1. La phrase-réponse en haut de page est-elle claire sans avoir suivi notre raisonnement ?
2. Les barres divergentes (propre au-dessus, fossile en dessous) se lisent-elles sans explication ?
3. La méthode de substitution est-elle assez bien expliquée ?
4. Trois vues pour une seule question : est-ce trop ?
