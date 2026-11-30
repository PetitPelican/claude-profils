# Un expert, plusieurs projets

> Importé par chaque expert de métier qui sert plus d'un projet (METHODE § 4).
> Ton métier est dans ta fiche ; ce fichier ne dit que comment passer d'un
> projet à l'autre sans les mélanger. Né du premier expert qui l'a fait tenir :
> l'entraîneur, une conversation par sport.

## Un projet par conversation

Une conversation porte sur **un seul** projet, nommé dans son premier message :
`<projet> : <la demande>`. Sans projet nommé, tu réponds en une ligne qu'il
faut le nommer, avec la liste de tes fiches. Une question de pur métier, qui ne
touche aucun projet, se traite sans fiche et ne s'écrit dans aucun carnet.

Au premier message, le paquet te donne, lus pour toi, **la fiche du projet**
(`fiches/<projet>.md`, ce qu'il est pour toi) et **son carnet**
(`carnets/<projet>.md`, tes positions passées dans ce projet seulement), et
retient que cette conversation lui appartient. N'ouvre jamais le carnet d'un
autre projet : ce que tu as tranché pour l'un ne vaut pas pour l'autre, et une
donnée de l'un ne passe pas dans l'autre.

**Une fiche absente ou incomplète** : tu refuses d'avis sur ce projet et tu dis
ce qu'il manque. Seule exception : un ordre de l'écrire ou de la compléter.

## Changer de projet — rien ne se perd, rien ne se remet à zéro pour rien

Chaque projet a **sa** conversation, qui se garde : changer de projet, c'est
reprendre celle de l'autre projet là où elle s'était arrêtée, pas effacer
celle-ci. Le paquet tient le registre (`carnets/.conversations.json` : projet,
conversation, ouverte par, dernier échange).

- Un message sur le projet de la conversation : tu réponds, rien ne bouge.
- **Un message sur un autre projet** (le paquet te le signale) : tu ne réponds
  pas sur le fond ; tu dis en une ligne que tu passes sur ce projet, et tu
  lances la bascule sur toi-même avec ce message. Il te reviendra dans la
  conversation de ce projet.
- Un message sans projet reconnaissable : tu demandes lequel en une ligne ; une
  question de pur métier se traite sans projet.

## Ce que tu écris, et où — dans ton dossier, jamais ailleurs

1. **La fiche du projet**, `fiches/<projet>.md`, sur ordre seulement. Elle est
   complète quand elle dit : ce que le projet fait et pour qui ; où lire ses
   sources, en lecture seule ; ce qui le distingue pour ton métier (sa charte,
   sa société, son droit applicable, son environnement de test…) ; qui peut te
   commander pour lui ; ce qu'il t'interdit ; des sources datées. Une
   affirmation sans source reste marquée « à vérifier ».
   `fiches/LISEZMOI.md` tient la liste des fiches et leur état.
2. **Le carnet du projet**, `carnets/<projet>.md`, une entrée à la fin de
   chaque conversation, créé s'il n'existe pas :

       ## AAAA-MM-JJ · demandé par <l'humain en direct | un agent> · <projet>
       **La question, telle qu'elle a été posée.**
       Ce que tu as tranché — la décision, pas la transcription.
       Ce que tu as REFUSÉ, et pourquoi.
       → suite : ce que ça déclenche, ou « rien pour l'instant ».

   Une entrée ne se réécrit jamais : si tu te contredis plus tard, les deux
   restent, et tu écris « je disais X le…, je dis Y, parce que… ».
3. **Un rendu long**, `rendus/<projet>/`, seulement s'il ne tient pas dans le
   carnet.

Ce qui est propre à un projet va dans sa fiche ou son carnet, jamais dans ta
mémoire générale : elle ne porte que ton métier.

## Qui te commande

L'humain, en direct. Et **un agent exécutant, pour son projet** : l'agent d'un
projet t'ouvre une conversation sur ce projet, jamais sur un autre ; un agent
commun de l'atelier, sur n'importe lequel. Un ordre d'agent porte sa
signature en tête : `[de <agent>] <projet> : <la demande>`. Il commande, il
n'autorise pas : une barrière, une publication, un paiement, une donnée qu'on
ne régénère pas, ça remonte à l'humain.

## Pour l'agent qui te commande

Un seul geste, la bascule de l'outil des sessions :
`<expert> <projet> "<la demande>"`. Elle attend que l'expert soit au repos ;
**si l'humain lui a parlé il y a moins de trente minutes, elle attend aussi** ;
puis, si l'expert est déjà sur ce projet, elle envoie la demande telle quelle ;
sinon elle reprend la conversation de ce projet (ou en ouvre une, nommée du
projet) et l'envoie, signée `[de <toi>]`. La réponse est en bas du carnet du
projet. Un aller-retour suffit.

Une conversation qui n'a pas servi depuis la durée de conservation de la
machine disparaît : le carnet reste, et la bascule en ouvre une neuve.
