---
name: graphiques-composer
description: Le côté graphiste d'un graphique ou d'une infographie — donner à une donnée une forme propre à son sujet, belle et mémorable, sans perdre la justesse de lecture. Tirer du sujet une direction graphique (palette, typographie, motif), dessiner des glyphes sur mesure à partir de la donnée (à la manière de Giorgia Lupi et Federica Fragapane), compter en unités répétées (Isotype), composer la page (grille, étoile, portrait, paysage, spirale), écrire la conclusion sur l'image, esquisser trois directions avant d'en garder une. À charger pour une infographie, une affiche de données, une page éditoriale, une couverture, ou dès qu'on demande « original », « beau », « mémorable », « pas un graphique de tableur ». Déclencheurs : « infographie », « affiche », « fais quelque chose d'original », « rends ça beau », « une visualisation qui marque », /graphiques-composer.
---

# Composer une image de données

Deux exigences se tiennent ensemble, sans que l'une n'écrase l'autre :

- **la lecture**, selon Tufte, Cleveland et McGill : une quantité se lit par
  une position ou une longueur, jamais par un volume ni par une perspective ;
- **la voix**, selon Lupi et Fragapane : des marques dessinées à partir du
  sujet, du contexte écrit sur l'image, une incertitude avouée. La densité est
  permise quand chaque marque correspond à une donnée.

L'infographie bon marché (un gros chiffre, une illustration de banque
d'images, un camembert en relief) échoue des deux côtés. C'est la liste de ce
qu'on ne fait pas.

Chaque étape laisse une trace écrite, appelée « produit ».
`graphiques-livrer` la relira.

## 1. La structure, avant les marques

Lis la source et range-la dans une seule structure :

| la donnée est… | structure | composition qui la sert |
|---|---|---|
| des éléments sans ordre | liste | grille, étoile |
| des étapes, des dates | suite | portrait (frise verticale), paysage |
| des emboîtements | hiérarchie | portrait, arbre |
| deux groupes ou plus | comparaison | grille de petits multiples |
| des grandeurs | valeurs | portrait-grille : une affirmation en tête, la grille dessous |
| des liens que la source nomme | relation | réseau, flux, spirale si la source est un cycle |

Ne prends la spirale que si le sujet tourne vraiment : une saison, un cycle,
une révolution. Ne prends l'écorché (corps, machine) que si le sujet est un
objet qu'on ouvre.

Produit : la structure choisie et sa raison, en une ligne.

## 2. La direction graphique, tirée du sujet

Une direction graphique n'est pas un thème qu'on choisit dans une liste : elle
se tire **des matières, des instruments et du vocabulaire du sujet**. Pour la
météo, ce peut être un baromètre, un carnet de relevés, la palette du ciel
sur l'année. Pour une cave à vin, le papier des étiquettes et la couleur des
robes.

1. Note trois à cinq **ancres** de la source : des noms concrets, des
   dates, des chiffres.
2. Tire-en une **palette de cinq couleurs au plus**. Chaque couleur a un
   rôle : fond, encre, accent, et une ou deux couleurs de données. Fais-la
   valider par le programme du savoir-faire `dataviz`. Une couleur qui vient
   du sujet ne dispense pas de la validation.
3. Choisis **deux familles de caractères** : une pour les titres, qui a du
   caractère, et une pour le texte et les chiffres, avec des chiffres de
   largeur fixe. Fixe une échelle de tailles et ne t'en écarte plus.
4. Écris la direction en **une phrase** : « un carnet de relevés d'un
   observatoire, encre bleue sur papier quadrillé, chiffres à la machine ».

Produit : les ancres, la palette avec le rôle de chaque couleur et le verdict
du programme, les deux familles, et la phrase.

## 3. Un alphabet visuel tiré de la donnée

1. Prends **une seule donnée** de la source (un jour, une personne, une
   bouteille) et dessine son glyphe. Chaque attribut de la donnée va sur un
   canal du glyphe. Par exemple, pour un jour de météo : la hauteur d'un trait
   pour la température, l'épaisseur d'une goutte pour la pluie, l'inclinaison
   pour le vent.
2. Vérifie le glyphe selon la hiérarchie des canaux de `graphiques-choisir`
   (étape 4). L'attribut qui porte la conclusion va sur le canal le plus
   précis : position ou longueur. Les attributs secondaires vont sur la
   forme, l'orientation ou la texture.
3. **Répète** le glyphe pour toutes les données, puis range-les selon la
   structure de l'étape 1. C'est l'ensemble qui fait l'image.
4. **Unités répétées (Isotype)** : pour des choses qu'on compte (personnes,
   sites, objets), une quantité plus grande s'affiche avec plus de
   pictogrammes de même taille, jamais avec un pictogramme plus gros.
5. Écris la **clé de lecture** sur l'image : un glyphe agrandi et annoté,
   qui montre ce que veut dire chaque partie.
6. Pas d'icônes génériques prises dans une bibliothèque : un glyphe qui ne
   correspond à aucune donnée est de la décoration.

Produit : le glyphe d'une donnée, la table qui relie attributs et canaux, et
la clé de lecture.

## 4. Trois esquisses, trois directions

1. Dessine **trois versions vraiment différentes** : par exemple une sobre,
   proche d'une forme du catalogue, une qui utilise l'alphabet de l'étape 3, et
   une qui change de repère (polaire, calendrier, carte, unités).
2. Rends-les toutes en image et regarde-les.
3. Garde celle qui réussit les deux examens de `graphiques-livrer` : le texte
   masqué (la forme parle seule) et le regard d'ensemble (est-ce qu'on s'en
   souvient le lendemain ?). En cas d'égalité, garde la plus originale.
4. Écris pourquoi tu écartes les deux autres.

Produit : les trois rendus, le choix et les raisons.

## 5. Composer la page

- **Une question** posée en tête, en une phrase, et **la réponse écrite**
  à côté de la figure. Le lecteur ne doit pas avoir à deviner.
- **Une hiérarchie** : l'image principale domine ; le reste soutient. Un seul
  point fort par page, et la composition entière y conduit.
- **Des annotations dans l'image** : une phrase qui pointe le pic, l'exception,
  le moment qui compte. C'est souvent ce qui rend une forme simple parlante.
- **Le contexte et l'incertitude** écrits sur l'image : la période, la source,
  ce qui manque, les seuils choisis.
- **Lisible à l'arrêt** : le survol peut ajouter, mais rien d'essentiel n'en
  dépend.
- **Les chiffres en tableau**, visible ou replié, sous la figure.
- Le mouvement, s'il y en a, sert le propos (une seule séquence), et respecte
  le réglage « réduire les animations ».

Produit : la question, la réponse, les annotations, et la liste de ce qui
reste lisible sans survol.

## Quand ça échoue

| symptôme | cause | remède |
|---|---|---|
| belle, mais on ne sait pas quoi en conclure | il n'y a pas de question écrite, ou pas de réponse à côté de la figure | étape 5 : écrire la question et la réponse sur l'image |
| on admire, puis on lit faux | la conclusion passe par l'aire ou la couleur | étape 3.2 : remettre la conclusion sur la position ou la longueur |
| la palette du sujet échoue au programme | des teintes proches pour un œil daltonien | garder les teintes du sujet pour le fond et l'accent ; pour les données, prendre les teintes validées les plus proches |
| le glyphe est illisible en petit | trop d'attributs, ou des canaux trop fins | garder trois attributs au plus ; montrer le reste au survol ou dans le tableau |
| les trois esquisses se ressemblent | elles changent la couleur, pas la forme | changer de repère ou de structure (étape 4.1) |
| « ça fait gabarit » | la direction n'a pas été tirée du sujet | refaire l'étape 2 à partir des ancres |

## Licences et sources

La structure de ce savoir-faire est adaptée de `Kayforkind/reimagine-it`
(`skills/reimagine-it/infographic` et son dossier de recherche
`infographic-craft.md`). Ce sont :
- l'équilibre entre Tufte et Lupi ;
- le routage par structure, puis par composition (d'après InfoAlign) ;
- l'alphabet visuel tiré de la source ;
- la règle Isotype ;
- l'obligation de rester lisible à l'arrêt.

Copyright (c) 2026 kazimrmerchant, licence MIT. Le texte de la licence se trouve
dans `LICENCES.md`, à côté de ce fichier.

Sources premières :
- Cleveland et McGill, *Graphical Perception* (1984) ;
- Tufte, *The Visual Display of Quantitative Information* (1983) ;
- Bertin, *Sémiologie graphique* (1967) ;
- Neurath et Arntz, Isotype ;
- Cairo, *The Truthful Art* (2016) ;
- Lupi, *Data Humanism* ;
- le *Visual Vocabulary* du Financial Times.
