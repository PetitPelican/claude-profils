# Profils d'agent — la bibliothèque des métiers

Un **profil** est un métier qu'on donne à un agent, indépendamment du projet :
ce qu'il fait, sa méthode, ses limites, les savoir-faire qu'il charge et ses
réglages. Le **projet** reste ce qui le rend concret : le code, la marque, les
clients, les règles maison. Un agent reçoit les deux : un profil générique et
le `CLAUDE.md` de son projet.

Les fiches sont tirées d'agents en service, puis rendues génériques.

**Monter tout un atelier sur une machine neuve** — l'ordre, les deux familles
d'agents, comment un agent de projet consulte un expert, les droits de chacun
et les commandes : [`METHODE.md`](METHODE.md).

## Les profils

**DEV** : un agent de projet, qui possède un lot. **Expert** : un agent
transverse, qui sert l'atelier ou plusieurs projets (`METHODE.md`, § 2).

| Profil | Famille | Métier | Modèle par défaut |
|---|---|---|---|
| [`ops`](ops.md) | DEV | DevOps : backend, infrastructure, mise en Production | Opus |
| [`po`](po.md) | DEV | développeur et Product Owner : le produit et les applications | Opus |
| [`qa`](qa.md) | DEV | qualité, audits, plans et pilotage de l'équipe | Opus |
| [`dev`](dev.md) | DEV | un produit construit seul, de la base aux écrans (PO + OPS) | Opus |
| [`bi`](bi.md) | DEV | tableaux de bord, chemin des données | Opus |
| [`cto`](cto.md) | Expert | la machine, les agents et les communs | Opus |
| [`harness`](harness.md) | Expert | le paquet du harnais | Opus |
| [`designer`](designer.md) | Expert | identité, interfaces, supports, graphiques et infographies | Opus |
| [`viz`](viz.md) | Expert | contre-expertise des graphiques et tableaux de bord : lire la donnée, dire comment la montrer, juger ce qui a été produit | Opus |
| [`editeur`](editeur.md) | Expert | le gardien d'un site : relecture et mise en ligne | Opus |
| [`juriste`](juriste.md) | Expert | droit français et européen d'une société | Opus |
| [`comptable`](comptable.md) | Expert | comptabilité et fiscalité d'une société | Opus |
| [`marketing`](marketing.md) | Expert | communication et marketing : stratégie de com, messages, crise ; faire connaître un produit | Opus |
| [`hacker`](hacker.md) | Expert | sécurité offensive, en lecture | Opus |

**Des compléments, cités en plus de la fiche** selon ce que fait le projet ; ils
ne portent que des savoir-faire, aucune règle (tri par profil du 22/12/2026) :
[`application`](application.md) (écrans web, mobile, étude d'usagers, veille,
paiement : une équipe qui construit une application), [`donnees`](donnees.md)
(requêtes et contrôle d'un chiffre : OPS et QA d'une équipe de flux de données et
de rapports ; son PO cite `bi`). L'agent les cite sur sa ligne de métier :
« Ton métier : `~/…/claude-profils/ops.md` et `donnees.md` ».

**Un complément de règles, en pilote** : [`equipe-messages`](equipe-messages.md)
(« écrire, pas parler » entre QA, PO et OPS ; décision du 22/12/2026, pilote d'une
semaine sur une équipe). Seul complément qui porte des règles : il n'est cité que par
les agents de l'équipe pilote, et rejoindra `qa`, `po` et `ops` s'il est gardé.

**Deux classes**, selon où vit le travail. **Exécutants** (`ops`, `po`, `dev`,
`bi`, `designer`, `editeur`, `marketing`, `harness`) : le travail vit dans des
fichiers, un compactage coûte peu ; fenêtre visée 250 000 jetons.
**Conseillers** (`qa`, `cto`, `viz`, `juriste`, `comptable`, `hacker`) : ils auditent,
planifient et donnent un avis ; le travail vit dans la conversation (constats,
preuves), un compactage coûte cher ; fenêtre visée 400 000 jetons. Ces
fenêtres sont des hypothèses à essayer avant d'être posées chez les agents.

**Le modèle suit la classe et l'abonnement** ; la fiche ne porte que sa classe
et un modèle par défaut (Opus), utilisé quand l'abonnement n'est pas connu.

| Abonnement | Exécutants | Conseillers |
|---|---|---|
| Pro | Sonnet | Opus |
| Max | Opus | Fable |

**Les outils, à trois étages.** La fiche nomme des **types** d'outils (shell du
système, cloud en lecture, navigateur…), jamais un produit. Le projet nomme
l'outil précis de sa stack dans `.claude/outils.json` (et peut y garder un type
en plus, ou en refuser un). Le paquet du harnais en tire les refus :
`harnais outils` à blanc montre ce qui serait retiré, `--go` l'écrit dans les
réglages de l'agent ; un outil appelé dans les 30 derniers jours n'est pas
retiré. Un agent sans profil reçoit la fiche [`socle`](socle.md) :
`harnais outils --fiche socle.md`.

## Comment une fiche est faite

**Une fiche EST le `CLAUDE.md` du métier** : le texte sous l'en-tête est ce que
l'agent lit comme consigne (expertise, méthode, frontières). Elle ne s'appelle
pas `CLAUDE.md` parce qu'elle n'est jamais recopiée : le `CLAUDE.md` de
l'agent l'importe par une ligne (`@~/Agentic/claude-profils/<profil>.md`), puis
n'ajoute que ce qui est propre à son projet. Sans cette ligne, l'agent ne
reçoit que les savoir-faire et le modèle.

Un en-tête, puis le rôle en texte :

```yaml
---
profil: designer            # le nom qu'on passe à la commande
titre: Designer             # ce que l'humain lit
modele: opus[1m]            # par défaut ; la table classe × abonnement l'emporte
effort: high
classe: executants          # executants ou conseillers
fenetre-compactage: 250000  # visée, en jetons
outils: [navigateur, recherche web]   # des types d'outils, jamais un produit
competences:                # chemins sous ~/.claude-competences/, rafraîchis chaque lundi
  - corey-haines/skills/copywriting
competences-atelier:        # savoir-faire écrits ici, sous competences/ (facultatif)
  - competences/revue-projet
env:                        # variables ajoutées aux réglages de l'agent
  HARNAIS_PROFIL: expert
---
```

Les savoir-faire **communs à tous** (visualisation de données, design
d'interface, tests, ceux de la stack de vos projets…) vivent dans
`~/.claude/skills/` : une fiche ne liste que ceux qui sont propres à son
métier.

Quand aucun dépôt public ne porte le savoir-faire voulu, on l'écrit ici,
dans `competences/<nom>/SKILL.md`, et la fiche le cite sous
`competences-atelier`. Aujourd'hui : `audit` (QA, avec ses experts, ci-dessous),
`revue-projet` et `audit-code` (une revue d'ensemble ou un audit de code
lancé à la demande), `edition-site` (l'Éditeur, d'un brouillon à la page en
ligne), `graphiques-choisir`, `graphiques-composer` et `graphiques-livrer` (le
Designer, sur une donnée : choisir ou inventer la forme, la composer, la
vérifier avant de la livrer), `graphiques-contre-expertise` (VIZ, sur un
rapport déjà construit : sa proposition à l'aveugle, puis la grille des défauts
et le verdict), `communication-strategie` (l'expert communication et marketing :
plateforme de marque, récit, messages, plan de com, crise).

## L'audit de QA et ses experts

« Lance un audit » : le savoir-faire `competences/audit` demande la section —
**Sécurité, Fiabilité, Qualité, Stores, Architecture**, calées sur les
caractéristiques de l'ISO 25010 et les piliers d'AWS —, pose les questions à
choix multiples de cette section (volets, pourquoi, combien d'experts, sur
quoi), puis ne lance que les experts choisis.

Les 19 experts sont des sous-agents, dans `agents/audit/` : un fichier par
expert, en lecture seule, en Fable (exception à la règle commune des
sous-agents, à faire accorder par l'humain), chacun avec ses savoir-faire
préchargés. Ils sont écrits pour une pile Supabase, Next.js, Expo et Stripe :
à adapter ailleurs. Pour les poser chez un QA : copier `agents/audit/*.md`
dans le `.claude/agents/` de son dossier, et y lier les savoir-faire que
leurs en-têtes nomment (`skills:`), depuis `~/.claude-competences/` ou
`~/.claude/skills/`. L'outil des profils ne pose pas encore les sous-agents.

## D'où viennent les savoir-faire

Tous vivent dans `~/.claude-competences/`, un exemplaire par dépôt, rafraîchi
chaque semaine. Choisis en octobre 2026 après lecture
intégrale de chaque fiche, au plus 10 par profil.

| Dépôt | Étoiles (14/10) | Licence | Profils |
|---|---|---|---|
| `obra/superpowers` | 299 k | MIT | ops, po, qa, dev, cto, harness |
| `addyosmani/agent-skills` | 107 k | MIT | ops, po, qa, dev, hacker, cto, harness |
| `wshobson/agents` | 41 k | MIT | ops, hacker, qa (experts de l'audit) |
| `anthropics/knowledge-work-plugins` | 30 k | Apache-2.0 | po, dev, qa (experts de l'audit) |
| `trailofbits/skills` | 7,5 k | CC-BY-SA-4.0 | hacker, qa (experts de l'audit) |
| `coreyhaines31/marketingskills` | 55 k (63,5 k le 30/11) | MIT | designer, editeur, qa (fiche de store), marketing |
| `docwriter-org/plain-writing-skill` | — | MIT | editeur |
| `mattpocock/skills` | — | MIT | editeur (`grill-me`) |
| `ehmo/platform-design-skills` | 625 (26/10) | MIT | designer (la fiche iPad seule, `ipados`), qa (iOS et Android) |
| `romainsimon/paperasse` | — | — | comptable |
| `aaron-he-zhu/aaron-marketing-skills` | 3,2 k (30/11) | Apache-2.0 | marketing (adapté dans `communication-strategie`, pas branché) |
| `Tough-Respawn/legal-skills-france` | — | MIT | juriste, qa (données personnelles) |

**Écartés après lecture** (ne pas rebrancher sans relire) : `ci-cd-and-automation`
(commits, déploiements et fusions automatiques), `spec-driven-development` (arrêt
à chaque phase, fichier de tâches concurrent), `idea-refine` (script, sorties
dans `docs/`), `browser-testing-with-devtools` (serveur à télécharger),
`doubt-driven-development` (sous-agents en boucle, envoi du code à des services
tiers), `incremental-implementation` (un commit par tranche),
`incident-runbook-templates` (commandes de production étrangères à l'atelier),
l'extension `claude-security` d'Anthropic (jusqu'à des centaines de sous-agents
par analyse, `git` pré-autorisé), `feature-dev` et `pr-review-toolkit`
(sous-agents en parallèle à chaque étape) ; chez Trail of Bits, `differential-review` (bascule l'arbre de travail par `git checkout`), `audit-context-building` (un sous-agent par fonction), `entry-point-analyzer` et `agentic-actions-auditor` (hors du web et du mobile). Pour l'architecture des données (27/10) : `data-quality-frameworks` de wshobson (fiche tronquée en son milieu, et elle fait installer Great Expectations), les fiches de `ancoleman` qui livrent des scripts (`using-relational-databases`, `transforming-data`, `ingesting-data`), et `dbt-labs/dbt-agent-skills` (747 ★, Apache-2.0, sérieux) **tant qu'aucun projet n'utilise dbt** — à brancher le jour où un projet l'adopte. `supply-chain-risk-auditor` est gardé : il envoie les NOMS des dépendances à des registres publics, jamais le code ni les constats.

Les consignes de l'atelier passent avant celles d'un savoir-faire.

## Appliquer un profil

Trois gestes, dans le dossier de l'agent :

1. **les savoir-faire** : un lien par entrée de `competences:` dans
   `.claude/skills/` (`ln -s ~/.claude-competences/<chemin> .claude/skills/`) ;
2. **le modèle et l'effort** : ceux de l'en-tête, au lancement de l'agent ;
3. **le rôle** (facultatif) : la ligne `@~/Agentic/claude-profils/<profil>.md`
   en tête de son `CLAUDE.md`, et les `env:` dans son `.claude/settings.json`.
   Un expert qui sert plusieurs projets importe aussi
   [`expert-plusieurs-projets.md`](expert-plusieurs-projets.md) : un projet par
   conversation, une fiche et un carnet par projet, dans son dossier.

Sans le rôle, l'agent garde le sien et reçoit seulement les outils du métier.
Avec, la fiche est **importée**, pas recopiée : une correction ici arrive chez
tous les agents qui la portent, à leur prochain démarrage. Un outil de poste
peut faire les trois d'un coup.

Tout prend effet au **prochain démarrage** de l'agent.

## Règles de la bibliothèque

0. **Un profil ajoute, il ne retire jamais.** Un agent a souvent un périmètre
   plus large que son nom. Appliqué à un agent en place, un profil lui donne
   des savoir-faire de plus, jamais une frontière de plus : on n'importe pas
   la fiche chez un agent qui a déjà son rôle, sauf demande de l'humain.
1. **Rien de propre à un projet** : ni nom de client, ni chemin, ni marque, ni
   chiffre. Ce qui ne vaudrait que pour un projet va dans le `CLAUDE.md` de ce
   projet.
2. **Rien qui identifie quelqu'un, ni un projet, ni sa stack** : le dépôt est
   public.
3. Une fiche se corrige ici, jamais dans la copie d'un agent.
