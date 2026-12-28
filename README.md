Université : L’Université des Sciences et de la Technologie Houari Boumediene (USTHB) 
faculte: science biologique
Spécialité : Pharmacologie
Niveau : Master
Module :OPEN SOURCE
Année universitaire : 2026–2027
Groupe :7
CASE : [CASE-01]
----------------------------------------------------------------EXAMEN FINAL--------------------------------------------------------------------------------
1/Introduction: 
​Le cancer colorectal (CCR) se développe à partir de cellules anormales au niveau du côlon ou du rectum.
​Dans le cadre du programme ASTER une étude a cherché à évaluer l'intérêt d'un traitement expérimental contre cette maladie. Les travaux s'intéressent en particulier à EpCAM (Epithelial Cell Adhesion Molecule) une protéine de surface présente sur certaines cellules épithéliales et couramment suivie comme marqueur des cellules tumorales.
​Pourtant, l'analyse d'un même jeu d'images par deux équipes ( le Northbridge Institute for Experimental Pharmacology et le Westhaven Centre for Scientific Reproducibility) a abouti à des conclusions divergentes. Cet écart soulève une question centrale en recherche : jusqu'où peut-on se fier à ces mesures et dans quelle mesure une même analyse reste-t-elle reproductible à conditions équivalentes ?

Objectif: 
Ce travail a pour but de mener une expertise indépendante pour vérifier si les résultats avancés par les deux laboratoires sont à la fois fiables et reproductibles.
​Concrètement, notre démarche s'articule autour de plusieurs étapes :
• ​Reprendre les images d'immunohistochimie (IHC) et d'immunofluorescence (IF) afin de quantifier nous-mêmes le marquage d'EpCAM.
• ​Mesurer la viabilité cellulaire avant et après l'exposition au traitement.
• ​Confronter nos propres résultats aux données publiées par les deux équipes.
• ​Repérer d'éventuelles failles méthodologiques ou des problèmes de qualité dans les données.
• ​Clarifier les conclusions scientifiques que les données permettent réellement d'affirmer.
​Cas étudié : CASE 1


2/Matériel et méthodes:

​L'ensemble du traitement d'images et des mesures quantitatives a été réalisé sous Fiji/ImageJ. 

​Analyse et traitement des images sous Fiji
Paramètres généraux
Toutes les analyses ont été réalisées à l’aide du logiciel Fiji. Notre approche repose sur trois volets complémentaires : l'analyse immunohistochimique (IHC), l'immunofluorescence (IF) et l'évaluation de la viabilité cellulaire. Aucune calibration spatiale (Set Scale) n’a été appliquée, car les images ne comportaient pas d’échelle de référence ni d’informations de calibration. Les mesures de surface ont donc été exprimées en pixels², sans conversion en µm².
A. Analyse de l’immunohistochimie (IHC)
Neuf images réparties entre trois conditions expérimentales (NEG, POS et TRT) ont été analysées. La séparation des colorations a été effectuée avec l’outil Colour Deconvolution, en sélectionnant le profil H DAB. Le canal Colour_2, correspondant au signal DAB brun révélant la présence d’EpCAM, a ensuite été utilisé pour l’analyse.
Un seuil (Threshold) compris entre 0 et 200 a été retenu après une optimisation visuelle réalisée sur les trois images NEG. La valeur maximale a été progressivement augmentée jusqu’à l’apparition d’une coloration artificielle du fond, puis fixée à 200, avant cette modification. Ce seuil commun a ensuite été vérifié sur les images POS et TRT afin de s’assurer qu’il permettait de couvrir correctement les zones positivement marquées.
Dans Set Measurements, les paramètres Area, Area Fraction et Display Label ont été activés, avec deux décimales. L’option Limit to Threshold a été désactivée afin de conserver l’ensemble du champ comme référence pour les mesures. La mesure a été effectuée sur toute l’image et le pourcentage de surface positive (dab_area_pct) a été enregistré.
B. Analyse de l’immunofluorescence (IF)
Trois images correspondant aux conditions NEG, POS et TRT ont été analysées. Après séparation des canaux (Split Channels), le canal rouge, correspondant au signal EpCAM, a été isolé. L’intensité moyenne du signal (Mean Gray Value) a été mesurée sur l’ensemble de chaque image, sans application de seuil (Threshold), afin de préserver les variations d’intensité entre les pixels. Dans Set Measurements, les paramètres Area et Mean Gray Value ont été sélectionnés. Les valeurs obtenues ont ensuite été comparées entre les trois conditions.
C. Comptage des cellules vivantes et mortes (viabilité cellulaire)
Deux images, VIAB_BEFORE.tif et VIAB_AFTER.tif, ont été analysées afin de comparer la viabilité cellulaire avant et après traitement. Les canaux vert et rouge ont été séparés (Split Channels) pour distinguer respectivement les cellules vivantes (live_count) et mortes (dead_count).
Après application d’un seuil et conversion en masque binaire (Convert to Mask), le comptage a été réalisé à l’aide de l’outil Analyze Particles. Pour les cellules mortes de l’image BEFORE, aucune taille minimale n’a été imposée (0-Infinity), leur faible nombre (cinq cellules) permettant une détection satisfaisante. En revanche, une taille minimale de 500 pixels² a été appliquée aux cellules vivantes de BEFORE ainsi qu’aux cellules vivantes et mortes de AFTER, afin d’exclure les petits débris détectés lors des premiers essais.
L’outil Watershed a été utilisé dans le cas où certaines cellules étaient accolées, afin de faciliter leur séparation et leur comptage individuel. Il n’a pas été nécessaire pour l’image AFTER, où les cellules n’étaient pas accolées. Les contours (Outlines) ont été examinés pour vérifier la qualité de la détection.
Enfin, la viabilité apparente a été calculée selon la formule suivante :

Viabilité apparente (%)=[ Live Count /(Live Count + Dead Count)] ×100

Si cette méthode offre une bonne approximation de la proportion de cellules vivantes, elle garde quelques limites pratiques : le chevauchement de certaines cellules, la faiblesse de quelques signaux ou d'éventuelles ambiguïtés d'identification compliquent parfois le décompte. Les chiffres obtenus doivent donc être lus comme une estimation de la viabilité au sein des champs observés.

3/Qualité des données et principes FAIR:

Problèmes observés. Le fichier brut contient deux doublons exacts (Northbridge IHC_NEG_01, Westhaven IHC_NEG_02), une valeur manquante (Northbridge IHC_NEG_02) et une valeur impossible de 140 % (Westhaven IHC_TRT_03). La moyenne traitée annoncée par Westhaven (30,68 %) diffère de celle recalculée après exclusion (28,80 %). Aucune calibration physique n’est fournie et les paramètres d’analyse diffèrent entre laboratoires.

Nettoyage. Les doublons exacts et les valeurs manquante ou impossible ont été retirés, sans imputation, réduisant les données de 34 à 30 lignes. Le fichier source reste inchangé ; la version nettoyée est enregistrée dans results/measurements_clean.csv.


Évaluation FAIR du dossier fourni:

Findable : noms d’images structurés mais aucun identifiant pérenne , les données sont difficiles à retrouver et à citer.
Accessible : dossier distribué aux groupes sans dépôt public ni accès durable indiqué.
Interoperable : formats CSV et TIFF courants mais sans dictionnaire de données.
Reusable : ni licence ni métadonnées d’acquisition identifiées ce qui limite la réutilisation.

Améliorations. Notre dépôt ajoute le code, les paramètres et les données nettoyées. Il reste à prévoir une licence, un dictionnaire de données et un DOI.

Limites d’indépendance: Les images sont des simulations pédagogiques. Les images IHC et IF traitées sont des dérivés numériques de champs positifs : elles ne constituent pas des acquisitions biologiques indépendantes et ne permettent pas de conclure à un effet thérapeutique réel.

4/Résultats et comparaison:

### Immunohistochimie

| Équipe      | Négatif      | Positif     | Traité      | Diminution |
|-------------|--------------|-------------|-------------|------------|
| Independent | 0,04 (n=3)   | 66,40 (n=3) | 47,72 (n=3) | 28,1 %     |
| Northbridge | 0,00 (n=2)   | 40,82 (n=3) | 9,77 (n=3)  | 76,1 %     |
| Westhaven   | 0,001 (n=3)  | 55,51 (n=3) | 28,80 (n=2) | 48,1 %     |

![Comparaison IHC](results/figures/ihc_comparison.png)

Valeurs : surface DAB (%). Nous avons utilisé l’intervalle (0–200) Northbridge( 0–75) et Westhaven (0–150). Les trois analyses montrent une diminution d’ampleur variable selon le seuil. Nos résultats ne confirment pas une quasi-disparition du marquage.

### Immunofluorescence

| Condition | Independent | Northbridge | Westhaven |
|-----------|-------------|-------------|-----------|
| Négatif   | 1,58        | 0,00        | 1,58      |
| Positif   | 64,04       | 135,57      | 64,05     |
| Traité    | 28,81       | 42,19       | 28,81     |

La diminution est de 55,0 % (Independent et Westhaven) et de 68,9 % (Northbridge). La binarisation de Northbridge modifie les intensités : ses valeurs ne sont pas comparables aux nôtres.

### Comptage et viabilité apparente

| Équipe      | Avant : vivantes / mortes (%) | Après : vivantes / mortes (%) |
|-------------|-------------------------------|-------------------------------|
| Independent | 67 / 5 (93,1)                 | 29 / 27 (51,8)                |
| Northbridge | 52 / 5 (91,2)                 | 28 / 27 (50,9)                |
| Westhaven   | 52 / 1 (98,1)                 | 24 / 22 (52,2)                |

![Comparaison de viabilité](results/figures/viability_comparison.png)

La viabilité après traitement converge (51 à 52 %). Nous avons appliqué Watershed uniquement aux cellules vivantes avant traitement qui étaient accolées ; cela limite la comparaison. Le filtre de 1000 px² de Westhaven pourrait exclure de vraies cellules mortes.


5/Discussion scientifique et verdict:


Soutenu: Le marquage EpCAM mesuré diminue après traitement dans les trois analyses IHC et IF. La viabilité apparente passe d’environ 91–98 % à 51–52 %. Les contrôles négatifs IHC restent proches de zéro.

Partiellement soutenu: L’ampleur de la diminution dépend de la méthode : 28,1 à 76,1 % en IHC et 55,0 à 68,9 % en IF. IHC et IF vont dans le même sens mais ne mesurent pas la même grandeur (surface marquée et intensité moyenne).

Non soutenu: La « disparition presque complète » avancée par Northbridge n’est pas confirmée : nous mesurons encore 47,72 % de surface marquée après traitement. Le caractère « définitif » du comptage de Westhaven n’est pas justifié car son filtre de 1000 px² peut exclure de vraies cellules.

Effet du seuil: Sur (IHC_POS_03) la surface mesurée est de (38,78 % avec 0–75),(54,19 % avec 0–150) et (65,12 % avec 0–200) soit un écart de 26,34 points sur un même champ. Le choix du seuil explique donc une part importante des différences entre les équipes. 

Verdict: La direction des résultats est reproductible entre les analyses mais pas leur ampleur. Ces écarts traduisent des choix de mesure et non des différences biologiques.


6/Limites de l’étude:
L’étude porte sur trois champs IHC par condition, une image IF par condition et deux images de viabilité. Les images sont simulées et les dérivés traités ne remplacent pas des acquisitions biologiques indépendantes.Les seuils sont choisis manuellement, Watershed n’a été appliqué qu’aux cellules vivantes avant traitement et aucun test statistique n’a été réalisé.Aucune calibration physique n’est fournie. Une confirmation nécessiterait des réplicats biologiques indépendants, des réglages d’acquisition et d’analyse identiques et prédéfinis et des métadonnées complètes et une analyse en aveugle.


7/Reproductibilité et assistance technique/IA:

Outils : Fiji/ImageJ , Python (Google Colab) , Git/GitHub.

Organisation : images originales dans images/, mesures dans fiji_results.csv, analyse dans analysis_starter.ipynb, exports et preuves dans results/, figures dans results/figures/.

Assistance IA : plusieurs assistants IA ont été utilisés pour guider les commandes Git et les étapes Fiji, écrire le code d’analyse Python, corriger des erreurs, transcrire le contenu de fichiers, recouper certaines informations et rédiger des propositions pour plusieurs sections de ce rapport.

Responsabilité : le groupe a réalisé les mesures dans Fiji et reste responsable des choix méthodologiques, des calculs et des conclusions.

Université : L’Université des Sciences et de la Technologie Houari Boumediene (USTHB) 
* faculte:* science biologique
Spécialité : Pharmacologie
Niveau : Master
Année universitaire : 2026–2027
**Groupe :**7
CASE : [CASE-01]


## Membres du groupe

| Membre  | Contribution                                             |
|---------|----------------------------------------------------------|
| Membre  | Analyse des images avec Fiji                             |
| Membre  | Analyse des données avec Google Colab                    |
| Membre  | Analyse et comparaison des résultats                     |
| Membre  | Rédaction et organisation du rapport + Git Bash + Github |











