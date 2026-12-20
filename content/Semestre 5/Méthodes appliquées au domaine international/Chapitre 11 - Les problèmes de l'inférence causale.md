### Quatre problèmes à reconnaître
#### Une question pour chaque problème
- Le chapitre 3 a nommé trois problèmes de l’inférence causale. Ce chapitre les reprend et en ajoute un quatrième :
    - le biais de sélection : comment les cas ont-ils été choisis ?
    - la variable omise : quel facteur lié à la cause et à l’effet manque ?
    - l’endogénéité : la cause dépend-elle de l’effet ?
    - l’erreur de mesure : comment les variables sont-elles mesurées ?
- Puis une question de plus : dans quel sens le problème biaise-t-il l’effet estimé ?
- Au chapitre 5, « endogénéité » couvrait aussi la variable omise et la sélection. Ici, comme au chapitre 3, le mot ne désigne que le cas où la cause dépend de l’effet ([King et al. 1994, 185](https://moodle.unige.ch/pluginfile.php/2886238/mod_resource/content/1/MADI-chapitre9-diapositives.html#/références)).
#### Le biais de sélection touche toutes les méthodes
- _« Selection bias (or self-selection) refers to the problem of estimating the effects of variables given a nonrandom selection of cases »_ ([Sprinz et Wolinsky-Nahmias 2004, 368](https://moodle.unige.ch/pluginfile.php/2886238/mod_resource/content/1/MADI-chapitre9-diapositives.html#/références)).
- Les études de cas sur les causes de la guerre oublient souvent que beaucoup de différends entre pays ne dégénèrent pas en conflit armé [368]. Les analyses statistiques et les modèles formels ont le même problème [368-369].
- Sous ce nom, Sprinz et Wolinsky-Nahmias rangent aussi l’auto-sélection (_self-selection_) : qui reçoit la cause ? D’après les travaux de Fortna, les missions de paix vont plutôt aux guerres difficiles ([Fortna et Howard 2008, 290](https://moodle.unige.ch/pluginfile.php/2886238/mod_resource/content/1/MADI-chapitre9-diapositives.html#/références)).
    - Ce qui décide de l’envoi d’une mission peut aussi peser sur la durée de la paix ([Fortna 2004, 269](https://moodle.unige.ch/pluginfile.php/2886238/mod_resource/content/1/MADI-chapitre9-diapositives.html#/références)) : on traite ce cas en 9.3 comme une variable omise.
### Le choix des cas et le biais de sélection
#### Ne retenir que les échecs ou que les missions
- Première erreur, sur l’effet : les détracteurs du maintien de la paix citent souvent les échecs qui font la une et oublient les succès ([Fortna 2004, 269](https://moodle.unige.ch/pluginfile.php/2886238/mod_resource/content/1/MADI-chapitre9-diapositives.html#/références)).
- Cela revient à expliquer le déclenchement des guerres en n’étudiant que des guerres. Sans cas où l’effet ne s’est pas produit, on n’apprend rien de ses causes ([King et al. 1994, 129](https://moodle.unige.ch/pluginfile.php/2886238/mod_resource/content/1/MADI-chapitre9-diapositives.html#/références)).
- Seconde erreur, sur la cause : une grande partie des études de la deuxième vague (chapitre 1) n’examinait que des conflits avec mission. La cause ne variait pas : il n’y avait rien à comparer ([Fortna et Howard 2008, 289](https://moodle.unige.ch/pluginfile.php/2886238/mod_resource/content/1/MADI-chapitre9-diapositives.html#/références)).
- La correction : étudier toutes les guerres, avec et sans mission [289]. Une fois pris en compte ce qui décide de l’envoi des missions (9.3), on trouve qu’après une guerre civile elles rendent la paix plus stable ([Fortna 2004, 269](https://moodle.unige.ch/pluginfile.php/2886238/mod_resource/content/1/MADI-chapitre9-diapositives.html#/références)).
#### Sélectionner sur l’effet atténue l’estimation, sur la cause non
![[Pasted image 20261210212616.png]]
#### Tirer au sort ne protège pas quand on a peu de cas
- Avec beaucoup de cas, tirer au sort les cas à étudier élimine le biais de sélection ([King et al. 1994, 124](https://moodle.unige.ch/pluginfile.php/2886238/mod_resource/content/1/MADI-chapitre9-diapositives.html#/références)).
- Avec peu de cas, le tirage au sort peut faire pire qu’un choix raisonné [125-126].
    - Trois cas, aux valeurs de Y haute, moyenne et basse : on en garde deux.
    - Deux tirages sur trois écartent un extrême.
    - La sélection est alors liée à Y et biaise l’estimation [126].
- D’où le choix raisonné : retenir des cas qui couvrent toute l’étendue des valeurs de Y [126].
#### Trop de causes pour trop peu de cas : un plan indéterminé
- Un plan de recherche est indéterminé quand ses données ne permettent de presque rien apprendre sur l’hypothèse causale ([King et al. 1994, 118](https://moodle.unige.ch/pluginfile.php/2886238/mod_resource/content/1/MADI-chapitre9-diapositives.html#/références)).
    - Le risque existe en quantitatif comme en qualitatif.
- Première situation, fréquente dans les études de cas : plus d’effets à estimer que d’observations [119].
    - Trois cas de coopération entre pays pour un armement, sept causes possibles du succès : aucune description, si détaillée soit-elle, ne dit laquelle compte [119-120].
- Seconde situation : deux causes qui varient toujours ensemble, une multicolinéarité parfaite [119].
    - Si les pays voisins sont toujours de taille inégale et les non-voisins toujours de taille semblable, on ne peut pas séparer l’effet du voisinage de celui de la taille [122].
- Le problème ne se voit pas toujours [118].
    - En quantitatif, il est souvent évident : avec deux variables parfaitement colinéaires, `[lm()](https://rdrr.io/r/stats/lm.html)` n’estime qu’un des deux coefficients et affiche `NA` pour l’autre.
    - En qualitatif, rien d’aussi automatique ne le signale.
- Le VIF du chapitre 5 et du tutorat 3 mesure une multicolinéarité partielle.
    - Parfaite, elle rendrait le VIF infini.
    - Partielle, elle laisse l’estimation possible, mais plus incertaine [123].
### Variable omise, endogénéité, erreur de mesure
#### La variable omise : quand le contrôle renverse la relation
![[Pasted image 20261210212717.png]]
#### L’endogénéité : quand la cause dépend de l’effet
- La règle de KKV : _« dependent variables should be dependent »_ ([King et al. 1994, 107](https://moodle.unige.ch/pluginfile.php/2886238/mod_resource/content/1/MADI-chapitre9-diapositives.html#/références)). L’effet doit dépendre de la cause, et non l’inverse.
- L’aide : les donateurs privilégient peut-être les pays dont la croissance est faible ([Wright et Winters 2010, 65](https://moodle.unige.ch/pluginfile.php/2886238/mod_resource/content/1/MADI-chapitre9-diapositives.html#/références)). La faible croissance attirerait l’aide, et l’aide paraîtrait la freiner.
- Même question au chapitre 5, sur la relation estimée au tutorat 3 : la richesse mène-t-elle à la démocratie, ou la démocratie à la richesse ?
- En général, on ne connaît d’avance ni la taille ni le sens de ce biais : il change d’une étude à l’autre ([King et al. 1994, 188](https://moodle.unige.ch/pluginfile.php/2886238/mod_resource/content/1/MADI-chapitre9-diapositives.html#/références)).
- La théorie dit ce qui peut causer quoi [186-187]. Pour trancher, il faut un plan de recherche : mesurer la cause avant l’effet ([Wright et Winters 2010, 66](https://moodle.unige.ch/pluginfile.php/2886238/mod_resource/content/1/MADI-chapitre9-diapositives.html#/références)), retenir des cas où le problème ne se pose pas ([King et al. 1994, 191‑93](https://moodle.unige.ch/pluginfile.php/2886238/mod_resource/content/1/MADI-chapitre9-diapositives.html#/références)), compléter l’analyse statistique par des études de cas, comme Goemans (9.4).
#### L’erreur de mesure : une erreur aléatoire sur la cause tire l’estimation vers zéro
![[Pasted image 20261210212754.png]]
### Que faire ? Évaluer le sens du biais, combiner les méthodes
#### Que faire face à ces problèmes ?
- Évaluer le sens du biais : l’effet est-il surestimé ou sous-estimé ? Si le biais joue contre l’hypothèse, l’effet trouvé est un minimum et l’hypothèse en devient plus plausible ([King et al. 1994, 188](https://moodle.unige.ch/pluginfile.php/2886238/mod_resource/content/1/MADI-chapitre9-diapositives.html#/références)).
    - Exemple : si les missions vont aux cas les plus difficiles, leurs succès sont d’autant plus remarquables ([Fortna et Howard 2008, 290](https://moodle.unige.ch/pluginfile.php/2886238/mod_resource/content/1/MADI-chapitre9-diapositives.html#/références)).
- Contrôler ce qui décide de la cause et pèse aussi sur l’effet : Fortna tient compte de l’issue de la guerre et des autres facteurs qui peuvent agir à la fois sur l’envoi d’une mission et sur la durée de la paix ([Fortna 2004, 269, 275](https://moodle.unige.ch/pluginfile.php/2886238/mod_resource/content/1/MADI-chapitre9-diapositives.html#/références)).
- Des méthodes plus avancées existent, hors de ce cours :
    - l’appariement (_matching_) : comparer chaque conflit avec mission à un conflit sans mission qui lui ressemble sur les facteurs mesurés. Gilligan et Sergenti l’appliquent aux missions de paix ([Fortna et Howard 2008, 290](https://moodle.unige.ch/pluginfile.php/2886238/mod_resource/content/1/MADI-chapitre9-diapositives.html#/références)).
    - la correction de Heckman, contre le biais de sélection ([Sprinz et Wolinsky-Nahmias 2004, 369](https://moodle.unige.ch/pluginfile.php/2886238/mod_resource/content/1/MADI-chapitre9-diapositives.html#/références)).
#### Aucune méthode ne suffit seule
- Toute méthode a des faiblesses qui peuvent gêner l’inférence causale.
    - Combiner plusieurs méthodes dans une même étude, la recherche multiméthode (_multimethod research_), peut en révéler certaines et aider à les surmonter ([Sprinz et Wolinsky-Nahmias 2004, 377](https://moodle.unige.ch/pluginfile.php/2886238/mod_resource/content/1/MADI-chapitre9-diapositives.html#/références)).
- Les sanctions économiques, chez Martin : une analyse statistique de 90 cas appuie l’hypothèse que la participation d’une institution internationale encourage la coopération entre États.
    - Des études de cas, dont les sanctions contre l’Argentine pendant la guerre des Malouines (1982), examinent le mécanisme causal [375-376].
- La fin des guerres, chez Goemans : l’analyse statistique montre une association entre le type de régime et la fin de la guerre, sans établir avec certitude le sens de la causalité.
    - Des études de cas sur la Première Guerre mondiale complètent l’analyse [376-377].
- Ces recherches restent rares, mais progressent. Dans douze grandes revues, 2.4% des articles de relations internationales combinaient études de cas et statistique de 1980 à 2000, 7.5% de 2014 à 2018 ([Peez 2024, 64‑65](https://moodle.unige.ch/pluginfile.php/2886238/mod_resource/content/1/MADI-chapitre9-diapositives.html#/références)).
- _« no one method can address all the challenges of social science research »_ ([Sprinz et Wolinsky-Nahmias 2004, 378](https://moodle.unige.ch/pluginfile.php/2886238/mod_resource/content/1/MADI-chapitre9-diapositives.html#/références)).
#### Ce qu’il faut retenir
![[Pasted image 20261210212845.png]]

#MADI #UNIGE 