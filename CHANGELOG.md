# Changelog

Toutes les modifications notables de ce projet sont documentées dans ce fichier.

Le format est basé sur [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/)
et ce projet adhère au [Semantic Versioning](https://semver.org/lang/fr/).

## [1.15.1] - 2026-12-12

### Corrigé
- `\axegradue` et `\reperegradue` (et leurs variantes `…points`) :
  les points sont marqués d'une croix de la couleur du point, selon la
  convention scolaire, et non plus d'un disque plein.

### Version
- 1.15.0 → 1.15.1

## [1.15.0] - 2026-11-07

### Ajouté
- Option `coupureformules` : `\usepackage[coupureformules]{outilsprof}`
  rend à LaTeX ses valeurs de `\relpenalty` et `\binoppenalty`
  (coupure des formules en ligne autorisée, pas de débordement en
  colonne étroite). Une option inconnue déclenche un avertissement.

### Modifié
- `profbox` : un titre vide (`\begin{profbox}[][couleur]`) donne le
  titre par défaut au lieu d'une barre de titre vide ; on peut ainsi
  changer la couleur seule.

### Corrigé
- Couleur composée dans les boîtes (`retenir`, `vigilance`, `methode`,
  `profbox` et les commandes `\boite…`) : `[red!50]` provoquait
  l'erreur « Undefined color » (`red!50!10`). La couleur passe
  désormais par `\colorlet`, ce qui marche aussi pour les boîtes
  imbriquées.

### Documentation
- README : option `coupureformules`, ordre des arguments de `profbox`,
  `couleurProf` dans les couleurs par défaut.

### Tests
- Section 16 de `tests/test-commandes.tex` : `profbox`, couleurs
  composées, boîtes imbriquées, coupure sur plusieurs pages, formule
  non coupée.

### Version
- 1.14.0 → 1.15.0

## [1.14.0] - 2026-11-06

### Ajouté
- Environnement `profbox` pour les fiches enseignant :
  `\begin{profbox}[titre][couleur] ... \end{profbox}`. Titre par défaut
  « Note pour l'enseignant », couleur par défaut `couleurProf` (gris
  foncé). La boîte est sécable sur plusieurs pages (bibliothèque
  tcolorbox `breakable`, désormais chargée par le package).

### Version
- 1.13.0 → 1.14.0

## [1.13.0] - 2026-11-06

### Modifié
- Plus de coupure de formule en fin de ligne après un « = » ou un « + » :
  le package fixe `\relpenalty=10000` et `\binoppenalty=10000`. Une
  égalité qui ne tient pas en fin de ligne passe entière à la ligne
  suivante. Ces deux lignes n'ont plus à figurer dans les préambules.

### Version
- 1.12.9 → 1.13.0

## [1.12.9] - 2026-10-24

### Modifié
- Noms internes préfixés : les 87 macros, longueurs, compteurs et
  booléens internes des sections 1-A et 1-B (`\axeLongueur`, `\tmpX`,
  `\repereListeElements`, `\largeurPt`…) deviennent `\op@…`, et
  `\dopMaskedContent` devient `\__dop_contenu_masque:`. Ils ne peuvent
  plus entrer en conflit avec un autre package ou une macro du
  document. Seules les commandes documentées restent sans préfixe.
  Rendu inchangé (exemples et tests identiques au pixel près).

### Version
- 1.12.8 → 1.12.9

## [1.12.8] - 2026-10-24

### Modifié
- Dépendances : `pgffor` n'est plus chargé explicitement (TikZ le
  charge déjà). `xparse` est gardé, avec un commentaire : il reste
  nécessaire avant LaTeX 2020-10 (TexpadTeX 2017).
- `\soustraction` : suppression de deux affectations inutiles dans
  l'échange des termes (rendu inchangé).
- Makefile :
  - `VERSION` est lue dans le `.sty` : la version ne se change plus
    qu'à un seul endroit.
  - `make ci` part de `cleanall` : les PDF sont toujours recompilés
    (avec `clean`, ils pouvaient paraître à jour).
  - `make git-commit` ne fait plus `git add .` ni de push : il commite
    les fichiers déjà indexés. Nouvelle cible `make push`.
  - `make smoke-test` compile dans `tests/smoke/` avec le `.sty` du
    dépôt, au lieu de `/tmp` et de la version installée.

### Version
- 1.12.7 → 1.12.8

## [1.12.7] - 2026-10-24

### Corrigé
- `\division` décimale : la virgule du quotient avait une police
  fixe (`\small\bfseries`) et ignorait l'option `taille`. Elle
  suit maintenant `taille`, en gras ; le rendu par défaut ne change
  pas.
- Commentaire de la section 3-B : `taille` vaut `small` par défaut,
  et non `normalsize`.

### Ajouté (tests)
- `tests/test-commandes.tex` : section 15, division décimale en
  `taille=Large`.

### Version
- 1.12.6 → 1.12.7

## [1.12.6] - 2026-10-24

### Corrigé
- `\reperegradue` : les espaces des noms de points disparaissaient
  (`Point A/(1,2)` s'affichait « PointA »), car la liste était lue
  jeton par jeton avec un argument non délimité. Les espaces sont
  maintenant gardés dans les noms ; ceux en début et en fin de
  chaque partie (nom, coordonnées, couleur) sont retirés.

### Ajouté (tests)
- `tests/test-commandes.tex` : section 14, noms de points avec espaces.

### Version
- 1.12.5 → 1.12.6

## [1.12.5] - 2026-10-23

### Corrigé
- Variables internes `\l_tmpc_int`, `\l_tmpd_int`, `\l_tmpc_tl`
  déclarées dans l'espace de noms du noyau LaTeX : si un autre
  package les déclarait aussi, le chargement échouait
  (« Control sequence \l_tmpc_int already defined »). Elles
  deviennent `\l__op_tmpc_int`, `\l__op_tmpd_int`, `\l__op_tmpc_tl`.
- `\l_tmpd_tl` était utilisée sans être déclarée ; elle devient
  `\l__op_tmpd_tl`, déclarée. Vérifié avec le mode
  `check-declarations` d'expl3 : plus aucune variable expl3 non
  déclarée.

### Ajouté (tests)
- `tests/test-commandes.tex` : le préambule déclare ces variables
  avant de charger le package.

### Version
- 1.12.4 → 1.12.5

## [1.12.4] - 2026-10-23

### Ajouté
- Opérations sur durées et angles : option `taille`, comme les
  autres opérations posées. La figure (colonnes, interlignes)
  s'agrandit avec la police. Sans l'option, rendu inchangé.

### Corrigé
- Opérations sur durées et angles : un résultat nul n'affichait
  rien ; il s'écrit désormais `0` dans la dernière colonne utilisée
  par les termes (`\soustractiondurees[solution]{1+2, 1+2}` → « 0 h »).
- `\division` : un reste nul est écrit (convention scolaire).
- Section 4-D : `\int_incr:N` remplacé, conformément à la note de
  compatibilité expl3 2017 (TexpadTeX).

### Ajouté (tests)
- `tests/test-commandes.tex` : section 13, un cas par correction.

### Divers
- Makefile : `make test` (et donc `make ci`) compile aussi les tests
  de non-régression (`make compile-tests`) ; un test en échec arrête
  make et affiche la fin du log.
- Makefile : la compilation utilise le `.sty` du dépôt et non la
  copie installée dans `TEXMF_HOME`.

### Version
- 1.12.3 → 1.12.4

## [1.12.3] - 2026-10-23

### Corrigé
- `\reperegradue` : quand l'origine n'est pas (0 ; 0), l'étiquette
  masquée était celle de la valeur 0 et non celle de l'origine.
  Avec `origine={(2,3)}`, « 2 » et « 3 » chevauchaient « Ω(2 ; 3) »
  et le « 0 » manquait sur les deux axes.
- `\reperegradue` : séparateur des milliers à la française
  (`2 000` et non `2.000`), comme `\axegradue`.
- `\reperegradue` : les étiquettes des graduations et le « O » sont
  inclus dans la boîte englobante ; ils ne débordent plus sur le
  texte voisin ni dans la marge.
- `\addition` et opérations sur durées et angles : message d'erreur
  clair au-delà de la limite de TeX, au lieu d'un résultat faux
  (`2000000000 + 2000000000` donnait `-294967296`).
- `\division` : les espaces dans `dividende` et `diviseur` sont
  ignorés (`dividende=1 234` provoquait « Missing number »).

### Ajouté (tests)
- `tests/test-commandes.tex` : section 12, un cas par correction.

### Version
- 1.12.2 → 1.12.3

## [1.12.2] - 2026-10-23

### Corrigé
- Section 4-D : un `|` en fin de composante ajoutait des minutes
  (ou des secondes pour les angles) fantômes au résultat.
  `\additiondurees[solution]{3+4||, 0+5}` donnait « 19 j 21 h 2 min ».
- Section 4-D : l'option `couleurcorrige` était ignorée.
- Sections 3-B et 4-D : une seule règle de masquage, commune aux
  deux sections. Chaque `|` masque le caractère suivant ; un `|`
  suivi d'un autre `|` ou placé en fin de nombre masque un `0`
  implicite compté dans le calcul. Corrige :
  - `4||` en mode `corrige` qui affichait « 4|0 » au lieu de « 400 » ;
  - `4||` en section 4-D qui n'affichait qu'une case ;
  - `1||4` qui affichait trois cases mais valait 14 (vaut désormais 104).
- `\axegradue`, `\reperegradue` : les options ne persistent plus
  d'un appel au suivant.
- `\axegradue` : les points sont placés à la même échelle que les
  graduations, même si `fin − debut` n'est pas un multiple de `pas`.
- Opérations posées : le résultat et les produits partiels sont
  écrits en chiffres bruts (`6912` et non `6 912`), alignés sur les
  termes ; les cases masquées ont la largeur d'un chiffre.
- Option `taille` : elle n'avait aucun effet (nœuds forcés en
  `\small`). Elle fonctionne désormais ; défaut `small`, rendu
  inchangé. Ajoutée aussi à `\division`.
- Messages d'erreur clairs pour un diviseur nul et pour les nombres
  dépassant la limite de TeX (division, multiplication), au lieu de
  « Arithmetic overflow ».
- Commentaire du `.sty` corrigé : `\additiondurees{3+12, 5+30}`
  signifie 3 j 12 h + 5 j 30 h (le premier champ est le jour).

### Modifié
- Cases des chiffres masqués : rectangle gris avec une bordure
  noire fine (au lieu d'un contour blanc), plus visible à l'impression.

### Ajouté (tests)
- `tests/test-commandes.tex` : section 11, un cas par correction.

### Version
- 1.12.1 → 1.12.2

## [1.12.1] - 2026-10-23

### Corrigé
- Section 1-A (`\axegradue`) : les graduations s'affichent sans
  « .0 » final (`1, 2, 3` au lieu de `1.0, 2.0, 3.0`), avec la
  virgule décimale (`0,5`) et l'espace des milliers (`1 000`).
  Le calcul des valeurs est désormais décimal exact (`\fp_eval:n`),
  ce qui supprime les erreurs d'arrondi (`0.20001`, `0.30002`…).
- Section 1-B (`\reperegradue`) : virgule décimale sur les
  graduations, l'origine Ω et les coordonnées des points.

### Divers
- Makefile : `VERSION` alignée sur la version du package
  (était restée à `1.2`).

### Version
- 1.12.0 → 1.12.1

## [1.12.0] - 2026-10-08

### Ajouté
- Section 3-B et 4-D : option `corrige` pour afficher en couleur
  (bleu par défaut) les chiffres masqués par `|`, au lieu du
  rectangle gris. Utile pour générer un corrigé d'exercice.
- Option `couleurcorrige` pour personnaliser la couleur des
  chiffres cachés (défaut : `blue!80!black`).

  ```latex
  \addition[solution]{1|4, 56}                 % élève : 1▢ + 56
  \addition[solution, corrige]{1|4, 56}        % corrigé : 1𝟒 + 56
  \addition[solution, corrige,
            couleurcorrige=red!80!black]{1|4, 56}  % en rouge
  ```

  L'option est disponible sur `\addition`, `\soustraction`,
  `\multiplication`, ainsi que sur les quatre opérations de la
  section 4 (`\additiondurees`, `\soustractiondurees`,
  `\additionangles`, `\soustractionangles`).

### Ajouté (tests)
- Dossier `tests/` avec un fichier de non-régression enrichi
  `tests/test-commandes.tex` couvrant les cas limites du masquage
  (`47|`, `4||`, `|12`, nombres entièrement masqués), les
  opérations sur nombres, durées et angles, la division
  euclidienne et décimale, les axes, repères, boîtes colorées,
  et le mode corrigé avec couleurs personnalisées.

### Version
- 1.11.1 → 1.12.0

## [1.11.1] - 2026-09-27

### Corrigé
- Section 3-B (`\addition`, `\soustraction`, `\multiplication`) :
  un `|` en fin de nombre masque désormais un `0` implicite qui
  est **utilisé dans le calcul**, et non plus ignoré.

  Avant, `47|` était nettoyé en `47` pour le calcul, alors que
  l'affichage montrait `47▢` — la valeur affichée ne correspondait
  pas à la valeur calculée.

  | Entrée        | Avant           | Après             |
  |---------------|-----------------|-------------------|
  | `47\|`        | 47              | **470**           |
  | `47\|\|`      | 47              | **4700**          |
  | `4\|7`        | 47 (inchangé)   | 47 (inchangé)     |
  | `\|47`        | 47 (inchangé)   | 47 (inchangé)     |

  Les `|` **au milieu** ou **en début** de nombre restent de
  simples marqueurs de masquage : aucun `0` n'est ajouté.

- Section 4-D (`\additiondurees`, `\soustractiondurees`,
  `\additionangles`, `\soustractionangles`) : même correction,
  appliquée composante par composante.

  Exemple : `\soustraction[solution]{8|3, 47|}` affiche
  maintenant `387` (calcul de `470 − 83`), au lieu de `36`
  (calcul de `47 − 83`).

### Ajouté
- Dossier `tests/` avec un fichier de non-régression
  `tests/test-commandes.tex` couvrant toutes les commandes du
  package : masquage `|` (additions, soustractions,
  multiplications, durées, angles), division euclidienne et
  décimale, axes, repères, boîtes colorées, unités.
- Règles `.gitignore` pour les fichiers de test temporaires à la
  racine (`/test_*.tex`, `/testminimal.tex`) et les PDF générés.

### Version
- 1.11.0 → 1.11.1

## [1.11.0] - 2026-09-27

### Ajouté
- Section 3-A : option `decimales=n` pour `\division`. Le dividende
  reste un entier, mais `n` colonnes vides sont réservées à droite
  pour le développement décimal, et le quotient est affiché avec
  `n` décimales.

  ```latex
  \division[dividende=1000, diviseur=70, solution, decimales=5,
            etapes={70, 280, 140, 560, 350, 490, 70}]

## [1.10.2] - 2026-09-26

### Corrigé
- Section 3-B : correction de la macro `\__op_underscore:` qui
  provoquait l'erreur `pgfkeys Error: I do not know the key
  '/tikz/linewidth'` à chaque appel de `\addition`,
  `\soustraction` ou `\multiplication`. En mode expl3, `line width`
  (avec espace) est lu comme `linewidth` ; la clé correcte est
  `line~width` (tilde = espace non absorbé), ou plus simplement
  `thin`.

### Modifié
- Section 3-B : les rectangles de masquage des chiffres ont
  désormais un contour blanc fin (`draw=white, thin`) qui les
  sépare visuellement des chiffres voisins.
- Section 3-B : les rectangles sont descendus d'1 mm
  (`baseline=-0.5ex+1mm`) pour mieux s'aligner avec la ligne
  de base du texte.

### Version
- 1.10.1 → 1.10.2

## [1.10.1] - 2026-09-25

### Corrigé
- Section 3-B : le rectangle de masquage `|` s'affiche désormais en
  gris clair (`gray!20`) via un `\fill` TikZ pur, au lieu d'un
  rectangle noir dû à `\fcolorbox` mal interprété dans un nœud.
- Section 3-B : suppression de l'option `baseline={...current
  bounding box...}` dans les trois `tikzpicture` d'opérations
  (`\addition`, `\soustraction`, `\multiplication`), qui
  provoquait l'erreur `No shape named 'currentboundingbox' is
  known`. L'alignement vertical est désormais assuré par un
  `\raisebox{-0.5\height}{...}` autour de chaque picture.
- Section 3-B : position des traits horizontaux ajustée
  (`+ 0.5mm` au lieu de `+ 3.5mm` / `+ 2mm`) dans `\addition`,
  `\soustraction` et `\multiplication`. Suppression d'un bloc de
  trait dupliqué dans la multiplication, qui produisait un trait
  double sous les produits partiels.
- Section 3-B, `\addition` : le trait et le résultat sont désormais
  positionnés relativement au dernier terme (décalages de `-3mm` et
  `-6mm` par rapport à `-n \l__op_h_dim`) au lieu d'occuper une
  ligne complète supplémentaire (`-(n+1)` et `-(n+1.2)`). Rendu
  plus compact et lisible.

### Modifié
- Section 3-B, `\multiplication` : l'espace réservé aux produits
  partiels et le trait de séparation qui les suit sont toujours
  affichés (dès que le multiplicateur comporte plusieurs chiffres),
  y compris sans l'option `solution`. En revanche, les **valeurs**
  des produits partiels et le **résultat final** ne s'affichent que
  si `solution` est activée. Comportement adapté à la préparation
  d'exercices à trous.

### Exemple
\multiplication{234, 56}             → place réservée, rien rempli
\multiplication[solution]{234, 56}   → tout affiché (1 404, 11 700, 13 104)

### Version
- 1.10 → 1.10.1

## [1.10] - 2026-09-24

### Ajouté
- Section 2 : commande `\reponse` pour tracer une ligne à compléter
  de longueur fixe (6 cm par défaut, modifiable via un argument
  optionnel).
- Section 2 : commande `\grandeReponse` pour tracer une ligne à
  compléter sur une fraction de `\textwidth` (1 par défaut).
- Rendu basé sur `\rule[-0.5ex]{longueur}{0.4pt}` : trait net,
  positionné sous la ligne de base, épaisseur contrôlée.

### Exemples
\reponse              → ligne de 6 cm
\reponse[3cm]         → ligne de 3 cm
\grandeReponse        → ligne sur toute la largeur
\grandeReponse[0.5]   → ligne sur 50 % de la largeur

### Version
- 1.9 → 1.10

## [1.9] - 2026-09-23

### Ajouté
- Masquage de chiffres avec `|` dans les opérations de nombres
  (`\addition`, `\soustraction`, `\multiplication`) : le chiffre
  qui suit le `|` est utilisé dans le calcul mais remplacé par
  un underscore bas à l'affichage.
- Même fonctionnalité pour les opérations sur durées et angles
  (`\additiondurees`, `\soustractiondurees`, `\additionangles`,
  `\soustractionangles`).

### Exemple
\addition[solution]{1|4, 56}   →  « 1 _ » + « 5 6 » = « 7 0 »

## [1.8] - 2026-09-23

### Ajouté
- Section 4-A : commande `\unite{nombre}{unité}` pour afficher une
  grandeur avec son unité, via `\SI` de `siunitx` (typographie
  française automatique : virgule décimale, espace insécable).
- Section 4-B : commande `\degre{degrés+minutes+secondes}` pour les
  angles en degrés, minutes et secondes.
- Section 4-C : commandes `\dureeminute`, `\dureeheure`,
  `\dureejour` et `\dureesemaine` pour les durées, du plus petit
  point de départ au plus grand.
- Section 4-D : commandes `\additiondurees`, `\soustractiondurees`,
  `\additionangles` et `\soustractionangles` pour poser les
  opérations sur durées et angles.
  - Retenues et emprunts gérés automatiquement.
  - Colonnes alignées verticalement (j/h/min/s ou °/′/″).
  - Composantes nulles à droite masquées.
  - Trait ajusté à la dernière colonne utilisée par les termes.
  - Signe « − » affiché si le résultat est négatif.
  - Option `solution` pour afficher ou masquer le résultat.
- Déclaration des unités personnalisées `\jour` (j) et
  `\semaine` (sem) via `\DeclareSIUnit`.

### Corrigé
- Section 1-B : `\reperegradue` écrasait la commande publique
  `\unite` par une variable interne (facteur d'échelle du repère).
  La variable est renommée `\repereUnite`, ce qui évite le conflit.
- Section 4-B : `\degre` était déjà défini par `babel french`.
  Utilisation de `\RenewDocumentCommand` pour éviter l'erreur
  « Command \degre already defined ».
- Section 4-A et 4-C : utilisation de `\SI` (siunitx v2) au lieu
  de `\qty` (siunitx v3), pour compatibilité avec TexpadTeX.

### Version
- 1.7.2 → 1.8

## [1.7.2] - 2026-09-22

### Modifié
- Section 2 : les boîtes colorées (`\boiteRetenir`, `\boiteVigilance`,
  `\boiteMethode` et les environnements `retenir`, `vigilance`,
  `methode`) sont désormais centrées horizontalement.
- `\boitecalcul` reste inchangée : elle possède déjà sa propre
  largeur fixe.

### Version
- 1.7.1 → 1.7.2

## [1.7.1] - 2026-09-18

### Ajouté
- Utilitaire `outils/division_etapes.py` pour calculer
  automatiquement les étapes d'une division euclidienne et
  générer la commande `\division` correspondante.
- Option `-o` / `--tex` du script pour écrire un fichier `.tex`
  autonome, prêt à compiler.

### Corrigé
- Section 3-A : affichage complet du reste dans `\division`
  quand celui-ci comporte plusieurs chiffres (bug de
  collision entre la variable source et la variable
  destination de `\__div_char:nn`).

### Version
- 1.7 → 1.7.1

## [1.7] - 2026-09-17

### Corrigé
- Section 3-B, `\addition` : correction de l'erreur
  « Illegal unit of measure (pt inserted) » lors du calcul
  de `\l_tmpa_dim`. Utilisation d'une variable dédiée
  `\l__op_nbchiffres_int` et calcul explicite.
- Section 3-A, `\division` : la syntaxe attend désormais une
  seule liste d'options
  `\division[dividende=..., diviseur=..., solution, etapes={...}]`.

### Ajouté
- `\l__op_nbchiffres_int` déclarée dans la section 3-B.

### Version
- 1.6 → 1.7

## [1.6] - 2026-09-16

### Ajouté
- Section 3-A : commande `\division` pour poser une division
  euclidienne en TikZ, avec options `dividende`, `diviseur`,
  `solution` et `etapes`.
- Section 3-B : commandes `\addition`, `\soustraction` et
  `\multiplication` pour poser les opérations élémentaires
  en TikZ, avec options `solution` et `taille`.
- Rendu entièrement TikZ : plus aucun `\halign` ni `&`.

### Modifié
- Déclaration explicite de `\l__op_solution_bool` dans la
  section 3-B.

### Supprimé
- Les `\typeout` de débogage hérités des versions précédentes.

### Compatibilité
- expl3 2017/12/16 (TexpadTeX), boucles via
  `\int_while_do:nNnn`.

### Version
- 1.5 → 1.6

## [1.5] - 2026-09-15

### Modifié
- `\boitecalcul` : le contenu devient facultatif (3ᵉ argument
  optionnel).

### Corrigé
- Mise à jour de `\ProvidesPackage` (cohérence version/date).

### Version
- 1.3 → 1.5

> **Note** : la version 1.4 n'a pas fait l'objet d'une
> publication séparée.

## [1.3] - 2026-09-12

### Corrigé
- Section 3-A : décalage de la division ajusté.
- Suppression des `\typeout` de débogage.

### Version
- 1.2 → 1.3

## [1.2] - 2026-09-11

### Ajouté
- Boîtes colorées pour la mise en valeur pédagogique :
  - Environnement `retenir` (bleu par défaut) et commande
    `\boiteRetenir`
  - Environnement `vigilance` (rouge par défaut) et commande
    `\boiteVigilance`
  - Environnement `methode` (vert par défaut) et commande
    `\boiteMethode`
  - Commande `\boitecalcul` avec dimensions réglables
- Couleurs par défaut personnalisables : `couleurRetenir`,
  `couleurVigilance`, `couleurMethode`
- Chaque boîte accepte un argument optionnel pour changer sa
  couleur
- Nouvelle commande `\reperegradue` : trace un repère orthogonal
  gradué avec TikZ
  - Fenêtre rectangulaire personnalisable via `bg` et `hd`
  - Position de l'intersection des axes personnalisable via
    `origine`
  - Grille fine optionnelle via `grille`
  - Graduations principales et secondaires indépendantes sur
    chaque axe (`pasx`, `pasy`, `nombrex`, `nombrey`)
  - Placement de points avec syntaxe naturelle
    `points={A/(4,5), B/(-2,3)/blue, C/(1,-2)/green}`
    (les virgules internes aux parenthèses sont automatiquement
    protégées)
- Nouvelle commande `\reperegraduepoints` : variante de
  `\reperegradue` avec les points en argument obligatoire
- Étiquette dynamique au point d'intersection des axes :
  - `O` si l'origine est `(0,0)`
  - `Ω(a;b)` sinon, avec les coordonnées de l'intersection
- Nouvelles options pour les étiquettes de points :
  - `affichernom` (booléen, `true` par défaut) : afficher le
    nom du point
  - `affichercoords` (booléen, `false` par défaut) : afficher
    les coordonnées du point sous la forme `(x;y)`

### Modifié
- Section 1-B du package : `\reperegradue` bénéficie de toutes
  les améliorations issues des tests intensifs
- Le découpage de la liste `points` est désormais robuste : les
  virgules internes aux parenthèses sont détectées et protégées,
  ce qui permet la syntaxe naturelle sans accolades
  supplémentaires

### Corrigé
- Bug d'unités TikZ : les coordonnées des tracés sont maintenant
  explicitement en points (`pt`), ce qui évite un débordement
  vertical et horizontal du `tikzpicture`
- Bug de découpage des points multiples : `\foreach` traite
  correctement chaque point individuellement
- Bug d'affichage des couleurs : la couleur d'un point ne
  s'affiche plus à côté de son étiquette
- Bug `(NaN,NaN)` : les coordonnées vides ne sont plus transmises
  à `\pgfmathsetmacro`

## [1.0] - 2026-09-10

### Ajouté
- Première version de `\axegradue` : trace un axe gradué
  horizontal avec TikZ
  - Paramètres nommés : `longueur`, `debut`, `fin`, `pas`,
    `nombre`, `points`
  - Placement de points avec syntaxe `nom/position` ou
    `nom/position/couleur`
- Première version de `\axegraduepoints` : variante avec les
  points en argument obligatoire