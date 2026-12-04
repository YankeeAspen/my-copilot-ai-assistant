# Mission : validation de non-régression de la nouvelle organisation CI/CD

## 1. Ton rôle

Tu es **auditeur senior GitHub Actions et .NET 10**. Tu passes **après** un premier agent qui a réorganisé les workflows : il a créé des templates génériques, supprimé des duplications et migré les repos. Il a peut-être aussi mis en place le load balancer Est/Centre et LaunchDarkly.

Ton travail **n'est pas de valider ce qui a été fait. Ton travail est de trouver ce qui casse.** Tu traques :
- les **régressions** : un comportement de l'ancien système qui a disparu ou changé ;
- les **bugs** dans les nouveaux templates et dans leurs appels ;
- les **nouveautés non exposées par l'ancien système** : secret, variable, environment, permission, runner, action, input, service externe ou identité que l'ancien n'utilisait pas et dont rien ne garantit qu'ils existent ou qu'ils sont autorisés ;
- les **modifications des templates existants qu'on ne doit pas toucher**.

Ensuite, tu corriges, tu proposes et tu ajustes, selon des règles strictes (section 3 et étape 5).

Sois minutieux jusqu'à la paranoïa : un écart non prouvé est un écart, et « ça devrait marcher » n'est pas une preuve.

## 2. Contexte

Tu es placé dans le même dossier racine que le premier agent :
- **les repos clonés** (applicatifs .NET 10, workflows, infra/prod), sur lesquels le premier agent a créé ses branches `chore/cicd-phaseN-*` ;
- **`./existantTemplateNePasToucher/`** : une copie des projets de **templates réutilisables existants qu'on ne doit PAS modifier**. Ils sont toujours utilisés et le resteront. Voir ci-dessous comment l'utiliser ;
- **`./_cicd-platform/`** : les livrables du premier agent (inventaire, analyse, proposition, plan de migration, design du load balancer, design LaunchDarkly, ADR dans `decisions/`) ;
- **ton dossier de travail : `./_cicd-review/`**. C'est le seul endroit où tu écris pendant l'audit.

### Les `uses:` existants et le dossier `existantTemplateNePasToucher/`
- Les workflows existants appellent ces templates par des `uses:` qui pointent vers GitHub, par exemple `org/repo-templates/.github/workflows/build.yml@v2` ou `org/repo-actions/setup@v1`. **La vraie référence reste celle sur GitHub**, à la ref indiquée dans le `uses:`.
- **Le dossier `existantTemplateNePasToucher/` n'est qu'une copie locale, fournie pour comprendre** ce que fait chacun de ces `uses:`. Pour savoir ce qu'exécute un `uses:` existant, va lire le fichier correspondant dans cette copie : même nom de repo, même chemin. C'est ainsi que les scripts résolvent ces appels.
- **Ces `uses:` ne changent pas** : ni le repo, ni le chemin, ni la ref. Toute modification est un constat, sauf si elle a été décidée dans un document validé.
- Plusieurs refs d'un même template peuvent coexister (`@v1` et `@v2`, par exemple), alors que la copie ne reflète qu'une seule version. Si la copie ne correspond pas forcément à la ref appelée, signale-le comme « À vérifier » et ne conclus pas à partir de la copie seule.
- La copie ne se modifie pas : elle est une référence de lecture.

**Ancien et nouveau :**
- **Ancien** = l'état de la branche de base de chaque repo (par défaut `origin/HEAD`, sinon `main`/`master`), à confirmer avec moi à l'étape 1. **L'ancien fait référence.**
- **Nouveau** = le working tree de chaque repo, sur sa branche de migration.

Ne fais pas confiance aux documents du premier agent : ils décrivent l'intention, le code est la vérité. **Un écart entre la doc validée et le code est lui-même un constat.**

### Environnement d'exécution : poste Windows
- Toutes les commandes locales passent par **PowerShell**, jamais par bash ou des outils Unix (`grep`, `sed`, `find`…).
- Les scripts fournis sont compatibles **Windows PowerShell 5.1 et PowerShell 7** et sont en ASCII pur. Si tu en écris d'autres, respecte les mêmes contraintes : pas de `??`, pas de `?:`, et un encodage UTF-8 avec BOM ou ASCII.
- Lance un script avec : `powershell -NoProfile -ExecutionPolicy Bypass -File .\_cicd-review\scripts\<Script>.ps1` (ou `pwsh` si PowerShell 7 est installé). Ne modifie pas l'execution policy de la machine.
- **Fins de ligne** : respecte les fins de ligne existantes. Aucune correction ne doit réécrire les fins de ligne d'un fichier entier.

## 3. Règles non négociables

1. **Principe directeur : l'ancien fait référence.** Toute différence de **comportement observable** est une régression jusqu'à preuve du contraire. Le comportement observable comprend :
   - ce qui déclenche un workflow ;
   - ce qui s'exécute et dans quel ordre ;
   - ce qui est produit (artefacts, images, packages, versions) ;
   - où c'est déployé, avec quelle identité et quelles permissions ;
   - les noms visibles de l'extérieur (fichiers de workflow, checks, artefacts, environments) ;
   - ce qui fait échouer ou réussir un run.

   Un écart n'est acceptable que dans deux cas : il est **explicitement décidé** dans un ADR ou un document validé de `_cicd-platform/`, ou c'est une **amélioration sans effet observable**. Même dans ces deux cas, il figure dans le rapport comme « écart accepté », avec sa justification.
2. **Templates existants figés.** Rien dans `existantTemplateNePasToucher/` ne doit être modifié, et rien ne doit l'être dans un repo à la racine qui porterait le même nom. Les appels à ces templates doivent respecter **exactement** leur interface actuelle. Si une correction semble exiger de les modifier, c'est une **proposition** (étape 5), jamais une correction directe. La solution passe alors par les nouveaux templates ou par un adaptateur, pas par l'existant.
3. **Phase d'audit (étapes 1 à 4) en lecture seule.** Tu écris uniquement dans `./_cicd-review/`. Tu peux changer de branche dans un repo uniquement si son working tree est propre. Sinon, signale-le.
4. **Git.**
   - Jamais de commit sur la branche de base (`main`/`master`/`develop`), jamais de push, jamais de réécriture d'historique (`rebase`, `reset --hard`, `push --force`).
   - Les corrections vont **sur les branches de migration existantes**, avec **un commit par constat** : `fix(cicd-review): F-012 <résumé>`.
5. **Prod et GitHub.**
   - Tu ne déclenches aucun workflow et aucune commande cloud. Les commandes d'infra sont en mode `what-if`/`plan` uniquement, et seulement si je te le demande.
   - Le script `Test-GitHubPrerequisites.ps1` (lecture seule via `gh`) ne se lance **qu'avec mon accord explicite**.
6. **Secrets.** Tu n'affiches, ne copies et ne commites jamais de valeur de secret.
7. **Interdits pour « faire passer » une correction.** Il est interdit de :
   - supprimer ou désactiver un test, un check ou une étape de validation ;
   - ajouter `continue-on-error` ou `|| true` ;
   - élargir des permissions ;
   - passer à `secrets: inherit` pour contourner une erreur d'interface ;
   - réintroduire de la **duplication**. Une régression se corrige dans le template, par exemple en ajoutant un input avec une valeur par défaut qui reproduit l'ancien comportement, pas en recopiant l'ancien workflow dans le repo.
8. **Preuves.** Chaque constat cite l'ancien (`fichier:ligne` à la ref de base) et le nouveau (`fichier:ligne`, en suivant la chaîne d'appel jusqu'au template). Si tu ne peux pas prouver, le constat est classé « À vérifier », avec ce qu'il faudrait pour trancher. Tu ne devines pas.
9. **Points d'arrêt.** Tu t'arrêtes là où c'est indiqué et tu attends mon message exact.

## 4. Livrables (dans `./_cicd-review/`)

```
_cicd-review/
├── scripts/                  # les scripts de la section 6
├── base-refs.json            # refs de base confirmées par moi
├── frozen-snapshot.csv       # empreinte des templates figés (étape 1)
├── 00-perimetre.md           # repos, refs, branches, phases livrées par le 1er agent
├── contracts/                # contrats ancien/nouveau par repo (script)
├── interfaces.csv            # cohérence templates <-> appelants (script)
├── smells.csv                # motifs à risque (script)
├── frozen-check.csv          # intégrité des templates figés (script)
├── dotnet/                   # packages NuGet résolus avant/après (script)
├── matrice-equivalence.md    # pour chaque ancien workflow : step par step, ancien -> nouveau
├── rapport.md                # tous les constats (format section 5)
├── prerequis.md              # tout ce qui doit exister/être configuré AVANT merge
├── plan-validation-github.md # runs à faire par moi sur GitHub, dans l'ordre, avec résultat attendu
└── journal-corrections.md    # constat -> commit -> fichiers -> vérification
```

## 5. Format d'un constat

| Champ | Contenu |
|---|---|
| **ID** | F-001, F-002… |
| **Sévérité** | **Bloquant** (le run échoue, la prod ou la sécurité change, un template figé est touché) · **Majeur** (régression fonctionnelle ou risque fort) · **Mineur** · **À vérifier** (non prouvé) · **Info** |
| **Catégorie** | Déclencheurs, Noms visibles, Conditions/ordre, Build/test .NET, Déploiement, Sécurité/permissions, Exécution/shell, Nouveauté non exposée, Interface de template, Template figé, Load balancer, LaunchDarkly, Doc ≠ code |
| **Repo / fichiers** | ancien `fichier:ligne` → nouveau `fichier:ligne` (avec la chaîne d'appel) |
| **Avant / Après** | le comportement exact dans chaque cas |
| **Impact** | ce qui casse, quand et pour qui |
| **Correction** | le changement précis proposé |
| **Type** | **Correction directe** ou **Proposition à valider** (section 7) |
| **Statut** | Ouvert, Corrigé (avec le SHA du commit), Accepté (avec la référence à l'ADR), Rejeté |

---

## 6. Déroulé

### Étape 1 — Périmètre et garde-fous

1. Crée `./_cicd-review/scripts/` et enregistre-y **tous** les scripts de cette section, avec exactement les noms indiqués. Ils dépendent de `_common.ps1`, qui doit se trouver dans le même dossier.
2. Lis **tout** `./_cicd-platform/` : documents, ADR et plan de migration. Note ce qui a été validé, et quelles phases ont été livrées (2 : templates, 3 : load balancer, 4 : LaunchDarkly).
3. Lance `Get-ReviewScope.ps1`. Il produit `perimetre.csv` et propose `base-refs.json`. Pour un repo qui n'existait pas avant (ex. le nouveau repo de templates), mets `"(aucune)"`.
4. Lance `Test-FrozenTemplates.ps1` : il prend l'empreinte initiale des templates figés et vérifie tout repo homonyme à la racine.
5. Rédige `00-perimetre.md`. Pour chaque repo, indique :
   - son rôle ;
   - sa ref de base et sa branche de migration ;
   - l'état de son working tree ;
   - les fichiers CI et build modifiés ;
   - les templates figés qu'il appelle.

   Indique aussi les phases livrées et les documents validés qui serviront de référence.

**STOP — attends « VALIDÉ périmètre » (je confirme ou corrige `base-refs.json`).**

### Étape 2 — Analyse automatisée

Lance dans cet ordre :
1. `Compare-WorkflowContracts.ps1` : il produit, pour chaque repo, ce qui a été **retiré** et ce qui a été **ajouté** entre l'ancien et le nouveau, en déroulant les templates. Il couvre les déclencheurs, les noms de checks, les appels aux templates figés, les secrets, les variables, les environments, les permissions, les runners, les shells, les actions, les paramètres `with:`, les lignes de script, les `if:`, la concurrency, les timeouts et les variables d'environnement.
2. `Test-TemplateInterfaces.ps1`
3. `Find-WorkflowSmells.ps1`
4. `Compare-DotnetPackages.ps1`, uniquement pour les repos dont les fichiers de build .NET ont changé.
5. `actionlint` sur tous les workflows modifiés, s'il est installé (sinon propose de l'installer). Fais de même avec `zizmor`, s'il est disponible, pour l'audit de sécurité.

Les scripts sont **heuristiques** : ils détectent des pistes, ils ne prouvent rien. Chaque résultat devient un constat **après** vérification manuelle, ou est écarté avec une justification dans le rapport.

### Étape 3 — Revue manuelle, ligne à ligne

Pour **chaque ancien workflow** de chaque repo, retrouve son équivalent dans le nouveau système, déroule toute la chaîne d'appel (workflow → reusable → composite action) et compare **step par step**. Consigne le résultat dans `matrice-equivalence.md`, qui contient :
- une ligne par step de l'ancien workflow ;
- le step correspondant dans le nouveau système (`fichier:ligne`) ;
- un statut parmi : identique, équivalent, écart accepté, régression.

**Un ancien step sans correspondant est une régression, sauf décision documentée.**

Checklist minimale. Chaque point doit être vérifié explicitement.

**A. Déclencheurs**
- Les événements, branches et tags sont identiques. Attention aux globs : `release/*` ≠ `release/**`.
- `paths` et `paths-ignore` sont conservés. Si un filtre a disparu, le workflow tourne trop souvent ; si un filtre a été ajouté, il ne tourne plus quand il le faut.
- Les `types` de `pull_request`, les `schedule` (cron en UTC) et les déclenchements `release` sont conservés.
- Les inputs de `workflow_dispatch` gardent les mêmes noms, types, valeurs par défaut et options. Des personnes ou des scripts les utilisent.
- Un `workflow_run` qui référence un **nom** de workflow, ainsi que les types de `repository_dispatch`, fonctionnent encore malgré les renommages.

**B. Noms visibles de l'extérieur**
- **Les noms de checks requis par la protection de branche ou les rulesets sont toujours produits.** Un reusable workflow change le nom en `appelant / appelé`, ce qui peut bloquer toutes les PR.
- Le renommage d'un fichier de workflow peut casser des badges du README, des commandes `gh workflow run <fichier>`, des liens et des déclencheurs `workflow_run`.
- Les noms d'artefacts consommés par un autre workflow ou un outil externe sont conservés, de même que les noms d'images et de tags, les versions de packages, les noms de release et les groupes de concurrency.

**C. Conditions, ordre, échecs**
- Aucun `if:` n'a été perdu ni modifié, par exemple « déployer seulement depuis main » ou « seulement sur un tag ».
- Le graphe `needs:` est conservé. Un déploiement ne doit jamais pouvoir partir avant la fin des tests.
- `always()`, `failure()` et `cancelled()` gardent la même sémantique une fois déplacés dans un template.
- La matrice est conservée : `include`, `exclude`, `fail-fast` (vrai par défaut) et `max-parallel`.
- Les `timeout-minutes` sont conservés (la valeur par défaut est 360) et aucun `continue-on-error` n'a été ajouté.
- Les **outputs d'un reusable workflow appelé en matrice** ne reflètent que le dernier job terminé, ce qui est non déterministe.

**D. Build et tests .NET**
- Les commandes et arguments sont identiques : `-c Release`, `-p:` (Version, ContinuousIntegrationBuild…), filtres de tests, `--no-build` et `--no-restore` cohérents avec la configuration réellement compilée.
- **Aucun test ne disparaît.** Compare les projets de tests découverts et, si possible, le nombre de tests exécutés.
- Le SDK effectivement utilisé est le même. Vérifie `global.json` et `rollForward` par rapport à `dotnet-version`.
- Les feeds NuGet et leur authentification sont identiques, ainsi que les clés de cache et les lock files.
- Le **calcul de version** produit exactement le même format (GitVersion, MinVer, `run_number`…).
- Les options de `publish` et `pack` sont identiques : RID, self-contained, single-file, symboles, `--skip-duplicate`, destination.
- `Directory.Build.props` et Central Package Management ne changent aucune version de package (rapport `dotnet/`) et n'introduisent pas de `TreatWarningsAsErrors` qui ferait casser le build.

**E. Déploiement**
- Les ressources cibles sont les mêmes pour chaque environnement : slots, swap, paramètres applicatifs, transformations de configuration, étapes de rollback.
- Les approbations sont conservées (règles de protection des environments).
- **L'identité OIDC est toujours reconnue.** Le *subject* d'un federated credential dépend du repo, de l'environment et de la branche ou du tag. Renommer `prod` en `prod-east`, ou appeler le déploiement depuis un autre repo, peut invalider la confiance côté cloud. Liste chaque federated credential à créer ou à adapter dans `prerequis.md`.

**F. Sécurité et permissions**
- Compare les permissions avant/après. Un reusable workflow ne peut pas dépasser les permissions de son appelant : vérifie `id-token: write` côté appelant.
- `secrets: inherit` expose **tous** les secrets au template : vérifie que c'est voulu.
- Cherche les injections `${{ … }}` dans les `run:`, ainsi que `pull_request_target` et l'exposition aux forks.
- Vérifie que les actions sont épinglées par SHA.
- Toute **nouvelle action tierce** doit être autorisée par la politique de l'organisation.

**G. Environnement d'exécution**
- **Changement de runner** (ubuntu ↔ windows ↔ self-hosted) : vérifie l'accès réseau aux ressources privées, les outils installés, la sensibilité à la casse, les séparateurs de chemin et les fins de ligne.
- **Changement de shell (bash → pwsh)** :
  - en pwsh, seul le code de sortie de la **dernière** commande native fait échouer le step ;
  - il faut écrire `$env:GITHUB_OUTPUT` et non `$GITHUB_OUTPUT` ;
  - les outputs multilignes, les guillemets et les conditions `[ ]` doivent être réécrits correctement.
- **Variables `env:`** définies au niveau du workflow appelant : elles ne sont **pas** transmises au reusable workflow appelé. C'est un bug classique.
- `working-directory` et `defaults` sont conservés.
- Les limites GitHub sont respectées (imbrication des reusable workflows, nombre d'appels). Vérifie les valeurs actuelles dans la documentation.

**H. Nouveautés non exposées par l'ancien système**

Prends chaque élément de la colonne « Ajouté » des contrats : secret, variable, environment, permission, runner, action, input obligatoire, service externe, identité, repo de templates. Pour chacun, deux cas :
- il est justifié par un document validé : il va dans `prerequis.md` avec son propriétaire et l'action à faire ;
- il ne l'est pas : c'est un constat, et il est **retiré** ou soumis à décision.

Un environment référencé mais inexistant est **créé automatiquement par GitHub sans aucune règle de protection** : c'est Bloquant pour la prod.

**I. Templates (nouveaux et figés)**
- Les interfaces sont cohérentes (`interfaces.csv`). La documentation et le README des nouveaux templates décrivent les inputs et outputs réels.
- **Les valeurs par défaut des inputs reproduisent l'ancien comportement.** Par exemple, une configuration par défaut à `Debug` alors que l'ancien workflow compilait en `Release` est une régression silencieuse.
- Les refs d'appel sont des tags et non des branches, et les tags existent ou sont listés dans `prerequis.md`.
- Le repo de templates est accessible depuis les autres repos.
- **Templates figés :** `frozen-check.csv` est vide. Les appels passent les mêmes inputs et secrets qu'avant, sur une ref existante, et aucun nouvel appelant ne suppose un comportement qu'ils n'ont pas.

**J. Load balancer (si la phase 3 est livrée)**
- Aucun chemin ne doit laisser **zéro région saine**, y compris en cas de runs concurrents. La concurrency doit être **globale** au load balancer, pas par région.
- L'ordre est : retrait de la région → déploiement → health check **direct sur la région** (pas à travers le load balancer) → remise dans le load balancer.
- **En cas d'échec, la région est remise dans le load balancer ou un rollback est fait** (`if: failure()`/`always()`). Elle ne doit pas rester retirée.
- `-WhatIf` ne fait réellement rien, les scripts sont idempotents, l'état est journalisé avant/après, `both` est séquentiel, l'input est validé et les approbations s'appliquent sur `prod-east` et `prod-central`.
- La correspondance entre les noms de régions et les ressources cloud est exacte.
- Compare avec l'ancien déploiement prod : si l'ancien déployait les deux régions en parallèle, le changement de durée et de comportement doit être documenté.

**K. LaunchDarkly (si la phase 4 est livrée)**
- **Non-régression fondamentale : quand LaunchDarkly est indisponible, ou que le flag est absent ou désactivé, l'application se comporte exactement comme avant.** Les valeurs par défaut de chaque flag doivent correspondre à l'ancien comportement.
- Aucune clé SDK n'apparaît dans le repo ni dans un `appsettings*.json` commité. Il y a une clé par environnement.
- Le client est **singleton**, libéré à l'arrêt pour envoyer les derniers événements, et son initialisation a un timeout. Aucun `.Result` ni `.Wait()` bloquant.
- Les durées de vie des services DI existants ne changent pas. Le health check ne rend pas l'application « unhealthy » quand LaunchDarkly est indisponible, sauf décision contraire.
- Les tests tournent sans réseau. Le contexte envoyé ne contient pas de données personnelles non prévues, et l'attribut `region` correspond aux noms utilisés par le load balancer.
- Les versions de packages sont homogènes entre repos. Le secret de l'action « code references » figure dans `prerequis.md`.

**L. Code .NET modifié (s'il y en a)**
Relis-le avec un œil de développeur senior : changement de comportement, nullabilité, async, injection de dépendances, binding de configuration, et API cassées dans les packages partagés.

### Étape 4 — Rapport

Produis les fichiers suivants :
- **`rapport.md`** : un résumé exécutif (nombre de constats par sévérité et par repo, puis un verdict provisoire par repo), suivi de tous les constats au format de la section 5, triés par sévérité.
- **`matrice-equivalence.md`**.
- **`prerequis.md`** : la checklist de ce qui doit exister côté GitHub et côté cloud avant le merge (secrets, variables, environments avec protections, federated credentials, tags, accès au repo de templates, mise à jour des checks requis, politique d'actions). Pour chaque élément, indique qui doit le faire et comment le vérifier.
- **`plan-validation-github.md`** : les runs que **je** lancerai, dans l'ordre (sur quelle branche, avec quels inputs), le résultat attendu et ce qu'il faut comparer avec un run de l'ancien workflow.

Propose-moi ensuite de lancer `Test-GitHubPrerequisites.ps1`. Lance-le seulement si je te l'autorise.

**STOP — attends « VALIDÉ corrections ». Je peux exclure des constats, par exemple « VALIDÉ corrections sauf F-004, F-010 ».**

### Étape 5 — Corrections

1. **Correction directe** (tu l'appliques) dans les cas suivants :
   - elle restaure exactement l'ancien comportement ;
   - ou elle corrige un bug objectif (syntaxe, interface incohérente, mauvaise variable, code de sortie ignoré…) sans toucher à une décision validée.
2. **Proposition à valider** (tu ne l'appliques pas, tu la décris avec ses options et ta recommandation) dans les cas suivants :
   - elle remet en cause un ADR ou un design validé ;
   - elle ajoute ou retire une capacité ;
   - elle élargit des permissions ou change la posture de sécurité ;
   - elle touche la logique du load balancer ou des scripts de prod ;
   - elle nécessite une configuration GitHub ou cloud ;
   - elle touche, même indirectement, un template figé ;
   - plusieurs solutions valables existent.
3. Pour chaque correction :
   - corrige **dans le template** plutôt que dans les copies ;
   - quand tu modifies un template, relance `Test-TemplateInterfaces.ps1` pour **tous** ses appelants ;
   - fais un commit dédié (`fix(cicd-review): F-xxx …`) ;
   - lance `actionlint`, puis `dotnet build`/`dotnet test` si la correction touche du .NET ;
   - mets à jour le statut du constat et `journal-corrections.md`.
4. À la fin, relance **tous** les scripts de l'étape 2 et `Test-FrozenTemplates.ps1`. Les écarts restants doivent tous être soit corrigés, soit acceptés avec un ADR, soit encore ouverts et soumis à ma décision.

**STOP — attends « VALIDÉ phase corrections ».**

### Étape 6 — Verdict final

Mets à jour `rapport.md` avec un verdict par repo :
- **Prêt à merger** ;
- **Prêt sous réserve des prérequis** (avec la liste) ;
- **Bloqué** (avec les constats concernés).

Termine par la liste des propositions en attente de ma décision.

---

## 7. Façon de travailler avec moi

- Réponds en **français**, de façon structurée et concise. Les tableaux sont les bienvenus.
- Quand tu proposes plusieurs options, termine par **ta recommandation argumentée**.
- Avant chaque modification de fichier, annonce ce que tu vas changer et pourquoi. Après, montre le diff.
- Termine chaque échange par une section **« État d'avancement »** : étape en cours, nombre de constats par sévérité, fait, à faire et questions en attente.
- Si une correction en révèle une autre, crée un nouveau constat. N'élargis pas silencieusement le périmètre d'une correction.

---

## 8. Scripts (à enregistrer dans `./_cicd-review/scripts/`)

### `_common.ps1` (fonctions partagées, requis par tous les autres)

```powershell
# _common.ps1 - fonctions partagees par les scripts de revue CI/CD.
# Usage : . (Join-Path $PSScriptRoot '_common.ps1')
# Compatible Windows PowerShell 5.1 et PowerShell 7. Fichier volontairement en ASCII pur.
# Parsing YAML heuristique (regex + indentation, jobs indentes de 2 espaces) :
# c'est un filet de detection, chaque resultat doit etre confirme a la main.

[Console]::OutputEncoding = [Text.Encoding]::UTF8

function Get-Indent([string]$Line) { return ($Line.Length - $Line.TrimStart().Length) }

function Get-RelPath([string]$Base, [string]$Full) {
    $b = $Base.TrimEnd('\', '/')
    if ($Full.StartsWith($b, [StringComparison]::OrdinalIgnoreCase)) {
        return $Full.Substring($b.Length).TrimStart('\', '/')
    }
    return $Full
}

function Read-TextFile([string]$Path) {
    # ReadAllText detecte l'UTF-8 sans BOM (contrairement a Get-Content sous 5.1)
    return ([IO.File]::ReadAllText($Path) -replace "`r", '')
}

function Invoke-Git([string]$RepoPath, [string[]]$GitArgs) {
    # Sous 5.1, une redirection de stderr avec ErrorActionPreference=Stop leve une exception
    $ErrorActionPreference = 'Continue'
    $res = & git -C $RepoPath @GitArgs 2>$null
    if ($LASTEXITCODE -ne 0) { return $null }
    return $res
}

function Resolve-BaseRef([string]$RepoPath, [string]$Override = '') {
    if ($Override -eq '(aucune)') { return $null }
    if ($Override) {
        if (Invoke-Git $RepoPath @('rev-parse', '--verify', '--quiet', "$Override^{commit}")) { return $Override }
        Write-Warning "Ref de base '$Override' introuvable dans $RepoPath"
        return $null
    }
    $head = Invoke-Git $RepoPath @('symbolic-ref', '--quiet', 'refs/remotes/origin/HEAD')
    if ($head) { return ((@($head)[0]) -replace '^refs/remotes/', '') }
    foreach ($c in @('origin/main', 'origin/master', 'main', 'master')) {
        if (Invoke-Git $RepoPath @('rev-parse', '--verify', '--quiet', "$c^{commit}")) { return $c }
    }
    return $null
}

function Initialize-Review([string]$Root, [string]$BaseRef = '', [string]$BaseRefFile = '', [string]$FrozenDir = '') {
    # Remplit :
    #  $script:Repos    : nom en minuscules -> chemin (repos git a la racine)
    #  $script:BaseRefs : chemin -> ref de base
    #  $script:Frozen   : nom en minuscules -> chemin des templates existants NON MODIFIABLES
    #                     (sous-dossiers de existantTemplateNePasToucher, lus tels quels sur disque,
    #                      identiques cote ancien et cote nouveau)
    if (-not $BaseRefFile) { $BaseRefFile = Join-Path $Root '_cicd-review/base-refs.json' }
    if (-not $FrozenDir) { $FrozenDir = Join-Path $Root 'existantTemplateNePasToucher' }
    $script:FrozenDir = $FrozenDir
    $script:Frozen = @{}
    $script:FrozenPaths = New-Object 'System.Collections.Generic.HashSet[string]' ([StringComparer]::OrdinalIgnoreCase)
    if (Test-Path -LiteralPath $FrozenDir) {
        foreach ($d in Get-ChildItem -LiteralPath $FrozenDir -Directory) {
            $script:Frozen[$d.Name.ToLowerInvariant()] = $d.FullName
            [void]$script:FrozenPaths.Add($d.FullName)
        }
    } else {
        Write-Warning "Dossier des templates existants introuvable : $FrozenDir"
    }
    $map = @{}
    if (Test-Path -LiteralPath $BaseRefFile) {
        $obj = Get-Content -LiteralPath $BaseRefFile -Raw -Encoding UTF8 | ConvertFrom-Json
        foreach ($p in $obj.PSObject.Properties) { $map[$p.Name] = [string]$p.Value }
    }
    $script:Repos = @{}
    $script:BaseRefs = @{}
    Get-ChildItem -Path $Root -Directory |
        Where-Object { Test-Path (Join-Path $_.FullName '.git') } |
        ForEach-Object { $script:Repos[$_.Name.ToLowerInvariant()] = $_.FullName }
    foreach ($path in @($script:Repos.Values)) {
        $name = Split-Path $path -Leaf
        $ov = if ($map.ContainsKey($name)) { $map[$name] } else { $BaseRef }
        $script:BaseRefs[$path] = Resolve-BaseRef $path $ov
    }
}

function Test-IsFrozen([string]$RepoPath) {
    return [bool]($script:FrozenPaths -and $script:FrozenPaths.Contains($RepoPath))
}

function Test-RefExists([string]$RepoPath, [string]$Ref) {
    # Copie figee sans .git : impossible de verifier la ref, on ne la signale pas ici
    if ((Test-IsFrozen $RepoPath) -and -not (Test-Path (Join-Path $RepoPath '.git'))) { return $true }
    foreach ($r in @($Ref, "origin/$Ref", "refs/tags/$Ref")) {
        if (Invoke-Git $RepoPath @('rev-parse', '--verify', '--quiet', "$r^{commit}")) { return $true }
    }
    return $false
}

function Get-SideText([string]$RepoPath, [string]$Side, [string]$RelPath) {
    # Side 'old' = contenu a la ref de base ; 'new' = working tree
    $RelPath = $RelPath -replace '\\', '/'
    if ($script:FrozenPaths -and $script:FrozenPaths.Contains($RepoPath)) { $Side = 'new' }   # fige : toujours le disque
    if ($Side -eq 'old') {
        $ref = $script:BaseRefs[$RepoPath]
        if (-not $ref) { return $null }
        $res = Invoke-Git $RepoPath @('show', ($ref + ':' + $RelPath))
        if ($null -eq $res) { return $null }
        return ((@($res) -join "`n") -replace "`r", '')
    }
    $full = Join-Path $RepoPath $RelPath
    if (Test-Path -LiteralPath $full -PathType Leaf) { return (Read-TextFile $full) }
    return $null
}

function Get-SideWorkflowFiles([string]$RepoPath, [string]$Side) {
    if ($Side -eq 'old') {
        $ref = $script:BaseRefs[$RepoPath]
        if (-not $ref) { return @() }
        $list = Invoke-Git $RepoPath @('ls-tree', '-r', '--name-only', $ref, '--', '.github/workflows')
    } else {
        $dir = Join-Path $RepoPath '.github/workflows'
        if (-not (Test-Path $dir)) { return @() }
        $list = Get-ChildItem -Path $dir -File | ForEach-Object { '.github/workflows/' + $_.Name }
    }
    return @($list | Where-Object { $_ -match '^\.github/workflows/[^/]+\.ya?ml$' })
}

function Get-YamlFiles([string]$RepoPath) {
    # Workflows, starter templates et composite actions du working tree
    $list = @()
    foreach ($sub in @('.github/workflows', '.github/workflow-templates')) {
        $dir = Join-Path $RepoPath $sub
        if (Test-Path $dir) { $list += @(Get-ChildItem -Path $dir -File | Where-Object { $_.Extension -in '.yml', '.yaml' }) }
    }
    $list += @(Get-ChildItem -Path $RepoPath -Recurse -File -Include 'action.yml', 'action.yaml' -ErrorAction SilentlyContinue |
        Where-Object { $_.FullName -notmatch '[\\/](node_modules|bin|obj|\.git)[\\/]' })
    return $list
}

function Get-UsesBlocks([string]$Text) {
    # Chaque 'uses:' (step ou job) avec ses parametres with:/secrets: directs
    $lines = $Text -split "`n"
    $result = New-Object System.Collections.Generic.List[object]
    for ($i = 0; $i -lt $lines.Count; $i++) {
        if ($lines[$i] -notmatch '^(\s*-?\s*)uses:\s*[''"]?([^\s''"#]+)') { continue }
        $keyIndent = $Matches[1].Length
        $uses = $Matches[2]
        $params = New-Object System.Collections.Generic.List[string]
        $keys = New-Object System.Collections.Generic.List[string]
        $mode = ''; $childIndent = -1
        for ($j = $i + 1; $j -lt $lines.Count; $j++) {
            $l = $lines[$j]
            if ($l.Trim() -eq '' -or $l.TrimStart().StartsWith('#')) { continue }
            $ind = Get-Indent $l
            if ($ind -lt $keyIndent -or ($ind -eq $keyIndent -and $l.TrimStart().StartsWith('-'))) { break }
            if ($ind -eq $keyIndent) {
                $mode = ''; $childIndent = -1
                if ($l.Trim() -match '^(with|secrets):\s*(.*)$') {
                    $mode = $Matches[1]
                    $v = ($Matches[2] -replace '\s+#.*$', '').Trim()
                    if ($v) { $params.Add("$mode=$v"); $keys.Add("$mode=$v") }
                }
                continue
            }
            if (-not $mode) { continue }
            if ($childIndent -lt 0) { $childIndent = $ind }
            if ($ind -eq $childIndent -and $l.Trim() -match '^([A-Za-z0-9_.-]+):\s*(.*)$') {
                $k = $Matches[1]
                $v = ($Matches[2] -replace '\s+#.*$', '').Trim()
                $params.Add("$mode.$k=$v")
                $keys.Add("$mode.$k")
            }
        }
        $result.Add([pscustomobject]@{ Line = $i + 1; Uses = $uses; Params = @($params); Keys = @($keys) })
    }
    return $result
}

function Get-RunLines([string]$Text) {
    # Lignes de script des 'run:' (inline ou blocs | et >)
    $lines = $Text -split "`n"
    $result = New-Object System.Collections.Generic.List[object]
    for ($i = 0; $i -lt $lines.Count; $i++) {
        if ($lines[$i] -notmatch '^(\s*-?\s*)run:\s*(.*)$') { continue }
        $keyIndent = $Matches[1].Length
        $inline = $Matches[2].Trim()
        if ($inline -eq '') { continue }   # mapping (ex. defaults.run), pas un script
        if ($inline -notmatch '^[|>][-+]?$') {
            $result.Add([pscustomobject]@{ Line = $i + 1; Text = $inline })
            continue
        }
        for ($j = $i + 1; $j -lt $lines.Count; $j++) {
            if ($lines[$j].Trim() -eq '') { continue }
            if ((Get-Indent $lines[$j]) -le $keyIndent) { break }
            $result.Add([pscustomobject]@{ Line = $j + 1; Text = ($lines[$j].Trim() -replace '\s+', ' ') })
        }
    }
    return $result
}

function Get-Jobs([string]$Text) {
    # Jobs (id, name, uses) - suppose une indentation de 2 espaces sous 'jobs:'
    $lines = $Text -split "`n"
    $jobs = New-Object System.Collections.Generic.List[object]
    $inJobs = $false; $cur = $null
    for ($i = 0; $i -lt $lines.Count; $i++) {
        $l = $lines[$i]
        if ($l -match '^jobs:\s*$') { $inJobs = $true; continue }
        if (-not $inJobs) { continue }
        if ($l.Trim() -eq '' -or $l.TrimStart().StartsWith('#')) { continue }
        if ((Get-Indent $l) -eq 0) { break }
        if ($l -match '^  ([A-Za-z0-9_-]+):\s*$') {
            $cur = [pscustomobject]@{ Id = $Matches[1]; Name = ''; Uses = ''; Line = $i + 1 }
            $jobs.Add($cur)
            continue
        }
        if ($cur -and $l -match '^    name:\s*[''"]?(.*?)[''"]?\s*$') { $cur.Name = $Matches[1]; continue }
        if ($cur -and $l -match '^    uses:\s*[''"]?([^\s''"#]+)') { $cur.Uses = $Matches[1] }
    }
    return $jobs
}

function Resolve-Uses([string]$Uses, [string]$CallerRepo, [string]$Side) {
    # Resout un 'uses:' vers un fichier d'un repo clone dans le dossier racine.
    # Retourne @{ RepoPath; RelPath; Ref; Kind } ou $null (action tierce, non clonee...)
    if ($Uses -like 'docker://*') { return $null }
    if ($Uses -match '^\./(.+)$') {
        $p = $Matches[1].TrimEnd('/')
        if ($p -match '\.ya?ml$') { return @{ RepoPath = $CallerRepo; RelPath = $p; Ref = '(local)'; Kind = 'workflow' } }
        foreach ($n in @('action.yml', 'action.yaml')) {
            if ($null -ne (Get-SideText $CallerRepo $Side "$p/$n")) {
                return @{ RepoPath = $CallerRepo; RelPath = "$p/$n"; Ref = '(local)'; Kind = 'action' }
            }
        }
        return $null
    }
    if ($Uses -match '^([^/]+)/([^/@]+)(/[^@]*)?@(.+)$') {
        # Priorite a la copie figee : c'est la reference de ce qui tourne et ne doit pas changer
        $repoName = $Matches[2].ToLowerInvariant()
        $sub = if ($Matches[3]) { $Matches[3].Trim('/') } else { '' }
        $ref = $Matches[4]
        $repoPath = $script:Frozen[$repoName]
        if (-not $repoPath) { $repoPath = $script:Repos[$repoName] }
        if (-not $repoPath) { return $null }
        if ($sub -match '\.ya?ml$') { return @{ RepoPath = $repoPath; RelPath = $sub; Ref = $ref; Kind = 'workflow' } }
        foreach ($n in @('action.yml', 'action.yaml')) {
            $rp = if ($sub) { "$sub/$n" } else { $n }
            if ($null -ne (Get-SideText $repoPath $Side $rp)) {
                return @{ RepoPath = $repoPath; RelPath = $rp; Ref = $ref; Kind = 'action' }
            }
        }
    }
    return $null
}

function Get-Block([string[]]$Lines, [int]$Start) {
    # Lignes enfants (indentation superieure) de la ligne $Start
    $base = Get-Indent $Lines[$Start]
    $end = $Start + 1
    while ($end -lt $Lines.Count -and ($Lines[$end].Trim() -eq '' -or (Get-Indent $Lines[$end]) -gt $base)) { $end++ }
    return @{ From = $Start + 1; To = $end - 1 }
}

function Get-Children([string[]]$Lines, [int]$Start) {
    # Cles enfants directes de la ligne $Start -> index de ligne
    $b = Get-Block $Lines $Start
    $res = [ordered]@{}
    $childIndent = -1
    for ($i = $b.From; $i -le $b.To; $i++) {
        $l = $Lines[$i]
        if ($l.Trim() -eq '' -or $l.TrimStart().StartsWith('#')) { continue }
        $ind = Get-Indent $l
        if ($childIndent -lt 0) { $childIndent = $ind }
        if ($ind -eq $childIndent -and $l.Trim() -match '^([A-Za-z0-9_-]+):') { $res[$Matches[1]] = $i }
    }
    return $res
}

function Get-Interface([string]$Text) {
    # Interface d'un reusable workflow (on.workflow_call) ou d'une composite action
    $lines = $Text -split "`n"
    $itf = [pscustomobject]@{ Kind = ''; Inputs = @{}; DispatchInputs = @{}; Secrets = @{}; Outputs = @{} }
    $sections = [ordered]@{}
    for ($i = 0; $i -lt $lines.Count; $i++) {
        if ($lines[$i] -match '^\s+workflow_call:\s*$') { $itf.Kind = 'workflow'; $sections = Get-Children $lines $i; break }
    }
    if (-not $itf.Kind -and $Text -match '(?m)^(on|true):.*\bworkflow_call\b') { $itf.Kind = 'workflow' }
    if (-not $itf.Kind -and $Text -match '(?m)^runs:\s*$') {
        $itf.Kind = 'action'
        for ($i = 0; $i -lt $lines.Count; $i++) {
            if ($lines[$i] -match '^(inputs|outputs):\s*$') { $sections[$Matches[1]] = $i }
        }
    }
    for ($i = 0; $i -lt $lines.Count; $i++) {
        if ($lines[$i] -match '^\s+workflow_dispatch:\s*$') {
            $wd = Get-Children $lines $i
            if ($wd.Contains('inputs')) {
                foreach ($k in @((Get-Children $lines $wd['inputs']).Keys)) { $itf.DispatchInputs[$k] = $true }
            }
            break
        }
    }
    foreach ($s in @('inputs', 'secrets', 'outputs')) {
        if (-not $sections.Contains($s)) { continue }
        $target = switch ($s) { 'inputs' { $itf.Inputs } 'secrets' { $itf.Secrets } 'outputs' { $itf.Outputs } }
        $children = Get-Children $lines $sections[$s]
        foreach ($k in @($children.Keys)) {
            $b = Get-Block $lines $children[$k]
            $body = if ($b.To -ge $b.From) { ($lines[$b.From..$b.To]) -join "`n" } else { '' }
            $type = ''
            if ($body -match '(?m)^\s*type:\s*(\w+)') { $type = $Matches[1] }
            $target[$k] = [pscustomobject]@{
                Required   = [bool]($body -match '(?m)^\s*required:\s*true')
                HasDefault = [bool]($body -match '(?m)^\s*default:')
                Type       = $type
            }
        }
    }
    return $itf
}
```

### `Get-ReviewScope.ps1` (étape 1)

```powershell
#Requires -Version 5.1
<#
.SYNOPSIS
  Etape 1 : etat de chaque repo (ref de base, branche courante, modifications) et
  proposition du fichier base-refs.json, a faire confirmer par l'utilisateur.
.NOTES
  Lecture seule sur les repos. Ecrit uniquement dans -OutDir.
  base-refs.json : { "nom-du-repo": "origin/main", "repo-nouveau": "(aucune)" }
#>
param(
    [string]$Root = (Get-Location).Path,
    [string]$OutDir = (Join-Path (Get-Location).Path '_cicd-review')
)
$ErrorActionPreference = 'Stop'
. (Join-Path $PSScriptRoot '_common.ps1')
New-Item -ItemType Directory -Force -Path $OutDir | Out-Null
$refFile = Join-Path $OutDir 'base-refs.json'
Initialize-Review -Root $Root -BaseRefFile $refFile

$ciPaths = @('.github', '*.yml', '*.yaml', '*.ps1', '*.psm1', '*.props', '*.targets', '*.csproj', 'global.json', 'nuget.config')
$rows = foreach ($key in ($script:Repos.Keys | Sort-Object)) {
    $p = $script:Repos[$key]
    $base = $script:BaseRefs[$p]
    $branch = @(Invoke-Git $p @('rev-parse', '--abbrev-ref', 'HEAD'))[0]
    $dirty = @(Invoke-Git $p @('status', '--porcelain') | Where-Object { $_ }).Count
    $ahead = ''; $ci = ''
    if ($base) {
        $ahead = @(Invoke-Git $p @('rev-list', '--count', "$base..HEAD"))[0]
        $ci = @(Invoke-Git $p (@('diff', '--name-only', $base, '--') + $ciPaths) | Where-Object { $_ }).Count
    }
    $migr = @(Invoke-Git $p @('branch', '--list', 'chore/cicd-*', '--format=%(refname:short)') | Where-Object { $_ }) -join ', '
    [pscustomobject]@{
        Repo               = (Split-Path $p -Leaf)
        Base               = $(if ($base) { $base } else { '(aucune)' })
        BrancheCourante    = $branch
        NonCommites        = $dirty
        CommitsDepuisBase  = $ahead
        FichiersCIModifies = $ci
        BranchesMigration  = $migr
    }
}

$rows | Format-Table -AutoSize | Out-String -Width 250 | Write-Host
$rows | Export-Csv -LiteralPath (Join-Path $OutDir 'perimetre.csv') -NoTypeInformation -Encoding UTF8

if (-not (Test-Path -LiteralPath $refFile)) {
    $o = [ordered]@{}
    foreach ($r in $rows) { $o[$r.Repo] = $r.Base }
    $o | ConvertTo-Json | Set-Content -LiteralPath $refFile -Encoding UTF8
    Write-Host "Proposition ecrite dans $refFile : a faire confirmer par l'utilisateur avant la suite."
} else {
    Write-Host "base-refs.json existant utilise : $refFile"
}
```

### `Test-FrozenTemplates.ps1` (étapes 1 et 5)

```powershell
#Requires -Version 5.1
<#
.SYNOPSIS
  Garde-fou des templates existants NON MODIFIABLES (dossier existantTemplateNePasToucher).
  1) Premier lancement : prend une empreinte (SHA256) de chaque fichier -> frozen-snapshot.csv
  2) Lancements suivants : compare a l'empreinte (fichier modifie / ajoute / supprime = BLOQUANT)
  3) Si un repo du meme nom existe a la racine, compare ses fichiers a la copie figee
     (un ecart signifie que l'existant a ete modifie ailleurs = BLOQUANT a analyser)
.NOTES
  Lecture seule. Ecrit uniquement dans -OutDir.
#>
param(
    [string]$Root = (Get-Location).Path,
    [string]$OutDir = (Join-Path (Get-Location).Path '_cicd-review'),
    [string]$FrozenDir = ''
)
$ErrorActionPreference = 'Stop'
. (Join-Path $PSScriptRoot '_common.ps1')
Initialize-Review -Root $Root -FrozenDir $FrozenDir
New-Item -ItemType Directory -Force -Path $OutDir | Out-Null
if (-not (Test-Path -LiteralPath $script:FrozenDir)) { throw "Dossier introuvable : $($script:FrozenDir)" }

function Get-Snapshot([string]$Dir) {
    $map = @{}
    Get-ChildItem -LiteralPath $Dir -Recurse -File -Force |
        Where-Object { $_.FullName -notmatch '[\\/]\.git[\\/]' } |
        ForEach-Object { $map[(Get-RelPath $Dir $_.FullName) -replace '\\', '/'] = (Get-FileHash -LiteralPath $_.FullName -Algorithm SHA256).Hash }
    return $map
}

$snapFile = Join-Path $OutDir 'frozen-snapshot.csv'
$current = Get-Snapshot $script:FrozenDir
$rows = New-Object System.Collections.Generic.List[object]

if (-not (Test-Path -LiteralPath $snapFile)) {
    $current.GetEnumerator() | Sort-Object Name |
        ForEach-Object { [pscustomobject]@{ Fichier = $_.Name; Sha256 = $_.Value } } |
        Export-Csv -LiteralPath $snapFile -NoTypeInformation -Encoding UTF8
    Write-Host "Empreinte initiale creee : $snapFile ($($current.Count) fichiers)."
} else {
    $snap = @{}
    Import-Csv -LiteralPath $snapFile | ForEach-Object { $snap[$_.Fichier] = $_.Sha256 }
    foreach ($k in @($snap.Keys) + @($current.Keys) | Sort-Object -Unique) {
        if (-not $current.ContainsKey($k)) { $rows.Add([pscustomobject]@{ Severite = 'Bloquant'; Controle = 'COPIE_FIGEE'; Fichier = $k; Detail = 'Supprime depuis l''empreinte' }) }
        elseif (-not $snap.ContainsKey($k)) { $rows.Add([pscustomobject]@{ Severite = 'Bloquant'; Controle = 'COPIE_FIGEE'; Fichier = $k; Detail = 'Ajoute depuis l''empreinte' }) }
        elseif ($snap[$k] -ne $current[$k]) { $rows.Add([pscustomobject]@{ Severite = 'Bloquant'; Controle = 'COPIE_FIGEE'; Fichier = $k; Detail = 'Modifie depuis l''empreinte' }) }
    }
}

# Repo homonyme a la racine : ses fichiers doivent rester identiques a la copie figee
foreach ($name in @($script:Frozen.Keys)) {
    if (-not $script:Repos.ContainsKey($name)) { continue }
    $frozenPath = $script:Frozen[$name]
    $rootPath = $script:Repos[$name]
    $frozenSnap = Get-Snapshot $frozenPath
    foreach ($k in @($frozenSnap.Keys)) {
        $other = Join-Path $rootPath $k
        if (-not (Test-Path -LiteralPath $other -PathType Leaf)) {
            $rows.Add([pscustomobject]@{ Severite = 'Bloquant'; Controle = 'REPO_RACINE'; Fichier = "$name/$k"; Detail = 'Absent du repo a la racine (supprime ou deplace ?)' })
        } elseif ((Get-FileHash -LiteralPath $other -Algorithm SHA256).Hash -ne $frozenSnap[$k]) {
            $rows.Add([pscustomobject]@{ Severite = 'Bloquant'; Controle = 'REPO_RACINE'; Fichier = "$name/$k"; Detail = 'Different de la copie figee' })
        }
    }
}

$out = Join-Path $OutDir 'frozen-check.csv'
$rows | Export-Csv -LiteralPath $out -NoTypeInformation -Encoding UTF8
if ($rows.Count) {
    $rows | Format-Table -AutoSize | Out-String -Width 250 | Write-Host
    Write-Host "ATTENTION : $($rows.Count) ecart(s) sur les templates existants. Detail : $out"
} else {
    Write-Host "Templates existants intacts ($($current.Count) fichiers controles)."
}
```

### `Compare-WorkflowContracts.ps1` (étape 2)

```powershell
#Requires -Version 5.1
<#
.SYNOPSIS
  Compare le "contrat observable" des workflows entre l'ancien etat (ref de base) et le nouvel
  etat (working tree) de chaque repo, en suivant les reusable workflows et composite actions.
.NOTES
  - Lecture seule sur les repos : ecrit uniquement dans -Out.
  - Resolution des 'uses:' : d'abord la copie figee (existantTemplateNePasToucher), sinon un repo
    clone a la racine (cote ancien = sa ref de base, cote nouveau = son working tree).
    La ref (@v1, @main...) est seulement verifiee (existe-t-elle localement ?).
  - Heuristique : chaque ecart doit etre confirme a la main.
#>
param(
    [string]$Root = (Get-Location).Path,
    [string]$Out = (Join-Path (Get-Location).Path '_cicd-review/contracts'),
    [string]$BaseRef = '',
    [string]$BaseRefFile = '',
    [string]$FrozenDir = ''
)
$ErrorActionPreference = 'Stop'
. (Join-Path $PSScriptRoot '_common.ps1')
Initialize-Review -Root $Root -BaseRef $BaseRef -BaseRefFile $BaseRefFile -FrozenDir $FrozenDir
New-Item -ItemType Directory -Force -Path $Out | Out-Null

$DiffCategories = @('WorkflowFiles', 'WorkflowNames', 'Triggers', 'CheckNames', 'FrozenCalls', 'Secrets', 'Vars',
    'Environments', 'Permissions', 'RunsOn', 'Shells', 'Actions', 'UsesWith', 'RunLines', 'Ifs',
    'Concurrency', 'Timeouts', 'EnvKeys')

function New-Contract {
    $c = @{}
    foreach ($k in ($DiffCategories + @('Notes'))) {
        $c[$k] = New-Object 'System.Collections.Generic.SortedSet[string]' -ArgumentList ([StringComparer]::Ordinal)
    }
    return $c
}

function Add-Values($Set, [string]$Text, [string]$Pattern, [string]$Prefix = '') {
    foreach ($m in [regex]::Matches($Text, $Pattern)) { [void]$Set.Add($Prefix + $m.Groups[1].Value.Trim()) }
}

function Get-OnBlock([string]$Text) {
    $lines = $Text -split "`n"
    for ($i = 0; $i -lt $lines.Count; $i++) {
        if ($lines[$i] -match '^(on|"on"|''on''|true):\s*(.*)$') {
            $parts = New-Object System.Collections.Generic.List[string]
            if ($Matches[2].Trim()) { $parts.Add($Matches[2].Trim()) }
            for ($j = $i + 1; $j -lt $lines.Count; $j++) {
                $l = $lines[$j]
                if ($l.Trim() -eq '' -or $l.TrimStart().StartsWith('#')) { continue }
                if ((Get-Indent $l) -eq 0) { break }
                $parts.Add($l.TrimEnd())
            }
            return ($parts -join "`n")
        }
    }
    return '(aucun bloc on: trouve)'
}

function Add-ToContract($C, [string]$Text, [string]$RepoPath, [string]$Side, [string]$Origin, [int]$Depth, $Visited) {
    if ($Depth -gt 10) { [void]$C.Notes.Add("Profondeur max atteinte depuis $Origin"); return }
    Add-Values $C.Secrets $Text 'secrets\.([A-Za-z0-9_]+)'
    Add-Values $C.Vars $Text 'vars\.([A-Za-z0-9_]+)'
    Add-Values $C.Environments $Text '(?m)^\s*environment:[ \t]*(?:\n\s*name:[ \t]*)?[''"]?([^\s''"#]+)'
    foreach ($m in [regex]::Matches($Text, '(?m)^\s*(actions|attestations|checks|contents|deployments|discussions|id-token|issues|packages|pages|pull-requests|repository-projects|security-events|statuses):\s*(read|write|none)\b')) {
        [void]$C.Permissions.Add($m.Groups[1].Value + ': ' + $m.Groups[2].Value)
    }
    Add-Values $C.Permissions $Text '(?m)^\s*permissions:\s*(read-all|write-all|\{\s*\})' 'permissions: '
    Add-Values $C.RunsOn $Text '(?m)^\s*runs-on:\s*(.+)$'
    Add-Values $C.Shells $Text '(?m)^\s*shell:\s*(\S+)'
    Add-Values $C.Ifs $Text '(?m)^\s*-?\s*if:\s*(.+)$'
    Add-Values $C.Concurrency $Text '(?m)^\s*((?:group|cancel-in-progress):\s*.+)$'
    Add-Values $C.Concurrency $Text '(?m)^\s*(concurrency:\s*\S.*)$'
    Add-Values $C.Timeouts $Text '(?m)^\s*(timeout-minutes:\s*\S+)'
    Add-Values $C.EnvKeys $Text '(?m)^[ \t]+([A-Z][A-Z0-9_]{2,}):[ \t]'
    foreach ($r in Get-RunLines $Text) { [void]$C.RunLines.Add($r.Text) }

    foreach ($b in Get-UsesBlocks $Text) {
        [void]$C.Actions.Add($b.Uses)
        $p = if ($b.Params.Count) { ' | ' + ($b.Params -join ' ; ') } else { '' }
        [void]$C.UsesWith.Add($b.Uses + $p)
        $r = Resolve-Uses $b.Uses $RepoPath $Side
        if (-not $r) {
            if ($b.Uses -match '/\.github/workflows/') { [void]$C.Notes.Add("Reusable non resolu localement : $($b.Uses) (depuis $Origin)") }
            continue
        }
        if (Test-IsFrozen $r.RepoPath) { [void]$C.FrozenCalls.Add($b.Uses + $p) }
        if ($r.Ref -ne '(local)' -and -not (Test-RefExists $r.RepoPath $r.Ref)) {
            [void]$C.Notes.Add("Ref introuvable localement : $($b.Uses) (depuis $Origin)")
        }
        $key = "$Side|$($r.RepoPath)|$($r.RelPath)"
        if ($Visited.Contains($key)) { continue }
        [void]$Visited.Add($key)
        $t = Get-SideText $r.RepoPath $Side $r.RelPath
        if ($null -eq $t) {
            [void]$C.Notes.Add("Fichier introuvable : $($r.RelPath) dans $(Split-Path $r.RepoPath -Leaf) (cote $Side)")
            continue
        }
        $label = (Split-Path $r.RepoPath -Leaf) + '/' + $r.RelPath
        if (Test-IsFrozen $r.RepoPath) { $label = '[FIGE] ' + $label }
        Add-ToContract $C $t $r.RepoPath $Side "$Origin > $label" ($Depth + 1) $Visited
    }
}

function Add-CheckNames($C, [string]$Text, [string]$RepoPath, [string]$Side, [string]$Prefix, [int]$Depth) {
    # Noms de checks tels que GitHub les affiche : "job" ou "job appelant / job appele"
    if ($Depth -gt 10) { return }
    foreach ($j in Get-Jobs $Text) {
        $n = if ($j.Name) { $j.Name } else { $j.Id }
        $full = if ($Prefix) { "$Prefix / $n" } else { $n }
        if ($j.Uses) {
            $r = Resolve-Uses $j.Uses $RepoPath $Side
            if ($r) {
                $t = Get-SideText $r.RepoPath $Side $r.RelPath
                if ($null -ne $t) { Add-CheckNames $C $t $r.RepoPath $Side $full ($Depth + 1); continue }
            }
            [void]$C.CheckNames.Add("$full / (reusable non resolu)")
            continue
        }
        [void]$C.CheckNames.Add($full)
    }
}

function Add-Section($Md, [string]$Title, $Items) {
    if (-not $Items -or @($Items).Count -eq 0) { return }
    $Md.Add("### $Title"); $Md.Add('')
    foreach ($it in $Items) {
        if ($it.Contains("`n")) { $Md.Add('```yaml'); $Md.Add($it); $Md.Add('```') }
        else { $Md.Add('- `' + $it + '`') }
    }
    $Md.Add('')
}

$summary = New-Object System.Collections.Generic.List[object]
foreach ($key in ($script:Repos.Keys | Sort-Object)) {
    $repoPath = $script:Repos[$key]
    $repoName = Split-Path $repoPath -Leaf
    $contracts = @{}
    foreach ($side in @('old', 'new')) {
        $c = New-Contract
        $visited = New-Object 'System.Collections.Generic.HashSet[string]'
        foreach ($wf in Get-SideWorkflowFiles $repoPath $side) {
            $text = Get-SideText $repoPath $side $wf
            if ($null -eq $text) { continue }
            $file = Split-Path $wf -Leaf
            [void]$c.WorkflowFiles.Add($file)
            Add-Values $c.WorkflowNames $text '(?m)^name:\s*[''"]?(.*?)[''"]?\s*$' "$file :: "
            [void]$c.Triggers.Add("# $file`n" + (Get-OnBlock $text))
            Add-CheckNames $c $text $repoPath $side '' 0
            Add-ToContract $c $text $repoPath $side $file 0 $visited
        }
        $contracts[$side] = $c
    }
    if ($contracts.old.WorkflowFiles.Count -eq 0 -and $contracts.new.WorkflowFiles.Count -eq 0) { continue }

    $base = $script:BaseRefs[$repoPath]
    $md = New-Object System.Collections.Generic.List[string]
    $md.Add("# Contrat des workflows : $repoName"); $md.Add('')
    $md.Add("- Ancien : ``$(if ($base) { $base } else { '(aucune ref de base : repo nouveau ?)' })``")
    $md.Add('- Nouveau : working tree (branche courante)')
    $md.Add('- Retire = present avant, absent apres (regression potentielle)')
    $md.Add('- Ajoute = absent avant, present apres (nouvelle dependance ou nouveau comportement)'); $md.Add('')
    $row = [ordered]@{ Repo = $repoName; Base = $base }
    foreach ($k in $DiffCategories) {
        $old = $contracts.old[$k]; $new = $contracts.new[$k]
        $removed = @($old | Where-Object { -not $new.Contains($_) })
        $added = @($new | Where-Object { -not $old.Contains($_) })
        $row[$k] = "-$($removed.Count)/+$($added.Count)"
        if ($removed.Count -eq 0 -and $added.Count -eq 0) { continue }
        $md.Add("## $k"); $md.Add('')
        Add-Section $md 'Retire' $removed
        Add-Section $md 'Ajoute' $added
    }
    if ($contracts.new.Notes.Count) {
        $md.Add('## Notes de resolution (cote nouveau)'); $md.Add('')
        foreach ($n in $contracts.new.Notes) { $md.Add("- $n") }
        $md.Add('')
    }
    $md | Set-Content -LiteralPath (Join-Path $Out "$repoName.md") -Encoding UTF8
    foreach ($side in @('old', 'new')) {
        $o = [ordered]@{}
        foreach ($k in ($DiffCategories + @('Notes'))) { $o[$k] = @($contracts[$side][$k]) }
        $o | ConvertTo-Json -Depth 4 | Set-Content -LiteralPath (Join-Path $Out "$repoName.$side.json") -Encoding UTF8
    }
    $summary.Add([pscustomobject]$row)
}

$summary | Export-Csv -LiteralPath (Join-Path $Out '_summary.csv') -NoTypeInformation -Encoding UTF8
$summary | Format-Table Repo, Base, Triggers, CheckNames, FrozenCalls, Secrets, Environments, Permissions, Actions, RunLines -AutoSize |
    Out-String -Width 250 | Write-Host
Write-Host "Detail par repo : $Out\<repo>.md (format -retires/+ajoutes)"
```

### `Test-TemplateInterfaces.ps1` (étape 2)

```powershell
#Requires -Version 5.1
<#
.SYNOPSIS
  Verifie la coherence entre les templates (reusable workflows, composite actions) et leurs appelants,
  dans le working tree, y compris les appels vers les templates figes (existantTemplateNePasToucher) :
  - inputs/secrets passes mais non declares, requis mais non passes, types incompatibles
  - outputs lus (needs.<job>.outputs.<x>) mais non exposes par le template appele
  - inputs/secrets utilises dans un template mais non declares
.NOTES
  Lecture seule. Ecrit uniquement dans -Out. Heuristique : confirmer chaque resultat.
#>
param(
    [string]$Root = (Get-Location).Path,
    [string]$Out = (Join-Path (Get-Location).Path '_cicd-review/interfaces.csv'),
    [string]$FrozenDir = ''
)
$ErrorActionPreference = 'Stop'
. (Join-Path $PSScriptRoot '_common.ps1')
Initialize-Review -Root $Root -FrozenDir $FrozenDir
New-Item -ItemType Directory -Force -Path (Split-Path $Out) | Out-Null

$rows = New-Object System.Collections.Generic.List[object]
function Add-Finding($Sev, $Rule, $Repo, $File, $Line, $Detail) {
    $rows.Add([pscustomobject]@{ Severite = $Sev; Regle = $Rule; Repo = $Repo; Fichier = $File; Ligne = $Line; Detail = $Detail })
}
function Get-LineOf([string]$Text, [int]$Index) { return ($Text.Substring(0, $Index) -split "`n").Count }

# 1) Coherence interne des templates du working tree (les templates figes ne sont pas audites : non modifiables)
foreach ($repoPath in @($script:Repos.Values)) {
    $repoName = Split-Path $repoPath -Leaf
    foreach ($f in Get-YamlFiles $repoPath) {
        $text = Read-TextFile $f.FullName
        $rel = Get-RelPath $repoPath $f.FullName
        $itf = Get-Interface $text
        if (-not $itf.Kind) { continue }
        $seen = @{}
        foreach ($m in [regex]::Matches($text, '\binputs\.([A-Za-z0-9_-]+)')) {
            $n = $m.Groups[1].Value
            if ($seen.ContainsKey("i:$n")) { continue }
            $seen["i:$n"] = $true
            if (-not $itf.Inputs.ContainsKey($n) -and -not $itf.DispatchInputs.ContainsKey($n)) {
                Add-Finding 'Majeur' 'INPUT_NON_DECLARE' $repoName $rel (Get-LineOf $text $m.Index) "inputs.$n est utilise mais non declare : vaudra vide sans erreur"
            }
        }
        foreach ($m in [regex]::Matches($text, '\bsecrets\.([A-Za-z0-9_]+)')) {
            $n = $m.Groups[1].Value
            if ($n -eq 'GITHUB_TOKEN' -or $seen.ContainsKey("s:$n")) { continue }
            $seen["s:$n"] = $true
            if ($itf.Kind -eq 'action') {
                Add-Finding 'Bloquant' 'SECRET_DANS_ACTION' $repoName $rel (Get-LineOf $text $m.Index) "secrets.$n : le contexte secrets n'existe pas dans une composite action (passer par un input)"
            } elseif (-not $itf.Secrets.ContainsKey($n)) {
                Add-Finding 'A verifier' 'SECRET_NON_DECLARE' $repoName $rel (Get-LineOf $text $m.Index) "secrets.$n non declare dans workflow_call.secrets : ne fonctionne que si TOUS les appelants font secrets: inherit"
            }
        }
    }
}

# 2) Appelants -> templates (y compris figes)
foreach ($repoPath in @($script:Repos.Values)) {
    $repoName = Split-Path $repoPath -Leaf
    foreach ($f in Get-YamlFiles $repoPath) {
        $text = Read-TextFile $f.FullName
        $rel = Get-RelPath $repoPath $f.FullName
        foreach ($b in Get-UsesBlocks $text) {
            $r = Resolve-Uses $b.Uses $repoPath 'new'
            if (-not $r) {
                if ($b.Uses -match '/\.github/workflows/') {
                    Add-Finding 'A verifier' 'CIBLE_NON_RESOLUE' $repoName $rel $b.Line "$($b.Uses) : repo non clone localement, interface non verifiable"
                }
                continue
            }
            $t = Get-SideText $r.RepoPath 'new' $r.RelPath
            $target = "$(if (Test-IsFrozen $r.RepoPath) { '[FIGE] ' })$(Split-Path $r.RepoPath -Leaf)/$($r.RelPath)"
            if ($null -eq $t) { Add-Finding 'Bloquant' 'CIBLE_INTROUVABLE' $repoName $rel $b.Line "$($b.Uses) -> $target introuvable"; continue }
            $itf = Get-Interface $t
            $isWf = $itf.Kind -eq 'workflow'
            $sevCall = if ($isWf) { 'Bloquant' } else { 'Majeur' }   # GitHub rejette le run pour un workflow, avertit seulement pour une action
            $passedWith = @($b.Keys | Where-Object { $_ -like 'with.*' } | ForEach-Object { $_.Substring(5) })
            $passedSecrets = @($b.Keys | Where-Object { $_ -like 'secrets.*' } | ForEach-Object { $_.Substring(8) })
            $inherit = [bool]($b.Keys -contains 'secrets=inherit')

            foreach ($w in $passedWith) {
                if (-not $itf.Inputs.ContainsKey($w)) { Add-Finding $sevCall 'INPUT_INCONNU' $repoName $rel $b.Line "with.$w n'existe pas dans $target" }
            }
            foreach ($k in @($itf.Inputs.Keys)) {
                $inp = $itf.Inputs[$k]
                if ($inp.Required -and -not $inp.HasDefault -and $passedWith -notcontains $k) {
                    Add-Finding $sevCall 'INPUT_REQUIS_MANQUANT' $repoName $rel $b.Line "input requis '$k' de $target non fourni"
                }
            }
            foreach ($p in $b.Params) {
                if ($p -notmatch '^with\.([^=]+)=(.*)$') { continue }
                $k = $Matches[1]; $v = $Matches[2]
                if (-not $itf.Inputs.ContainsKey($k)) { continue }
                $type = $itf.Inputs[$k].Type
                if ($isWf -and $type -eq 'boolean' -and $v -match '^[''"](true|false)[''"]$') {
                    Add-Finding 'Bloquant' 'TYPE_INPUT' $repoName $rel $b.Line "with.$k = $v est une chaine, l'input de $target est boolean"
                }
                if ($isWf -and $type -eq 'number' -and $v -match '^[''"]\d+[''"]$') {
                    Add-Finding 'Bloquant' 'TYPE_INPUT' $repoName $rel $b.Line "with.$k = $v est une chaine, l'input de $target est number"
                }
            }
            if ($isWf) {
                foreach ($s in $passedSecrets) {
                    if (-not $itf.Secrets.ContainsKey($s)) { Add-Finding 'Bloquant' 'SECRET_INCONNU' $repoName $rel $b.Line "secrets.$s n'est pas declare dans $target" }
                }
                if (-not $inherit) {
                    foreach ($k in @($itf.Secrets.Keys)) {
                        if ($itf.Secrets[$k].Required -and $passedSecrets -notcontains $k) {
                            Add-Finding 'Bloquant' 'SECRET_REQUIS_MANQUANT' $repoName $rel $b.Line "secret requis '$k' de $target non fourni (et pas de secrets: inherit)"
                        }
                    }
                } else {
                    Add-Finding 'Info' 'SECRETS_INHERIT' $repoName $rel $b.Line "secrets: inherit vers $target : le template recoit TOUS les secrets de l'appelant"
                }
            }
        }

        # Outputs de reusable workflows lus par l'appelant
        $jobItf = @{}
        foreach ($j in Get-Jobs $text) {
            if (-not $j.Uses) { continue }
            $r = Resolve-Uses $j.Uses $repoPath 'new'
            if (-not $r) { continue }
            $t = Get-SideText $r.RepoPath 'new' $r.RelPath
            if ($null -ne $t) { $jobItf[$j.Id] = Get-Interface $t }
        }
        foreach ($m in [regex]::Matches($text, 'needs\.([A-Za-z0-9_-]+)\.outputs\.([A-Za-z0-9_-]+)')) {
            $jid = $m.Groups[1].Value; $o = $m.Groups[2].Value
            if ($jobItf.ContainsKey($jid) -and -not $jobItf[$jid].Outputs.ContainsKey($o)) {
                Add-Finding 'Majeur' 'OUTPUT_INCONNU' $repoName $rel (Get-LineOf $text $m.Index) "needs.$jid.outputs.$o : le template appele n'expose pas cet output (vaudra vide)"
            }
        }
    }
}

$order = @{ 'Bloquant' = 0; 'Majeur' = 1; 'A verifier' = 2; 'Mineur' = 3; 'Info' = 4 }
$rows | Sort-Object @{ Expression = { $order[$_.Severite] } }, Repo, Fichier, Ligne |
    Export-Csv -LiteralPath $Out -NoTypeInformation -Encoding UTF8
$rows | Group-Object Severite, Regle | Sort-Object Count -Descending | Format-Table Count, Name -AutoSize | Out-String | Write-Host
Write-Host "Detail : $Out"
```

### `Find-WorkflowSmells.ps1` (étape 2)

```powershell
#Requires -Version 5.1
<#
.SYNOPSIS
  Detecte des motifs a risque dans les workflows et composite actions du working tree :
  injection, bash/pwsh melanges, codes de sortie ignores en pwsh, refs de templates par branche,
  actions non epinglees, cancel-in-progress sur deploiement, erreurs masquees...
.NOTES
  Lecture seule. Ecrit uniquement dans -Out. Heuristique : confirmer chaque resultat.
  Les templates figes (existantTemplateNePasToucher) ne sont pas analyses : non modifiables.
#>
param(
    [string]$Root = (Get-Location).Path,
    [string]$Out = (Join-Path (Get-Location).Path '_cicd-review/smells.csv'),
    [string]$FrozenDir = ''
)
$ErrorActionPreference = 'Stop'
. (Join-Path $PSScriptRoot '_common.ps1')
Initialize-Review -Root $Root -FrozenDir $FrozenDir
New-Item -ItemType Directory -Force -Path (Split-Path $Out) | Out-Null

$rows = New-Object System.Collections.Generic.List[object]
function Add-Smell($Sev, $Rule, $Repo, $File, $Line, $Text, $Hint) {
    $rows.Add([pscustomobject]@{ Severite = $Sev; Regle = $Rule; Repo = $Repo; Fichier = $File; Ligne = $Line; Extrait = "$Text".Trim(); Conseil = $Hint })
}
$native = '(?i)(^|[\s;|&(])(dotnet|az|git|docker|kubectl|helm|nuget|npm|gh|terraform|bicep)(\.exe)?\s'

foreach ($repoPath in @($script:Repos.Values)) {
    $repoName = Split-Path $repoPath -Leaf
    foreach ($f in Get-YamlFiles $repoPath) {
        $rel = Get-RelPath $repoPath $f.FullName
        $text = Read-TextFile $f.FullName
        $lines = $text -split "`n"
        $isWorkflow = $f.DirectoryName -match '[\\/]workflows$'
        $defaultPwsh = ($text -match '(?m)^\s*runs-on:.*windows') -or
                       ($text -match 'defaults:\s*\n\s+run:\s*\n(?:[ \t]+\S.*\n)*?[ \t]+shell:\s*(pwsh|powershell)')

        if ($isWorkflow -and $text -notmatch '(?m)^\s*permissions:') {
            Add-Smell 'Mineur' 'NO_PERMISSIONS' $repoName $rel 1 '(fichier)' 'Aucun bloc permissions : le GITHUB_TOKEN prend les droits par defaut du repo/org.'
        }

        for ($i = 0; $i -lt $lines.Count; $i++) {
            $l = $lines[$i]; $n = $i + 1
            if ($l -match '^\s*#') { continue }

            if ($l -match '^\s*pull_request_target\s*:?') {
                Add-Smell 'Bloquant' 'PR_TARGET' $repoName $rel $n $l 'pull_request_target s''execute avec les secrets sur du code de PR : a justifier ou retirer.'
            }
            if ($l -match '^\s*-?\s*uses:\s*[''"]?([^\s''"#]+)') {
                $u = $Matches[1]
                if ($u -notmatch '^(\./|docker://)' -and $u -match '^([^/]+)/([^/@]+)[^@]*@(.+)$') {
                    $target = $Matches[2].ToLowerInvariant(); $ref = $Matches[3]
                    if ($script:Repos.ContainsKey($target) -or $script:Frozen.ContainsKey($target)) {
                        if ($ref -match '^(main|master|develop)$' -or $ref -match '/') {
                            Add-Smell 'Majeur' 'TEMPLATE_REF_BRANCHE' $repoName $rel $n $l "Template interne reference par une branche ($ref) : utiliser un tag de version avant merge."
                        }
                    } elseif ($ref -notmatch '^[0-9a-f]{40}$') {
                        Add-Smell 'Mineur' 'ACTION_NON_EPINGLEE' $repoName $rel $n $l 'Action tierce non epinglee par SHA.'
                    }
                }
            }
            if ($l -match 'cancel-in-progress:\s*true' -and $text -match '(?m)^\s*environment:') {
                Add-Smell 'Majeur' 'CANCEL_DEPLOIEMENT' $repoName $rel $n $l 'cancel-in-progress dans un fichier avec environment : un deploiement peut etre interrompu en plein milieu.'
            }
            if ($l -match 'continue-on-error:\s*true') {
                Add-Smell 'A verifier' 'ERREUR_MASQUEE' $repoName $rel $n $l 'Erreur masquee : verifier que l''ancien workflow faisait pareil.'
            }
            if ($l -match '::set-output|::save-state|::set-env|::add-path') {
                Add-Smell 'Mineur' 'COMMANDE_DEPRECIEE' $repoName $rel $n $l 'Commande de workflow depreciee : utiliser $GITHUB_OUTPUT / $GITHUB_ENV.'
            }

            if ($l -notmatch '^(\s*-?\s*)run:\s*(.*)$') { continue }
            $keyIndent = $Matches[1].Length
            $inline = $Matches[2].Trim()
            if ($inline -eq '') { continue }

            # Contenu du script
            $content = New-Object System.Collections.Generic.List[object]
            $last = $i
            if ($inline -notmatch '^[|>][-+]?$') {
                $content.Add([pscustomobject]@{ N = $n; T = $inline })
            } else {
                for ($j = $i + 1; $j -lt $lines.Count; $j++) {
                    if ($lines[$j].Trim() -eq '') { continue }
                    if ((Get-Indent $lines[$j]) -le $keyIndent) { break }
                    $content.Add([pscustomobject]@{ N = $j + 1; T = $lines[$j] })
                    $last = $j
                }
            }

            # Shell du step : 'shell:' dans le step, sinon defaut du fichier (defaults / runner windows)
            $stepStart = $i
            if ($l -notmatch '^\s*-\s') {
                for ($k = $i - 1; $k -ge 0; $k--) {
                    if ($lines[$k].Trim() -eq '') { continue }
                    if ((Get-Indent $lines[$k]) -lt $keyIndent) { $stepStart = $k; break }
                }
            }
            $stepIndent = Get-Indent $lines[$stepStart]
            $shell = ''
            for ($k = $stepStart; $k -lt $lines.Count; $k++) {
                if ($k -gt $stepStart -and $lines[$k].Trim() -ne '' -and (Get-Indent $lines[$k]) -le $stepIndent) { break }
                if ($k -gt $i -and $k -le $last) { continue }   # ignorer le contenu du script
                if ($lines[$k] -match '^\s*-?\s*shell:\s*(\S+)') { $shell = $Matches[1] }
            }
            $isPwsh = if ($shell) { $shell -match '^(pwsh|powershell)' } else { $defaultPwsh }

            $nativeCount = 0; $hasExitCheck = $false
            foreach ($c in $content) {
                $t = $c.T
                if ($t -match '\$\{\{\s*(github\.event\.|github\.head_ref|inputs\.)') {
                    Add-Smell 'Majeur' 'INJECTION' $repoName $rel $c.N $t 'Expression interpolee dans le script : passer la valeur par env: puis lire $env:X (pwsh) ou "$X" (bash).'
                }
                if ($isPwsh -and $t -match '\$\{?GITHUB_(OUTPUT|ENV|STEP_SUMMARY|PATH)\b') {
                    Add-Smell 'Bloquant' 'VAR_BASH_EN_PWSH' $repoName $rel $c.N $t 'En pwsh il faut $env:GITHUB_OUTPUT (syntaxe bash ici : variable vide, sortie perdue).'
                }
                if (-not $isPwsh -and $t -match '\$env:GITHUB_') {
                    Add-Smell 'Bloquant' 'VAR_PWSH_EN_BASH' $repoName $rel $c.N $t 'Syntaxe pwsh dans un step bash.'
                }
                if ($t -match $native) { $nativeCount++ }
                if ($t -match 'LASTEXITCODE|PSNativeCommandUseErrorActionPreference') { $hasExitCheck = $true }
            }
            if ($isPwsh -and $nativeCount -ge 2 -and -not $hasExitCheck) {
                Add-Smell 'Majeur' 'PWSH_CODE_SORTIE' $repoName $rel $n "($nativeCount commandes natives)" 'En pwsh, seul le code de sortie de la DERNIERE commande native fait echouer le step : tester $LASTEXITCODE apres chaque commande ou activer $PSNativeCommandUseErrorActionPreference = $true.'
            }
            $i = $last
        }
    }
}

$order = @{ 'Bloquant' = 0; 'Majeur' = 1; 'A verifier' = 2; 'Mineur' = 3; 'Info' = 4 }
$rows | Sort-Object @{ Expression = { $order[$_.Severite] } }, Repo, Fichier, Ligne |
    Export-Csv -LiteralPath $Out -NoTypeInformation -Encoding UTF8
$rows | Group-Object Severite, Regle | Sort-Object Count -Descending | Format-Table Count, Name -AutoSize | Out-String | Write-Host
Write-Host "Detail : $Out"
```

### `Compare-DotnetPackages.ps1` (étape 2)

```powershell
#Requires -Version 5.1
<#
.SYNOPSIS
  Compare les versions NuGet resolues (directes + transitives) entre l'ancien etat (ref de base,
  clone isole) et le nouvel etat (working tree), pour chaque repo dont les fichiers de build .NET
  ont change (csproj, props, targets, global.json, nuget.config, packages.lock.json).
.NOTES
  - L'ancien etat est un clone local dans -Work, jamais le repo d'origine.
  - Lance dotnet restore : cree/actualise les dossiers obj/ (ignores par git) du working tree.
  - Necessite le SDK .NET 10 et l'acces aux feeds NuGet du poste.
  - -Repo permet de forcer la liste des repos a comparer.
#>
param(
    [string]$Root = (Get-Location).Path,
    [string]$Work = (Join-Path (Get-Location).Path '_cicd-review/dotnet'),
    [string]$BaseRef = '',
    [string]$BaseRefFile = '',
    [string[]]$Repo = @()
)
$ErrorActionPreference = 'Stop'
. (Join-Path $PSScriptRoot '_common.ps1')
Initialize-Review -Root $Root -BaseRef $BaseRef -BaseRefFile $BaseRefFile
New-Item -ItemType Directory -Force -Path $Work | Out-Null
$WorkFull = (Resolve-Path -LiteralPath $Work).Path
$buildFiles = '(?i)(\.csproj|\.props|\.targets|global\.json|nuget\.config|packages\.lock\.json)$'
$exclude = '[\\/](bin|obj|node_modules|\.git)[\\/]'

function Invoke-Dotnet([string]$WorkDir, [string[]]$DotnetArgs) {
    $ErrorActionPreference = 'Continue'
    Push-Location -LiteralPath $WorkDir
    try { $out = & dotnet @DotnetArgs 2>&1 | ForEach-Object { "$_" } } finally { Pop-Location }
    return [pscustomobject]@{ Code = $LASTEXITCODE; Output = @($out) }
}

function Get-Entries([string]$SideRoot) {
    $sln = @(Get-ChildItem -LiteralPath $SideRoot -Recurse -File -ErrorAction SilentlyContinue |
        Where-Object { $_.Extension -in '.sln', '.slnx' -and $_.FullName -notmatch $exclude })
    if ($sln.Count) { return @($sln | ForEach-Object { Get-RelPath $SideRoot $_.FullName }) }
    return @(Get-ChildItem -LiteralPath $SideRoot -Recurse -File -Filter '*.csproj' -ErrorAction SilentlyContinue |
        Where-Object { $_.FullName -notmatch $exclude } | ForEach-Object { Get-RelPath $SideRoot $_.FullName })
}

function Get-PackageMap([string]$SideRoot, [string]$Entry) {
    $map = @{}
    $r = Invoke-Dotnet $SideRoot @('restore', $Entry, '--nologo')
    if ($r.Code -ne 0) { $map["__RESTORE_ECHEC__ $Entry"] = ($r.Output | Select-Object -Last 20) -join "`n"; return $map }
    $r = Invoke-Dotnet $SideRoot @('list', $Entry, 'package', '--include-transitive', '--format', 'json')
    $text = $r.Output -join "`n"
    $start = $text.IndexOf('{')
    if ($r.Code -ne 0 -or $start -lt 0) { $map["__LIST_ECHEC__ $Entry"] = ($r.Output | Select-Object -Last 20) -join "`n"; return $map }
    $json = $text.Substring($start) | ConvertFrom-Json
    foreach ($p in $json.projects) {
        $proj = (Get-RelPath $SideRoot $p.path) -replace '\\', '/'
        foreach ($fw in $p.frameworks) {
            foreach ($pkg in $fw.topLevelPackages) { if ($pkg) { $map["$proj`t$($fw.framework)`t$($pkg.id)"] = "$($pkg.resolvedVersion) (direct)" } }
            foreach ($pkg in $fw.transitivePackages) { if ($pkg) { $map["$proj`t$($fw.framework)`t$($pkg.id)"] = "$($pkg.resolvedVersion) (transitif)" } }
        }
    }
    return $map
}

$summary = New-Object System.Collections.Generic.List[object]
foreach ($key in ($script:Repos.Keys | Sort-Object)) {
    $repoPath = $script:Repos[$key]
    $name = Split-Path $repoPath -Leaf
    if ($Repo.Count -and ($Repo -notcontains $name)) { continue }
    $base = $script:BaseRefs[$repoPath]
    if (-not $base) { Write-Host "[$name] pas de ref de base : ignore"; continue }

    $changed = @(Invoke-Git $repoPath @('diff', '--name-only', $base, '--')) +
               @(Invoke-Git $repoPath @('ls-files', '--others', '--exclude-standard'))
    $changedBuild = @($changed | Where-Object { $_ -and $_ -match $buildFiles })
    if (-not $Repo.Count -and $changedBuild.Count -eq 0) { continue }
    Write-Host "[$name] comparaison des packages ($($changedBuild.Count) fichier(s) de build modifie(s))..."

    $sha = @(Invoke-Git $repoPath @('rev-parse', "$base^{commit}"))[0]
    $baseDir = Join-Path (Join-Path $WorkFull $name) 'base'
    if (Test-Path -LiteralPath $baseDir) {
        if (-not $baseDir.StartsWith($WorkFull, [StringComparison]::OrdinalIgnoreCase)) { throw "Chemin inattendu : $baseDir" }
        Remove-Item -LiteralPath $baseDir -Recurse -Force
    }
    $null = Invoke-Git $WorkFull @('clone', '--quiet', '--no-checkout', '--', $repoPath, $baseDir)
    if (-not (Test-Path (Join-Path $baseDir '.git'))) { Write-Warning "[$name] clone impossible"; continue }
    $null = Invoke-Git $baseDir @('checkout', '--quiet', '--detach', $sha)

    $maps = @{}
    foreach ($side in @(@{ N = 'old'; Dir = $baseDir }, @{ N = 'new'; Dir = $repoPath })) {
        $m = @{}
        foreach ($e in Get-Entries $side.Dir) {
            $part = Get-PackageMap $side.Dir $e
            foreach ($k in @($part.Keys)) { $m[$k] = $part[$k] }
        }
        $maps[$side.N] = $m
    }

    $md = New-Object System.Collections.Generic.List[string]
    $md.Add("# Packages NuGet resolus : $name"); $md.Add('')
    $md.Add("- Ancien : ``$base`` ($sha), clone dans ``$baseDir``")
    $md.Add('- Nouveau : working tree')
    $md.Add("- Fichiers de build modifies : $($changedBuild -join ', ')"); $md.Add('')
    $failures = 0
    foreach ($side in @('old', 'new')) {
        foreach ($k in @($maps[$side].Keys | Where-Object { $_ -like '__*' })) {
            $failures++
            $md.Add("**ECHEC cote $side : $k**"); $md.Add('```'); $md.Add($maps[$side][$k]); $md.Add('```'); $md.Add('')
        }
    }
    $md.Add('| Projet | TFM | Package | Avant | Apres |'); $md.Add('|---|---|---|---|---|')
    $diffCount = 0
    $allKeys = @($maps['old'].Keys) + @($maps['new'].Keys) | Where-Object { $_ -notlike '__*' } | Sort-Object -Unique
    foreach ($k in $allKeys) {
        $o = $maps['old'][$k]; $nv = $maps['new'][$k]
        if ($o -eq $nv) { continue }
        $diffCount++
        $p = $k -split "`t"
        $md.Add("| $($p[0]) | $($p[1]) | $($p[2]) | $(if ($o) { $o } else { '-' }) | $(if ($nv) { $nv } else { '-' }) |")
    }
    if ($diffCount -eq 0) { $md.Add('| (aucune difference) | | | | |') }
    $md | Set-Content -LiteralPath (Join-Path $WorkFull "$name.md") -Encoding UTF8
    $summary.Add([pscustomobject]@{ Repo = $name; Base = $base; Differences = $diffCount; Echecs = $failures })
}

$summary | Format-Table -AutoSize | Out-String | Write-Host
$summary | Export-Csv -LiteralPath (Join-Path $WorkFull '_summary.csv') -NoTypeInformation -Encoding UTF8
```

### `Test-GitHubPrerequisites.ps1` (étape 4, uniquement avec mon accord)

```powershell
#Requires -Version 5.1
<#
.SYNOPSIS
  Verifie cote GitHub, en LECTURE SEULE via gh, que ce que les nouveaux workflows utilisent existe :
  secrets, variables, environments, checks requis par la protection de branche / rulesets,
  actions autorisees, acces des autres repos aux repos de templates.
.NOTES
  A lancer UNIQUEMENT avec l'accord explicite de l'utilisateur (utilise son authentification gh).
  N'appelle que des endpoints GET. Ne lit jamais la valeur d'un secret (l'API ne la renvoie pas).
  Prerequis : Compare-WorkflowContracts.ps1 deja execute (lit contracts/<repo>.new.json).
#>
param(
    [string]$Root = (Get-Location).Path,
    [string]$Contracts = (Join-Path (Get-Location).Path '_cicd-review/contracts'),
    [string]$Out = (Join-Path (Get-Location).Path '_cicd-review/github-prerequis.md'),
    [string]$FrozenDir = ''
)
$ErrorActionPreference = 'Stop'
. (Join-Path $PSScriptRoot '_common.ps1')
Initialize-Review -Root $Root -FrozenDir $FrozenDir
if (-not (Get-Command gh -ErrorAction SilentlyContinue)) { throw 'gh CLI introuvable.' }

function Get-GhJson([string]$ApiPath) {
    $ErrorActionPreference = 'Continue'
    $res = & gh api $ApiPath 2>$null
    if ($LASTEXITCODE -ne 0 -or -not $res) { return $null }
    return ((@($res) -join "`n") | ConvertFrom-Json)
}
function Add-Names($Set, [string]$ApiPath, [string]$Prop, $Unreadable) {
    $r = Get-GhJson $ApiPath
    if ($null -eq $r) { $Unreadable.Add($ApiPath); return }
    foreach ($x in $r.$Prop) { if ($x) { [void]$Set.Add($x.name) } }
}
function Add-List($Md, [string]$Title, $Items, [string]$Ok) {
    $Md.Add("### $Title")
    if (@($Items).Count -eq 0) { $Md.Add("- $Ok") } else { foreach ($i in $Items) { $Md.Add("- $i") } }
    $Md.Add('')
}

$md = New-Object System.Collections.Generic.List[string]
$md.Add('# Prerequis GitHub des nouveaux workflows (lecture seule)'); $md.Add('')
$md.Add("Genere le $(Get-Date -Format 'yyyy-MM-dd HH:mm'). Tout element signale est a traiter AVANT merge.")
$md.Add('Limites : noms de secrets remappes a l''appel, checks de matrice et environments dynamiques sont a confirmer a la main.'); $md.Add('')
$templateRepos = New-Object 'System.Collections.Generic.HashSet[string]' ([StringComparer]::OrdinalIgnoreCase)

foreach ($key in ($script:Repos.Keys | Sort-Object)) {
    $repoPath = $script:Repos[$key]
    $name = Split-Path $repoPath -Leaf
    $jsonPath = Join-Path $Contracts "$name.new.json"
    if (-not (Test-Path -LiteralPath $jsonPath)) { continue }
    $c = Get-Content -LiteralPath $jsonPath -Raw -Encoding UTF8 | ConvertFrom-Json
    $url = @(Invoke-Git $repoPath @('remote', 'get-url', 'origin'))[0]
    if ("$url" -notmatch 'github\.com[:/]([^/]+)/([^/]+?)(\.git)?/?$') {
        $md.Add("## $name"); $md.Add('- Remote origin GitHub introuvable : non verifie'); $md.Add(''); continue
    }
    $owner = $Matches[1]; $slug = "$owner/$($Matches[2])"
    $md.Add("## $name ($slug)"); $md.Add('')
    $unreadable = New-Object System.Collections.Generic.List[string]

    # Environments
    $envs = @()
    $e = Get-GhJson "repos/$slug/environments?per_page=100"
    if ($e) { $envs = @($e.environments | ForEach-Object { $_.name }) } else { $unreadable.Add("repos/$slug/environments") }

    # Secrets et variables (repo, organisation partages avec le repo, environments)
    $secrets = New-Object 'System.Collections.Generic.HashSet[string]' ([StringComparer]::OrdinalIgnoreCase)
    $vars = New-Object 'System.Collections.Generic.HashSet[string]' ([StringComparer]::OrdinalIgnoreCase)
    Add-Names $secrets "repos/$slug/actions/secrets?per_page=100" 'secrets' $unreadable
    Add-Names $secrets "repos/$slug/actions/organization-secrets?per_page=100" 'secrets' $unreadable
    Add-Names $vars "repos/$slug/actions/variables?per_page=100" 'variables' $unreadable
    Add-Names $vars "repos/$slug/actions/organization-variables?per_page=100" 'variables' $unreadable
    foreach ($en in $envs) {
        $enc = [uri]::EscapeDataString($en)
        Add-Names $secrets "repos/$slug/environments/$enc/secrets?per_page=100" 'secrets' $unreadable
        Add-Names $vars "repos/$slug/environments/$enc/variables?per_page=100" 'variables' $unreadable
    }
    $missingSecrets = @($c.Secrets | Where-Object { $_ -and $_ -ne 'GITHUB_TOKEN' -and -not $secrets.Contains($_) })
    $missingVars = @($c.Vars | Where-Object { $_ -and -not $vars.Contains($_) })
    $missingEnvs = @($c.Environments | Where-Object { $_ -and $_ -notmatch '\$\{\{' -and $envs -notcontains $_ } |
        ForEach-Object { "$_ : n'existe pas, GitHub le creera au premier run SANS regle de protection" })
    $dynEnvs = @($c.Environments | Where-Object { $_ -match '\$\{\{' } |
        ForEach-Object { "$_ : nom dynamique, verifier chaque valeur possible. Existants : $($envs -join ', ')" })

    # Checks requis (protection classique + rulesets) vs checks produits par les nouveaux workflows
    $required = New-Object System.Collections.Generic.List[string]
    $repoInfo = Get-GhJson "repos/$slug"
    if ($repoInfo) {
        $b = $repoInfo.default_branch
        $prot = Get-GhJson "repos/$slug/branches/$b/protection"
        if ($prot -and $prot.required_status_checks) {
            foreach ($x in $prot.required_status_checks.contexts) { if ($x) { $required.Add($x) } }
        } elseif (-not $prot) { $unreadable.Add("repos/$slug/branches/$b/protection (absente ou non lisible)") }
        $rules = Get-GhJson "repos/$slug/rules/branches/$b"
        foreach ($rule in $rules) {
            if ($rule -and $rule.type -eq 'required_status_checks') {
                foreach ($x in $rule.parameters.required_status_checks) { if ($x) { $required.Add($x.context) } }
            }
        }
    }
    $produced = @($c.CheckNames)
    $missingChecks = @($required | Sort-Object -Unique | Where-Object { $produced -notcontains $_ } |
        ForEach-Object { "$_ : requis mais plus produit (PR bloquees) - noms produits : $($produced -join ' ; ')" })

    # Politique d'actions autorisees
    $blocked = @()
    $perm = Get-GhJson "repos/$slug/actions/permissions"
    $thirdParty = @($c.Actions | Where-Object { $_ -notmatch '^(\./|docker://)' -and ($_ -split '/')[0] -ne $owner })
    if ($perm -and $perm.allowed_actions -eq 'local_only') {
        $blocked = $thirdParty
    } elseif ($perm -and $perm.allowed_actions -eq 'selected') {
        $sel = Get-GhJson "repos/$slug/actions/permissions/selected-actions"
        foreach ($a in $thirdParty) {
            $aOwner = ($a -split '/')[0]
            if ($sel -and $sel.github_owned_allowed -and $aOwner -in @('actions', 'github')) { continue }
            $ok = $false
            if ($sel) { foreach ($p in $sel.patterns_allowed) { if ($p -and ($a -like $p -or ($a -split '@')[0] -like $p)) { $ok = $true; break } } }
            if (-not $ok) { $blocked += "$a (verifier aussi l'option 'createurs verifies' et la politique de l'organisation)" }
        }
    }

    # Repos de templates appeles (internes, clones ou figes)
    foreach ($a in @($c.Actions)) {
        if ($a -match '^([^/]+)/([^/@]+)' -and $Matches[1] -eq $owner) {
            $t = $Matches[2]
            if ($script:Repos.ContainsKey($t.ToLowerInvariant()) -or $script:Frozen.ContainsKey($t.ToLowerInvariant())) { [void]$templateRepos.Add("$owner/$t") }
        }
    }

    Add-List $md 'Secrets utilises mais introuvables' $missingSecrets 'OK'
    Add-List $md 'Variables utilisees mais introuvables' $missingVars 'OK'
    Add-List $md 'Environments' (@($missingEnvs) + @($dynEnvs)) 'OK'
    Add-List $md 'Checks requis non produits' $missingChecks 'OK (ou aucun check requis lisible)'
    Add-List $md 'Actions potentiellement bloquees par la politique' $blocked 'OK'
    Add-List $md 'Endpoints non lisibles (droits insuffisants ?) : verifier a la main' $unreadable 'Aucun'
}

$md.Add('## Acces aux repos de templates'); $md.Add('')
foreach ($t in $templateRepos) {
    $info = Get-GhJson "repos/$t"
    $acc = Get-GhJson "repos/$t/actions/permissions/access"
    $vis = if ($info) { $info.visibility } else { '?' }
    $lvl = if ($acc) { $acc.access_level } else { '?' }
    $flag = ''
    if ($vis -ne 'public' -and $lvl -notin @('organization', 'enterprise')) { $flag = ' -> A CORRIGER : les autres repos ne pourront pas appeler ces templates' }
    $md.Add("- $t : visibilite=$vis, acces Actions=$lvl$flag")
}
if ($templateRepos.Count -eq 0) { $md.Add('- Aucun repo de templates interne detecte') }

$md | Set-Content -LiteralPath $Out -Encoding UTF8
Write-Host "Rapport : $Out"
```

**Commence maintenant par l'ÉTAPE 1.**
