---
name: graphiques-choisir
description: Choisir — ou inventer — la forme d'un graphique à partir de la donnée et de la question, et construire un ensemble de graphiques sans redondance. Lire la donnée avant de la dessiner (unités, manques, moyenne trompeuse), écrire la phrase que le lecteur doit conclure, se demander si une phrase ou un tableau suffit, choisir dans un catalogue de plus de soixante formes rangées par intention, inventer un encodage par la hiérarchie des canaux quand rien ne convient, puis comparer les graphiques deux à deux. À charger avant tout graphique, tableau de bord, rapport chiffré ou page de données. Déclencheurs : « fais un graphique », « visualise », « quel graphique pour », « tableau de bord », « rends ça lisible », « trouve une forme originale », /graphiques-choisir.
---

# Choisir la forme d'un graphique

La forme sort de trois choses, dans cet ordre : **ce que dit la donnée**,
**ce que le lecteur doit en conclure**, **ce qu'il en fera**. Jamais de
l'habitude, ni de la bibliothèque sous la main, ni de l'envie d'impressionner.

Chaque étape laisse une trace écrite, appelée « produit » ; c'est elle que
`graphiques-livrer` relira. Une étape sans produit n'a pas été faite.

## 1. Lire la donnée

Avant de dessiner, ouvre la donnée elle-même : un aperçu des lignes, des
comptages, les valeurs minimale et maximale. Une description ne suffit pas.

Pour chaque colonne qui servira, note :

| question | pourquoi |
|---|---|
| ce qu'elle mesure, et son **unité** | un chiffre sans unité ne se décode pas |
| sa **nature** : catégorie, catégorie ordonnée, quantité, date, lieu, lien | la nature choisit les canaux (étape 4) |
| combien de valeurs, combien de catégories | 3 et 300 ne se dessinent pas pareil |
| ce qui **manque** : vides, périodes absentes, dernière période incomplète | un mois en cours ressemble à une chute |
| la **distribution** : la moyenne et la médiane s'écartent-elles ? | une moyenne tirée par trois extrêmes ment |
| des **sous-groupes** qui s'inversent quand on les mélange (paradoxe de Simpson) | le total peut dire le contraire de chaque groupe |
| une **seule définition** : même date de coupure, même définition de la semaine, même source partout | deux graphiques sur deux périodes se contredisent |

Produit : le tableau ci-dessus rempli pour la donnée. Une case qu'on ne sait
pas remplir est une question à poser au propriétaire de la donnée, pas une
hypothèse.

## 2. Écrire la phrase de chaque graphique

Pour chaque graphique envisagé, écris :

> Le lecteur conclut **___**, donc il fait **___**.

- Une phrase sans action (« les ventes sont stables entre 29 et 42 ») passe la
  forme, mais le graphique est inutile : supprime-le.
- Un titre qui a besoin de trois parenthèses décrit trois graphiques, pas un.
- Deux séries n'ont leur place sur le même graphique que si une même phrase
  explique pourquoi chacune est haute ou basse. Sinon, fais deux graphiques.
- Désigne **l'information principale de l'ensemble**, une seule. C'est elle
  qui doit ressortir le plus ; le reste passe au second plan.

Produit : une phrase par graphique, et l'information principale en une ligne.

## 3. Une phrase ou un tableau suffirait-il ?

- Un seul chiffre avec son contexte se dit en une phrase, ou s'affiche comme
  un grand nombre accompagné d'une courbe miniature. Pas de graphique.
- Moins d'une quinzaine de valeurs, dont on veut les chiffres exacts : un
  tableau, trié par la valeur qui compte, éventuellement avec des courbes
  miniatures dans une colonne.
- Un graphique qui occupe la moitié de la page doit apporter l'équivalent en
  information. S'il ne dit qu'une évidence, c'est une erreur de structure.

Produit : pour chaque phrase, « graphique », « tableau » ou « phrase », avec
la raison.

## 4. Choisir la forme

1. **Nomme l'intention** de la phrase parmi les neuf de
   `references/catalogue.md` : écart, corrélation, évolution, classement,
   distribution, partie d'un tout, ampleur, lieu, flux.
2. **Prends trois candidats** dans la section de cette intention, pas un seul,
   **dont au moins une forme marquée ◆**. Pour chacun, lis sa ligne « à éviter
   quand ». Rends la forme ◆ avant de l'écarter : on écarte une forme qu'on a
   vue, pas une forme qu'on a imaginée.
3. **Classe-les selon le canal** qui porte la comparaison principale. Du plus
   précis au moins précis, pour une quantité (Cleveland et McGill, Mackinlay) :
   1. position sur une échelle commune ;
   2. position sur des échelles alignées mais distinctes (petits multiples) ;
   3. longueur ;
   4. angle, pente ;
   5. aire ;
   6. volume, courbure ;
   7. intensité de couleur ;
   8. teinte.

   Pour une **catégorie**, l'ordre est différent : position groupée, puis
   teinte, puis forme du symbole. La comparaison que dit la phrase va sur le
   canal le plus haut. Ce qui est secondaire va sur les canaux plus bas.
4. **Garde le candidat qui se lit le mieux sur cette donnée-là. À lecture
   égale, garde le plus original.** C'est la lecture qui arbitre, pas
   l'habitude : une forme rare ou inventée l'emporte dès qu'elle dit la
   conclusion aussi bien, texte masqué. Écris en une ligne ce qui l'a fait
   gagner.
5. **Règles qui ne se discutent pas** :
   - jamais deux échelles verticales sur un même graphique ; on fait deux
     graphiques, des petits multiples, ou on ramène les séries à une base 100 ;
   - un empilement montre une partie d'un tout, jamais une comparaison entre
     séries ;
   - les barres partent de zéro ;
   - un axe du temps garde des intervalles réguliers : un mois sans donnée
     laisse un trou, il ne disparaît pas ;
   - au-delà de 5 lignes ou de 8 couleurs, on regroupe en « Autres » ou on
     passe aux petits multiples ;
   - on trie par la valeur qui compte, jamais par ordre alphabétique.

Produit : pour chaque graphique, l'intention, les trois candidats, le canal
de chacun, le choix et sa raison.

## 5. Inventer, quand rien ne convient

Quand aucun des trois candidats ne porte la phrase sur un canal assez haut,
ou que la donnée a une forme que le catalogue ne prévoit pas, invente :

1. **Fais l'inventaire de ce que tu as** : les dimensions de la donnée
   (étape 1) et les canaux disponibles. Les canaux sont la position x et y, la
   longueur, l'angle, l'aire, la couleur, la forme du symbole, la texture,
   l'ordre, le regroupement, le lien, l'animation, et le support lui-même
   (page, écran, impression).
2. **Associe chaque dimension à un canal** : la dimension de la phrase au
   canal le plus haut encore libre, puis la suivante, et ainsi de suite.
   Un canal ne porte qu'une dimension.
3. **Pars d'une forme connue et déplace-la** : replie-la (un calendrier au
   lieu d'une ligne de temps), découpe-la (petits multiples), superpose-la à
   une référence (ombre de l'année précédente, cible), change de repère
   (polaire pour un cycle, carte en grille pour des régions de tailles
   inégales), fais-en une unité (un point par personne, en gaufre ou en
   essaim). Les formes établies du catalogue sont nées ainsi.
4. **Dessine trois versions**, rends-les, regarde-les toutes. Ne garde que
   celle qui passe le mieux le test du texte masqué de `graphiques-livrer`.
5. **Écris la clé de lecture sur le graphique** : tout encodage qui n'est pas
   une convention (couleur pour une catégorie, longueur pour une quantité)
   s'explique à côté de la forme, en une ligne. Une barre plus pâle sans
   explication se lit comme une autre catégorie.
6. **Compare à la meilleure forme classique** : la forme inventée reste si
   elle se lit au moins aussi bien. Si elle se lit moins bien, retravaille
   d'abord l'encodage (étape 5.2) avant de revenir à la forme classique, et
   note pourquoi.

Produit : le tableau dimensions-canaux, les trois versions rendues, la clé de
lecture, et la comparaison avec la forme classique.

## 6. L'ensemble ne se répète pas

Quand il y a plusieurs graphiques (page, rapport, tableau de bord) :

1. Fais la liste de tous les **graphiques et tableaux**.
   Un tableau de repli replié (« voir les chiffres »), qui sert à
   l'accessibilité, n'est pas une redondance : il ne compte pas dans les paires.
2. Pour **chaque paire**, demande : « le lecteur croira-t-il que ces deux-là
   disent la même chose ? » Si non, écris pourquoi (« le 1 montre la tendance
   de A, le 2 la répartition de B »). Si oui, fusionne ou supprime.
3. **Un même chiffre affiché à deux endroits** (un grand nombre en haut, une
   phrase dans le texte, une barre) doit sortir d'un seul calcul, puis être
   comparé une fois. Deux chiffres qui ne concordent pas font douter le lecteur
   de toute la page.
4. **Un même objet garde partout la même couleur, la même place et le même
   ordre.**
5. Vérifie que l'information principale (étape 2) **se voit** : une
   annotation, un grand chiffre ou une couleur d'accent. Il ne suffit pas
   qu'elle figure « quelque part » dans les graphiques.

Produit : la liste des paires, avec un verdict et une raison pour chacune.

## Quand ça échoue

| symptôme | cause | remède |
|---|---|---|
| on ne trouve pas la phrase | la donnée n'a pas été comprise, ou elle ne sert pas | retour à l'étape 1 ; sinon, pas de graphique |
| trois candidats identiques | on a choisi par habitude | prendre les candidats dans deux intentions voisines (évolution et classement, par exemple) |
| la forme inventée ne se lit qu'avec sa légende | la dimension principale est sur un canal bas | refaire l'étape 5.2, ou revenir à la forme classique |
| le lecteur lit une autre conclusion que la phrase | le canal le plus haut porte une dimension secondaire | inverser les dimensions entre les canaux |
| la page « en dit trop » | des paires redondantes ont passé l'étape 6 | refaire l'étape 6 en écrivant la raison de chaque « non » |
| deux chiffres ne concordent pas d'un graphique à l'autre | deux calculs, ou deux définitions | un seul calcul, une seule date de coupure |

## Licences et sources

- La table de choix et les questions « une phrase ou un tableau suffirait-il ? »
  sont reprises de `aref-vc/tufte-claude-skill`. Copyright (c) 2026
  tufte-claude-skill contributors, licence MIT.
- Les règles « une phrase par graphique », « un objet dessiné une fois » et
  « comparer les graphiques deux à deux » sont adaptées et traduites de
  `daymade/claude-code-skills` (`data-visualization-discipline`). Copyright
  (c) 2025 daymade, licence MIT.

Le texte de ces deux licences se trouve dans `LICENCES.md`, à côté de ce fichier.
