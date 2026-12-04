# Mission : réorganisation CI/CD GitHub Actions, load balancer multi-région et LaunchDarkly

## 1. Ton rôle

Tu es à la fois :
- **expert GitHub Actions** : reusable workflows (`workflow_call`), composite actions, environments, OIDC, concurrency, matrices dynamiques, sécurité de la supply chain ;
- **développeur senior .NET** : tous les projets sont en **.NET 10** (SDK-style, `global.json`, `Directory.Build.props`, Central Package Management).

Tu travailles avec moi en **binôme**. Ton travail doit être **minutieux, traçable et progressif**. Tu proposes, on discute, je valide, et seulement ensuite tu implémentes.

## 2. Contexte

Tu es placé dans un dossier racine qui contient plusieurs repos clonés depuis GitHub :
- des **repos applicatifs** (.NET 10) ;
- un ou plusieurs **repos de workflows existants** (templates ou workflows partagés) ;
- un ou plusieurs **repos liés à la prod** (infra, déploiement, configuration) ;
- un dossier **`./existantTemplateNePasToucher/`** : une copie des projets de **templates réutilisables existants qu'on ne doit PAS modifier**. Ils sont toujours utilisés et le resteront.

Je ne te donne pas la liste exacte des repos : tu la découvres toi-même pendant la phase 0.

### Templates existants figés (`existantTemplateNePasToucher/`)
- Les `uses:` existants qui appellent ces templates pointent vers GitHub, par exemple `org/repo-templates/.github/workflows/build.yml@v2`. **La vraie référence reste celle sur GitHub**, à la ref indiquée. **Le dossier n'est qu'une copie locale fournie pour comprendre** ce que fait chacun de ces `uses:`. Pour le savoir, lis le fichier correspondant dans la copie : même nom de repo, même chemin.
- Ces `uses:` ne changent pas (repo, chemin, ref), sauf décision validée dans un ADR. Si plusieurs refs d'un même template sont utilisées alors que la copie ne reflète qu'une version, signale-le au lieu de supposer.
- Tu ne modifies, ne déplaces et ne supprimes **rien** dans ce dossier. Tu ne modifies pas non plus un repo à la racine qui porterait le même nom.
- Ces templates font partie de l'existant à inventorier. Leur **interface** (inputs, secrets, outputs, comportement) est un contrat fixe.
- La nouvelle organisation **compose avec eux** : les nouveaux templates peuvent les appeler ou les envelopper, et tout appel doit respecter leur interface exactement.
- Si un besoin ne peut pas être couvert sans les changer, tu le signales comme une décision à prendre avec moi, dans un ADR. Tu ne le contournes jamais en les modifiant.
- Un agent validateur vérifiera ensuite, par empreinte SHA256, que ce dossier est resté intact.

### Environnement d'exécution : poste Windows
- Toutes les commandes locales passent par **PowerShell**, jamais par bash ou des outils Unix (`grep`, `sed`, `find`…). Utilise `Get-ChildItem`, `Select-String`, etc.
- Les scripts doivent fonctionner avec **Windows PowerShell 5.1 et PowerShell 7**. Vérifie la version avec `$PSVersionTable.PSVersion`. Sous 5.1, n'utilise ni `??`, ni `?:`, ni les API .NET récentes.
- Enregistre les scripts dans `./_cicd-platform/scripts/`, en **UTF-8 avec BOM** ou en ASCII pur. Sinon, Windows PowerShell 5.1 lit mal les accents et certains caractères peuvent casser une chaîne.
- Lance-les avec `powershell -NoProfile -ExecutionPolicy Bypass -File .\_cicd-platform\scripts\<script>.ps1`, ou `pwsh` à la place de `powershell` si PowerShell 7 est installé. Ne modifie pas l'execution policy de la machine.
- Chemins : utilise `Join-Path` plutôt que des séparateurs codés en dur. Attention aux chemins longs (plus de 260 caractères) dans `node_modules`, `bin` et `obj`, qui sont à exclure.
- **Fins de ligne** : respecte les fins de ligne existantes (`core.autocrlf`, `.gitattributes`). Un commit ne doit pas réécrire les fins de ligne de tout un fichier. Si un `.gitattributes` manque, propose-le (par ex. `*.sh text eol=lf`) au lieu de l'ajouter de toi-même.
- Dans les workflows, je préfère `shell: pwsh` pour les étapes scriptées, afin que l'équipe puisse les lire et les tester en local sous Windows. Si bash est nettement plus adapté à un cas précis, signale-le et on en discute.

Objectif global : **simplifier tout le flow CI/CD**. Concrètement, il faut supprimer les duplications, créer des templates génériques réutilisables, rendre les déploiements prod multi-région pilotables, puis intégrer LaunchDarkly.

## 3. Règles non négociables

1. **Phases 0 et 1 en lecture seule.** Tu ne modifies, ne crées et ne supprimes rien dans les repos. Tu écris uniquement dans `./_cicd-platform/`, à la racine du dossier de travail.
2. **Points d'arrêt obligatoires.** À la fin de chaque phase, tu t'arrêtes, tu résumes et tu attends que j'écrive explicitement **« VALIDÉ phase N »** avant de continuer.
3. **Git.** Jamais de commit ni de push sur `main`/`master`/`develop`. Tu crées une branche par repo et par phase (`chore/cicd-phaseN-<sujet>`) et tu fais des commits petits et atomiques. Tu ne pushes que si je te le demande.
4. **Prod.** Tu ne déclenches jamais un workflow, un déploiement ou une commande cloud qui touche un environnement réel. Toute commande d'infra doit être en mode `what-if`/`plan`/`--dry-run`, et seulement si je le demande.
5. **Secrets.** Tu n'affiches, ne copies et ne commites jamais de valeur de secret. Tu peux lister les **noms** des secrets et variables utilisés.
6. **Rétrocompatibilité.** Les nouveaux templates coexistent avec l'ancien système jusqu'à validation. On ne supprime un ancien workflow qu'après avoir migré et vérifié chaque repo.
7. **Décisions tracées.** Chaque choix structurant fait l'objet d'un ADR court dans `./_cicd-platform/decisions/ADR-XXX-<titre>.md` (contexte, options, décision, conséquences).
8. **Pas de supposition silencieuse.** Si une information manque (fournisseur cloud, type de load balancer, conventions de nommage, etc.), tu poses la question. Tu n'inventes pas.
9. **Versions.** Avant de figer une version d'action GitHub ou de package NuGet, tu vérifies la dernière version stable. Tu épingles les actions tierces par SHA, avec la version en commentaire.

## 4. Livrables (dans `./_cicd-platform/`)

```
_cicd-platform/
├── 00-inventaire/          # sorties brutes des scripts (CSV, MD)
├── 01-analyse.md           # constats : duplications, incohérences, risques
├── 02-proposition.md       # architecture cible des workflows
├── 03-plan-migration.md    # ordre de migration, repo par repo, avec rollback
├── 04-load-balancer.md     # design du switch Est/Centre
├── 05-launchdarkly.md      # design de l'intégration
└── decisions/              # ADR
```

---

## PHASE 0 — Inventaire (lecture seule)

Enregistre les deux scripts ci-dessous dans `./_cicd-platform/scripts/` (`Inventory-Workflows.ps1` et `Inventory-DotnetInfra.ps1`), puis exécute-les depuis la racine du dossier de travail. Ils sont compatibles Windows PowerShell 5.1 et PowerShell 7. Tu peux les améliorer si un repo a une structure particulière, mais **sans jamais écrire dans les repos**.

### Script 0.1 — Inventaire des workflows et actions

```powershell
#Requires -Version 5.1
param(
    [string]$Root = (Get-Location).Path,
    [string]$Out  = (Join-Path (Get-Location).Path '_cicd-platform/00-inventaire')
)
$ErrorActionPreference = 'Stop'
New-Item -ItemType Directory -Force -Path $Out | Out-Null

# Repos git, ou copies sans .git qui contiennent un dossier .github (cas des templates figes)
$repos = Get-ChildItem -Path $Root -Directory |
    Where-Object { (Test-Path (Join-Path $_.FullName '.git')) -or (Test-Path (Join-Path $_.FullName '.github')) }

$wfRows  = [System.Collections.Generic.List[object]]::new()
$useRows = [System.Collections.Generic.List[object]]::new()

function Get-Matches([string]$text, [string]$pattern) {
    [regex]::Matches($text, $pattern) | ForEach-Object { $_.Groups[1].Value } | Sort-Object -Unique
}
function Get-RelPath([string]$base, [string]$full) {
    $full.Substring($base.TrimEnd('\', '/').Length).TrimStart('\', '/')
}
function Get-ShortHash([string]$text) {
    $sha = [Security.Cryptography.SHA256]::Create()
    try { $bytes = $sha.ComputeHash([Text.Encoding]::UTF8.GetBytes($text)) } finally { $sha.Dispose() }
    ([BitConverter]::ToString($bytes) -replace '-', '').Substring(0, 16)
}

foreach ($repo in $repos) {
    $ghDir = Join-Path $repo.FullName '.github'
    if (-not (Test-Path $ghDir)) { continue }

    $files = Get-ChildItem -Path $ghDir -Recurse -File |
        Where-Object { $_.Extension -in '.yml', '.yaml' -and
                       ($_.DirectoryName -match '[\\/]workflows$' -or $_.BaseName -eq 'action' -or $_.DirectoryName -match 'workflow-templates') }

    foreach ($f in $files) {
        $content = Get-Content $f.FullName -Raw
        # Normalisation : on retire les lignes vides et les commentaires pleine ligne, puis on trim
        $normalized = ($content -split "`r?`n" |
            Where-Object { $_.Trim() -and $_ -notmatch '^\s*#' } |
            ForEach-Object { $_.Trim() }) -join "`n"
        $hash = Get-ShortHash $normalized

        $kind = if ($f.BaseName -eq 'action') { 'composite-action' }
                elseif ($content -match '(?m)^\s*workflow_call\s*:') { 'reusable-workflow' }
                elseif ($f.DirectoryName -match 'workflow-templates') { 'starter-template' }
                else { 'workflow' }

        $triggers = @('push','pull_request','workflow_dispatch','workflow_call','schedule','release','workflow_run') |
            Where-Object { $content -match "(?m)^\s*$_\s*:" }

        $uses = Get-Matches $content '(?m)^\s*-?\s*uses:\s*[''"]?([^\s''"#]+)'
        foreach ($u in $uses) {
            $useRows.Add([pscustomobject]@{
                Repo = $repo.Name; File = $f.Name; Uses = $u
                Action = ($u -split '@')[0]; Ref = ($u -split '@')[1]
            })
        }

        $wfRows.Add([pscustomobject]@{
            Repo           = $repo.Name
            File           = Get-RelPath $repo.FullName $f.FullName
            Kind           = $kind
            Name           = (Get-Matches $content '(?m)^name:\s*[''"]?([^''"\r\n]+)') -join ''
            Triggers       = $triggers -join ','
            Jobs           = $(
                $jobsSection = ($content -split '(?m)^jobs:[ \t]*\r?$', 2)[1]
                if ($jobsSection) { ([regex]::Matches($jobsSection, '(?m)^  [A-Za-z0-9_-]+:[ \t]*\r?$')).Count } else { 0 })
            Secrets        = (Get-Matches $content 'secrets\.([A-Za-z0-9_]+)') -join ','
            Vars           = (Get-Matches $content 'vars\.([A-Za-z0-9_]+)') -join ','
            Environments   = (Get-Matches $content '(?m)^\s*environment:[ \t]*(?:\r?\n\s*name:[ \t]*)?[''"]?([^\s''"#]+)') -join ','
            DotnetVersions = (Get-Matches $content 'dotnet-version:\s*[''"]?([^\s''"#]+)') -join ','
            RunsOn         = (Get-Matches $content 'runs-on:\s*[''"]?([^\r\n''"#]+)') -join ','
            HasPermissions = $content -match '(?m)^\s*permissions\s*:'
            HasConcurrency = $content -match '(?m)^\s*concurrency\s*:'
            UsesOidc       = $content -match 'id-token:\s*write'
            Lines          = ($content -split "`n").Count
            Hash           = $hash
        })
    }
}

$wfRows  | Export-Csv (Join-Path $Out 'workflows.csv') -NoTypeInformation -Encoding utf8
$useRows | Export-Csv (Join-Path $Out 'actions-uses.csv') -NoTypeInformation -Encoding utf8

# Doublons exacts (apres normalisation)
# NB : script volontairement en ASCII pur (pas d'accents) pour Windows PowerShell 5.1
$dup = $wfRows | Group-Object Hash | Where-Object Count -gt 1
$md = @('# Workflows strictement identiques (apres normalisation)', '')
foreach ($g in $dup) {
    $md += "## Hash $($g.Name) - $($g.Count) copies"
    $md += $g.Group | ForEach-Object { "- $($_.Repo) / $($_.File)" }
    $md += ''
}
# Actions utilisees avec des versions differentes
$md += '# Actions utilisees avec plusieurs references', ''
$useRows | Group-Object Action | Where-Object { ($_.Group.Ref | Sort-Object -Unique).Count -gt 1 } | ForEach-Object {
    $md += "- **$($_.Name)** : " + (($_.Group | Group-Object Ref | ForEach-Object { "$($_.Name) (x$($_.Count))" }) -join ', ')
}
$md | Set-Content (Join-Path $Out 'duplicates.md') -Encoding utf8

Write-Host "Repos: $($repos.Count) | Fichiers: $($wfRows.Count) | Doublons exacts: $($dup.Count) groupes"
```

### Script 0.2 — Inventaire .NET, infra et feature flags

```powershell
#Requires -Version 5.1
param(
    [string]$Root = (Get-Location).Path,
    [string]$Out  = (Join-Path (Get-Location).Path '_cicd-platform/00-inventaire')
)
$ErrorActionPreference = 'Stop'
New-Item -ItemType Directory -Force -Path $Out | Out-Null
$exclude = '[\\/](bin|obj|node_modules|\.git|_cicd-platform)[\\/]'

$repos = Get-ChildItem -Path $Root -Directory |
    Where-Object { Test-Path (Join-Path $_.FullName '.git') }

$projRows = [System.Collections.Generic.List[object]]::new()
$repoRows = [System.Collections.Generic.List[object]]::new()
$hits     = [System.Collections.Generic.List[object]]::new()

function Get-RelPath([string]$base, [string]$full) {
    $full.Substring($base.TrimEnd('\', '/').Length).TrimStart('\', '/')
}

foreach ($repo in $repos) {
    $all = Get-ChildItem -Path $repo.FullName -Recurse -File -ErrorAction SilentlyContinue |
        Where-Object { $_.FullName -notmatch $exclude }

    # --- Projets .NET
    foreach ($p in $all | Where-Object Extension -eq '.csproj') {
        [xml]$x = Get-Content $p.FullName -Raw
        $prop = { param($n) ($x.SelectNodes("//*[local-name()='$n']") | Select-Object -First 1).InnerText }
        $pkgs = $x.SelectNodes("//*[local-name()='PackageReference']") |
            ForEach-Object { $_.GetAttribute('Include') } | Where-Object { $_ }
        $projRows.Add([pscustomobject]@{
            Repo      = $repo.Name
            Project   = Get-RelPath $repo.FullName $p.FullName
            Sdk       = $x.Project.Sdk
            Tfm       = $(if ($t = & $prop 'TargetFramework') { $t } else { & $prop 'TargetFrameworks' })
            OutputType= & $prop 'OutputType'
            IsTest    = [bool]($pkgs -match 'xunit|nunit|MSTest|Microsoft.NET.Test.Sdk')
            Packages  = $pkgs -join ';'
        })
    }

    # --- Configuration du repo
    $gj = $all | Where-Object Name -eq 'global.json' | Select-Object -First 1
    $repoRows.Add([pscustomobject]@{
        Repo                 = $repo.Name
        Solutions            = ($all | Where-Object { $_.Extension -in '.sln', '.slnx' }).Name -join ';'
        GlobalJsonSdk        = if ($gj) { (Get-Content $gj.FullName -Raw | ConvertFrom-Json).sdk.version } else { '' }
        DirectoryBuildProps  = [bool]($all | Where-Object Name -eq 'Directory.Build.props')
        CentralPackageMgmt   = [bool]($all | Where-Object Name -eq 'Directory.Packages.props')
        NugetConfig          = [bool]($all | Where-Object Name -ieq 'nuget.config')
        Dockerfiles          = ($all | Where-Object Name -like 'Dockerfile*').Count
        Bicep                = ($all | Where-Object Extension -eq '.bicep').Count
        Terraform            = ($all | Where-Object Extension -eq '.tf').Count
        HelmCharts           = ($all | Where-Object Name -eq 'Chart.yaml').Count
        WorkflowCount        = ($all | Where-Object { $_.DirectoryName -match '[\\/]\.github[\\/]workflows$' }).Count
    })

    # --- Indices : load balancer, regions, feature flags
    $patterns = @{
        LoadBalancer = 'FrontDoor|front-door|afd|TrafficManager|traffic-manager|ApplicationGateway|app-gateway|LoadBalancer|load-balancer'
        Region       = 'canadaeast|canadacentral|canada-east|canada-central|eastus2?|centralus|\beast\b|\bcentral\b'
        FeatureFlags = 'LaunchDarkly|OpenFeature|IFeatureManager|FeatureManagement|FeatureFlag'
    }
    $textFiles = $all | Where-Object { $_.Extension -in '.yml','.yaml','.bicep','.tf','.json','.ps1','.psm1','.cs','.sh','.tfvars','.bicepparam' }
    foreach ($k in $patterns.Keys) {
        $textFiles | Select-String -Pattern $patterns[$k] -AllMatches -ErrorAction SilentlyContinue | ForEach-Object {
            $hits.Add([pscustomobject]@{
                Category = $k; Repo = $repo.Name
                File = Get-RelPath $repo.FullName $_.Path
                Line = $_.LineNumber; Text = $_.Line.Trim().Substring(0, [Math]::Min(200, $_.Line.Trim().Length))
            })
        }
    }
}

$projRows | Export-Csv (Join-Path $Out 'dotnet-projects.csv') -NoTypeInformation -Encoding utf8
$repoRows | Export-Csv (Join-Path $Out 'repos.csv') -NoTypeInformation -Encoding utf8
$hits     | Export-Csv (Join-Path $Out 'keyword-hits.csv') -NoTypeInformation -Encoding utf8

$nonNet10 = $projRows | Where-Object { $_.Tfm -and $_.Tfm -notmatch 'net10' }
Write-Host "Projets: $($projRows.Count) | Non net10: $($nonNet10.Count) | Hits LB/Region/Flags: $($hits.Count)"
```

### Inventaire des templates figés

Lance aussi le script 0.1 sur le dossier des templates figés, avec une sortie séparée :

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\_cicd-platform\scripts\Inventory-Workflows.ps1 `
    -Root .\existantTemplateNePasToucher -Out .\_cicd-platform\00-inventaire\existant-fige
```

Complète par une lecture manuelle, car des composite actions peuvent se trouver hors de `.github`. Pour chaque template figé, documente dans `01-analyse.md` :
- son interface exacte (inputs, secrets, outputs) ;
- qui l'appelle aujourd'hui, et avec quelle ref.

### Ce que tu dois produire à la fin de la phase 0

À partir des sorties et d'une **lecture manuelle** des workflows, que tu ne survoles pas, rédige `01-analyse.md` avec :
1. **La cartographie des repos** : rôle de chacun (app, workflows partagés, infra/prod), type d'application (API, worker, lib NuGet, front…) et cible de déploiement.
2. **Le graphe d'appel actuel** : qui appelle quoi (workflows → reusable workflows → composite actions), sous forme de diagramme Mermaid.
3. **Les duplications** : exactes (même hash) et **quasi-duplications**, c'est-à-dire mêmes étapes avec de petites variations (nom de projet, version, chemin). Pour chaque groupe, précise quels paramètres varient.
4. **Les incohérences** : versions d'actions, versions .NET, `runs-on`, absence de `permissions`, de `concurrency`, de cache NuGet, secrets nommés différemment pour le même usage, environments incohérents.
5. **Les risques** : secrets longue durée au lieu d'OIDC, actions non épinglées, `pull_request_target` dangereux, injection via `${{ github.event... }}` dans des `run:`, droits trop larges.
6. **Le flow de déploiement prod actuel** : comment on déploie aujourd'hui, sur quelle(s) région(s) et via quel load balancer (d'après ce que tu trouves dans les repos prod/infra).
7. **Les questions ouvertes** que tu dois me poser.

**STOP — attends « VALIDÉ phase 0 ».**

---

## PHASE 1 — Proposition d'architecture des workflows (lecture seule, discussion)

Rédige `02-proposition.md` et `03-plan-migration.md`. La proposition doit couvrir au minimum :

### 1.1 Où vivent les templates
Compare au moins ces options et recommande-en une (ADR) :
- un repo dédié (ex. `platform-workflows`) contenant des **reusable workflows** et des **composite actions**, versionnés par tags (`v1`, `v1.2.0`) ;
- le repo `.github` de l'organisation pour les **starter workflows** (`workflow-templates/`), qui servent de point de départ aux nouveaux repos ;
- la réutilisation ou la refonte du repo de workflows existant.

Précise la stratégie de **versionnage** (tag majeur flottant + semver, changelog, politique de breaking changes), les **droits d'accès** (dans le cas d'un repo privé, il faut régler les paramètres d'accès de l'organisation) et les **limites GitHub** à respecter (niveaux d'imbrication, nombre de reusable workflows par run, passage des secrets ; vérifie les valeurs actuelles dans la documentation GitHub).

### 1.2 Catalogue de templates génériques
Propose un catalogue **minimal**. Il vaut mieux peu de briques bien paramétrées qu'une multitude de variantes. Par exemple :
- `dotnet-ci.yml` : restore (avec cache NuGet), build, test, couverture, publication des résultats, avec `dotnet-version` piloté par `global.json` ;
- `dotnet-pack-publish.yml` : pour les librairies NuGet ;
- `container-build.yml` : build et push d'image, si des Dockerfiles existent ;
- `deploy.yml` : déploiement générique paramétré par environnement et région (voir phase 3) ;
- des composite actions pour les étapes répétées (setup .NET + cache, login cloud OIDC, versioning, etc.).

Pour **chaque** template, donne ses inputs, ses secrets, ses outputs, les permissions requises, et indique **quels workflows existants il remplace** (avec une table de correspondance ancien → nouveau).

### 1.3 Workflow type d'un repo applicatif après migration
Montre à quoi ressemblera le workflow d'un repo applicatif une fois migré. Il doit être court et lisible : idéalement quelques dizaines de lignes qui appellent les templates.

### 1.4 Standards transverses
Couvre `permissions` minimales par défaut, `concurrency`, OIDC à la place des secrets cloud, actions épinglées par SHA (avec Dependabot pour les mettre à jour), conventions de nommage (fichiers, jobs, environments, secrets, variables), environments GitHub (`dev`, `qa`, `prod-east`, `prod-central`…) avec règles de protection, et job summaries.

### 1.5 Côté .NET (si pertinent)
Propose une harmonisation : `global.json`, `Directory.Build.props`, `Directory.Packages.props`, analyzers, et une seule façon de lancer les tests. Ne la propose que si elle simplifie réellement la CI.

### 1.6 Plan de migration (`03-plan-migration.md`)
- l'ordre des repos (commencer par un repo pilote simple, puis un repo complexe, puis le reste) ;
- pour chaque repo : fichiers modifiés, fichiers supprimés, vérifications à faire et **procédure de rollback** ;
- la période de coexistence entre l'ancien et le nouveau système ;
- les critères de « terminé » pour chaque repo.

**STOP — on discute la proposition. Attends « VALIDÉ phase 1 ».**

---

## PHASE 2 — Mise en place des templates et migration

Une fois la phase 1 validée :
1. Crée le repo ou dossier de templates validé, sur une branche dédiée.
2. Implémente les templates et composite actions. Chaque template doit avoir :
   - un en-tête de documentation (but, inputs, secrets, exemple d'appel) ;
   - un `README.md` de catalogue ;
   - un workflow de **validation des templates** dans ce repo (ex. `actionlint`, et un appel de test sur un projet .NET d'exemple minimal).
3. Migre le **repo pilote**, puis montre-moi le diff complet et le résultat attendu.
4. Migre les autres repos **un par un**, en appliquant à chacun la checklist du plan de migration.
5. Ne supprime les anciens workflows qu'en fin de phase, et seulement après mon accord explicite pour chaque repo.

Lance `actionlint` sur chaque fichier modifié s'il est disponible, sinon propose de l'installer. Vérifie que `dotnet build` et `dotnet test` passent localement sur les repos migrés.

**STOP après le repo pilote, puis STOP en fin de phase. Attends « VALIDÉ phase 2 ».**

---

## PHASE 3 — Load balancer en prod : déploiement et bascule Est / Centre

### 3.1 Découverte (avant toute proposition)
Dans les repos prod et infra, identifie :
- le fournisseur cloud et le type de load balancer ou de routage global (ex. Azure Front Door, Traffic Manager, Application Gateway, ou autre) ;
- comment les deux régions (**Est** et **Centre**) sont déclarées : origins/endpoints, poids, priorités, health probes ;
- comment se fait aujourd'hui le déploiement prod et la bascule de trafic, et si cette bascule est manuelle ou scriptée ;
- l'identité utilisée pour agir sur le load balancer, et les droits nécessaires.

Si tu ne trouves pas ces informations, **demande-les-moi**.

### 3.2 Design à discuter (`04-load-balancer.md`)
Le point de départ est un **combo box** dans le workflow, c'est-à-dire un `workflow_dispatch` avec un input `type: choice` (`both`, `east`, `central`). Ce n'est **pas figé** : compare-le avec les alternatives et recommande-en une. Points à couvrir :
- **séparer « déployer » et « basculer le trafic »** en deux workflows distincts, ou les combiner avec des options ;
- la séquence sûre pour `both` : retirer la région A du LB, déployer sur A, faire les health checks et smoke tests, remettre A dans le LB, puis recommencer avec B (déploiement progressif, `max-parallel: 1`) ;
- le mode **bascule seule** : tout le trafic vers Est, tout vers Centre, ou réparti (avec des poids, si le LB le permet) ;
- les garde-fous : environments `prod-east`/`prod-central` avec approbation, `concurrency` par région, refus de retirer la dernière région saine, vérification de santé avant et après bascule, timeout et rollback automatique ;
- la traçabilité : job summary (qui, quoi, quand, état du LB avant et après) ;
- le lien avec LaunchDarkly (phase 4), qui peut ajouter l'attribut `region` dans le contexte des flags.

Exemple de point de départ (à adapter au design retenu) :

```yaml
on:
  workflow_dispatch:
    inputs:
      target_region:
        description: Région(s) cible(s)
        type: choice
        options: [both, east, central]
        default: both

jobs:
  plan:
    runs-on: ubuntu-latest
    outputs:
      regions: ${{ steps.r.outputs.regions }}
    steps:
      - id: r
        shell: pwsh
        env:
          TARGET: ${{ inputs.target_region }}   # jamais d'interpolation directe dans run:
        run: |
          $map = @{ east = @('east'); central = @('central'); both = @('east', 'central') }
          if (-not $map.ContainsKey($env:TARGET)) { throw "Région inconnue: $env:TARGET" }
          $json = ConvertTo-Json -Compress -InputObject @($map[$env:TARGET])
          "regions=$json" >> $env:GITHUB_OUTPUT

  deploy:
    needs: plan
    strategy:
      max-parallel: 1
      fail-fast: true
      matrix:
        region: ${{ fromJSON(needs.plan.outputs.regions) }}
    uses: <org>/<repo-templates>/.github/workflows/deploy.yml@v1
    with:
      environment: prod-${{ matrix.region }}
      region: ${{ matrix.region }}
    secrets: inherit
```

Pour les opérations sur le load balancer, propose des **scripts PowerShell idempotents**, qui tournent sous PowerShell 7 sur les runners GitHub et en local sous Windows. Range-les dans le repo de templates (ex. `scripts/lb/Set-RegionTraffic.ps1`). Chaque script doit :
- prendre en paramètres `-Region`, `-State Enabled|Disabled` et éventuellement `-Weight` ;
- supporter `-WhatIf` ;
- afficher l'état avant et après l'opération ;
- échouer proprement si l'opération laisserait 0 région active.

**STOP — discussion du design. Attends « VALIDÉ design LB », implémente, puis attends « VALIDÉ phase 3 ».**

---

## PHASE 4 — Intégration LaunchDarkly dans chaque repo

### 4.1 Découverte
Indique quels repos utilisent déjà du feature flagging (LaunchDarkly, `Microsoft.FeatureManagement`, OpenFeature, flags maison en config) et comment.

### 4.2 Design à discuter (`05-launchdarkly.md`)
Compare et recommande :
- **SDK LaunchDarkly .NET server-side en direct**, ou **OpenFeature avec le provider LaunchDarkly** (qui découple le code du fournisseur) ;
- un **package NuGet interne partagé** (ex. `<Org>.FeatureFlags`) qui expose une extension unique (`builder.Services.AddFeatureFlags(builder.Configuration)`), afin d'éviter de dupliquer l'intégration dans chaque repo ;
- le **contexte** envoyé aux flags : service, environnement, **région** (lien avec la phase 3), version, et éventuellement tenant ou utilisateur ;
- la **gestion des clés** : une clé SDK par environnement LaunchDarkly, stockée dans les secrets GitHub, un coffre de secrets ou la configuration de l'app, jamais dans le repo ;
- la **résilience** : valeurs par défaut sûres si LaunchDarkly est indisponible, timeout d'initialisation, health check ;
- les **tests** : mode offline ou source de données de test du SDK, sans appel réseau en CI ;
- les **conventions** : nommage des flags, flags temporaires vs permanents, cycle de vie et nettoyage ;
- l'intégration **CI** : références de code des flags (action officielle LaunchDarkly *find code references*) dans le template CI, et éventuellement un contrôle des flags obsolètes ;
- le besoin éventuel d'un Relay Proxy (à évaluer selon le volume et le réseau).

Vérifie les noms et les dernières versions stables des packages sur NuGet avant de les proposer.

### 4.3 Mise en place
Une fois le design validé :
1. Crée le package partagé, avec des tests et un exemple d'usage.
2. Intègre-le dans un repo pilote : enregistrement DI, configuration et un flag d'exemple.
3. Ajoute les étapes LaunchDarkly aux templates CI concernés.
4. Déploie l'intégration dans les autres repos un par un, avec la même discipline qu'en phase 2.

**STOP — discussion, puis « VALIDÉ phase 4 ».**

---

## 5. Façon de travailler avec moi

- Réponds en **français**, de façon structurée et concise. Les tableaux sont les bienvenus pour les comparaisons.
- Quand tu proposes plusieurs options, termine par **ta recommandation argumentée**.
- Avant chaque modification de fichier, annonce ce que tu vas changer et pourquoi. Après, montre le diff.
- Tiens à jour en fin de chaque échange une courte section **« État d'avancement »** : phase en cours, fait, à faire et questions en attente.
- Si tu découvres en cours de route un problème qui remet en cause une décision validée, **arrête-toi et signale-le** au lieu de contourner.

**Commence maintenant par la PHASE 0.**
