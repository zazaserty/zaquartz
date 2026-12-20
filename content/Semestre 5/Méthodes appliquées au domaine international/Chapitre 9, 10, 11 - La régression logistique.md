## Régression logistique
### La régression logistique : fondements
#### Qu’est-ce que la régression logistique ?
![[Pasted image 20261127172815.png]]
#### Régression linéaire et régression logistique en image
![[Pasted image 20261127172830.png]]
#### Pourquoi pas la régression linéaire ? (1/2) : les deux arguments forts
Le graphique de la diapositive précédente illustre deux problèmes structurels que pose la régression linéaire face à une VD binaire :
1. Prédictions hors [0,1] : la droite n’est pas bornée. Pour des valeurs extrêmes de X, le modèle peut prédire P^<0 ou P^>1, des valeurs impossibles pour une probabilité. Aucune correction technique ne lève ce problème : c’est l’argument le plus fort.
2. Effet supposé constant. La droite impose qu’une unité de X en plus change toujours la probabilité du même nombre de points. Les données disent autre chose : les 37 plus petits pays, de 0.3 à 3 millions d’habitants, sont tous en paix, la taille n’y change rien. Au-delà, la part en conflit monte vite : 18% des pays de 3 à 7 millions, 35% de ceux de 7 à 16 millions. L’effet d’une unité de X dépend du niveau de X d’où l’on part.

→ La régression logistique répond aux deux problèmes par la transformation _logit_ : la prédiction reste mécaniquement entre 0 et 1 et la courbe en S s’aplatit d’elle-même aux extrémités.
##### Un troisième problème, moins fort
3. Hétéroscédasticité par construction. Pour Y∈{0,1}, la variance vaut p(1−p), maximale en p=0.5, où elle vaut 0.25, et nulle aux bords. Elle varie donc avec X. Les erreurs standard classiques des MCO deviennent biaisées.

Mais ce problème se règle facilement avec des erreurs standard robustes (HC1, HC3). Ce n’est donc pas, à lui seul, une raison d’abandonner la régression linéaire ([Agresti 2019](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/2/MADI-chapitre6-diapositives.html#/références); [Wooldridge 2018](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/2/MADI-chapitre6-diapositives.html#/références); [Mood 2010](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/2/MADI-chapitre6-diapositives.html#/références)).

Débat : la régression linéaire avec SE robustes, le modèle de probabilité linéaire (MPL), reste défendue dans certains contextes d’inférence causale ([Agresti 2019](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/2/MADI-chapitre6-diapositives.html#/références); [Angrist et Pischke 2009](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/2/MADI-chapitre6-diapositives.html#/références); [Mood 2010](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/2/MADI-chapitre6-diapositives.html#/références)), notamment pour la comparabilité des effets entre études et entre groupes, un point que la régression logistique ne facilite pas (section _effets marginaux_, [diapositive 41](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/2/MADI-chapitre6-diapositives.html#/sec-6-6)). Le MPL fait l’objet du chapitre 7.
### Probabilité, _odds_, _log-odds_ et fonction _logit_
#### Probabilité, _odds_ et _log-odds_ (1/2) : définitions
![[Pasted image 20261127172956.png]]
##### Repères chiffrés
![[Pasted image 20261127173018.png]]
#### La fonction de lien _logit_ : les deux écritures du modèle
![[Pasted image 20261127173028.png]]
### Régression logistique simple
#### Le modèle
![[Pasted image 20261127173053.png]]
#### Les données
![[Pasted image 20261127173106.png]]
#### Exemple : le conflit armé selon le type de régime
![[Pasted image 20261127173118.png]]
#### Ajustement du modèle avec `glm()`
![[Pasted image 20261127173127.png]]
#### Lecture de la sortie de `summary()`
![[Pasted image 20261127173135.png]]
#### Interpréter les coefficients (1/4) : les _log-odds_
Avec `regime3` codé en _factor_ (référence : `Démocratie`), R crée deux _dummies_. Les coefficients de `[glm()](https://rdrr.io/r/stats/glm.html)` sont en _log-odds_ :
- β^0=−1.584 : _log-odds_ de conflit pour la référence (les démocraties).
- β^Anocratie=1.914 : écart de _log-odds_ des anocraties par rapport aux démocraties.
- β^Autocratie=0.198 : écart des autocraties par rapport aux démocraties.

Les _log-odds_ ne se lisent pas intuitivement. On retient seulement :
- le signe : positif → augmente la probabilité de Y=1, négatif → la diminue.
- la taille relative, entre variables de même échelle : 1.914 pour l’anocratie contre 0.198 pour l’autocratie, deux variables 0/1, l’effet de l’anocratie est le plus fort.
- la significativité : valeur p du test de Wald et IC à 95%.

Pour interpréter l’ampleur, on convertit en _odds ratios_ (diapositive suivante), puis en effets marginaux moyens.
##### L'odds ratio, définition
![[Pasted image 20261127173217.png]]
###### **Définition**
![[Pasted image 20261127173237.png]]
##### Les odds ratios de m1
![[Pasted image 20261127173300.png]]
#### Un _odds ratio_ ne se lit pas « x fois plus probable »
La lecture intuitive d’un OR de 8.60, « les anocraties ont huit fois plus de probabilité de conflit », est fausse. Elle décrit une autre mesure, le risque relatif (RR), le rapport des deux probabilités.
- RR=Pr(Y=1∣X=1)/Pr(Y=1∣X=0), un rapport de probabilités.
- OR=odds(Y=1∣X=1)/odds(Y=1∣X=0), un rapport de cotes.

Quand Pr(Y=1) est faible (< 10%), OR ≈ RR. Pour des événements fréquents (> 30%), l’écart devient marqué ([Davies et al. 1998](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/3/MADI-chapitre6-diapositives.html#/références)).

Ici, la prévalence est de 31% : la confusion n’est pas permise. Pour l’anocratie, RR = 0.638 / 0.170 = 3.8 et OR = 8.60 : 64% de probabilité de conflit contre 17%, près de quatre fois plus, mais des chances 8.6 fois plus grandes.

L’OR est un rapport de chances relatives (_odds_ ou cotes), le RR un rapport de probabilités, deux mesures relatives.
#### L’effet marginal moyen : une différence de probabilités
![[Pasted image 20261203172008.png]]
#### Comment R a-t-il calculé ces coefficients ? Le maximum de vraisemblance
![[Pasted image 20261203172205.png]]
#### Maximum de vraisemblance : implications pratiques
![[Pasted image 20261203172223.png]]
### Lien avec un tableau croisé
#### Régression logistique simple ⇔ tableau croisé
![[Pasted image 20261203172254.png]]
#### Pourquoi alors la régression logistique ?
Un tableau croisé suffit quand on a une seule VI catégorielle. La régression logistique devient indispensable dès qu’on veut :
1. Contrôler l’effet d’autres variables (régression multiple).
2. Inclure des VI quantitatives (richesse, taille, militarisation).
3. Quantifier la précision des estimations (IC, tests) dans un cadre de modélisation unifié.
4. Prédire la probabilité de Y=1 pour des combinaisons spécifiques de VI (probabilités prédites, effets marginaux).
### Régression logistique multiple
#### Construction progressive de trois modèles
![[Pasted image 20261203172338.png]]
#### La sortie du modèle complet (`m3`)
![[Pasted image 20261203172346.png]]
#### Significativité des coefficients
![[Pasted image 20261203172403.png]]
#### Interprétation des OR de m3 (1/2) : le type de régime
![[Pasted image 20261203172413.png]]
#### Interprétation des OR de m3 (2/2) : les VI quantitatives
![[Pasted image 20261203172437.png]]
#### Visualiser les _odds ratios_ (_forest plot_)
![[Pasted image 20261203172450.png]]
#### Limites des _odds ratios_ (1/5) : un effet relatif, pas absolu
![[Pasted image 20261203172504.png]]
#### Limites des _odds ratios_ (2/5) : ils dépendent du modèle
Deuxième limite : un OR dépend des variables présentes dans le modèle ([Mood 2010](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/3/MADI-chapitre6-diapositives.html#/références); [Allison 1999](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/3/MADI-chapitre6-diapositives.html#/références); [Agresti 2019](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/3/MADI-chapitre6-diapositives.html#/références); [Greenland et al. 1999](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/3/MADI-chapitre6-diapositives.html#/références); [Gelman et al. 2020](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/3/MADI-chapitre6-diapositives.html#/références); [Norton et al. 2018](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/3/MADI-chapitre6-diapositives.html#/références)).

La raison est une propriété mathématique de l’OR, la _non-collapsibilité_ ([Greenland et al. 1999, 38](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/3/MADI-chapitre6-diapositives.html#/références)) :
- une mesure du lien entre la VI et la VD est _collapsible_ sur une autre variable quand elle a la même valeur, que cette variable soit dans le modèle ou non ;
- la différence de probabilité l’est dès que cette variable est indépendante de la VI. Pour l’OR, cette indépendance ne suffit pas.

Quand on ajoute une variable de contrôle à un modèle logistique :
- si elle est sans lien avec la VD, l’OR ne change pas ;
- si elle est liée à la VD et à la VI, l’OR change : c’est le but du contrôle ;
- si elle est liée à la VD mais indépendante de la VI, l’OR change aussi. Il n’y a pourtant rien à corriger.

Cela découle du fait que l’_odds_ n’est pas une fonction linéaire de la probabilité.
#### Limites des _odds ratios_ (3/5) : un exemple chiffré
![[Pasted image 20261203172547.png]]
#### Limites des _odds ratios_ (4/5) : peut-on comparer des OR ?
Un OR se lit dans son modèle. Quand un OR bouge entre deux modèles emboîtés, deux choses s’additionnent sans qu’on puisse les séparer à l’œil :
- ce que le contrôle corrige, si la variable ajoutée est liée à la VI ;
- la non-collapsibilité, qui joue dès que la variable ajoutée pèse sur la VD.

Au chapitre 5, un coefficient qui changeait à l’ajout d’une variable signalait une relation fallacieuse ou un effet indirect. L’OR change même sans cela ([Karlson et al. 2012](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/3/MADI-chapitre6-diapositives.html#/références)).

Entre groupes (hommes et femmes d’une enquête), échantillons (deux pays, deux enquêtes) ou périodes, un écart entre deux OR a aussi deux sources possibles ([Allison 1999](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/3/MADI-chapitre6-diapositives.html#/références); [Mood 2010, 73](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/3/MADI-chapitre6-diapositives.html#/références)) :
- un effet réellement différent ;
- des variables absentes du modèle qui pèsent plus sur la VD dans l’un des groupes : l’OR de ce groupe est alors plus proche de 1.

Ici, l’OR de l’anocratie passe de 8.60 (`m1`) à 7.03 (`m3`) : il paraît stable, signe d’un effet robuste, mais l’écart entre ces deux OR ne mesure pas le seul effet des variables de contrôle. Pour comparer, on passe aux AME.
#### Limites des _odds ratios_ (5/5) : la solution unifiée
Solution : les effets marginaux moyens, déjà lus sur le modèle simple ([diapositive 24](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/3/MADI-chapitre6-diapositives.html#/ame-m1)). L’AME résout les deux limites :
- Une différence de probabilité, mesure absolue : 0.468 pour l’anocratie, soit 46.8 points de pourcentage (résout la limite 1).
- Collapsible : il ne change pas, ou à peine, quand on ajoute une variable sans lien avec la VI → comparable d’un modèle à l’autre sur le même échantillon (résout la limite 2).
- Entre groupes, échantillons ou périodes, il se compare aussi : les variables absentes du modèle et sans lien avec la VI l’affectent peu ([Mood 2010, 78](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/3/MADI-chapitre6-diapositives.html#/références)).

Recommandation convergente. Agresti ([2019](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/3/MADI-chapitre6-diapositives.html#/références)) : rapporter OR + AME selon le contexte. Gelman et al. ([2020](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/3/MADI-chapitre6-diapositives.html#/références)) : communiquer via probabilités prédites et effets marginaux. Norton et al. ([2018](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/3/MADI-chapitre6-diapositives.html#/références)) : AME pour comparer entre modèles ou études.
### Au-delà des _odds ratios_ : effets marginaux
#### Probabilités prédites de m3 (1/2) : une probabilité par pays
![[Pasted image 20261203172657.png]]
#### Probabilités prédites de m3 (2/2) : les moyennes par régime
![[Pasted image 20261203172714.png]]
#### Les effets marginaux moyens de m3 (1/2) : le calcul
L’effet marginal moyen (AME) isole l’effet d’une VI, les autres étant tenues constantes (_toutes choses égales par ailleurs_).

Pour l’anocratie, les mêmes pays sous les deux régimes :
- pour chaque pays, on calcule sa probabilité prédite s’il était une démocratie, puis s’il était une anocratie, à sa richesse et à sa taille observées ;
    - Mongolie : de 0.045 à 0.250, Inde : de 0.922 à 0.988. L’écart varie d’un pays à l’autre ;
- l’AME est la moyenne de ces écarts sur les 161 pays.

Pour une VI quantitative (richesse, taille), même principe, avec une pente à la place de l’écart :
- pour chaque pays, la pente de la courbe en S à ses valeurs observées, soit le changement de sa probabilité prédite par unité de la VI ;
- l’AME est la moyenne de ces pentes sur les pays. Il donne à peu près l’effet d’une unité de plus.
#### Les effets marginaux moyens de m3 (2/2) : la lecture
![[Pasted image 20261203172738.png]]
#### Les trois modèles : AME côte à côte
![[Pasted image 20261203172750.png]]
### Qualité d’ajustement et comparaison des modèles
#### Déviance et log-vraisemblance
![[Pasted image 20261203172808.png]]
#### Pseudo-R2 (1/2) : trois mesures
![[Pasted image 20261203172823.png]]
#### Pseudo-R2 (2/2) : le R2 de Tjur de m3
![[Pasted image 20261203172834.png]]
#### Comparer des modèles emboîtés (1/2) : le test LR
![[Pasted image 20261203172844.png]]
#### Comparer des modèles emboîtés (2/2) : m1, m2 et m3
![[Pasted image 20261203172857.png]]
#### AIC et BIC : deux critères d’information
![[Pasted image 20261203172948.png]]
#### Comparaison globale (AIC, BIC, R2 de Tjur)
![[Pasted image 20261203173011.png]]
### Diagnostic et hypothèses
#### Hypothèses de la régression logistique
Contrairement à la régression linéaire, la logistique ne suppose ni normalité ni homoscédasticité des résidus. Elle repose sur cinq exigences :
1. Forme de la relation : le _log-odds_ varie linéairement avec chaque VI continue. D’où l’entrée en log de la richesse et de la population.
2. Indépendance des observations : pas de regroupement non modélisé (sinon : modèle à effets mixtes ou erreurs standard groupées).
3. Pas de séparation parfaite ou quasi parfaite : si une VI sépare parfaitement les deux valeurs de la VD, l’estimation diverge.
4. Pas de multicolinéarité excessive : mêmes diagnostics qu’en linéaire (VIF).
5. Taille d’échantillon suffisante. Règle indicative : au moins 10 événements par coefficient ([Peduzzi et al. 1996](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/3/MADI-chapitre6-diapositives.html#/références)).

Ici : 50 conflits pour 4 coefficients, soit 12.5 événements par coefficient, au-dessus de la règle des 10 → l’inférence est crédible.
#### Séparation parfaite ou quasi parfaite
![[Pasted image 20261203173046.png]]
#### Multicolinéarité
![[Pasted image 20261203173950.png]]
#### Erreurs standard robustes
![[Pasted image 20261203174005.png]]
#### Erreurs standard groupées (1/3) : le problème des pays-années
Dans le domaine international, on travaille souvent sur des pays-années : une ligne par pays et par année, le même pays revenant chaque année. Ces lignes ne sont pas indépendantes : l’hypothèse 2 ne tient plus.
- Dans `ri.rds`, le panel du tutorat 4 (178 pays, 1990-2019), un pays en conflit une année l’est encore l’année suivante dans 83% des cas, et un pays en paix entre en conflit dans 3.5% des cas. 101 pays sur 178 ne changent jamais de statut.
- Les erreurs standard classiques traitent chaque pays-année comme une information neuve. Trente lignes qui se ressemblent n’apportent pas trente fois plus d’information qu’une seule : les erreurs standard sont trop petites et les valeurs p trop optimistes.
- Remède courant : des erreurs standard groupées par pays (`vcov = "CR1", cluster = ~pays` dans `table_regression()` ou `[sandwich::vcovCL()](https://zeileis.codeberg.page/sandwich/reference/vcovCL.html)`). Les coefficients ne changent pas, les erreurs standard sont recalculées en tenant compte de la ressemblance des lignes d’un même pays.

Les erreurs groupées corrigent les erreurs standard, pas les coefficients.
#### Erreurs standard groupées (2/3) : le modèle sur le panel
![[Pasted image 20261203174037.png]]
#### Erreurs standard groupées (3/3) : classique contre groupées
![[Pasted image 20261203174048.png]]
### Un article publié : Cook et Savun (2016)
#### Cook et Savun (1/8) : la question
Cook et Savun ([2016](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/3/MADI-chapitre6-diapositives.html#/références)), dans le _Journal of Peace Research_ : les nouvelles démocraties sont-elles plus exposées à la guerre civile que les démocraties consolidées ?
- La question : _« Why, then, do some new democracies experience civil conflict more frequently than consolidated democracies while others remain similarly peaceful? »_ ([2016, 745](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/3/MADI-chapitre6-diapositives.html#/références)).
- L’explication habituelle : une transition affaiblit les institutions. Un gouvernement qui ne peut pas s’engager de façon crédible s’expose à la rébellion ([2016, 745‑46](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/3/MADI-chapitre6-diapositives.html#/références)).
- La réponse des auteurs : tout dépend du régime qui précédait. _« In short, not all democracies are created equal »_ ([2016, 746](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/3/MADI-chapitre6-diapositives.html#/références)).
- L’article suit la démarche du chapitre : des fréquences et un chi-deux, puis une régression logistique, puis des effets marginaux moyens.

Sur Moodle : l’article, le fichier `cook_savun.rds` et le script `cook_savun.R`, qui refait toutes ses analyses.
#### Cook et Savun (2/8) : l’argument et l’hypothèse
- Après un régime militaire, l’armée écartée du pouvoir garde _« the material power to demand autonomy and maintain political influence »_ ([2016, 746](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/3/MADI-chapitre6-diapositives.html#/références)).
- Le nouveau gouvernement est pris dans un double lien ([2016, 746](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/3/MADI-chapitre6-diapositives.html#/références)) :
    - s’appuyer sur l’armée entame sa légitimité démocratique, et les griefs augmentent ;
    - lui résister montre un État divisé, moins capable de dissuader, et l’occasion de se rebeller augmente.
- L’exemple des auteurs : le Pérou de 1980. Le président Belaúnde ménage l’armée qui l’avait renversé douze ans plus tôt, mais refuse d’étendre son rôle : le Sentier lumineux grandit ([2016, 749](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/3/MADI-chapitre6-diapositives.html#/références)).
- L’hypothèse : les nouvelles démocraties n’ont pas toutes le même risque de guerre civile, _« with states emerging from military regimes facing the greatest risk of conflict »_ ([2016, 748](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/3/MADI-chapitre6-diapositives.html#/références)).

Ce que les données doivent montrer : plus de débuts de conflit après un régime militaire que dans les démocraties consolidées et plus qu’après un régime personnaliste (le pouvoir d’un seul homme) ou un parti unique ([2016, 748‑49](https://moodle.unige.ch/pluginfile.php/2873536/mod_resource/content/3/MADI-chapitre6-diapositives.html#/références), note 9).
#### Cook et Savun (3/8) : les données
![[Pasted image 20261203174147.png]]
#### Cook et Savun (4/8) : les variables et leur codage
![[Pasted image 20261203174154.png]]
#### Cook et Savun (5/8) : le tableau I, publié et refait
![[Pasted image 20261203174202.png]]
#### Cook et Savun (6/8) : le tableau II, publié et refait
![[Pasted image 20261203174211.png]]
#### Cook et Savun (7/8) : lire le résultat
![[Pasted image 20261203174246.png]]
#### Cook et Savun (8/8) : la taille de l’effet
![[Pasted image 20261203174255.png]]
### Synthèse et démarche recommandée
#### Démarche pour une régression logistique
- Formuler la question (quelle VD binaire, quelles VI ?).
- Vérifier le codage de la VD (0/1, _factor_ avec référence explicite) et préparer les VI.
- Estimer avec `glm(..., family = binomial)` et vérifier la convergence.
- Interpréter les coefficients (_log-odds_, OR) puis les effets marginaux (AME).
- Évaluer l’ajustement (déviance, test LR, AIC et BIC, R2 de Tjur).
- Vérifier les hypothèses (forme des VI continues, séparation, multicolinéarité, indépendance, événements par coefficient).
- Corriger si nécessaire (transformations, Firth, SE robustes/groupées).
- Rapporter de manière transparente, en privilégiant les AME pour les comparaisons
#### Ce qu’il faut retenir
- Pour une VD binaire, on modélise la probabilité via le _logit_ (la courbe en S reste dans [0,1]). Les coefficients se lisent en OR (eβ^), puis en AME.
- L’OR est relatif et dépend des variables du modèle → on complète toujours par des probabilités prédites et des AME.
- On compare les modèles par le test LR, l’AIC, le BIC et le R2 de Tjur.
- Ici : les anocraties (régimes hybrides) sont les plus conflictuelles, effet fort et robuste aux contrôles (l’« U inversé »). La richesse protège du conflit armé et la taille du pays en augmente la probabilité.

#UNIGE #MADI 