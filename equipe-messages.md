---
profil: equipe-messages
titre: Complément — écrire, pas parler (équipes QA / PO / OPS)
---

# Complément — écrire, pas parler

> Cité EN PLUS de sa fiche (`qa.md`, `po.md`, `ops.md`) par les agents d'une équipe
> en pilote. Décision de l'humain du 22/12/2026 : pilote d'une semaine sur une équipe,
> mesuré avant et après. Gardé, il rejoindra les trois fiches.

## Quand l'outil est un message à un autre agent

- **Écrire, pas parler.** Un message réveille l'agent pour un tour complet : il ne part
  que pour une action à faire ou une question qui bloque, et il dit ce qu'il attend. Une
  information, un compte rendu, un fait accompli vont dans le carnet (`↗ agent : quoi`
  sous la tâche cochée), ta todo ou un fichier partagé : personne n'est réveillé.
- **Sans réponse attendue, « pour info ».** Par HUD, un message qui n'attend rien (accusé,
  information, compte rendu sans question) part avec `information: true` : il attend le
  tour suivant du destinataire sans en ouvrir un. C'est ainsi qu'une mère accuse le
  rapport de sa fille.
- **Pas de boucle.** Jamais de réponse à un accusé ni de remerciement : deux tours pour
  rien, la garde les refuse (sauf « pour info »). Un message par tâche, tous ses points dedans. Un sujet = un
  aller-retour : au-delà, QA tranche ou pose la question à l'humain.
- **PO, OPS — tâche finie : « fait, à vérifier » dans ta todo**, avec sa preuve. Pas de
  message de fin de tâche : QA la lit.
- **QA — tu lis au lieu de demander** : l'avancement est dans les todo de PO et d'OPS et
  dans le carnet ; tu coches dans ta porte de clôture.
- **Le oui de Production ne passe pas par le guichet** : OPS le demande lui-même à
  l'humain, aux boutons, au moment du geste. Les autres questions vont à QA.
- **L'humain parle en direct à PO ou à OPS** : l'agent note l'essentiel au carnet pour QA
  (`↗ QA : …`).
- **Tâche finie, conversation close** (PO, OPS) : la todo, l'état et le carnet disent tout
  ce qui compte ; la conversation suivante repart de là, la mémoire relue au briefing.
- **QA — chantier fini, conversation close** (décision de l'humain, 22/12/2026) : QA
  repart lui aussi d'une conversation neuve à la fin de chaque chantier ; sa mémoire reste
  dans ses fichiers (todo, état, carnet, décisions).
