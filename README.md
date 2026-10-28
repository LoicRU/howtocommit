# howtocommit — Écrire de bons commits et de bonnes pull requests

> Guide de référence, du débutant à l'avancé. **Partie 1 :** le commit (messages, types `feat` / `fix` / `docs`…, verbes `Add` / `Update` / `Delete`…). **Partie 2 :** la pull request (PR), du premier push à la fusion. Chaque section se lit indépendamment.

## Comment utiliser ce guide

| Je veux… | Va à… |
| --- | --- |
| Savoir pourquoi soigner mes commits | [A. Pourquoi bien committer](#a-pourquoi-bien-committer) |
| Écrire un message correct tout de suite | [B. Anatomie d'un message](#b-anatomie-dun-message-de-commit) |
| Choisir entre `feat`, `fix`, `docs`, `chore`… | [C. Les types de commit](#c-les-types-de-commit) |
| Choisir le verbe (Add, Update, Delete…) | [D. Les verbes d'action](#d-les-verbes-daction) |
| Marquer un changement cassant, lier une issue | [E. Scope, changements cassants et pieds de page](#e-scope-changements-cassants-et-pieds-de-page) |
| Comprendre ce qu'est une pull request | [J. Comprendre la pull request](#j-comprendre-la-pull-request) |
| Ouvrir ma première PR | [K. Le workflow pas à pas](#k-le-workflow-pas-à-pas) |
| Relire ou répondre à une revue | [M. La revue de code](#m-la-revue-de-code) |

**Conventions du guide.**

- Les messages de commit sont montrés dans des blocs `text`. Les valeurs à remplacer sont en `MAJUSCULES` ou entre chevrons.
- Les exemples Markdown (modèles de PR) sont dans un bloc externe de cinq backticks pour que les backticks internes ne cassent pas l'affichage (principe expliqué dans le guide `howtoreadme.md`).
- Les messages sont écrits **en anglais** par défaut (convention la plus répandue) ; la section [B.5](#b5-anglais-ou-français) explique comment faire en français.
- Les commandes montrées modifient ton dépôt local : lis-les avant de les lancer.

## Table des matières

- [Comment utiliser ce guide](#comment-utiliser-ce-guide)
- [A. Pourquoi bien committer](#a-pourquoi-bien-committer)
- [B. Anatomie d'un message de commit](#b-anatomie-dun-message-de-commit)
  - [B.1 Structure](#b1-structure)
  - [B.2 Exemples complets](#b2-exemples-complets)
  - [B.3 Les règles du titre](#b3-les-règles-du-titre)
  - [B.4 Le corps et les pieds de page](#b4-le-corps-et-les-pieds-de-page)
  - [B.5 Anglais ou français](#b5-anglais-ou-français)
  - [B.6 Majuscule ou minuscule ?](#b6-majuscule-ou-minuscule-)
- [C. Les types de commit](#c-les-types-de-commit)
  - [C.1 Vue d'ensemble](#c1-vue-densemble)
  - [C.2 Quel type choisir ? L'arbre de décision](#c2-quel-type-choisir--larbre-de-décision)
  - [C.3 Chaque type en détail](#c3-chaque-type-en-détail)
  - [C.4 Cas ambigus](#c4-cas-ambigus)
- [D. Les verbes d'action](#d-les-verbes-daction)
  - [D.1 Le tableau des verbes](#d1-le-tableau-des-verbes)
  - [D.2 Verbes trop vagues à éviter](#d2-verbes-trop-vagues-à-éviter)
  - [D.3 Les trois verbes de base : Add, Update, Delete](#d3-les-trois-verbes-de-base--add-update-delete)
- [E. Scope, changements cassants et pieds de page](#e-scope-changements-cassants-et-pieds-de-page)
  - [E.1 Le scope](#e1-le-scope)
  - [E.2 Changements cassants](#e2-changements-cassants)
  - [E.3 Les pieds de page et les références](#e3-les-pieds-de-page-et-les-références)
- [F. Bonnes pratiques de commit](#f-bonnes-pratiques-de-commit)
  - [F.1 Un commit = une idée (commits atomiques)](#f1-un-commit--une-idée-commits-atomiques)
  - [F.2 Committer souvent, mais proprement](#f2-committer-souvent-mais-proprement)
  - [F.3 Que ne jamais committer](#f3-que-ne-jamais-committer)
  - [F.4 Vérifier avant de committer](#f4-vérifier-avant-de-committer)
  - [F.5 Corriger un commit](#f5-corriger-un-commit)
  - [F.6 Nettoyer avant la PR](#f6-nettoyer-avant-la-pr)
  - [F.7 Une branche par sujet](#f7-une-branche-par-sujet)
- [G. Outils et automatisation](#g-outils-et-automatisation)
  - [G.1 Un modèle de message avec commit.template](#g1-un-modèle-de-message-avec-committemplate)
  - [G.2 Écrire un message depuis la ligne de commande](#g2-écrire-un-message-depuis-la-ligne-de-commande)
  - [G.3 Faire respecter la convention avec commitlint](#g3-faire-respecter-la-convention-avec-commitlint)
  - [G.4 Vérifier aussi les titres de PR en CI](#g4-vérifier-aussi-les-titres-de-pr-en-ci)
  - [G.5 Générer un changelog et des versions](#g5-générer-un-changelog-et-des-versions)
  - [G.6 Voir ton historique](#g6-voir-ton-historique)
- [H. Erreurs fréquentes sur les commits](#h-erreurs-fréquentes-sur-les-commits)
  - [Avant / après](#avant--après)
- [I. Checklist avant de committer](#i-checklist-avant-de-committer)
- [J. Comprendre la pull request](#j-comprendre-la-pull-request)
  - [J.1 Qu'est-ce qu'une pull request ?](#j1-quest-ce-quune-pull-request-)
  - [J.2 À quoi ça sert](#j2-à-quoi-ça-sert)
  - [J.3 Les composants d'une PR](#j3-les-composants-dune-pr)
  - [J.4 Où se place la PR dans le cycle](#j4-où-se-place-la-pr-dans-le-cycle)
  - [J.5 PR sur le même dépôt ou depuis un fork](#j5-pr-sur-le-même-dépôt-ou-depuis-un-fork)
- [K. Le workflow pas à pas](#k-le-workflow-pas-à-pas)
  - [K.1 Préparer sa branche](#k1-préparer-sa-branche)
  - [K.2 Travailler et committer](#k2-travailler-et-committer)
  - [K.3 Rester à jour avec main](#k3-rester-à-jour-avec-main)
  - [K.4 Résoudre un conflit](#k4-résoudre-un-conflit)
  - [K.5 Pousser la branche](#k5-pousser-la-branche)
  - [K.6 Ouvrir la PR](#k6-ouvrir-la-pr)
  - [K.7 PR en brouillon (draft)](#k7-pr-en-brouillon-draft)
  - [K.8 Suivre et répondre](#k8-suivre-et-répondre)
  - [K.9 Aide-mémoire : commandes gh utiles](#k9-aide-mémoire--commandes-gh-utiles)
- [L. Un bon titre et une bonne description](#l-un-bon-titre-et-une-bonne-description)
  - [L.1 Le titre](#l1-le-titre)
  - [L.2 La description : ce qu'elle doit contenir](#l2-la-description--ce-quelle-doit-contenir)
  - [L.3 Modèle de PR prêt à copier](#l3-modèle-de-pr-prêt-à-copier)
  - [L.4 Lier une issue](#l4-lier-une-issue)
  - [L.5 La taille d'une PR](#l5-la-taille-dune-pr)
- [M. La revue de code](#m-la-revue-de-code)
  - [M.1 Pour l'auteur : faciliter la revue](#m1-pour-lauteur--faciliter-la-revue)
  - [M.2 Pour le relecteur : les trois types de retour](#m2-pour-le-relecteur--les-trois-types-de-retour)
  - [M.3 Que relire](#m3-que-relire)
  - [M.4 Bien formuler un commentaire](#m4-bien-formuler-un-commentaire)
  - [M.5 Pour l'auteur : répondre à la revue](#m5-pour-lauteur--répondre-à-la-revue)
- [N. Fusionner une pull request](#n-fusionner-une-pull-request)
  - [N.1 Quand fusionner](#n1-quand-fusionner)
  - [N.2 Les trois modes de fusion](#n2-les-trois-modes-de-fusion)
  - [N.3 Le titre de la PR devient le commit](#n3-le-titre-de-la-pr-devient-le-commit)
  - [N.4 Après la fusion](#n4-après-la-fusion)
- [O. Erreurs fréquentes sur les PR et checklists](#o-erreurs-fréquentes-sur-les-pr-et-checklists)
  - [O.1 Les erreurs courantes](#o1-les-erreurs-courantes)
  - [O.2 Checklist de l'auteur avant d'ouvrir la PR](#o2-checklist-de-lauteur-avant-douvrir-la-pr)
  - [O.3 Checklist du relecteur](#o3-checklist-du-relecteur)
  - [O.4 Checklist avant de fusionner](#o4-checklist-avant-de-fusionner)
- [P. Cas des étudiants et des projets d'équipe](#p-cas-des-étudiants-et-des-projets-déquipe)
- [Q. Sources et limites](#q-sources-et-limites)


---

## A. Pourquoi bien committer

Un **commit** est un instantané de ton projet accompagné d'un message. L'historique des commits est la **mémoire** du projet : quand quelque chose casse dans six mois, c'est là qu'on cherche *quand*, *pourquoi* et *par qui* un changement a été fait.

| Avec des commits soignés | Avec des commits bâclés (`fix`, `wip`, `update`) |
| --- | --- |
| On retrouve un bug avec `git log` et `git bisect` | On relit chaque diff à la main |
| La revue de PR est rapide : un commit = une idée | Le relecteur doit tout deviner |
| On peut annuler un changement précis (`git revert`) | Annuler un commit mélange plusieurs sujets |
| Un changelog peut être généré automatiquement | Le changelog s'écrit à la main, de mémoire |
| Les nouveaux arrivants comprennent l'évolution | L'historique est du bruit |

Le coût d'un bon message : **dix secondes**. Le bénéfice : chaque lecteur futur, toi compris.

> [!TIP]
> Écris tes messages pour **la personne qui lira l'historique dans six mois** et qui n'aura plus aucun contexte. C'est souvent toi.

---

## B. Anatomie d'un message de commit

### B.1 Structure

Ce guide s'appuie sur la spécification **Conventional Commits 1.0.0** : une convention simple qui rend les messages lisibles par les humains et par les outils.

```text
<type>[(scope)][!]: <description>

[corps optionnel]

[pied(s) de page optionnel(s)]
```

| Élément | Rôle | Obligatoire |
| --- | --- | --- |
| `type` | La **nature** du changement (`feat`, `fix`, `docs`…) | Oui |
| `(scope)` | La **zone** touchée (`parser`, `auth`, `readme`) | Non |
| `!` | Marque un **changement cassant** | Non |
| `description` | Résumé court, à l'impératif | Oui |
| corps | Le **pourquoi** et le contexte | Non |
| pieds de page | Références (`Closes #12`), `BREAKING CHANGE:` | Non |

Le titre, le corps et les pieds de page sont séparés par **une ligne vide**.

### B.2 Exemples complets

Message court (le plus fréquent) :

```text
feat: add CSV export for weekly statistics
```

Message avec scope :

```text
fix(parser): handle empty input without crashing
```

Message complet, avec corps et pied de page :

```text
fix(auth): refresh the token before it expires

The session token expired during long uploads, which logged the user out
in the middle of a transfer. Refresh it 60 seconds before expiry instead
of waiting for a 401 response.

Closes #42
```

### B.3 Les règles du titre

| Règle | Pourquoi | Exemple |
| --- | --- | --- |
| **50 à 72 caractères** maximum | Lisible dans `git log --oneline` et dans l'interface GitHub | `feat: add dark theme` |
| **Verbe à l'impératif** | Se lit comme « *si on applique ce commit, il… add / fix / remove* » | `add`, pas `added` ni `adds` |
| **Pas de point final** | C'est un titre | `fix: handle null user` |
| **Précis** | Dit *quoi*, pas « des trucs » | `fix: close file descriptor on error` |
| **Une seule idée** | Sinon, scinde en deux commits | pas de « add X and fix Y » |

Test de la phrase : complète « *If applied, this commit will…* ». `…add CSV export` fonctionne ; `…added CSV export` non.

### B.4 Le corps et les pieds de page

Le **corps** n'est pas obligatoire, mais devient utile dès que le *pourquoi* n'est pas évident.

- Explique le **pourquoi** et le **contexte** plutôt que le « comment » (le diff montre déjà le comment).
- Retourne à la ligne vers **72 caractères**.
- Mentionne les effets de bord, les alternatives écartées, les limites connues.

Les **pieds de page** portent les métadonnées : `Closes #12`, `Refs #30`, `Co-authored-by: Nom <email>`, `BREAKING CHANGE: …` (voir [E](#e-scope-changements-cassants-et-pieds-de-page)).

### B.5 Anglais ou français

| Contexte | Langue conseillée |
| --- | --- |
| Projet open source, équipe internationale | Anglais |
| Projet d'école ou d'équipe francophone, sans consigne | Au choix, **mais une seule langue dans tout le dépôt** |
| Outils automatiques (changelog, release) | Anglais, pour la cohérence avec les outils |

Les **types** (`feat`, `fix`…) et les mots-clés (`BREAKING CHANGE`, `Closes`) restent en anglais, même dans un message français :

```text
feat(export): ajoute l'export CSV des statistiques

Closes #12
```

En français, utilise l'**impératif** ou l'infinitif de façon uniforme (`ajoute`/`ajouter`) et garde ce choix partout.

### B.6 Majuscule ou minuscule ?

La spécification Conventional Commits ne rend pas la casse obligatoire. Deux styles coexistent :

| Style | Exemple | Remarque |
| --- | --- | --- |
| Minuscule | `feat: add dark theme` | Défaut de la configuration `@commitlint/config-conventional` |
| Majuscule initiale | `feat: Add dark theme` | Valide pour la spécification, mais **rejeté par commitlint avec la configuration par défaut** |

**Règle :** choisis un style, applique-le partout, et si tu utilises un linter, **configure-le pour ce style** (voir [G.3](#g3-faire-respecter-la-convention-avec-commitlint)). Les exemples de ce guide utilisent la minuscule ; le tableau de [D](#d-les-verbes-daction) montre aussi la variante avec majuscule.

---

## C. Les types de commit

Le **type** dit *ce que fait* le commit. Seuls `feat` et `fix` sont définis par la spécification ; les autres viennent de la convention Angular et de la configuration `@commitlint/config-conventional`, très répandues.

### C.1 Vue d'ensemble

| Type | Usage | Effet SemVer | Exemple |
| --- | --- | --- | --- |
| `feat` | Nouvelle **fonctionnalité** pour l'utilisateur | MINOR | `feat: add CSV export` |
| `fix` | Correction d'un **bug** | PATCH | `fix: handle empty input` |
| `docs` | **Documentation** seule | aucun | `docs: add installation steps to README` |
| `style` | Mise en forme **sans effet sur le code** (espaces, virgules, indentation) | aucun | `style: format with prettier` |
| `refactor` | Réécriture **sans changer le comportement** (ni nouvelle fonction, ni bug corrigé) | aucun | `refactor: extract parser into its own module` |
| `perf` | Amélioration de **performance** | aucun (souvent PATCH) | `perf: cache database queries` |
| `test` | Ajout ou correction de **tests** | aucun | `test: add edge cases for empty input` |
| `build` | Système de build, **dépendances** | aucun | `build: bump typescript to 5.6` |
| `ci` | Configuration d'**intégration continue** | aucun | `ci: run tests on pull requests` |
| `chore` | Tâches **diverses** sans impact sur le code source ni les tests | aucun | `chore: update .gitignore` |
| `revert` | **Annulation** d'un commit précédent | selon le cas | `revert: feat: add CSV export` |

> [!NOTE]
> Tout type peut être **cassant** (`feat!:`, `fix!:`…), ce qui équivaut à un incrément MAJOR. Voir [E.2](#e2-changements-cassants).

### C.2 Quel type choisir ? L'arbre de décision

```mermaid
flowchart TD
    A["Mon commit change…"] --> B{"Le comportement<br/>visible par l'utilisateur ?"}
    B -- "Oui, ajoute une capacité" --> FEAT["feat"]
    B -- "Oui, corrige un défaut" --> FIX["fix"]
    B -- "Non" --> C{"Que change-t-il ?"}
    C -- "Seulement des documents" --> DOCS["docs"]
    C -- "Seulement la mise en forme" --> STYLE["style"]
    C -- "La structure du code,<br/>même comportement" --> REF["refactor"]
    C -- "La vitesse ou la mémoire" --> PERF["perf"]
    C -- "Les tests" --> TEST["test"]
    C -- "Build, dépendances" --> BUILD["build"]
    C -- "Pipeline CI" --> CI["ci"]
    C -- "Autre maintenance" --> CHORE["chore"]
```

### C.3 Chaque type en détail

#### `feat` : une nouvelle fonctionnalité

À utiliser quand un utilisateur (ou un appelant de ton API) peut faire **quelque chose qu'il ne pouvait pas faire avant**.

```text
feat: add CSV export for weekly statistics
feat(cli): add --verbose option
feat(api): add pagination to the /users endpoint
```

Ne pas utiliser pour : une refonte interne (`refactor`), un correctif (`fix`), un simple fichier de doc (`docs`).

#### `fix` : une correction de bug

À utiliser quand le programme **faisait quelque chose d'incorrect** et que ce n'est plus le cas.

```text
fix: handle empty input without crashing
fix(auth): reject expired tokens
fix(ui): prevent button overflow on small screens
```

Bon réflexe : mentionne le **symptôme** ou la **cause** dans le corps, et lie l'issue (`Fixes #42`).

#### `docs` : la documentation

README, commentaires de documentation, guides, fichiers `docs/`, exemples de code dans la doc. **Aucun changement de comportement.**

```text
docs: add installation steps to README
docs(api): document the pagination parameters
docs: fix typo in CONTRIBUTING.md
```

#### `style` : la mise en forme

Espaces, indentation, points-virgules, ordre d'imports : tout ce qui ne change **pas la signification** du code. À ne pas confondre avec le style visuel (CSS), qui est généralement un `feat` ou un `fix` selon le cas.

```text
style: format with prettier
style: remove trailing whitespace
```

#### `refactor` : réorganiser sans changer le comportement

Renommer, extraire une fonction, simplifier, déplacer du code, **sans** ajouter de fonctionnalité ni corriger de bug.

```text
refactor: extract parser into its own module
refactor(core): replace nested loops with a map lookup
```

Test : *si je relance les tests existants, les résultats sont identiques.* Sinon, ce n'est pas un `refactor`.

#### `perf` : la performance

Un changement dont le **but** est d'aller plus vite ou d'utiliser moins de ressources.

```text
perf: cache database queries
perf(render): avoid re-rendering unchanged rows
```

#### `test` : les tests

Ajout, correction ou refonte de tests. **Pas** de changement du code de production.

```text
test: add edge cases for empty input
test(parser): cover malformed JSON
```

#### `build` : le build et les dépendances

Outils de compilation, gestionnaire de paquets, versions de dépendances, `Makefile`, `Dockerfile`, `package.json`.

```text
build: bump typescript to 5.6
build: add a make re rule
build(docker): use a smaller base image
```

#### `ci` : l'intégration continue

Fichiers de pipeline (`.github/workflows/`), configuration de l'automatisation.

```text
ci: run tests on pull requests
ci: cache npm dependencies
```

#### `chore` : le reste de la maintenance

Tâches qui ne touchent ni le comportement, ni les tests, ni la doc : `.gitignore`, fichiers de config d'éditeur, nettoyage. Évite d'en faire un fourre-tout : si un autre type convient, utilise-le.

```text
chore: update .gitignore
chore: remove unused scripts
```

#### `revert` : annuler un commit

Généré par `git revert`, que l'on complète avec la raison.

```text
revert: feat: add CSV export

This reverts commit 1a2b3c4. The export corrupts files larger than 2 GB.
```

### C.4 Cas ambigus

| Situation | Type | Raison |
| --- | --- | --- |
| Ajouter une règle de lint | `build` ou `chore` | Outillage, pas de comportement utilisateur |
| Corriger une faute dans un message d'erreur affiché | `fix` | Visible par l'utilisateur |
| Corriger une faute dans un commentaire de code | `docs` ou `style` | Aucun comportement |
| Mettre à jour une dépendance pour corriger une faille | `fix` (ou `build`) | `fix` si le comportement corrigé est visible, `build` sinon |
| Ajouter des tests ET un correctif | **Deux commits** : `fix` puis `test` | Une idée par commit |
| Renommer une variable pour la clarté | `refactor` | Même comportement |
| Changer la couleur d'un bouton | `feat` ou `fix` | Selon que c'est une nouveauté ou un défaut |
| Supprimer une fonctionnalité | `feat!` ou `refactor!` | Peut être cassant : voir [E.2](#e2-changements-cassants) |

---

## D. Les verbes d'action

Le **type** dit la *nature* du changement ; le **verbe** de la description dit l'*action* précise. Tous deux sont à l'impératif et se complètent : `feat: add …`, `fix: handle …`, `docs: update …`.

### D.1 Le tableau des verbes

| Verbe | Sens | Types fréquents | Exemple (minuscule) | Exemple (majuscule) |
| --- | --- | --- | --- | --- |
| **add** | Ajouter quelque chose de nouveau | `feat`, `test`, `docs`, `chore` | `feat: add dark theme` | `feat: Add dark theme` |
| **update** | Modifier ou mettre à jour l'existant | `docs`, `build`, `feat`, `fix` | `docs: update install steps` | `docs: Update install steps` |
| **remove** / **delete** | Supprimer | `refactor`, `chore`, `feat!`, `docs` | `chore: remove unused scripts` | `chore: Remove unused scripts` |
| **fix** | Corriger un défaut | `fix` | `fix: handle empty input` | `fix: Handle empty input` |
| **rename** | Changer un nom | `refactor` | `refactor: rename parse to parse_args` | `refactor: Rename parse to parse_args` |
| **move** | Déplacer un fichier ou du code | `refactor`, `chore` | `refactor: move helpers to utils/` | `refactor: Move helpers to utils/` |
| **extract** | Isoler dans une fonction ou un module | `refactor` | `refactor: extract parser module` | `refactor: Extract parser module` |
| **replace** | Remplacer une solution par une autre | `refactor`, `build` | `refactor: replace loop with map` | `refactor: Replace loop with map` |
| **implement** | Réaliser une fonction prévue | `feat` | `feat: implement login flow` | `feat: Implement login flow` |
| **improve** | Améliorer (à préciser !) | `perf`, `refactor` | `perf: improve startup time` | `perf: Improve startup time` |
| **bump** | Monter la version d'une dépendance | `build` | `build: bump eslint to 9.0` | `build: Bump eslint to 9.0` |
| **handle** | Gérer un cas particulier | `fix`, `feat` | `fix: handle missing config file` | `fix: Handle missing config file` |
| **prevent** / **avoid** | Empêcher un défaut | `fix` | `fix: prevent duplicate submissions` | `fix: Prevent duplicate submissions` |
| **format** | Mettre en forme | `style` | `style: format with prettier` | `style: Format with prettier` |
| **revert** | Annuler un commit précédent | `revert` | `revert: feat: add export` | |

### D.2 Verbes trop vagues à éviter

| Évite | Pourquoi | Préfère |
| --- | --- | --- |
| `update stuff`, `update code` | On ne sait pas quoi | `fix: handle empty input in parser` |
| `improve` seul | Améliorer quoi, comment ? | `perf: reduce startup time by lazy-loading modules` |
| `change`, `modify` | Presque vides de sens | Le verbe précis : `rename`, `replace`, `move` |
| `fix bug` | Quel bug ? | `fix: close file descriptor on error` |
| `misc`, `wip`, `tmp` | Aucune information | Fais un vrai commit ou utilise `git stash` |
| `done`, `finished` | Aucune information | Décris le résultat |

### D.3 Les trois verbes de base : Add, Update, Delete

Ce sont les trois verbes les plus courants. Ils s'accompagnent presque toujours d'un **type** différent selon ce qui change :

| Ce que tu fais | Quel commit |
| --- | --- |
| **Add** une fonctionnalité | `feat: add …` |
| **Add** un test | `test: add …` |
| **Add** de la doc | `docs: add …` |
| **Add** une dépendance | `build: add …` |
| **Update** de la doc | `docs: update …` |
| **Update** une dépendance | `build: bump … to X.Y.Z` |
| **Update** un comportement existant | `feat: …` ou `fix: …` (précise ce qui change) |
| **Delete** du code mort | `refactor: remove …` ou `chore: remove …` |
| **Delete** une fonctionnalité utilisée | `feat!: remove …` + `BREAKING CHANGE:` |
| **Delete** un fichier inutile | `chore: remove …` |

Exemples côte à côte :

```text
feat: add user avatar upload
docs: update API examples for v2
chore: delete unused assets
refactor: remove duplicated validation logic
feat!: remove the deprecated /v1 endpoints
```


---

## E. Scope, changements cassants et pieds de page

### E.1 Le scope

Le **scope** précise la **zone** du projet touchée. Il se place entre parenthèses après le type : `type(scope): description`.

```text
feat(parser): add support for nested arrays
fix(auth): reject expired tokens
docs(readme): add badges
ci(deploy): publish on tag
```

**Comment choisir tes scopes :**

- Un **nom court de module, dossier ou fonctionnalité** : `auth`, `api`, `cli`, `ui`, `db`, `parser`, `readme`.
- Une **liste fermée** que l'équipe connaît (écris-la dans `CONTRIBUTING.md`).
- **Cohérent** : `ui` partout, pas `ui` ici et `frontend` ailleurs.
- **Facultatif** : sans scope pertinent, ne force pas.

| Bon scope | Mauvais scope |
| --- | --- |
| `auth`, `parser`, `cli` | `stuff`, `misc`, `file1` |
| `readme`, `docs` | `fix` (c'est un type, pas un scope) |
| `deps` | `bugs` |

### E.2 Changements cassants

Un changement est **cassant** (*breaking change*) quand il oblige les utilisateurs à adapter leur code ou leur usage : une fonction supprimée, un format de fichier modifié, une option renommée. Il correspond à un incrément **MAJOR** en versionnement sémantique.

Deux façons de l'indiquer (combinables) :

**1. Le point d'exclamation `!`**, juste avant les deux-points :

```text
feat!: remove the deprecated /v1 endpoints
refactor(api)!: rename getUser to fetchUser
```

**2. Le pied de page `BREAKING CHANGE:`** (en majuscules), avec une explication de la migration :

```text
feat(config)!: switch the config format from INI to YAML

BREAKING CHANGE: config.ini is no longer read. Convert your file to
config.yaml; see docs/migration.md for a conversion script.
```

> [!IMPORTANT]
> Écris **ce que l'utilisateur doit faire** pour migrer, pas seulement ce qui a changé. `BREAKING CHANGE` doit être écrit en majuscules.

### E.3 Les pieds de page et les références

Les pieds de page ont le format `Mot-clé: valeur` ou `Mot-clé #numéro`.

| Pied de page | Effet / usage |
| --- | --- |
| `Closes #12`, `Fixes #12`, `Resolves #12` | Ferme automatiquement l'issue 12 quand la PR qui contient le commit est fusionnée dans la branche par défaut |
| `Refs #12` | Fait référence à l'issue 12 sans la fermer |
| `Co-authored-by: Prénom Nom <email>` | Crédite un co-auteur sur le commit |
| `Reviewed-by: Prénom Nom <email>` | Indique qui a relu |
| `BREAKING CHANGE: …` | Décrit un changement cassant |

Les mots de fermeture reconnus par GitHub sont : `close`, `closes`, `closed`, `fix`, `fixes`, `fixed`, `resolve`, `resolves`, `resolved`. Pour une issue d'un autre dépôt, écris le nom complet : `Fixes OWNER/REPO#100`.

> [!NOTE]
> La fermeture automatique ne fonctionne que si la PR cible la **branche par défaut** du dépôt (souvent `main`). Sur une autre branche, les mots-clés sont ignorés.

---

## F. Bonnes pratiques de commit

### F.1 Un commit = une idée (commits atomiques)

Un commit **atomique** contient **un seul changement logique** : on peut le comprendre, le relire et l'annuler seul.

| Commit atomique | Commit fourre-tout |
| --- | --- |
| `fix: handle empty input` | `fix stuff and add feature and rename files` |
| `test: add cases for empty input` | |
| `docs: document the empty-input behavior` | |

**Test :** peux-tu décrire le commit **sans** utiliser « et » ? Si non, scinde-le.

**Scinder un commit en préparation :** `git add -p` te laisse choisir les morceaux (*hunks*) à inclure.

```bash
git add -p            # choisis morceau par morceau (y = oui, n = non, s = scinder)
git commit -m "fix: handle empty input"
git add -p
git commit -m "docs: document the empty-input behavior"
```

### F.2 Committer souvent, mais proprement

- **Commit fréquent** : plusieurs petits commits valent mieux qu'un énorme en fin de journée.
- **Chaque commit devrait compiler** et passer les tests, pour que `git bisect` fonctionne.
- Avant de pousser, **relis ton historique** : `git log --oneline` et `git diff --staged`.

### F.3 Que ne jamais committer

| À exclure | Pourquoi | Solution |
| --- | --- | --- |
| Secrets (clés API, mots de passe, `.env`) | Restent dans l'historique pour toujours | `.gitignore`, `.env.example` |
| Binaires et fichiers générés (`*.o`, `a.out`, `dist/`, `node_modules/`) | Alourdit le dépôt, génère des conflits | `.gitignore` |
| Fichiers d'éditeur ou de système (`.vscode/`, `.DS_Store`) | Propres à ta machine | `.gitignore` global |
| Gros fichiers (vidéos, jeux de données volumineux) | Alourdissent l'historique | Stockage externe, Git LFS |

> [!CAUTION]
> Un secret commité reste dans l'historique même après suppression dans un commit ultérieur. **Révoque-le et régénère-le immédiatement**, puis nettoie l'historique si nécessaire.

### F.4 Vérifier avant de committer

```bash
git status            # quels fichiers sont modifiés / indexés ?
git diff              # changements non indexés
git diff --staged     # changements qui seront dans le commit
git commit -v         # ouvre l'éditeur avec le diff affiché
```

Prends l'habitude de lire `git diff --staged` : tu y verras les `console.log` oubliés, les fichiers parasites, les secrets.

### F.5 Corriger un commit

| Situation | Commande | Attention |
| --- | --- | --- |
| Corriger le **dernier message** | `git commit --amend` | Réécrit le commit : à éviter après un `push` partagé |
| Ajouter un oubli au **dernier commit** | `git add FICHIER` puis `git commit --amend --no-edit` | Idem |
| Désindexer un fichier | `git restore --staged FICHIER` | Ne perd pas le contenu |
| Annuler le dernier commit en gardant les modifs | `git reset --soft HEAD~1` | Local uniquement |
| Annuler un commit **déjà poussé** | `git revert HASH` | Crée un nouveau commit d'annulation : sûr |
| Préparer une correction d'un ancien commit | `git commit --fixup HASH` puis `git rebase -i --autosquash` | Réécrit l'historique de ta branche |

> [!WARNING]
> **Ne réécris jamais l'historique d'une branche partagée** (`main`, ou une branche sur laquelle d'autres travaillent) avec `--amend`, `reset` ou `rebase` suivis d'un `push --force`. Sur ta **propre** branche de PR, c'est acceptable, avec `git push --force-with-lease` plutôt que `--force`.

### F.6 Nettoyer avant la PR

Avant d'ouvrir ou de finaliser une PR, tu peux **réorganiser** tes commits locaux : regrouper les « fix typo », corriger les messages.

```bash
git rebase -i HEAD~4     # réécrit les 4 derniers commits (pick, reword, squash, fixup, drop)
```

Dans l'éditeur, remplace `pick` par `reword` (changer le message), `squash` ou `fixup` (fusionner avec le précédent), `drop` (supprimer).

### F.7 Une branche par sujet

Travaille sur une **branche dédiée** par sujet, jamais directement sur `main`. Nomme-la d'après le type du commit principal, ce qui garde tout aligné :

| Préfixe | Usage | Exemple |
| --- | --- | --- |
| `feat/` ou `feature/` | Nouvelle fonctionnalité | `feat/csv-export` |
| `fix/` | Correction | `fix/empty-input-crash` |
| `docs/` | Documentation | `docs/readme-install` |
| `refactor/` | Refonte | `refactor/parser-module` |
| `chore/` | Maintenance | `chore/update-deps` |

---

## G. Outils et automatisation

### G.1 Un modèle de message avec `commit.template`

Un fichier modèle s'affiche à chaque `git commit` (sans `-m`) pour te rappeler la convention.

Crée `~/.gitmessage` :

```text
# <type>(<scope>): <description>   (50 caractères max, impératif, sans point)
#
# Corps : pourquoi ce changement ? (72 caractères par ligne)
#
# Pieds de page : Closes #NUM / BREAKING CHANGE: ...
#
# Types : feat fix docs style refactor perf test build ci chore revert
```

Puis active-le :

```bash
git config --global commit.template ~/.gitmessage
```

### G.2 Écrire un message depuis la ligne de commande

```bash
# Titre seul
git commit -m "feat: add CSV export"

# Titre + corps (deux -m = deux paragraphes)
git commit -m "fix(auth): refresh the token before it expires" -m "The session expired during long uploads. Refresh 60 s before expiry."

# Ouvrir l'éditeur
git commit
```

### G.3 Faire respecter la convention avec commitlint

**commitlint** vérifie chaque message selon des règles. Installation (Node.js requis) :

```bash
npm install --save-dev @commitlint/cli @commitlint/config-conventional
```

Fichier `commitlint.config.js` (avec la configuration standard) :

```javascript
export default { extends: ["@commitlint/config-conventional"] };
```

Test d'un message :

```bash
echo "feat: add CSV export" | npx commitlint
```

Pour **autoriser la majuscule initiale** (`feat: Add …`), adapte la règle `subject-case` :

```javascript
export default {
  extends: ["@commitlint/config-conventional"],
  rules: {
    "subject-case": [0], // désactive la vérification de casse
  },
};
```

Pour exécuter la vérification **automatiquement à chaque commit**, branche-la sur un hook `commit-msg` avec un gestionnaire de hooks (par exemple Husky ou pre-commit). La syntaxe d'installation évolue : suis la documentation à jour de l'outil choisi.

> [!NOTE]
> Les noms de paquets et les options ci-dessus sont ceux de la documentation de commitlint au moment de la rédaction. Vérifie la documentation de l'outil pour la version que tu installes.

### G.4 Vérifier aussi les titres de PR en CI

Beaucoup de projets utilisent un **squash merge** : le **titre de la PR** devient le message du commit sur `main`. Il est donc utile de contrôler le titre avec une action GitHub (par exemple `amannn/action-semantic-pull-request`) ou avec commitlint dans un workflow. Voir [N.3](#n3-le-titre-de-la-pr-devient-le-commit).

### G.5 Générer un changelog et des versions

Les commits conventionnels permettent d'**automatiser** :

| Outil | Rôle |
| --- | --- |
| `semantic-release` | Calcule la version suivante (`feat` → MINOR, `fix` → PATCH, `!` → MAJOR), publie et génère le changelog |
| `release-please` | Ouvre une PR de release avec changelog et version |
| `conventional-changelog` | Génère un `CHANGELOG.md` à partir de l'historique |

C'est un des gains concrets d'un historique propre : le changelog s'écrit tout seul.

### G.6 Voir ton historique

```bash
git log --oneline                    # une ligne par commit
git log --oneline --graph --all      # avec les branches
git log --grep="^feat"               # uniquement les commits feat
git log -S"nom_de_fonction"          # commits qui ont ajouté/supprimé ce texte
```

---

## H. Erreurs fréquentes sur les commits

| Mauvais message | Pourquoi c'est un problème | Correction |
| --- | --- | --- |
| `fix` | Aucune information | `fix: handle empty input in parser` |
| `update` | Mais quoi ? | `docs: update install steps for Windows` |
| `wip` | Travail inachevé, inexploitable dans l'historique | Termine le commit, ou utilise `git stash` |
| `final`, `final2`, `final_v3` | Aucune information, historique en bazar | Message décrivant le résultat |
| `Fixed bug` | Passé, vague, pas de type | `fix: close file descriptor on error` |
| `feat: Added the new thing and fixed stuff` | Deux idées, passé, vague | Deux commits : `feat: add export` et `fix: handle null user` |
| `feat: add export.` | Point final | `feat: add export` |
| `FIX: HANDLE EMPTY INPUT` | Tout en capitales | `fix: handle empty input` |
| `fix: bug` | Quel bug ? | `fix: prevent crash on empty config` |
| `chore: everything` | Fourre-tout | Scinde en commits atomiques |
| `docs: change code` | Le type ne correspond pas au contenu | Utilise le bon type (`fix`, `refactor`…) |
| `Merge branch 'main' into feature` répété | Bruit | `git rebase main` sur ta branche, si possible |
| Description tantôt en français, tantôt en anglais | Historique incohérent | Une seule langue pour les descriptions |

### Avant / après

```text
Avant :  git commit -m "modifs"
Après :  git commit -m "fix(cli): print usage when no argument is given"

Avant :  git commit -m "ajout de trucs + correction + renommage"
Après :  3 commits :
         feat: add --verbose option
         fix: handle missing config file
         refactor: rename parse to parse_args
```

---

## I. Checklist avant de committer

**Contenu**

- [ ] Le commit contient **une seule idée** (test du « et »).
- [ ] J'ai relu `git diff --staged` : pas de debug oublié, pas de fichier parasite.
- [ ] Le code compile et les tests passent.
- [ ] Aucun secret, clé ou donnée personnelle.
- [ ] Pas de binaire ni de fichier généré (vérifié avec `.gitignore`).

**Message**

- [ ] Le **type** correspond à la nature du changement (`feat`, `fix`, `docs`…).
- [ ] Le titre est à l'**impératif**, sans point final, à moins de 72 caractères.
- [ ] La description est **précise** (quoi), le corps explique le **pourquoi** si nécessaire.
- [ ] Le scope, s'il existe, est cohérent avec ceux du projet.
- [ ] Un changement cassant est marqué (`!` ou `BREAKING CHANGE:`).
- [ ] Les issues liées sont référencées (`Closes #12`, `Refs #12`).
- [ ] Une seule langue et un seul style de casse dans le dépôt.


---

> **Partie 2 — How to PR.** Les sections J à Q expliquent la pull request, du premier push à la fusion.

## J. Comprendre la pull request

### J.1 Qu'est-ce qu'une pull request ?

Une **pull request** (PR) est une **proposition de fusion** de tes modifications dans un projet. Tu as travaillé sur une branche ; tu demandes : « *voici mes changements, peut-on les intégrer à `main` ?* ». La PR est l'endroit où l'on **discute**, **relit** et **valide** avant que le code n'entre dans la branche principale.

> Image mentale : tu rends un devoir à un relecteur **avant** qu'il soit publié. Il peut le commenter, demander des retouches, puis l'approuver.

Le mot « pull » vient de Git : le mainteneur « tire » (*pull*) tes changements dans sa branche. Sur GitLab, la même chose s'appelle *merge request* (MR).

### J.2 À quoi ça sert

| Bénéfice | Explication |
| --- | --- |
| **Relecture** | Un second regard repère bugs, oublis et problèmes de style avant la fusion |
| **Discussion** | On débat d'une approche, avec le contexte et le diff sous les yeux |
| **Contrôles automatiques** | Tests, lint et build s'exécutent sur la PR (intégration continue) |
| **Traçabilité** | Chaque changement est expliqué, lié à une issue, daté |
| **Protection de `main`** | Rien n'y entre sans validation |
| **Apprentissage** | Les retours des autres te font progresser |

### J.3 Les composants d'une PR

| Élément | Rôle |
| --- | --- |
| **Branche source** (`head`) | Ta branche avec les changements (`feat/csv-export`) |
| **Branche cible** (`base`) | Où tu veux fusionner (`main`) |
| **Titre** | Résumé du changement |
| **Description** | Contexte, ce qui change, comment tester |
| **Commits** | Les commits de ta branche |
| **Fichiers modifiés** (*Files changed*) | Le diff à relire |
| **Conversation** | Commentaires et revues |
| **Checks** | Résultats des tests et vérifications automatiques |
| **Relecteurs** (*reviewers*) | Les personnes sollicitées pour la revue |

### J.4 Où se place la PR dans le cycle

```mermaid
flowchart LR
    A["Créer une branche"] --> B["Committer"]
    B --> C["Pousser (push)"]
    C --> D["Ouvrir la PR"]
    D --> E["Checks + revue"]
    E -->|"Retours"| B
    E -->|"Approuvée"| F["Fusionner"]
    F --> G["Supprimer la branche"]
```

### J.5 PR sur le même dépôt ou depuis un fork

| Cas | Qui | Principe |
| --- | --- | --- |
| **Branche du même dépôt** | Équipe qui a les droits d'écriture | Tu pousses ta branche sur le dépôt, puis tu ouvres la PR |
| **Fork** | Contributeur externe (open source) | Tu copies le dépôt (*fork*), pousses sur ta copie, puis ouvres une PR vers le dépôt d'origine |

---

## K. Le workflow pas à pas

### K.1 Préparer sa branche

```bash
git switch main                      # va sur la branche principale
git pull                             # récupère les derniers changements
git switch -c feat/csv-export        # crée ta branche et s'y place
```

### K.2 Travailler et committer

Fais des **commits atomiques** avec des messages conventionnels (voir les parties A à I).

```bash
git add src/export.py
git commit -m "feat(export): add CSV export for weekly statistics"

git add tests/test_export.py
git commit -m "test(export): cover empty weeks"
```

### K.3 Rester à jour avec `main`

Pendant que tu travailles, `main` avance. Mets ta branche à jour **avant d'ouvrir la PR** (et ensuite si besoin) pour éviter les conflits tardifs :

```bash
git fetch origin
git rebase origin/main               # rejoue tes commits sur la dernière version de main
# ou, si tu préfères ne pas réécrire l'historique :
git merge origin/main
```

| Méthode | Avantage | Inconvénient |
| --- | --- | --- |
| `rebase` | Historique linéaire et propre | Réécrit tes commits (push `--force-with-lease` ensuite) |
| `merge` | N'altère pas les commits existants | Ajoute un commit de fusion |

Suis la règle de ton équipe ; en cas de doute, demande.

### K.4 Résoudre un conflit

Un **conflit** apparaît quand deux branches modifient les mêmes lignes. Git s'arrête et marque les zones :

```text
<<<<<<< HEAD
const timeout = 5000;
=======
const timeout = 10000;
>>>>>>> feat/csv-export
```

Procédure :

1. Ouvre chaque fichier en conflit et **choisis** (ou combine) la bonne version ; supprime les marqueurs `<<<<<<<`, `=======`, `>>>>>>>`.
2. Indexe le fichier : `git add FICHIER`.
3. Continue : `git rebase --continue` (ou `git commit` pour un merge).
4. **Relance les tests** : un conflit mal résolu compile parfois mais casse le comportement.

### K.5 Pousser la branche

```bash
git push -u origin feat/csv-export
```

Après un rebase qui a réécrit l'historique de **ta** branche :

```bash
git push --force-with-lease
```

### K.6 Ouvrir la PR

**Via l'interface GitHub :** après le push, un bandeau « *Compare & pull request* » apparaît. Sinon : onglet **Pull requests** → **New pull request**, puis choisis la base et ta branche.

**Via la ligne de commande avec GitHub CLI (`gh`) :**

```bash
gh pr create --title "feat(export): add CSV export for weekly statistics" \
             --body "Closes #12" \
             --base main
```

Renseigne : **titre**, **description** (voir [L](#l-un-bon-titre-et-une-bonne-description)), **relecteurs**, **étiquettes**, éventuellement **issue liée**.

### K.7 PR en brouillon (*draft*)

Une PR **brouillon** montre un travail en cours : elle ne peut pas être fusionnée et ne sollicite pas automatiquement les relecteurs. Utilise-la pour :

- Demander un **avis précoce** sur une approche.
- Laisser tourner la CI avant de demander une revue.
- Éviter qu'on relise une PR inachevée.

Passe-la en « **Ready for review** » quand elle est prête.

```bash
gh pr create --draft --title "feat: add CSV export" --body "WIP : approche à valider"
```

### K.8 Suivre et répondre

Une fois la PR ouverte :

1. **Surveille les checks** (onglet *Checks*) : corrige les échecs.
2. **Réponds aux commentaires** (voir [M](#m-la-revue-de-code)).
3. **Pousse tes corrections** sur la même branche : la PR se met à jour toute seule.
4. Quand tout est approuvé et vert : **fusionne** (voir [N](#n-fusionner-une-pull-request)).

### K.9 Aide-mémoire : commandes `gh` utiles

| Commande | Effet |
| --- | --- |
| `gh pr create` | Crée une PR |
| `gh pr list` | Liste les PR ouvertes |
| `gh pr status` | État de tes PR |
| `gh pr view 42` | Affiche la PR 42 |
| `gh pr checkout 42` | Récupère la branche de la PR 42 en local |
| `gh pr checks 42` | Résultat des vérifications |
| `gh pr ready 42` | Passe un brouillon en « prêt » |
| `gh pr merge 42` | Fusionne la PR (avec options de mode) |

---

## L. Un bon titre et une bonne description

### L.1 Le titre

Le titre est lu dans les listes, les notifications et l'historique. Il suit la **même convention que les commits** :

```text
feat(export): add CSV export for weekly statistics
fix(auth): refresh the token before it expires
docs: add installation steps to README
```

| À faire | À éviter |
| --- | --- |
| Type + description précise | `Update`, `Fix`, `Changes` |
| Impératif, moins de 72 caractères | Titre qui raconte la journée |
| Décrit le **résultat** | Décrit le **processus** (« j'ai essayé… ») |

### L.2 La description : ce qu'elle doit contenir

| Section | Contenu |
| --- | --- |
| **Contexte / pourquoi** | Le problème ou le besoin, avec un lien vers l'issue |
| **Ce qui change** | Les changements principaux, en quelques puces |
| **Comment tester** | Étapes pour vérifier, commandes, jeu de données |
| **Captures / démo** | Avant / après pour tout changement visuel |
| **Risques / points d'attention** | Ce qui mérite une attention particulière du relecteur |
| **Checklist** | Tests, docs, changelog |

### L.3 Modèle de PR prêt à copier

Crée le fichier `.github/PULL_REQUEST_TEMPLATE.md` : GitHub pré-remplira chaque nouvelle PR avec ce contenu. Copie ce qu'il y a **à l'intérieur** du bloc.

`````markdown
## Contexte

Pourquoi ce changement ? Quel problème résout-il ?

Closes #NUMERO_DE_L_ISSUE

## Ce qui change

- Changement 1
- Changement 2

## Comment tester

1. `git checkout BRANCHE`
2. `make test`
3. Étapes manuelles : …

## Captures ou démo

<!-- Avant / après pour les changements visuels, sinon supprimer cette section -->

## Points d'attention pour la relecture

<!-- Parties délicates, choix discutables, alternatives écartées -->

## Checklist

- [ ] Le titre suit la convention (`type(scope): description`)
- [ ] Les tests ajoutés ou mis à jour passent
- [ ] La documentation est à jour
- [ ] Aucun secret ni fichier généré commité
- [ ] J'ai relu mon propre diff
`````

### L.4 Lier une issue

Écris dans la description un mot de fermeture suivi du numéro : `Closes #12`, `Fixes #12`, `Resolves #12`. À la fusion, l'issue est fermée automatiquement. Pour une issue d'un autre dépôt : `Fixes OWNER/REPO#100`. Pour simplement faire référence, écris `Refs #12` ou `#12`.

> [!NOTE]
> La fermeture automatique ne fonctionne que si la PR cible la **branche par défaut** du dépôt.

### L.5 La taille d'une PR

**Conseil :** une PR **petite et focalisée** est relue plus vite et plus sérieusement. Une PR de 2 000 lignes reçoit des « LGTM » distraits.

| Taille | Effet |
| --- | --- |
| Moins de ~200 lignes modifiées | Relue rapidement, en une session |
| 200 à ~500 lignes | Acceptable si le sujet est unique |
| Plus de ~500 lignes | Difficile à relire : découpe |

Ces seuils sont des **repères d'usage**, pas des règles de GitHub. Pour découper :

- Une PR par **sujet** : une pour le refactor, une pour la fonctionnalité.
- **Sépare les changements mécaniques** (renommages, formatage) des changements logiques.
- Utilise des **PR empilées** (la seconde cible la branche de la première) quand les changements dépendent l'un de l'autre.

---

## M. La revue de code

### M.1 Pour l'auteur : faciliter la revue

- **Relis ton propre diff** (onglet *Files changed*) avant de demander une revue : tu trouveras la moitié des problèmes.
- Laisse **des commentaires d'auteur** sur les passages délicats.
- Assure-toi que la **CI est verte**.
- **Choisis des relecteurs** pertinents (ceux qui connaissent la zone).
- Reste **disponible** : une PR qui attend longtemps se périme.

### M.2 Pour le relecteur : les trois types de retour

Dans l'onglet *Files changed*, le bouton **Review changes** propose :

| Type | Quand l'utiliser |
| --- | --- |
| **Comment** | Remarques générales, sans décision |
| **Approve** | Le changement est prêt à être fusionné |
| **Request changes** | Des modifications sont nécessaires avant fusion |

### M.3 Que relire

| Axe | Questions |
| --- | --- |
| **Correction** | Le code fait-il ce qu'il prétend ? Les cas limites sont-ils couverts ? |
| **Clarté** | Le code est-il compréhensible ? Les noms sont-ils justes ? |
| **Tests** | Les tests couvrent-ils le changement ? |
| **Sécurité** | Entrées validées ? Secrets ? Droits ? |
| **Conception** | Le changement est-il au bon endroit ? Y a-t-il plus simple ? |
| **Cohérence** | Respecte-t-il les conventions du projet ? |
| **Documentation** | README, commentaires, changelog à jour ? |

### M.4 Bien formuler un commentaire

Un retour de revue est un échange entre personnes : vise le **code**, pas la personne, et explique le **pourquoi**.

| Moins bien | Mieux |
| --- | --- |
| « Ça, c'est nul. » | « Cette boucle est en O(n²) ; on pourrait utiliser un dictionnaire pour passer en O(n). » |
| « Pourquoi tu as fait ça ? » | « Peux-tu m'expliquer le choix de X plutôt que Y ? Je me demande si Y serait plus simple. » |
| « Change ça. » | « Suggestion : renommer `d` en `delay_ms` pour plus de clarté. » |

Une pratique courante consiste à **préfixer** le commentaire pour en indiquer la gravité :

| Préfixe | Sens |
| --- | --- |
| `nit:` | Détail mineur, facultatif |
| `question:` | Je cherche à comprendre |
| `suggestion:` | Idée d'amélioration |
| `blocking:` | À corriger avant fusion |
| `praise:` | Bien joué (oui, c'est important) |

**Suggestions de modification :** GitHub permet de proposer un changement que l'auteur applique en un clic, avec un bloc `suggestion` dans le commentaire :

`````markdown
```suggestion
const timeoutMs = 5000;
```
`````

### M.5 Pour l'auteur : répondre à la revue

1. **Lis tous les commentaires** avant de répondre.
2. **Corrige** ce qui est juste ; **explique** poliment ce que tu ne changes pas, avec une raison.
3. **Pose une question** si un retour n'est pas clair.
4. **Pousse les corrections** (de nouveaux commits, ou un `fixup`).
5. **Marque les conversations comme résolues** une fois traitées, ou laisse le relecteur le faire selon l'usage de l'équipe.
6. **Redemande une revue** (icône de rafraîchissement à côté du relecteur) quand tu as terminé.

> [!TIP]
> Un commentaire de revue n'est pas un jugement sur toi. Remercie, corrige, avance : c'est comme ça que les équipes progressent.

---

## N. Fusionner une pull request

### N.1 Quand fusionner

- [ ] Les **vérifications automatiques** sont vertes.
- [ ] Les **approbations** requises sont obtenues.
- [ ] Il n'y a **pas de conflit** avec la branche cible.
- [ ] Les **conversations** sont résolues.
- [ ] La description et le titre sont à jour.

Beaucoup de dépôts activent des **règles de protection de branche** : approbations obligatoires, checks requis, interdiction de pousser directement sur `main`. Elles empêchent la fusion tant que les conditions ne sont pas remplies.

### N.2 Les trois modes de fusion

| Mode | Ce qui se passe | Effet sur l'historique | Quand l'utiliser |
| --- | --- | --- | --- |
| **Merge commit** | Tous les commits de la branche sont ajoutés, avec un commit de fusion | Historique complet, avec un point de fusion explicite | Tu veux conserver chaque commit et la trace de la branche |
| **Squash and merge** | Tous les commits sont **combinés en un seul** | `main` reste concis : 1 PR = 1 commit | Beaucoup de petits commits de travail (« fix typo ») à regrouper |
| **Rebase and merge** | Chaque commit est rejoué sur la branche cible, sans commit de fusion | Historique **linéaire**, commits individuels conservés | Tes commits sont déjà propres et atomiques |

**Limites à connaître :**

- Le dépôt doit **autoriser** chaque mode : le mainteneur règle ceux qui sont disponibles.
- **Squash :** si tu continues à travailler sur une branche déjà squashée, les PR suivantes peuvent reprendre des commits déjà intégrés et provoquer des conflits répétés. Repars d'une branche à jour après un squash.
- **Rebase :** GitHub crée de nouveaux identifiants de commit ; son comportement diffère légèrement de `git rebase` en local.

**Lequel choisir ?** Suis la règle du projet. À défaut :

| Situation | Choix courant |
| --- | --- |
| Petits commits de travail désordonnés | **Squash** |
| Commits propres, convention respectée | **Rebase** ou **Merge** |
| Besoin de garder l'historique de branche | **Merge** |

### N.3 Le titre de la PR devient le commit

Avec **squash and merge**, GitHub propose comme message de commit le **titre de la PR** (et sa description comme corps). C'est pourquoi le titre doit suivre la convention (`feat(export): add CSV export`) : c'est lui qui entrera dans l'historique de `main` et alimentera ton changelog. Vérifie le message proposé **avant** de confirmer.

### N.4 Après la fusion

```bash
git switch main
git pull
git branch -d feat/csv-export                 # supprime la branche locale
git push origin --delete feat/csv-export      # supprime la branche distante (ou bouton « Delete branch »)
```

- Vérifie que l'**issue liée** s'est bien fermée.
- Le **déploiement** ou la **release** se déclenche selon la configuration du projet.
- Si la fusion a introduit un problème : `git revert` (voir [F.5](#f5-corriger-un-commit)) ou le bouton **Revert** sur la PR.

---

## O. Erreurs fréquentes sur les PR et checklists

### O.1 Les erreurs courantes

| Erreur | Pourquoi c'est un problème | Correction |
| --- | --- | --- |
| PR énorme (milliers de lignes) | Relue superficiellement, risque de bugs non vus | Découper en PR focalisées |
| Plusieurs sujets dans une PR | Impossible à relire ou à annuler seul | Une PR par sujet |
| Titre vague (`Update`, `Fix`) | Illisible dans l'historique et le changelog | `type(scope): description` |
| Description vide | Le relecteur doit tout deviner | Contexte, changements, comment tester |
| Ouvrir une PR sans relire son propre diff | Fichiers parasites, `console.log`, secrets | Relire *Files changed* avant tout |
| CI rouge ignorée | Fusion de code cassé | Corriger avant de demander la revue |
| Travailler directement sur `main` | Pas de revue possible | Toujours une branche dédiée |
| Branche très ancienne, non mise à jour | Conflits massifs | `rebase` ou `merge` de `main` régulièrement |
| Réécrire l'historique d'une branche partagée | Casse le travail des autres | Réécrire seulement sa propre branche |
| `push --force` aveugle | Peut écraser le travail d'un autre | `--force-with-lease` |
| Répondre à la revue sur la défensive | Bloque la collaboration | Lire, comprendre, répondre factuellement |
| Fusionner sans approbation quand elle est requise | Contourne le processus | Attendre ou demander la revue |
| Commit de secrets dans la PR | Exposition même après suppression | Révoquer, nettoyer l'historique |
| Mots-clés `Closes #N` sur une PR vers une autre branche que la branche par défaut | Ils sont ignorés, l'issue reste ouverte | Cibler la branche par défaut, ou fermer à la main |

### O.2 Checklist de l'auteur avant d'ouvrir la PR

- [ ] La branche est **à jour** avec la branche cible, sans conflit.
- [ ] Les commits sont **atomiques**, avec des messages conventionnels.
- [ ] J'ai **relu mon diff** : rien d'inutile, aucun secret.
- [ ] Les **tests** passent en local, et j'en ai ajouté si nécessaire.
- [ ] La **documentation** est à jour (README, changelog, commentaires).
- [ ] Le **titre** suit la convention.
- [ ] La **description** explique le contexte, les changements et comment tester.
- [ ] L'**issue** est liée (`Closes #N`).
- [ ] Des **relecteurs** sont assignés.
- [ ] La PR est **focalisée** (un sujet) et de taille raisonnable.

### O.3 Checklist du relecteur

- [ ] J'ai **compris** l'objectif de la PR (description, issue liée).
- [ ] J'ai relu **tout** le diff, y compris les tests.
- [ ] J'ai vérifié la **correction**, les **cas limites** et la **sécurité**.
- [ ] J'ai **exécuté** le code quand c'était pertinent.
- [ ] Mes commentaires sont **précis**, **bienveillants** et **justifiés**.
- [ ] J'ai distingué le **bloquant** du **facultatif**.
- [ ] J'ai rendu un **verdict clair** (approve / request changes) dans un délai raisonnable.

### O.4 Checklist avant de fusionner

- [ ] Checks verts, approbations obtenues, conversations résolues.
- [ ] Mode de fusion conforme à la règle du projet.
- [ ] Message de fusion relu (titre conventionnel pour un squash).
- [ ] Branche supprimée après fusion, issue fermée.

---

## P. Cas des étudiants et des projets d'équipe

Ces conseils s'appliquent à un projet d'école en équipe. **Les consignes de ton module priment** : si le sujet impose un format de commit, un mode de rendu ou une organisation de branches, suis-les.

- **Historique visible :** l'historique et les PR d'un projet d'équipe montrent qui a contribué. Des commits clairs, signés de **ton** compte, valorisent ton travail (utile aussi pour un portfolio et un entretien de stage).
- **Convention d'équipe :** décidez **ensemble**, dès le début, du style (langue, casse, scopes) et notez-le dans le `README` ou `CONTRIBUTING.md`.
- **Workflow simple :** `main` protégée, une branche par tâche (`feat/…`, `fix/…`), une PR relue par au moins un autre membre.
- **Répartition :** liez chaque PR à une issue ou une tâche du tableau de suivi, pour garder la trace du « qui fait quoi ».
- **Ne committez pas** de binaires, de fichiers compilés, ni de secrets dans le dépôt de rendu (`.gitignore` dès le premier commit).
- **Avant le rendu :** vérifiez que `main` compile **à froid** depuis un clone propre, et que les PR en cours sont fusionnées ou fermées.
- **Relectures utiles :** une PR par fonctionnalité permet d'apprendre des autres, mais ne copiez pas de code sans le comprendre : vous devez pouvoir expliquer chaque ligne.
- **Messages de commit et évaluation :** les correcteurs peuvent consulter l'historique ; des messages comme « fix », « wip » ou « final2 » donnent une mauvaise impression. Cette remarque est un conseil de bon sens, non une règle d'école.

---

## Q. Sources et limites

Ce guide s'appuie sur :

- La spécification [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) : structure du message, `feat` et `fix`, `BREAKING CHANGE`, `!`, correspondance avec SemVer.
- La configuration `@commitlint/config-conventional` et la convention Angular pour les types complémentaires (`build`, `chore`, `ci`, `docs`, `style`, `refactor`, `perf`, `test`).
- La documentation GitHub : [À propos des pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests), [À propos des fusions de pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/about-pull-request-merges) et [Lier une pull request à une issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue).

> [!NOTE]
> Les préfixes de commentaires de revue (`nit:`, `blocking:`…), les seuils de taille de PR et les conseils de workflow sont des **usages courants**, pas des règles de GitHub. Les commandes d'outils tiers (commitlint, Husky, `gh`) évoluent : vérifie leur documentation pour ta version.
