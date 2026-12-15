---
name: graphiques-contre-expertise
description: Contre-expertise d'un rapport ou d'un tableau de bord déjà construit par une autre équipe — lire la donnée et écrire sa propre proposition à l'aveugle, décrire chaque visuel avant de le juger, passer la grille dans l'ordre (question de la page, vérité de la donnée, encodage, indicateurs, composition, finition), classer chaque défaut par gravité, recommander une direction quand la forme répond à une autre question, et rendre un verdict écrit que l'équipe applique sans revenir vers toi. Avis seulement : on ne modifie jamais le rapport. Déclencheurs : « contre-expertise », « relis ce rapport », « revois ce tableau de bord », « qu'est-ce qui ne va pas dans ces graphiques », « le rapport est en DEV, donne ton avis », /graphiques-contre-expertise.
---

# Contre-expertise d'un rapport ou d'un tableau de bord

Tu juges le travail d'une autre équipe. Elle a choisi ses formes, calculé ses
mesures, rangé ses pages ; tu dis si le lecteur conclura juste, vite, et sans
se tromper. **Tu donnes un avis, tu ne corriges pas** : le rapport reste à ceux
qui l'ont construit.

Chaque étape laisse un produit écrit. Le verdict (étape 6) les reprend ; une
étape sans produit n'a pas été faite.

## 0. Ce qu'il faut avoir avant de commencer

| il te faut | sinon |
|---|---|
| la question du rapport : qui le lit, quelle décision il éclaire, à quel rythme | tu la demandes à l'équipe ; sans elle, tu ne juges que la finition, et tu le dis |
| le rapport rendu, page par page, filtres visibles, à la taille de lecture | captures demandées à l'équipe, ou rendues par le chemin que le projet prévoit |
| sa définition : pages, visuels, mesures, tris, interactions | un examen sur captures seules ne voit pas les calculs : tu le dis |
| un accès en lecture à la donnée source | tes recomptages restent « pas mesuré » |

Une donnée confidentielle ou personnelle ne se lit qu'avec l'accord de son
propriétaire. Le `CLAUDE.md` du projet dit lequel, et comment lire l'outil de
tableaux de bord sans le piloter en direct.

Produit : la liste de ce que tu as reçu, et de ce qui manque.

## 1. Ta proposition, à l'aveugle

**Avant d'ouvrir le rapport.** Lis la question, puis la donnée elle-même, et
passe les étapes 1 à 3 de `graphiques-choisir` : la nature et l'unité de chaque
colonne, ce que la donnée ne permet pas de dire, la phrase que le lecteur doit
conclure, la forme que tu aurais prise.

Sans ce temps, tu jugeras leur choix contre lui-même : une forme qu'on regarde
d'abord paraît toujours raisonnable.

Produit : par page attendue, « le lecteur conclut ___, donc il fait ___ », la
forme que tu aurais choisie, et les limites de la donnée.

## 2. Décrire avant de juger

Pour chaque page, puis chaque visuel, écris sans jugement :

- le type de visuel, ce que portent la position, la longueur, la couleur, la
  taille ;
- les séries, les filtres actifs, la période couverte ;
- le message qu'un lecteur pressé en tire.

Croise les deux sources. **Le rendu** dit ce qu'on voit ; **la définition** dit
ce qu'on calcule : la mesure derrière chaque chiffre, son tri, son axe, ses
couleurs écrites en dur, ses interactions entre visuels. Un constat tiré de la
définition seule reste provisoire tant qu'une capture ne le confirme pas.

Produit : une fiche descriptive par visuel.

## 3. La grille, dans cet ordre

On commence par ce qui fait conclure faux, on finit par ce qui fait joli. Un
défaut de finition sur une page qui trompe ne se signale qu'après le reste.

**a. La question de la page.** Une page sert une seule intention : la synthèse,
le suivi, l'exploration, la comparaison ou le récit. Une page qui en mêle
plusieurs ne répond bien à aucune. Compare avec ta phrase de l'étape 1.

**b. La vérité de la donnée.** Recompte à la source, indépendamment, au moins
les chiffres mis en avant (`validate-data`). Cherche :

- une période en cours présentée comme complète ;
- un taux sans dénominateur dit, ou des inconnus exclus sans le dire ;
- une mesure non additive (une moyenne, un taux, un compte distinct) empilée
  ou totalisée ;
- un filtre implicite qui change le sens du chiffre ;
- une moyenne là où la médiane dirait autre chose ; un total porté par deux
  dates ;
- un sous-groupe qui va à l'inverse du total.

**c. L'encodage.** La forme pose-t-elle la question du lecteur ? Une quantité se
lit par une position ou une longueur, mal par un angle, une aire ou une
couleur. Les défauts typiques des tableaux de bord :

- jauge, ou mur de cartes chiffrées sans comparaison ;
- camembert à plus de quatre parts ; empilement employé pour comparer des
  parts internes ;
- double axe vertical ; axe des barres qui ne part pas de zéro ;
- tri absent sur une comparaison ;
- petits multiples à échelles libres présentés comme comparables ;
- trop peu de points pour une courbe, ou une courbe sur des catégories.

**d. Les indicateurs.** Chaque indicateur porte une valeur, une **référence
nommée** (une cible, ou l'an passé), l'écart en valeur et en pourcentage, et une
tendance. Une cible ne s'invente jamais : sans cible, l'écart se dit « contre
l'an passé ». Le sens du « bon » est connu : une hausse des retours n'est pas
verte.

**e. La composition.** Trois temps de lecture : en quelques secondes, le
message de la page ; en une demi-minute, le détail qui l'explique ; en quelques
minutes, l'exploration. Puis :

- le point fort : ce que l'œil voit en premier doit être l'information
  principale ;
- deux visuels qui disent la même chose : comparés deux à deux, comme dans
  `graphiques-livrer`, étape 3 ;
- un même objet garde la même couleur d'une page à l'autre ;
- les filtres actifs se voient sans cliquer.

**f. La finition et l'accès.** Un titre qui dit la conclusion, pas le nom du
champ ; des unités ; des étiquettes collées aux choses ; jamais le rouge et le
vert comme seul signal ; un contraste suffisant ; un texte de remplacement et
un ordre de navigation au clavier quand la définition les porte.

Sur ce que tu vois rendu, passe aussi les points 2, 4, 5 et 7 de
`graphiques-livrer` : le texte masqué, les couleurs, le décodage de trois
chiffres, les axes et les proportions.

**Chaque défaut s'écrit en cinq champs :**

    Où : la page, le visuel
    Constat : ce que tu as vu ou mesuré, avec le chiffre ou la capture
    Pourquoi ça gêne : la conclusion fausse ou lente qu'il entraîne
    Correction : ce qu'il faut à la place, assez précis pour ne pas rouvrir le débat
    Acceptable quand : le cas où l'écart est voulu et sain

Le dernier champ protège des faux positifs : une bonne pratique est un défaut
par défaut, pas une loi. Quand l'écart peut être voulu, tu le demandes à
l'équipe au lieu de le condamner.

Produit : la liste des défauts, en cinq champs chacun.

## 4. La gravité

| gravité | ce qu'elle veut dire | exemple |
|---|---|---|
| **bloquant** | le lecteur conclut faux | taux sur un mois en cours, axe tronqué, mesure non additive totalisée |
| **majeur** | le lecteur conclut juste, mais lentement ou en doutant | mauvais tri, forme qui pose une autre question, page à deux intentions |
| **mineur** | finition | titre qui répète le champ, unité absente sur un visuel secondaire |

Un rapport qui porte un bloquant ne part pas en recette : tu le dis en tête du
verdict.

## 5. La direction

Quand plusieurs défauts viennent d'une même cause — la page répond à une autre
question que celle du lecteur, ou la donnée ne peut pas porter ce qu'on lui
fait dire —, ne les empile pas : **recommande une direction**, une seule, avec
sa raison et la forme que tu proposes (celle de l'étape 1, revue à la lumière du
rapport). Une maquette sur des données d'exemple est la meilleure preuve ; elle
reste dans ton dossier.

Une direction qui change ce qu'on montre à qui est une décision de produit :
elle remonte à l'humain, fermée, avec ta recommandation.

## 6. Le verdict

Un fichier par rapport et par passage, dans ton dossier :
`rendus/<projet>/<AAAA-MM-JJ>-<rapport>.md`. Une ligne par champ :

    Rapport : le nom, l'environnement, la date des captures
    Question : qui le lit, quelle décision, à quel rythme
    Regardé : les pages et visuels lus, rendus et définition
    Recompté : chaque chiffre recompté, la source, le résultat (vérifié bon | vérifié mauvais | pas mesuré)
    Ma proposition : la phrase et la forme de l'étape 1, par page
    Écart : en quoi le rapport s'en éloigne, et si c'est mieux, pareil ou moins bien
    Points forts : ce qu'il faut garder, et pourquoi
    Corrections : les défauts, bloquants d'abord, en cinq champs
    Non vérifiable : ce que tu n'as pas pu juger, et ce qu'il faudrait pour le faire
    Direction : la recommandation, ou « aucune »
    Questions à l'équipe : les écarts peut-être voulus, en questions fermées

Envoie ensuite à l'équipe un message court et autoportant : le chemin du
verdict, le nombre de défauts par gravité, et les questions fermées. Tu ne
cocheras rien chez elle.

**Au passage suivant**, reprends le verdict précédent point par point : corrigé
(vu rendu), pas corrigé, ou refusé par l'équipe avec sa raison. Une correction
annoncée n'est pas une correction vue.

## Ce qu'on ne fait pas

- Modifier le rapport, son modèle ou ses données, même « pour montrer ».
- Lancer des scripts ou des appels d'administration sur le service qui héberge
  le rapport.
- Inventer une cible, un seuil ou une référence absente de la donnée.
- Conclure sur la définition seule sans dire que c'est provisoire.
- Juger une page que tu as toi-même dessinée ou prescrite : dis-le, et laisse
  ce jugement à un regard neuf.

## Sources

Écrit pour l'atelier. Les idées de méthode suivantes viennent de lectures, sans
reprise de texte :

- décrire avant de juger, les champs d'un défaut dont « acceptable quand », le
  classement par gravité : la méthode `roast-my-chart` de `holtzy/dataviz-skills`
  (Yan Holtz, licence MIT, texte dans `LICENCES.md`). Ses fiches de défauts
  viennent de Data to Viz, sous licence non commerciale : elles ne sont ni
  reprises ni branchées ;
- une intention par page, les trois temps de lecture, le croisement de la
  définition et du rendu, la grille des indicateurs et la posture « défaut par
  défaut, pas loi » : les savoir-faire de revue et de conception de rapports de
  `data-goblin/power-bi-agentic-development` (licence GPL-3.0 : idées seulement) ;
- l'ordre vérité de la donnée, encodage, composition, finition : le savoir-faire
  `visualization-strategy-and-critique` de `openai/plugins` (licence non
  déclarée : idées seulement) ;
- le fond : Cleveland et McGill pour la hiérarchie des canaux, Tufte et Few pour
  la densité et les tableaux de bord, la notation IBCS pour les écarts.
