---
name: graphiques-livrer
description: La porte avant de livrer un graphique, une infographie, un tableau de bord ou une page de données. Rendre le résultat en image et le regarder, masquer tout le texte pour vérifier que la forme parle seule, comparer les graphiques deux à deux pour chasser la redondance, valider les couleurs par programme, décoder trois chiffres, vérifier moyennes, dénominateurs, axes et proportions mesurées. Chaque point laisse une preuve écrite ; un point sans preuve n'est pas passé. À charger avant de montrer, d'envoyer ou de publier tout graphique. Déclencheurs : « c'est prêt ? », « vérifie le graphique », « avant d'envoyer », « relis ce tableau de bord », /graphiques-livrer.
---

# Livrer un graphique

On ne répond pas à cette porte de mémoire, ni en relisant le code. On y
répond **devant le rendu** : l'image du graphique, ouverte et regardée.

Chaque point demande une **preuve qu'on peut constater** : « j'ai compté 6
couleurs » vaut quelque chose, « le graphique est clair » ne vaut rien. Écris
la preuve de chaque point. Un point sans preuve n'est pas passé, et la porte
reste fermée.

## 0. Rendre et regarder

1. Rends le graphique en image, à la taille où il sera lu. Pour une page HTML :
   `"<chrome>" --headless=new --disable-gpu --hide-scrollbars --screenshot=rendu.png --window-size=1280,900 --virtual-time-budget=2000 page.html`
   où `<chrome>` est le binaire de Chrome ou de Chromium de la machine.
2. Vérifie que l'image n'est pas vide : un rendu peut sortir blanc sans
   erreur. Son poids dépasse quelques dizaines de Ko, et une zone de données
   est visible.
3. **Ouvre l'image et regarde-la**, bords compris : étiquettes qui se
   chevauchent, texte coupé, légende hors cadre, défilement horizontal.
4. Refais un rendu à 375 px de large si la page se lira sur téléphone.

Preuve : le chemin de chaque image, et ce que tu y as vu.

## 1. Les phrases

1. Reprends la phrase de chaque graphique (`graphiques-choisir`, étape 2) :
   « Le lecteur conclut ___, donc il fait ___ ». Il y a autant de phrases que
   de graphiques.
2. Note l'information principale de l'ensemble, et **où elle se voit** :
   annotation, grand chiffre, couleur d'accent.
3. Toute phrase qui affirme une cause (« A entraîne B ») cite la donnée qui
   la soutient. S'il n'y en a pas, elle devient « A va avec B ».

Preuve : la liste des phrases et une ligne « l'information principale se voit
à ___ ».

## 2. Le texte masqué

1. Rends une version **sans aucun texte** : titres, étiquettes, valeurs et
   légende masqués. Le plus simple est d'ajouter à la page
   `* { color: transparent !important; } svg text { fill: transparent !important; }`
   puis de refaire le rendu.
2. **Regarde cette image seule** et écris les relations que tu y lis :
   « la deuxième barre est la plus longue », « la courbe chute au dernier
   tiers ».
3. Compare chaque phrase de l'étape 1 à ce que tu as lu. Une conclusion qui
   ne se lit pas sans texte n'est pas montrée par le graphique : elle ne vit
   que dans les étiquettes.

Si tu n'as que l'image finale, sans le code, cache toi-même les zones de
texte, mais lis toujours sur l'image. Ce qu'on écrit de mémoire ou en lisant
la donnée ne compte pas.

Preuve : l'image sans texte, la liste des relations lues, et la comparaison
avec chaque phrase.

## 3. Deux à deux

1. Fais la liste de **tous** les graphiques et tableaux.
2. Pour chaque paire, demande : « le lecteur croira-t-il qu'ils disent la même
   chose ? » Écris la réponse **avec sa raison**, même quand c'est non. Une
   colonne de « non » sans raison ne prouve rien.
3. Pour chaque chiffre affiché à deux endroits, vérifie que **les deux valeurs
   sont identiques**, et note-le.
4. Pour chaque graphique, écris une ligne : « forme → la question qu'elle
   pose → la question du lecteur ». Si les deux questions diffèrent, change
   de forme. Ce point ne se saute jamais, même pour un graphique seul, parce
   que c'est là qu'on attrape un empilement employé pour comparer.

Preuve : la liste des paires, avec un verdict et une raison pour chacune, la
comparaison des chiffres en double, et une ligne de forme par graphique.

## 4. Les couleurs

1. Passe la palette au programme du savoir-faire `dataviz`
   (`scripts/validate_palette.js`), en mode clair et en mode sombre. Corrige
   chaque échec avant de continuer.
2. Un même objet garde la même couleur dans tous les graphiques.
3. Pas plus de 8 couleurs de catégorie par graphique.
4. Le rouge ne marque que le négatif, et jamais un bon résultat.
5. Tout ce qui se distingue par la couleur se distingue aussi autrement :
   forme du symbole, position, texte ou clarté.

Preuve : le compte rendu du programme, la table objet-couleur, et le nombre de
couleurs de chaque graphique.

## 5. Décoder trois chiffres

1. Tire au hasard trois chiffres visibles (ou tous, s'il y en a moins de
   trois).
2. Pour chacun, écris : « c'est la mesure Y de l'objet X, en unité Z ». Si tu
   n'y arrives pas, le chiffre n'est pas assez annoncé.
3. Tout encodage qui n'est pas une convention (une barre pâle, un trait
   pointillé, une hachure) a son explication écrite sur le graphique.

Preuve : les trois phrases de décodage, et la liste des encodages avec
l'endroit où chacun est expliqué.

## 6. Moyennes et dénominateurs

1. Pour chaque moyenne affichée : à quoi sert-elle (une valeur typique, une
   estimation de total) ? Selon la réponse, est-ce la moyenne ou la médiane ?
   Vérifie l'écart entre les deux.
2. Pour chaque total sur une période : quelle part viennent des deux plus
   fortes dates ? Au-delà de la moitié, c'est un pic et non un régime, et le
   graphique doit le montrer.
3. Pour chaque taux : écris-le sous la forme `numérateur / dénominateur`,
   avec le nombre de cas inconnus, et dis s'ils ont été exclus ou affichés.
4. Vérifie si les sous-groupes vont tous dans le même sens que le total.

Preuve : une ligne par moyenne, par total et par taux.

## 7. Axes et proportions

1. Il n'y a pas deux échelles verticales.
2. L'axe des barres part de zéro.
3. L'axe du temps a des intervalles réguliers.
4. Le lecteur peut toujours retrouver une valeur : par l'axe gradué, ou par
   l'étiquette de chaque valeur. Un axe gradué avec deux ou trois étiquettes sur
   les valeurs clés est permis. Ce qui est interdit, c'est un graphique sans axe
   gradué où seules certaines valeurs sont étiquetées.
5. **Mesure trois marques** sur le rendu : la plus petite valeur positive, et
   deux valeurs nettement différentes. Leurs longueurs doivent être dans le
   même rapport que les valeurs (de 0,95 à 1,05). Pour une page HTML, mesure
   avec `getBoundingClientRect()` dans le navigateur. Une largeur minimale,
   une bordure ou un arrondi qui gonfle les petites barres fait échouer ce
   point, même si les grandes tombent juste.

Preuve : oui ou non pour chaque règle, et pour les trois marques la valeur,
la longueur attendue et la longueur mesurée.

## 8. Le regard de graphiste

1. **Le test du retrait** : pour chaque élément qui ne porte pas de donnée
   (illustration, motif, cadre, texture), retire-le en pensée. Si l'image ne
   perd rien d'autre que de l'ambiance, l'élément doit au moins venir du sujet
   (direction de `graphiques-composer`, étape 2). Sinon, il part.
2. **Le point fort** : regarde l'image deux secondes, puis détourne les yeux.
   Note ce que tu as vu en premier. Ce doit être l'information principale.
3. **Le souvenir** : dis en une phrase ce qu'on retiendra de cette image le
   lendemain. Si la réponse est « un graphique en barres », l'image n'a pas
   encore de voix. Retourne aux esquisses (`graphiques-composer`, étape 4).

Preuve : la liste des éléments sans donnée avec leur verdict, ce que l'œil a
vu en premier, et la phrase du souvenir.

## Quand un point ne s'applique pas

| point | il ne s'applique pas quand | ce qui reste dû |
|---|---|---|
| 2 | il n'y a qu'un tableau, sans aucune forme graphique | rien |
| 3 | il n'y a qu'un seul graphique | **la ligne de forme**, qui reste toujours due |
| 4 | il n'y a qu'une seule série, sans couleur de catégorie | le sens du rouge, s'il y a du rouge |
| 5 | il n'y a aucun chiffre visible | l'explication des encodages inventés |
| 6 | il n'y a ni moyenne, ni taux, ni total | rien |
| 7 | il n'y a ni axe ni barre | rien |

Écris quelle condition s'applique (« 3 : un seul graphique »). Écrire seulement
« ne s'applique pas » revient à sauter le point.

## Quand ça échoue

| symptôme | cause | remède |
|---|---|---|
| l'image du rendu est blanche | page pas encore dessinée au moment de la capture | allonger `--virtual-time-budget`, vérifier les erreurs de la page dans la console |
| la conclusion ne se lit plus une fois le texte masqué | l'écart est trop faible pour le canal choisi | changer de canal (`graphiques-choisir`, étape 4), resserrer l'axe d'un graphique en points, ou annoncer l'écart par une annotation |
| deux graphiques disent la même chose | l'ensemble n'a pas été comparé deux à deux | en garder un ; l'autre devient une phrase ou disparaît |
| deux valeurs d'un même chiffre ne concordent pas | deux calculs, ou deux dates de coupure | un seul calcul, puis afficher la même valeur partout |
| le programme de couleurs signale un échec | des teintes voisines se confondent pour un œil daltonien | suivre la correction qu'il propose, ou regrouper les séries |
| la plus petite barre est trop longue | largeur minimale ou bordure dans la feuille de style | supprimer la largeur minimale, placer l'étiquette en dehors de la barre |

## Licences et sources

Cette porte est adaptée et traduite de la porte « 交付前自检闸 » de
`daymade/claude-code-skills` (`data-visualization-discipline`). Copyright (c)
2025 daymade, licence MIT. Des points de la liste de vérification viennent de
`aref-vc/tufte-claude-skill`. Copyright (c) 2026 tufte-claude-skill
contributors, licence MIT. Le texte de ces deux licences se trouve dans
`LICENCES.md`, à côté de ce fichier.
