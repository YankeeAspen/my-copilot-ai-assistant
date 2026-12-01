# Compilation du projet MajFournisseur

Ce document contient **l'intégralité** du projet `MajFournisseur` : arborescence, rôle de chaque fichier et
contenu exact de chaque fichier. Il sert à reconstruire le projet à l'identique (voir `mini-instruction.md`).

- Langage : PowerShell 7.2+ (`pwsh`), avec un module C# (`lib/SqlOutils.cs`) compilé au lancement via `Add-Type`.
- Encodage de tous les fichiers : **UTF-8 sans BOM**, fins de ligne **LF**.
- Chaque fichier est donné entre des blocs délimités par **quatre** accents graves (````). Le contenu entre
  ces délimiteurs doit être recopié **caractère pour caractère** (les ``` à l'intérieur font partie du fichier).
- Fichiers ignorés par git (non fournis, générés à l'usage) : `config/config.json` (copie locale de
  `config.example.json`) et `travail/` (dossier de travail).

## 1. Arborescence

```text
MajFournisseur/
├── .gitignore
├── .vscode/
│   └── settings.json            # associe config/*.json au mode JSON avec commentaires
├── config/
│   └── config.example.json      # configuration commentée (à copier en config.json)
├── lib/                         # chargé en dot-source par MajFournisseur.ps1 (tous les *.ps1)
│   ├── Commun.ps1               # contexte $script:Ctx, logs, config, état, saisies, utilitaires texte/YAML
│   ├── Git.ps1                  # clone/synchro, branches, commits, push, tags
│   ├── Livraison.ps1            # détection de version, inventaire de la livraison
│   ├── SqlOutils.cs             # traitement ligne à ligne rapide du script SQL (C#)
│   ├── Sql.ps1                  # étape 2 : préparation du script SQL + personnalisations
│   ├── Packages.ps1             # étapes 3 et 4 : paquets Artifactory, upload, transfert
│   ├── Pipeline.ps1             # lancement/suivi du pipeline Azure DevOps Fx_Maintenance
│   ├── Projets.ps1              # étapes 5 et 6 : dépôts projets, templates chapel, tags
│   ├── PullRequests.ps1         # étape 7 : PR Azure DevOps / GitHub
│   └── Linux.ps1                # étape 8 : manifestes YAML du dépôt Linux
├── MajFournisseur.ps1           # point d'entrée : paramètres, menu interactif, enchaînement des étapes
├── README.md
└── tests/
    ├── MockAzureDevOps.ps1      # simulation de l'API Azure DevOps pour les tests
    ├── New-EnvironnementTest.ps1 # crée des dépôts git factices + une livraison d'exemple
    └── Test-Complet.ps1         # suite de tests automatisée (unitaires + bout en bout)
```

## 2. Carte des fonctions

| Fichier | Fonctions |
|---|---|
| `MajFournisseur.ps1` | `Initialize-Livraison`, `Invoke-Action`, `Test-StatutBloquant`, `Show-Etat`, `Show-Menu` |
| `lib/Commun.ps1` | `Write-Log`, `Write-Etape`, `Import-Config`, `Get-Cfg`, `Format-Modele`, `Get-NomBranche`, `Get-NomTag`, `Get-WorkRoot`, `Initialize-DossierVersion`, `Get-DossierDepots`, `Get-DossierRapports`, `Get-DossierArtifactory`, `Read-Etat`, `Save-Etat`, `Set-EtatEtape`, `Register-Branche`, `Read-Confirmation`, `Read-Valeur`, `Confirm-ActionDistante`, `Find-FichierLivraison`, `Read-TexteAvecDetection`, `Write-TexteUtf8`, `Set-VariableYaml` |
| `lib/Git.ps1` | `Invoke-Git`, `Test-Git`, `Get-NomDepotDepuisUrl`, `Sync-Depot`, `Switch-BrancheTravail`, `Save-Commit`, `Push-Branche`, `Test-TagDistant`, `New-TagPousse`, `Reset-Depot` |
| `lib/Linux.ps1` | `Update-CleYaml`, `Update-DepotLinux`, `Invoke-EtapeLinux` |
| `lib/Livraison.ps1` | `Get-VersionsCandidates`, `Resolve-Version`, `Read-VersionObligatoire`, `Get-DossierDeltaDb`, `Get-VersionDepartDelta`, `Get-ScriptUpgradeSource`, `Get-PackagesPresents`, `Show-Inventaire` |
| `lib/Packages.ps1` | `New-ZipDepuisEntrees`, `New-Paquet`, `Invoke-EtapePaquets`, `Get-EntetesArtifactory`, `Get-UrlArtifactory`, `Send-PaquetsArtifactory`, `Test-PaquetsArtifactory`, `Invoke-EtapeTransfert` |
| `lib/Pipeline.ps1` | `Get-ProjetAzurePipeline`, `Get-UrlApiRuns`, `Start-PipelineTransfert`, `Wait-PipelineTransfert`, `Get-EtatRun`, `Test-AttendrePipeline`, `Set-ResultatTransfert`, `Complete-PipelineTransfert`, `Test-TransfertTermine` |
| `lib/Projets.ps1` | `Get-DefPaquet`, `Get-ProjetsConcernes`, `Get-ProjetParNom`, `Compare-TemplatesPaquet`, `Update-DepotProjet`, `Invoke-EtapeProjets`, `Invoke-EtapeTags`, `Get-DernierTag`, `Get-TagSuivant`, `Invoke-TagIncremental` |
| `lib/PullRequests.ps1` | `Get-InfosAzureDevOps`, `Get-EntetesAzureDevOps`, `Get-InfosGitHub`, `Get-StatutHttp`, `Get-MessageHttp`, `New-PullRequest`, `Invoke-EtapePullRequests` |
| `lib/Sql.ps1` | `Test-LigneCommentee`, `ConvertTo-ScriptPrepare`, `Get-ProchainNomScript`, `Test-CoherenceDelta`, `Get-ObjetsSql`, `Find-ConflitsPersonnalisations`, `Test-EncodageScript`, `Invoke-EtapeSql` |
| `tests/New-EnvironnementTest.ps1` | `Write-Fichier`, `New-DepotOrigine` |
| `tests/Test-Complet.ps1` | `Assert`, `Start-Scenario`, `Test-Filtre`, `Write-Log`, `Invoke-WebRequest`, `New-Env`, `Set-ConfigTest`, `Invoke-Outil`, `Get-StatutEtape`, `Get-Origine`, `Get-Branches`, `Get-Tags`, `Get-FichierOrigine`, `Get-NbCommits`, `Get-Erreurs` |
| `lib/SqlOutils.cs` | classes `LigneModifiee`, `ResultatPreparation`, `SqlOutils` (`Preparer`, `AnalyserCaracteres`, `FormaterModifications`, `ExtraireObjets`) |

## 3. Fonctionnement (résumé)

`MajFournisseur.ps1` charge tous les `lib/*.ps1`, lit la config (JSON avec commentaires `//`), puis exécute
les étapes 1 à 8 (menu interactif ou `-Etapes`). Mode **simulation par défaut** (aucun push/tag/PR/pipeline/upload),
`-Reel` pour agir. L'avancement est stocké dans `travail/<version>/etat.json` et les étapes sont relançables.
Ordre de l'enchaînement complet : 1, 2, 3, 4, 5, 6, 8, 7. Le détail complet est dans le README (section 4, dernier fichier).

## 4. Contenu des fichiers

Ordre conseillé de création : configuration, puis bibliothèques (dépendances d'abord), point d'entrée, tests, README.

### `.gitignore`

````text
config/config.json
travail/
````

### `.vscode/settings.json`

````jsonc
{
  // Les fichiers de config contiennent des commentaires (acceptés par l'outil).
  "files.associations": {
    "config/*.json": "jsonc"
  }
}
````

### `config/config.example.json`

````jsonc
// =====================================================================================================
// Configuration de MajFournisseur : copier ce fichier en config.json, puis adapter.
//
// - Les commentaires (// et /* */) sont acceptés par l'outil.
// - {version} est remplacé par le numéro de la livraison (ex. 4.25.42.25.B), lu dans install.log.
// - Un paramètre marqué « facultatif » peut être supprimé : la valeur par défaut indiquée s'applique.
// - Ne JAMAIS mettre de jeton ou de mot de passe ici : seulement le NOM de la variable d'environnement
//   qui le contient (patEnvVar, tokenEnvVar).
// =====================================================================================================
{
  // ---------------------------------------------------------------------------------- général

  // Dossier de travail : clones des dépôts (_depots\), puis par version : journaux, rapports, paquets, état.
  // Chemin relatif = relatif au dossier de l'outil. Facultatif, défaut : "travail".
  "workRoot": "travail",

  // Branche d'origine utilisée pour un dépôt qui ne précise pas la sienne ("originBranch").
  // Chaque dépôt (database, projets, linux) peut avoir sa propre branche d'origine.
  "defaultOriginBranch": "develop",

  // Hébergement par défaut des dépôts, pour créer les pull requests :
  //   "azuredevops" (API Azure DevOps), "github" (API GitHub), ou tout autre valeur = PR à créer à la main.
  "defaultProvider": "azuredevops",

  // Nom de la branche de travail créée dans chaque dépôt. Donne par ex. feature/4.25.42.25.B
  "branchFormat": "feature/{version}",

  // true pour accepter un certificat HTTPS non reconnu (serveur interne à certificat auto-signé).
  // À laisser à false sauf besoin avéré.
  "skipCertificateCheck": false,

  // Identité des commits faits par l'outil. Vide = configuration git du poste (git config user.name/email).
  "git": { "userName": "", "userEmail": "" },

  // ---------------------------------------------------------------------------------- version

  "installLog": {
    // Fichier de la livraison qui contient le numéro de version.
    "path": "install.log",
    // Ligne recherchée ; le groupe (?<version>...) est le numéro retenu.
    // Ex. « Release package version 4.25.42.25.B » -> 4.25.42.25.B
    "regex": "(?i)Release\\s+package\\s+version\\s*[:=]?\\s*(?<version>[^\\s,;]+)"
  },

  // ---------------------------------------------------------------------------------- tags

  "tags": {
    // Tag posé à l'étape 6 sur chaque dépôt projet. Ex. v4.25.42.25.B-1.0.0.0
    "format": "v{version}-1.0.0.0",
    // Reconnaissance des tags existants (tag incrémental) : version + 4 nombres n1.n2.n3.n4
    "regex": "^v(?<version>.+)-(?<n1>\\d+)\\.(?<n2>\\d+)\\.(?<n3>\\d+)\\.(?<n4>\\d+)$",
    // Nombre incrémenté par le tag incrémental : n4 -> v…-1.0.0.0 devient v…-1.0.0.1
    "incrementGroup": "n4"
  },

  // ---------------------------------------------------------------------------------- accès API

  "azureDevOps": {
    // Variable d'environnement contenant le PAT Azure DevOps
    // (droits Code: Read & Write, Build: Read & execute). Sans jeton : PR et pipeline à faire à la main.
    "patEnvVar": "AZDO_PAT",
    // Versions d'API REST. 6.0 convient à Azure DevOps Services et Azure DevOps Server 2020 et plus.
    "apiVersion": "6.0",
    "pipelinesApiVersion": "6.0-preview.1"
  },

  "github": {
    // Variable d'environnement contenant le jeton GitHub (PR du dépôt Linux).
    "tokenEnvVar": "GITHUB_TOKEN",
    // URL de l'API. Vide = déduite du dépôt (api.github.com, ou https://<serveur>/api/v3 pour GitHub Enterprise).
    "apiUrl": ""
  },

  "pullRequests": {
    // Titre et description des pull requests créées à l'étape 7.
    "titleFormat": "Mise à jour fournisseur {version}",
    "description": "Mise à jour fournisseur version {version} (générée par MajFournisseur)."
  },

  // ---------------------------------------------------------------------------------- Artifactory (étape 3)

  "artifactory": {
    // false = dépôt manuel des paquets (l'outil ouvre le dossier et rappelle de le faire).
    // true  = dépôt automatique par l'API Artifactory (paramètres ci-dessous requis).
    "enabled": false,
    // Page affichée au développeur pour le dépôt manuel. Facultatif.
    "uploadPageUrl": "https://artifactory.exemple.local/ui/repos/tree/General/depot-upload",
    // --- dépôt automatique uniquement :
    // URL du dépôt Artifactory cible.
    "baseUrl": "https://artifactory.exemple.local/artifactory/depot-upload",
    // Chemin de chaque fichier sous baseUrl ({file} = nom du paquet, {version} disponible).
    "targetPathFormat": "{file}",
    // Variable d'environnement contenant le jeton Artifactory.
    "tokenEnvVar": "ARTIFACTORY_TOKEN",
    // "bearer" (jeton d'accès) ou "apikey" (ancienne clé d'API).
    "authMode": "bearer",
    "skipCertificateCheck": false
  },

  // ---------------------------------------------------------------------------------- base de données (étape 2)

  "database": {
    // Nom du clone local (dossier dans _depots\). Facultatif, défaut : nom tiré de l'URL.
    "name": "fx-database",
    "repoUrl": "https://dev.azure.com/ORGANISATION/PROJET/_git/fx-database",
    // Branche à partir de laquelle feature/{version} est créée, et cible de la PR.
    "originBranch": "develop",
    // Hébergement du dépôt pour la PR (voir defaultProvider).
    "provider": "azuredevops",
    // Dossier qui reçoit le script fournisseur préparé.
    "cycleLongPath": "scripts/cycle_long/sql",
    // Dossier des personnalisations de l'équipe (procédures stockées surtout), comparées au script fournisseur.
    "cycleCourtPath": "scripts/cycle_court/sql",
    // Nomenclature des scripts de cycle_long. Le groupe (?<increment>) est augmenté de 1 à partir du
    // dernier script ; les autres groupes nommés sont recopiés tels quels.
    // Ex. V001_0041_01_4.25.41.10.A-UpgradeScript.sql -> V001_0042_01_4.25.42.25.B-UpgradeScript.sql
    "fileNameRegex": "^V(?<prefixe>\\d+)_(?<increment>\\d+)_(?<suffixe>\\d+)_(?<version>.+)-UpgradeScript\\.sql$",
    "fileNameFormat": "V{prefixe}_{increment}_{suffixe}_{version}-UpgradeScript.sql",
    // Encodage du script reçu : détecté automatiquement dans l'ordre
    //   1. BOM UTF-8 / UTF-16  2. UTF-16 sans BOM  3. UTF-8 valide  4. sinon cet encodage de repli.
    // windows-1252 est l'encodage habituel des scripts SQL Server sous Windows (accents français).
    // L'étape 2 affiche les caractères accentués lus et alerte si le résultat semble faux (« Ã© », « � »...) :
    // dans ce cas, essayer "iso-8859-1" ou "ibm850" ici, ou réenregistrer le script en UTF-8.
    "sourceEncodingFallback": "windows-1252",
    // true = script écrit en UTF-8 avec BOM ; false = UTF-8 sans BOM.
    "outputUtf8Bom": false,
    // Préfixe ajouté aux lignes mises en commentaire (GRANT, print 'GRANTING', section sysusers).
    "commentPrefix": "-- ",
    // false = les deux « go » qui encadrent la section sysusers restent actifs (seul le contenu est commenté).
    "commentSectionGoLines": false
  },

  // ---------------------------------------------------------------------------------- transfert (étape 4)

  "transfert": {
    "name": "Fx_Maintenance",
    "repoUrl": "https://dev.azure.com/ORGANISATION/PROJET/_git/Fx_Maintenance",
    // Branche modifiée et poussée directement (pas de branche feature ni de PR pour ce dépôt).
    "branch": "transfert_file",
    // Fichier et variable mis à jour avec le numéro de version.
    "pipelineFile": "buildscripts/azure-pipelines.yml",
    "variable": "version",
    // N° du pipeline de transfert, visible dans son URL : …/_build?definitionId=NN
    // null = pipeline à lancer à la main (l'outil demande ensuite s'il a réussi).
    "pipelineId": null,
    // URL du projet Azure DevOps du pipeline (ex. https://dev.azure.com/ORG/PROJET).
    // Vide = même projet que repoUrl. À renseigner seulement si le pipeline est dans un autre projet.
    "projectUrl": "",
    // true = l'étape 4 attend la fin du pipeline (réponse proposée par défaut dans le menu).
    // false = lancement sans attente ; l'étape 6 vérifiera sa réussite avant de poser les tags.
    "waitForCompletion": true,
    // Intervalle entre deux vérifications de l'état du pipeline, en secondes.
    "pollSeconds": 20,
    // Durée maximale d'attente, en minutes. Au-delà, relancer l'étape 4 reprend le suivi du même run.
    "timeoutMinutes": 60
  },

  // ---------------------------------------------------------------------------------- paquets (étape 3)
  // Un paquet n'est traité que si sa source est présente (et non vide) dans la livraison.
  //   name   : identifiant, référencé par "package" dans les projets ci-dessous
  //   source : chemin relatif à la livraison, jokers * acceptés
  //   output : nom du fichier produit dans travail\<version>\artifactory
  //   type   : "zip"    -> fichier(s) mis dans un zip, sous le dossier "zipFolder" (ex. bin/fx_srv.exe)
  //            "zipDir" -> contenu du dossier source zippé, sans le dossier lui-même (ex. mqbridge)
  //            "copy"   -> fichier copié et renommé (ex. .war -> .zip)
  "packages": [
    { "name": "fx_srv",                "type": "zip",    "source": "bin/fx_srv.exe",   "zipFolder": "bin", "output": "fx_srv-{version}.zip" },
    { "name": "open_srv",              "type": "zip",    "source": "bin/open_srv.exe", "zipFolder": "bin", "output": "open_srv-{version}.zip" },
    { "name": "mqbridge",              "type": "zipDir", "source": "mqbridge",                             "output": "mqbridge-{version}.zip" },
    { "name": "AuthenticationServer",  "type": "copy",   "source": "installables/AuthenticationServer.zip", "output": "AuthenticationServer-{version}.zip" },
    { "name": "chapel",                "type": "copy",   "source": "installables/chapel-*-SNAPSHOT.war",   "output": "chapel-{version}.zip" },
    { "name": "fxsentry",              "type": "copy",   "source": "installables/fxsentry-*-SNAPSHOT.war", "output": "fxsentry-{version}.zip" },
    { "name": "liquidityhub",          "type": "copy",   "source": "installables/liquidityhub-server-*-SNAPSHOT.war", "output": "liquidityhub-server-{version}.zip" },
    { "name": "ratehub-server",        "type": "copy",   "source": "installables/ratehub-server-*-SNAPSHOT.war", "output": "ratehub-server-{version}.zip" },
    { "name": "sentry-ws-server",      "type": "copy",   "source": "installables/sentry-ws-server-*-SNAPSHOT.war", "output": "sentry-ws-server-{version}.zip" },
    { "name": "webswing-admin-server", "type": "copy",   "source": "installables/webswing-admin-server-*-SNAPSHOT.war", "output": "webswing-admin-server-{version}.zip" }
  ],

  // ---------------------------------------------------------------------------------- dépôts projets (étapes 5 et 6)
  // Un dépôt n'est traité que si son paquet est présent dans la livraison.
  // Plusieurs dépôts peuvent partager un paquet (ex. les mqbridge) : ajouter une entrée par dépôt.
  //
  //   name          : nom du dépôt (dossier du clone, nom affiché, option -TagIncremental)
  //   package       : "name" du paquet (section packages) dont dépend ce dépôt
  //   repoUrl       : URL git du dépôt
  //   originBranch  : branche de départ de feature/{version} et cible de la PR. Défaut : defaultOriginBranch
  //   pipelineFile  : fichier mis à jour. Défaut : "scripts/azure-pipelines.yml"
  //   variable      : variable mise à jour avec le nom du paquet. Défaut : "fichierCGI"
  //                   (formes reconnues : « fichierCGI: '…' » et « - name: fichierCGI / value: '…' »)
  //   provider      : hébergement pour la PR. Défaut : defaultProvider
  //   tag           : false pour ne pas poser de tag sur ce dépôt. Défaut : true
  //   disabled      : true pour ignorer ce dépôt sans supprimer son entrée. Défaut : false
  //   linuxKey      : clé de "linux.manifests" à mettre à jour avec le tag. Absent = pas de déploiement Linux
  //   templateCheck : comparaison des templates du dépôt avec le paquet fournisseur (voir chapel). Absent = aucune
  "projets": [
    { "name": "AuthenticationServer",  "package": "AuthenticationServer",  "originBranch": "develop", "repoUrl": "https://dev.azure.com/ORGANISATION/PROJET/_git/AuthenticationServer" },
    { "name": "chapel",                "package": "chapel",                "originBranch": "develop", "repoUrl": "https://dev.azure.com/ORGANISATION/PROJET/_git/chapel",
      "linuxKey": "chapel",
      "templateCheck": {
        // Dossier du dépôt contenant les templates de référence (copies des fichiers fournisseur d'origine).
        "templateDir": "template",
        // Dossier où l'équipe fait le merge manuel (templates avec personnalisations). Indiqué dans les avertissements.
        "mergeDir": "livrables/Common",
        // Sous-dossier du war où se trouvent les fichiers. Vide = racine du war.
        "zipSubPath": "",
        // true = une différence de fins de ligne seule (CRLF / LF) n'est pas considérée comme une modification.
        "ignoreLineEndings": true
      } },
    { "name": "fxsentry",              "package": "fxsentry",              "originBranch": "develop", "repoUrl": "https://dev.azure.com/ORGANISATION/PROJET/_git/fxsentry", "linuxKey": "fxsentry" },
    { "name": "liquidityhub",          "package": "liquidityhub",          "originBranch": "develop", "repoUrl": "https://dev.azure.com/ORGANISATION/PROJET/_git/liquidityhub", "linuxKey": "liquidityhub" },
    // fx_srv et open_srv : fichier pipeline à la racine du dépôt.
    { "name": "fx_srv",                "package": "fx_srv",                "originBranch": "develop", "repoUrl": "https://dev.azure.com/ORGANISATION/PROJET/_git/fx_srv", "pipelineFile": "azure-pipelines.yml" },
    { "name": "open_srv",              "package": "open_srv",              "originBranch": "develop", "repoUrl": "https://dev.azure.com/ORGANISATION/PROJET/_git/open_srv", "pipelineFile": "azure-pipelines.yml" },
    { "name": "ratehub-server",        "package": "ratehub-server",        "originBranch": "develop", "repoUrl": "https://dev.azure.com/ORGANISATION/PROJET/_git/ratehub-server", "linuxKey": "ratehub-server" },
    { "name": "sentry-ws-server",      "package": "sentry-ws-server",      "originBranch": "develop", "repoUrl": "https://dev.azure.com/ORGANISATION/PROJET/_git/sentry-ws-server" },
    { "name": "webswing-admin-server", "package": "webswing-admin-server", "originBranch": "develop", "repoUrl": "https://dev.azure.com/ORGANISATION/PROJET/_git/webswing-admin-server" },
    // mqbridge : une entrée par dépôt mqbridge réel (liste à compléter).
    { "name": "mqbridge-a",            "package": "mqbridge",              "originBranch": "develop", "repoUrl": "https://dev.azure.com/ORGANISATION/PROJET/_git/mqbridge-a" },
    { "name": "mqbridge-b",            "package": "mqbridge",              "originBranch": "develop", "repoUrl": "https://dev.azure.com/ORGANISATION/PROJET/_git/mqbridge-b" }
  ],

  // ---------------------------------------------------------------------------------- dépôt GitHub Linux (étape 8)

  "linux": {
    "name": "fx-linux-deploiement",
    "repoUrl": "https://github.com/ORGANISATION/fx-linux-deploiement.git",
    // Branche de départ de feature/{version} et cible de la PR.
    "originBranch": "main",
    "provider": "github",
    // Dossier des manifestes et clé mise à jour avec le tag : fx_app_version: "v4.25.42.25.B-1.0.0.0"
    "manifestDir": "manifest",
    "versionKey": "fx_app_version",
    // Branche utilisée pour un tag incrémental lancé sans version (option -TagIncremental sans -Version).
    "adHocBranchFormat": "feature/{tag}",
    // Manifestes à mettre à jour par projet (clé = "linuxKey" du projet). * = début de nom quelconque.
    // Tous les fichiers trouvés sont mis à jour ; un motif sans fichier correspondant est signalé.
    "manifests": {
      "chapel":         ["*fxtresorerie_1.yml", "*fxtresorerie_5.yml"],
      "ratehub-server": ["*fxtresorerie_2.yml", "*fxtresorerie_6.yml"],
      "fxsentry":       ["*fxtresorerie_3.yml", "*fxtresorerie_7.yml"],
      "liquidityhub":   ["*fxtresorerie_4.yml", "*fxtresorerie_8.yml"]
    }
  }
}
````

### `lib/Commun.ps1`

````powershell
#Requires -Version 7.2
# Fonctions communes : journalisation, configuration, état, saisies, utilitaires.

Set-StrictMode -Version Latest
$PSNativeCommandUseErrorActionPreference = $false

$script:Ctx = [ordered]@{
    Config       = $null    # configuration chargée (PSCustomObject)
    ConfigPath   = $null
    Livraison    = $null    # dossier fournisseur reçu
    Version      = $null    # numéro de la nouvelle version
    Simulation   = $true    # aucune action distante (push, tag, PR, pipeline, upload) si vrai
    NonInteractif = $false
    PaquetsDeposes = $false # confirme d'avance le dépôt Artifactory (mode non interactif)
    TransfertTermine = $false # confirme d'avance la fin du pipeline Fx_Maintenance (mode non interactif)
    SansAttente = $false # ne pas attendre la fin du pipeline Fx_Maintenance à l'étape 4
    DossierVersion = $null  # <workRoot>/<version>
    FichierLog   = $null
    FichierAvert = $null
    Etat         = $null
}

# --------------------------------------------------------------------------- journalisation

function Write-Log {
    param(
        [Parameter(Mandatory)][string]$Message,
        [ValidateSet('INFO', 'OK', 'WARN', 'ERREUR', 'ETAPE', 'SIMU')][string]$Niveau = 'INFO'
    )
    $couleur = @{ INFO = 'Gray'; OK = 'Green'; WARN = 'Yellow'; ERREUR = 'Red'; ETAPE = 'Cyan'; SIMU = 'Magenta' }[$Niveau]
    $prefixe = @{ INFO = '   '; OK = ' ✔ '; WARN = ' ⚠ '; ERREUR = ' ✖ '; ETAPE = '== '; SIMU = ' ~ ' }[$Niveau]
    Write-Host "$prefixe$Message" -ForegroundColor $couleur
    $ligne = '{0:yyyy-MM-dd HH:mm:ss} [{1,-6}] {2}' -f (Get-Date), $Niveau, $Message
    if ($script:Ctx.FichierLog) { Add-Content -LiteralPath $script:Ctx.FichierLog -Value $ligne -Encoding utf8 }
    if ($Niveau -in 'WARN', 'ERREUR' -and $script:Ctx.FichierAvert) {
        Add-Content -LiteralPath $script:Ctx.FichierAvert -Value $ligne -Encoding utf8
    }
}

function Write-Etape([string]$Titre) {
    Write-Host ''
    Write-Log -Niveau ETAPE -Message $Titre
}

# --------------------------------------------------------------------------- configuration

function Import-Config([string]$Chemin) {
    if (-not (Test-Path -LiteralPath $Chemin)) {
        throw "Fichier de configuration introuvable : $Chemin (copier config/config.example.json vers config/config.json et l'adapter)"
    }
    $cfg = Get-Content -LiteralPath $Chemin -Raw -Encoding utf8 | ConvertFrom-Json
    $script:Ctx.Config = $cfg
    $script:Ctx.ConfigPath = (Resolve-Path -LiteralPath $Chemin).Path
    return $cfg
}

function Get-Cfg {
    # Lit une valeur de config par chemin pointé, avec valeur par défaut : Get-Cfg 'database.originBranch' 'develop'
    param([string]$Chemin, $Defaut = $null, $Objet = $script:Ctx.Config)
    $courant = $Objet
    foreach ($partie in $Chemin.Split('.')) {
        if ($null -eq $courant) { return $Defaut }
        $prop = $courant.PSObject.Properties[$partie]
        if (-not $prop) { return $Defaut }
        $courant = $prop.Value
    }
    if ($null -eq $courant -or ($courant -is [string] -and $courant -eq '')) { return $Defaut }
    return $courant
}

function Format-Modele([string]$Modele, [hashtable]$Valeurs = @{}) {
    # Remplace {version}, {branch}... dans un modèle de nom.
    $v = @{ version = $script:Ctx.Version } + $Valeurs
    $res = $Modele
    foreach ($k in $v.Keys) { $res = $res.Replace("{$k}", [string]$v[$k]) }
    return $res
}

function Get-NomBranche { Format-Modele (Get-Cfg 'branchFormat' 'feature/{version}') }
function Get-NomTag     { Format-Modele (Get-Cfg 'tags.format' 'v{version}-1.0.0.0') }

# --------------------------------------------------------------------------- dossiers de travail / état

function Get-WorkRoot {
    # workRoot relatif = relatif au dossier de l'outil (MajFournisseur).
    $outil = Split-Path $PSScriptRoot -Parent
    return [System.IO.Path]::GetFullPath((Get-Cfg 'workRoot' 'travail'), $outil)
}

function Initialize-DossierVersion {
    $racine = Get-WorkRoot
    $dv = Join-Path $racine $script:Ctx.Version
    foreach ($d in @($dv, (Join-Path $dv 'logs'), (Join-Path $dv 'rapports'), (Join-Path $dv 'artifactory'))) {
        New-Item -ItemType Directory -Force -Path $d | Out-Null
    }
    New-Item -ItemType Directory -Force -Path (Get-DossierDepots) | Out-Null
    $script:Ctx.DossierVersion = $dv
    $horodatage = Get-Date -Format 'yyyyMMdd-HHmmss'
    $script:Ctx.FichierLog = Join-Path $dv "logs\maj-$horodatage.log"
    $script:Ctx.FichierAvert = Join-Path $dv 'logs\avertissements.log'
    $script:Ctx.Etat = Read-Etat
    Write-Log "Dossier de travail : $dv"
    Write-Log "Journal : $($script:Ctx.FichierLog)"
}

function Get-DossierDepots {
    # Clones partagés entre versions (évite de recloner à chaque livraison).
    return Join-Path (Get-WorkRoot) '_depots'
}

function Get-DossierRapports  { Join-Path $script:Ctx.DossierVersion 'rapports' }
function Get-DossierArtifactory { Join-Path $script:Ctx.DossierVersion 'artifactory' }

function Read-Etat {
    $f = Join-Path $script:Ctx.DossierVersion 'etat.json'
    $e = $null
    if (Test-Path -LiteralPath $f) {
        try { $e = Get-Content -LiteralPath $f -Raw -Encoding utf8 | ConvertFrom-Json -AsHashtable } catch { $e = $null }
        if ($e -isnot [hashtable]) {
            # Fichier vide ou tronqué (arrêt brutal) : on le met de côté et on repart d'un état vierge.
            $copie = "$f.illisible-$(Get-Date -Format 'yyyyMMdd-HHmmss')"
            Move-Item -LiteralPath $f -Destination $copie -Force
            Write-Log -Niveau WARN "etat.json illisible, mis de côté ($copie) : l'avancement repart de zéro (les étapes déjà faites seront reconnues à la relance)"
            $e = $null
        }
    }
    if (-not $e) { $e = @{ version = $script:Ctx.Version; etapes = @{}; branches = @{}; tags = @{}; pullRequests = @{} } }
    foreach ($k in 'etapes', 'branches', 'tags', 'pullRequests') { if (-not $e.ContainsKey($k)) { $e[$k] = @{} } }
    $e.livraison = $script:Ctx.Livraison
    return $e
}

function Save-Etat {
    # Écriture dans un fichier temporaire puis remplacement : un arrêt brutal ne laisse jamais un état tronqué.
    $f = Join-Path $script:Ctx.DossierVersion 'etat.json'
    $tmp = "$f.tmp"
    $script:Ctx.Etat | ConvertTo-Json -Depth 10 | Set-Content -LiteralPath $tmp -Encoding utf8
    Move-Item -LiteralPath $tmp -Destination $f -Force
}

function Set-EtatEtape([string]$Etape, [string]$Statut, [string]$Detail = '') {
    $script:Ctx.Etat.etapes[$Etape] = @{ statut = $Statut; detail = $Detail; date = (Get-Date -Format 'yyyy-MM-dd HH:mm:ss'); simulation = $script:Ctx.Simulation }
    Save-Etat
}

function Register-Branche {
    # Mémorise une branche poussée (sert ensuite aux pull requests).
    param([string]$Cle, [string]$Depot, [string]$Url, [string]$Chemin, [string]$Branche, [string]$Base, [string]$Fournisseur)
    # Une branche déjà poussée en réel le reste, même si l'étape est relancée ensuite en simulation.
    $dejaPoussee = $script:Ctx.Etat.branches.ContainsKey($Cle) -and $script:Ctx.Etat.branches[$Cle].poussee -and
                   $script:Ctx.Etat.branches[$Cle].branche -eq $Branche
    $script:Ctx.Etat.branches[$Cle] = @{
        depot = $Depot; url = $Url; chemin = $Chemin; branche = $Branche; base = $Base
        fournisseur = $Fournisseur; poussee = ((-not $script:Ctx.Simulation) -or $dejaPoussee)
    }
    Save-Etat
}

# --------------------------------------------------------------------------- saisies

function Read-Confirmation([string]$Question, [bool]$Defaut = $true) {
    if ($script:Ctx.NonInteractif) { return $Defaut }
    $suffixe = if ($Defaut) { '[O/n]' } else { '[o/N]' }
    $r = Read-Host "$Question $suffixe"
    if ([string]::IsNullOrWhiteSpace($r)) { return $Defaut }
    return $r.Trim().ToLower() -in 'o', 'oui', 'y', 'yes'
}

function Read-Valeur([string]$Question, [string]$Defaut = '') {
    if ($script:Ctx.NonInteractif) { return $Defaut }
    $aff = if ($Defaut) { "$Question [$Defaut]" } else { $Question }
    $r = Read-Host $aff
    if ([string]::IsNullOrWhiteSpace($r)) { return $Defaut }
    return $r.Trim()
}

function Confirm-ActionDistante([string]$Description) {
    # Garde-fou avant toute action visible par les autres (push, tag, PR, pipeline, upload).
    if ($script:Ctx.Simulation) { Write-Log -Niveau SIMU "[simulation] $Description"; return $false }
    return $true
}

# --------------------------------------------------------------------------- fichiers

function Find-FichierLivraison([string]$Motif) {
    # Motif relatif à la livraison, jokers autorisés (ex. installables/chapel-*-SNAPSHOT.war).
    # La livraison est échappée : un [ ou ] dans son chemin ne doit pas être lu comme un joker.
    $chemin = Join-Path ([WildcardPattern]::Escape($script:Ctx.Livraison)) $Motif
    $trouves = @(Get-Item -Path $chemin -ErrorAction SilentlyContinue)
    return $trouves
}

function Read-TexteAvecDetection {
    # Lit un fichier texte en détectant l'encodage (BOM UTF-8/UTF-16, UTF-8 strict, sinon repli).
    param([string]$Chemin, [string]$EncodageRepli = 'windows-1252')
    $octets = [System.IO.File]::ReadAllBytes($Chemin)
    if ($octets.Length -ge 3 -and $octets[0] -eq 0xEF -and $octets[1] -eq 0xBB -and $octets[2] -eq 0xBF) {
        return @{ Texte = [System.Text.Encoding]::UTF8.GetString($octets, 3, $octets.Length - 3); Encodage = 'UTF-8 (BOM)' }
    }
    if ($octets.Length -ge 2 -and $octets[0] -eq 0xFF -and $octets[1] -eq 0xFE) {
        return @{ Texte = [System.Text.Encoding]::Unicode.GetString($octets, 2, $octets.Length - 2); Encodage = 'UTF-16 LE' }
    }
    if ($octets.Length -ge 2 -and $octets[0] -eq 0xFE -and $octets[1] -eq 0xFF) {
        return @{ Texte = [System.Text.Encoding]::BigEndianUnicode.GetString($octets, 2, $octets.Length - 2); Encodage = 'UTF-16 BE' }
    }
    # UTF-16 sans BOM : un octet sur deux est nul dans un texte essentiellement latin.
    $echantillon = [Math]::Min($octets.Length, 4096) -band -2
    if ($echantillon -ge 8) {
        $nulsPairs = 0; $nulsImpairs = 0
        for ($i = 0; $i -lt $echantillon; $i += 2) {
            if ($octets[$i] -eq 0) { $nulsPairs++ }
            if ($octets[$i + 1] -eq 0) { $nulsImpairs++ }
        }
        $moitie = $echantillon / 2
        if ($nulsImpairs -gt $moitie * 0.4 -and $nulsPairs -lt $moitie * 0.05) {
            return @{ Texte = [System.Text.Encoding]::Unicode.GetString($octets); Encodage = 'UTF-16 LE (sans BOM)' }
        }
        if ($nulsPairs -gt $moitie * 0.4 -and $nulsImpairs -lt $moitie * 0.05) {
            return @{ Texte = [System.Text.Encoding]::BigEndianUnicode.GetString($octets); Encodage = 'UTF-16 BE (sans BOM)' }
        }
    }
    try {
        $strict = [System.Text.UTF8Encoding]::new($false, $true)
        return @{ Texte = $strict.GetString($octets); Encodage = 'UTF-8' }
    } catch {
        try { [System.Text.Encoding]::RegisterProvider([System.Text.CodePagesEncodingProvider]::Instance) } catch { }
        $enc = [System.Text.Encoding]::GetEncoding($EncodageRepli)
        return @{ Texte = $enc.GetString($octets); Encodage = $EncodageRepli }
    }
}

function Write-TexteUtf8([string]$Chemin, [string]$Texte, [bool]$Bom = $false) {
    [System.IO.File]::WriteAllText($Chemin, $Texte, [System.Text.UTF8Encoding]::new($Bom))
}

function Set-VariableYaml {
    # Met à jour une variable de pipeline Azure DevOps, sous l'une des deux formes :
    #   nomVar: 'valeur'                    (forme courte)
    #   - name: nomVar <retour> value: '…'  (forme liste)
    # La recherche est limitée au bloc « variables: » de premier niveau s'il existe (évite de modifier un
    # « version: » d'une tâche). La première occurrence est retenue ; une clé suivie d'un sous-bloc est ignorée.
    # Conserve guillemets et commentaire. Retourne l'ancienne valeur, ou $null si introuvable.
    param([string]$Chemin, [string]$Variable, [string]$NouvelleValeur)
    $lu = Read-TexteAvecDetection $Chemin
    $texte = $lu.Texte
    $debut = 0; $fin = $texte.Length
    $bloc = [regex]::Match($texte, '(?m)^variables[ \t]*:[ \t]*(#[^\r\n]*)?\r?$')
    if ($bloc.Success) {
        $debut = $bloc.Index + $bloc.Length
        $suivant = [regex]::Match($texte.Substring($debut), '(?m)^[^\s#\-]')   # prochaine clé de premier niveau
        if ($suivant.Success) { $fin = $debut + $suivant.Index }
    }
    $v = [regex]::Escape($Variable)
    $formes = @(
        "(?m)^(?<avant>[ \t]*-?[ \t]*$v[ \t]*:[ \t]*)(?<q>['`"]?)(?<val>[^'`"\r\n#]*?)\k<q>(?<apres>[ \t]*(#[^\r\n]*)?)(?=\r?$)",
        "(?m)^(?<avant>[ \t]*-[ \t]*name[ \t]*:[ \t]*['`"]?$v['`"]?[ \t]*\r?\n[ \t]*value[ \t]*:[ \t]*)(?<q>['`"]?)(?<val>[^'`"\r\n#]*?)\k<q>(?<apres>[ \t]*(#[^\r\n]*)?)(?=\r?$)"
    )
    $retenu = $null
    foreach ($f in $formes) {
        foreach ($m in [regex]::Matches($texte, $f)) {
            if ($m.Index -lt $debut -or $m.Index -ge $fin) { continue }
            if (-not $m.Groups['q'].Value -and -not $m.Groups['val'].Value) { continue }   # sous-bloc, pas une valeur
            if (-not $retenu -or $m.Index -lt $retenu.Index) { $retenu = $m }
            break
        }
    }
    if (-not $retenu) { return $null }
    $q = if ($retenu.Groups['q'].Value) { $retenu.Groups['q'].Value } else { "'" }
    $nouveau = $retenu.Groups['avant'].Value + $q + $NouvelleValeur + $q + $retenu.Groups['apres'].Value
    $texte = $texte.Substring(0, $retenu.Index) + $nouveau + $texte.Substring($retenu.Index + $retenu.Length)
    Write-TexteUtf8 $Chemin $texte ($lu.Encodage -eq 'UTF-8 (BOM)')
    return $retenu.Groups['val'].Value
}

````

### `lib/Git.ps1`

````powershell
#Requires -Version 7.2
# Opérations git. Les actions distantes (push, push de tag) respectent le mode simulation.

function Invoke-Git {
    # Fonction volontairement « simple » (sans param()) : les options git (-m, -B, --prune…) arrivent
    # telles quelles dans $args au lieu d'être interprétées comme paramètres PowerShell.
    # Usage : Invoke-Git <dossierDepot> <arguments git...>
    $Depot = [string]$args[0]
    [string[]]$Arguments = @($args | Select-Object -Skip 1 | ForEach-Object { [string]$_ })
    $sortie = & git -C $Depot @Arguments 2>&1
    $code = $LASTEXITCODE
    $texte = ($sortie | ForEach-Object { "$_" }) -join "`n"
    if ($code -ne 0) { throw "git $($Arguments -join ' ') a échoué (code $code) dans $Depot :`n$texte" }
    return $texte
}

function Test-Git([string]$Depot, [string[]]$Arguments) {
    & git -C $Depot @Arguments 2>&1 | Out-Null
    return $LASTEXITCODE -eq 0
}

function Get-NomDepotDepuisUrl([string]$Url) {
    $nom = ($Url.TrimEnd('/') -split '[/:]')[-1]
    return ($nom -replace '\.git$', '')
}

function Sync-Depot {
    # Clone le dépôt s'il n'existe pas, sinon fetch. Refuse de continuer si des modifications locales traînent.
    param([Parameter(Mandatory)][string]$Url, [string]$Nom)
    if (-not $Nom) { $Nom = Get-NomDepotDepuisUrl $Url }
    $chemin = Join-Path (Get-DossierDepots) $Nom
    if (-not (Test-Path -LiteralPath (Join-Path $chemin '.git'))) {
        Write-Log "Clonage de $Url"
        $sortie = & git clone --quiet $Url $chemin 2>&1
        if ($LASTEXITCODE -ne 0) { throw "Clonage impossible de $Url :`n$($sortie -join "`n")" }
    } else {
        Write-Log "Mise à jour du clone local $chemin"
        $actuelle = (& git -C $chemin remote get-url origin 2>$null)
        if ($actuelle -and $actuelle -ne $Url) { Invoke-Git $chemin remote set-url origin $Url | Out-Null }
        Invoke-Git $chemin fetch origin --prune --tags --force --quiet | Out-Null
    }
    $statut = Invoke-Git $chemin status --porcelain
    if ($statut) {
        throw ("Le clone $chemin contient des modifications non commitées (rien n'a été écrasé) :`n$statut`n" +
            "  - si c'est un merge manuel à garder : git -C `"$chemin`" add -A ; git -C `"$chemin`" commit -m `"...`" ; git -C `"$chemin`" push`n" +
            "  - si ce sont des restes à jeter     : git -C `"$chemin`" reset --hard ; git -C `"$chemin`" clean -fd`n" +
            "puis relancer l'étape.")
    }
    $nomUtil = Get-Cfg 'git.userName'
    $mailUtil = Get-Cfg 'git.userEmail'
    if ($nomUtil) { Invoke-Git $chemin config user.name $nomUtil | Out-Null }
    if ($mailUtil) { Invoke-Git $chemin config user.email $mailUtil | Out-Null }
    return $chemin
}

function Switch-BrancheTravail {
    # Positionne le clone sur la branche de travail. Si elle existe déjà sur origin (relance), on la reprend ;
    # sinon on la crée à partir de origin/<base>.
    param([string]$Depot, [string]$Branche, [string]$Base)
    if (-not (Test-Git $Depot @('rev-parse', '--verify', '--quiet', "refs/remotes/origin/$Base"))) {
        throw "La branche d'origine '$Base' n'existe pas sur origin dans $Depot"
    }
    if (Test-Git $Depot @('rev-parse', '--verify', '--quiet', "refs/remotes/origin/$Branche")) {
        Write-Log "La branche $Branche existe déjà sur origin : reprise de celle-ci"
        Invoke-Git $Depot checkout --quiet -B $Branche "origin/$Branche" | Out-Null
    } else {
        Write-Log "Création de la branche $Branche depuis origin/$Base"
        Invoke-Git $Depot checkout --quiet -B $Branche "origin/$Base" | Out-Null
    }
}

function Save-Commit {
    # Commit de tous les changements. Retourne $true si un commit a été créé.
    param([string]$Depot, [string]$Message)
    Invoke-Git $Depot add --all | Out-Null
    $statut = Invoke-Git $Depot status --porcelain
    if (-not $statut) { Write-Log 'Aucun changement à valider (déjà à jour)'; return $false }
    Invoke-Git $Depot commit --quiet -m $Message | Out-Null
    Write-Log -Niveau OK "Commit : $Message"
    return $true
}

function Push-Branche([string]$Depot, [string]$Branche) {
    if (-not (Confirm-ActionDistante "git push origin $Branche ($Depot)")) { return }
    Invoke-Git $Depot push --quiet -u origin $Branche | Out-Null
    Write-Log -Niveau OK "Branche poussée : $Branche"
}

function Test-TagDistant([string]$Depot, [string]$Tag) {
    $r = & git -C $Depot ls-remote --tags origin "refs/tags/$Tag" 2>$null
    return [bool]$r
}

function New-TagPousse {
    # Retourne 'pousse' (créé maintenant), 'existe' (déjà sur origin) ou 'simule' (mode simulation).
    param([string]$Depot, [string]$Tag, [string]$Ref, [string]$Message)
    if (Test-TagDistant $Depot $Tag) { Write-Log -Niveau WARN "Le tag $Tag existe déjà sur origin : ignoré"; return 'existe' }
    if (-not (Confirm-ActionDistante "création et push du tag $Tag sur $Ref ($Depot)")) { return 'simule' }
    if (Test-Git $Depot @('rev-parse', '--verify', '--quiet', "refs/tags/$Tag")) { Invoke-Git $Depot tag -d $Tag | Out-Null }
    Invoke-Git $Depot tag -a $Tag $Ref -m $Message | Out-Null
    Invoke-Git $Depot push --quiet origin "refs/tags/$Tag" | Out-Null
    Write-Log -Niveau OK "Tag poussé : $Tag"
    return 'pousse'
}

function Reset-Depot([string]$Depot) {
    # Après un échec en cours d'étape (avant commit) : remet le clone propre pour permettre la relance.
    & git -C $Depot reset --quiet --hard 2>&1 | Out-Null
    & git -C $Depot clean -fdq 2>&1 | Out-Null
    Write-Log -Niveau WARN "Modifications non validées annulées dans $Depot (échec de l'étape avant commit)"
}
````

### `lib/Livraison.ps1`

````powershell
#Requires -Version 7.2
# Analyse du dossier livré par le fournisseur : détection de version et inventaire.

function Get-VersionsCandidates {
    # Cherche le numéro de la NOUVELLE version : install.log d'abord, puis les noms de fichiers de la livraison.
    # Attention : database/DeltaDbFrom.<n> porte le numéro de la version PRÉCÉDENTE ; il n'est donc pas utilisé ici.
    $regles = @(Get-Cfg 'versionDetection' @(
            [pscustomobject]@{ motif = 'installables/*-SNAPSHOT.war'; regex = '^.+?-(?<version>[^-]+)-SNAPSHOT\.war$' }
            [pscustomobject]@{ motif = 'doc/Database.HTML.Documentation-*.zip'; regex = '^Database\.HTML\.Documentation-(?<version>.+)\.zip$' }
            [pscustomobject]@{ motif = 'doc/release notes DESJ *.pdf'; regex = '^release notes DESJ (?<version>.+)\.pdf$' }
        ))
    $candidats = [ordered]@{}
    # Source principale : install.log, ligne « Release package version xxxxxx ».
    # Lecture en flux (le fichier peut peser ~50 Mo) avec arrêt à la première occurrence.
    $log = Join-Path $script:Ctx.Livraison (Get-Cfg 'installLog.path' 'install.log')
    if (Test-Path -LiteralPath $log) {
        $regexLog = Get-Cfg 'installLog.regex' '(?i)Release\s+package\s+version\s*[:=]?\s*(?<version>[^\s,;]+)'
        $m = Select-String -LiteralPath $log -Pattern $regexLog -List | Select-Object -First 1
        if ($m) {
            $v = $m.Matches[0].Groups['version'].Value
            $candidats[$v] = [System.Collections.Generic.List[string]]::new()
            $candidats[$v].Add("install.log ligne $($m.LineNumber)")
        } else {
            Write-Log -Niveau WARN "install.log présent mais sans ligne « Release package version »"
        }
    }
    foreach ($r in $regles) {
        foreach ($f in (Find-FichierLivraison $r.motif)) {
            $m = [regex]::Match($f.Name, $r.regex)
            if ($m.Success) {
                $v = $m.Groups['version'].Value
                if (-not $candidats.Contains($v)) { $candidats[$v] = [System.Collections.Generic.List[string]]::new() }
                $candidats[$v].Add($f.Name)
            }
        }
    }
    return $candidats
}

function Resolve-Version {
    # Détermine la version : paramètre explicite, sinon détection (avec confirmation si interactif).
    param([string]$VersionImposee)
    if ($VersionImposee) { return $VersionImposee }
    $candidats = Get-VersionsCandidates
    if ($candidats.Count -eq 0) {
        Write-Log -Niveau WARN "Numéro de la nouvelle version introuvable (ni dans install.log, ni dans les noms de fichiers)"
        return (Read-VersionObligatoire)
    }
    $premier = @($candidats.Keys)[0]
    $depuisLog = [bool]($candidats[$premier] -like 'install.log*')
    if ($depuisLog -and $candidats.Count -gt 1) {
        # install.log fait foi ; les autres noms ne servent qu'au contrôle.
        Write-Log "Version lue dans install.log : $premier"
        foreach ($k in @($candidats.Keys | Select-Object -Skip 1)) {
            Write-Log -Niveau WARN "Numéro différent dans les noms de fichiers : $k <- $($candidats[$k] -join ', ') (install.log fait foi)"
        }
    } elseif ($candidats.Count -gt 1) {
        Write-Log -Niveau WARN 'Plusieurs numéros de version dans les noms de fichiers, et pas de install.log pour trancher :'
        foreach ($k in $candidats.Keys) { Write-Log -Niveau WARN "  $k  <- $($candidats[$k] -join ', ')" }
        return (Read-VersionObligatoire)   # pas de valeur proposée : le choix doit être explicite
    } else {
        Write-Log "Version détectée : $premier (d'après $($candidats[$premier] -join ', '))"
    }
    return (Read-Valeur 'Numéro de la nouvelle version' $premier)
}

function Read-VersionObligatoire {
    # Demande le numéro de la nouvelle version tant qu'il n'est pas valide. Sans menu : erreur explicite.
    if ($script:Ctx.NonInteractif) { throw 'Numéro de la nouvelle version introuvable ou ambigu : le fournir avec le paramètre -Version' }
    for ($essai = 1; $essai -le 5; $essai++) {
        $v = Read-Valeur 'Numéro de la NOUVELLE version (ex. 4.25.42.25.B)'
        if ($v -match '^[\w.\-]+$') { return $v }
        Write-Host '   Numéro obligatoire (lettres, chiffres, points, tirets).' -ForegroundColor Yellow
    }
    throw 'Numéro de la nouvelle version non fourni : arrêt'
}

function Get-DossierDeltaDb {
    # database/DeltaDbFrom.<version précédente>. S'il y en a plusieurs, on ne devine pas : on demande
    # (une seule fois par lancement), ou erreur sans menu.
    $d = @(Find-FichierLivraison 'database/DeltaDbFrom.*' | Where-Object PSIsContainer)
    if ($d.Count -eq 0) { return $null }
    if ($d.Count -eq 1) { return $d[0].FullName }
    $cle = "$($script:Ctx.Livraison)"
    if ((Get-Variable -Scope Script -Name DeltaChoisi -ErrorAction SilentlyContinue) -and $script:DeltaChoisi.Livraison -eq $cle) {
        return $script:DeltaChoisi.Chemin
    }
    Write-Log -Niveau WARN "Plusieurs dossiers de script BD dans la livraison : $($d.Name -join ', ')"
    if ($script:Ctx.NonInteractif) { throw "Plusieurs dossiers DeltaDbFrom.* : ne laisser que le bon dans la livraison, ou lancer avec le menu pour choisir" }
    for ($i = 0; $i -lt $d.Count; $i++) { Write-Host ('  {0}. {1}' -f ($i + 1), $d[$i].Name) }
    $essai = 0
    do {
        if (++$essai -gt 5) { throw 'Aucun dossier DeltaDbFrom choisi : arrêt' }
        $choix = Read-Valeur 'Numéro du dossier à utiliser'
    } until ($choix -match '^\d+$' -and [int]$choix -ge 1 -and [int]$choix -le $d.Count)
    $script:DeltaChoisi = @{ Livraison = $cle; Chemin = $d[[int]$choix - 1].FullName }
    return $script:DeltaChoisi.Chemin
}

function Get-VersionDepartDelta {
    # Version précédente, lue dans le nom du dossier DeltaDbFrom.<version> ($null si absent).
    $delta = Get-DossierDeltaDb
    if (-not $delta) { return $null }
    return ((Split-Path $delta -Leaf) -replace '^DeltaDbFrom\.', '')
}

function Get-ScriptUpgradeSource {
    $delta = Get-DossierDeltaDb
    if (-not $delta) { return $null }
    $f = Join-Path $delta 'UpgradeScript.sql'
    if (Test-Path -LiteralPath $f) { return $f }
    return $null
}

function Get-PackagesPresents {
    # Retourne les définitions de paquets dont la source est présente dans la livraison.
    # Un dossier source (ex. mqbridge) n'est retenu que s'il contient au moins un fichier.
    if (-not (Get-Variable -Scope Script -Name DossiersVidesSignales -ErrorAction SilentlyContinue)) {
        $script:DossiersVidesSignales = [System.Collections.Generic.HashSet[string]]::new()
    }
    $presents = @()
    foreach ($p in (Get-Cfg 'packages' @())) {
        $src = @(Find-FichierLivraison $p.source)
        $utiles = @($src | Where-Object { -not $_.PSIsContainer -or (Get-ChildItem -LiteralPath $_.FullName -Recurse -File | Select-Object -First 1) })
        if ($src.Count -and -not $utiles.Count -and $script:DossiersVidesSignales.Add($p.name)) {
            Write-Log -Niveau WARN "$($p.name) : $($p.source) est présent mais vide, paquet considéré comme absent"
        }
        if ($utiles.Count) { $presents += $p }
    }
    return $presents
}

function Show-Inventaire {
    Write-Etape "Inventaire de la livraison $($script:Ctx.Livraison)"
    $script = Get-ScriptUpgradeSource
    if ($script) { Write-Log -Niveau OK "Script BD : $script (delta depuis la version $(Get-VersionDepartDelta))" } else { Write-Log 'Script BD : absent (pas de changement base de données)' }

    $presents = @(Get-PackagesPresents)
    foreach ($p in (Get-Cfg 'packages' @())) {
        if ($p -in $presents) {
            $src = @(Find-FichierLivraison $p.source)
            Write-Log -Niveau OK ("Paquet {0,-22} <- {1}" -f $p.name, ($src.Name -join ', '))
        } else {
            Write-Log ("Paquet {0,-22}    absent" -f $p.name)
        }
    }

    $projets = @(Get-ProjetsConcernes)
    Write-Log "Dépôts projets concernés : $(if ($projets) { ($projets.name -join ', ') } else { 'aucun' })"

    # Fichiers présents mais non traités par l'outil (pour information)
    $connus = @((Get-Cfg 'packages' @()).source) + @('database/*', 'doc/*', 'install.log', 'install.properties')
    $nonTraites = Get-ChildItem -LiteralPath $script:Ctx.Livraison -Recurse -File | ForEach-Object {
        $rel = [System.IO.Path]::GetRelativePath($script:Ctx.Livraison, $_.FullName).Replace('\', '/')
        $couvert = $false
        foreach ($c in $connus) {
            $base = $c.TrimEnd('*').TrimEnd('/')
            if ($rel -like $c -or $rel -like "$base/*") { $couvert = $true; break }
        }
        if (-not $couvert) { $rel }
    }
    if ($nonTraites) { Write-Log "Fichiers non traités par l'outil : $($nonTraites -join ', ')" }
    return [pscustomobject]@{ ScriptBd = $script; Packages = $presents; Projets = $projets }
}
````

### `lib/SqlOutils.cs`

````csharp
// Traitements lourds sur les scripts SQL (jusqu'à plusieurs dizaines de Mo / millions de lignes).
// Écrit en C# car une boucle PowerShell ligne à ligne prend plusieurs minutes sur 40 Mo.
// Chargé par lib/Sql.ps1 via Add-Type.
using System;
using System.Collections.Generic;
using System.Text;
using System.Text.RegularExpressions;

namespace MajFournisseur
{
    public class LigneModifiee
    {
        public int Ligne;
        public string Raison;
        public string Avant;
    }

    public class ResultatPreparation
    {
        public string Texte;
        public List<LigneModifiee> Modifications = new List<LigneModifiee>();
        public int Sections;
        public int Grants; // lignes GRANT / print 'GRANTING' mises en commentaire
        public List<string> Avertissements = new List<string>();
    }

    public static class SqlOutils
    {
        const RegexOptions Opts = RegexOptions.Compiled | RegexOptions.CultureInvariant;
        static readonly Regex RegexGo = new Regex(@"^\s*go\s*(--.*)?$", Opts | RegexOptions.IgnoreCase);
        static readonly Regex RegexEnd = new Regex(@"^\s*(--\s*)?end\b", Opts | RegexOptions.IgnoreCase);
        static readonly Regex RegexExecGrantView = new Regex(@"exec\s*\(\s*'--\s*grant\s+view", Opts | RegexOptions.IgnoreCase);
        // Ligne de suite d'un GRANT écrit sur plusieurs lignes
        static readonly Regex RegexSuiteGrant = new Regex(@"^\s*(,|(to|on|with\s+grant\s+option|as|cascade)\b)", Opts | RegexOptions.IgnoreCase);
        // IF / ELSE dont l'instruction est sur la ligne suivante (pas de begin)
        static readonly Regex RegexIfElse = new Regex(@"^\s*(if\b(?!.*\bbegin\s*$).*|else\s*)$", Opts | RegexOptions.IgnoreCase);
        static readonly Regex RegexGrantDansIf = new Regex(@"^\s*(if|else)\b.*\bgrant\s", Opts | RegexOptions.IgnoreCase);

        static bool EstCommentee(string l)
        {
            int i = 0;
            while (i < l.Length && char.IsWhiteSpace(l[i])) i++;
            return i + 1 < l.Length && l[i] == '-' && l[i + 1] == '-';
        }

        public static ResultatPreparation Preparer(string texte, string prefixe, string regexDebutSection,
                                                   bool inclureGo, string regexPrintGrant, string regexGrant)
        {
            var res = new ResultatPreparation();
            string fin = texte.Contains("\r\n") ? "\r\n" : "\n";
            string[] lignes = texte.Split('\n');
            for (int i = 0; i < lignes.Length; i++)
                if (lignes[i].EndsWith("\r")) lignes[i] = lignes[i].Substring(0, lignes[i].Length - 1);

            var debutSection = new Regex(regexDebutSection, Opts);
            var printGrant = new Regex(regexPrintGrant, Opts);
            var grant = new Regex(regexGrant, Opts);

            Action<int, string> commenter = (i, raison) =>
            {
                if (!EstCommentee(lignes[i]) && lignes[i].Trim().Length > 0)
                {
                    res.Modifications.Add(new LigneModifiee { Ligne = i + 1, Raison = raison, Avant = lignes[i] });
                    lignes[i] = prefixe + lignes[i];
                }
            };

            // 1) Sections « go / if exists(select 1 from sysusers where name = '...') ... go »
            for (int i = 0; i < lignes.Length; i++)
            {
                if (!RegexGo.IsMatch(lignes[i])) continue;
                int j = i + 1;
                while (j < lignes.Length && lignes[j].Trim().Length == 0) j++;
                if (j >= lignes.Length || !debutSection.IsMatch(lignes[j])) continue;
                int k = j + 1;
                while (k < lignes.Length && !RegexGo.IsMatch(lignes[k])) k++;
                if (k >= lignes.Length)
                {
                    res.Avertissements.Add($"Section sysusers commençant ligne {i + 1} sans 'go' de fin : non commentée, à vérifier à la main");
                    continue;
                }
                res.Sections++;
                int d = inclureGo ? i : i + 1, f = inclureGo ? k : k - 1;
                string raison = $"section sysusers ({i + 1}-{k + 1})";
                for (int n = d; n <= f; n++) commenter(n, raison);

                // Contrôle : le go de fin doit être suivi de 'end' puis exec('--grant view ...')
                var suite = new List<string>();
                for (int n = k + 1; n < lignes.Length && suite.Count < 2; n++)
                    if (lignes[n].Trim().Length > 0) suite.Add(lignes[n]);
                if (!suite.Exists(s => RegexEnd.IsMatch(s)) || !suite.Exists(s => RegexExecGrantView.IsMatch(s)))
                    res.Avertissements.Add($"Section sysusers lignes {i + 1}-{k + 1} : le 'go' de fin n'est pas suivi de 'end' + exec('--grant view...') comme attendu, vérifier le résultat");
                i = k - 1; // le go de fin peut ouvrir la section suivante
            }

            // 2) print 'GRANTING ...' et lignes GRANT (avec leurs lignes de suite : TO ..., ON ..., virgules)
            int avantGrants = res.Modifications.Count;
            for (int i = 0; i < lignes.Length; i++)
            {
                if (printGrant.IsMatch(lignes[i])) { commenter(i, "print GRANTING"); continue; }
                if (RegexGrantDansIf.IsMatch(lignes[i]) && !EstCommentee(lignes[i]))
                {
                    res.Avertissements.Add($"Ligne {i + 1} : GRANT dans un IF/ELSE sur la même ligne, non commenté, à traiter à la main : {lignes[i].Trim()}");
                    continue;
                }
                if (!grant.IsMatch(lignes[i]) || EstCommentee(lignes[i])) continue;

                // Un GRANT seul sous un IF/ELSE sans begin : commenté, le IF n'a plus d'instruction (SQL invalide).
                int p = i - 1;
                while (p >= 0 && (lignes[p].Trim().Length == 0 || EstCommentee(lignes[p]))) p--;
                if (p >= 0 && RegexIfElse.IsMatch(lignes[p]))
                    res.Avertissements.Add($"Ligne {i + 1} : GRANT commenté juste après un IF/ELSE sans begin/end (ligne {p + 1}) : le IF n'a plus d'instruction, à corriger à la main");

                commenter(i, "GRANT");
                for (int j = i + 1; j < lignes.Length; j++)
                {
                    string l = lignes[j];
                    if (l.Trim().Length == 0 || RegexGo.IsMatch(l) || EstCommentee(l)) break;
                    string precedente = lignes[j - 1].TrimEnd();
                    if (precedente.EndsWith(";")) break;
                    if (!precedente.EndsWith(",") && !RegexSuiteGrant.IsMatch(l)) break;
                    commenter(j, "GRANT (suite)");
                    i = j;
                }
            }
            res.Grants = res.Modifications.Count - avantGrants;

            res.Modifications.Sort((a, b) => a.Ligne.CompareTo(b.Ligne));
            res.Texte = string.Join(fin, lignes);
            return res;
        }

        // Contrôle de l'encodage après lecture : caractères non ASCII les plus fréquents, et indices de
        // mauvais décodage (caractères de contrôle C1, caractère de remplacement, séquences « Ã© » typiques
        // d'un texte UTF-8 relu comme du windows-1252).
        public class AnalyseCaracteres
        {
            public List<KeyValuePair<char, int>> Frequents = new List<KeyValuePair<char, int>>();
            public int Suspects;
            public List<string> Exemples = new List<string>();
        }

        static readonly Regex RegexMojibake = new Regex(@"[ÃÂ][\u0080-¿]|â€[\u0080-¿‘-›ŒœŠšŸŽž]?", Opts);

        public static AnalyseCaracteres AnalyserCaracteres(string texte, int max = 15)
        {
            var res = new AnalyseCaracteres();
            var compte = new Dictionary<char, int>();
            foreach (char c in texte)
            {
                if (c < 128) continue;
                compte.TryGetValue(c, out int n);
                compte[c] = n + 1;
                if ((c >= '\u0080' && c <= '\u009F') || c == '�') res.Suspects++;
            }
            var liste = new List<KeyValuePair<char, int>>(compte);
            liste.Sort((a, b) => b.Value.CompareTo(a.Value));
            res.Frequents = liste.GetRange(0, Math.Min(max, liste.Count));
            foreach (Match m in RegexMojibake.Matches(texte))
            {
                res.Suspects++;
                if (res.Exemples.Count < 5)
                {
                    int d = Math.Max(0, m.Index - 15), l = Math.Min(texte.Length - d, 40);
                    res.Exemples.Add(texte.Substring(d, l).Replace("\r", " ").Replace("\n", " "));
                }
            }
            return res;
        }

        // Rapport texte des lignes mises en commentaire (peut compter des centaines de milliers de lignes).
        public static string FormaterModifications(List<LigneModifiee> modifs)
        {
            var sb = new StringBuilder(modifs.Count * 80);
            foreach (var m in modifs) sb.AppendFormat("{0,6}  [{1}]  {2}\n", m.Ligne, m.Raison, m.Avant);
            return sb.ToString();
        }

        static readonly Regex RegexCommentaires = new Regex(@"/\*[\s\S]*?\*/|--[^\r\n]*", Opts);

        // Objets SQL touchés : nom normalisé (sans schéma ni crochets, minuscules) -> numéros de ligne.
        public static Dictionary<string, List<int>> ExtraireObjets(string texte, bool ignorerCommentaires, string[] motifs)
        {
            if (ignorerCommentaires)
            {
                // Remplace les commentaires par des espaces en gardant les retours à la ligne (positions inchangées).
                char[] c = texte.ToCharArray();
                foreach (Match m in RegexCommentaires.Matches(texte))
                    for (int i = m.Index; i < m.Index + m.Length; i++)
                        if (c[i] != '\r' && c[i] != '\n') c[i] = ' ';
                texte = new string(c);
            }
            var debuts = new List<int> { 0 };
            for (int i = texte.IndexOf('\n'); i >= 0; i = texte.IndexOf('\n', i + 1)) debuts.Add(i + 1);

            var res = new Dictionary<string, List<int>>();
            foreach (string motif in motifs)
            {
                foreach (Match m in new Regex(motif, Opts).Matches(texte))
                {
                    var brut = new StringBuilder();
                    foreach (char ch in m.Groups["nom"].Value)
                        if (ch != '[' && ch != ']' && ch != '"' && !char.IsWhiteSpace(ch)) brut.Append(ch);
                    string[] parties = brut.ToString().Split('.');
                    string nom = parties[parties.Length - 1].ToLowerInvariant();
                    if (nom.Length == 0 || nom.StartsWith("#")) continue; // tables temporaires
                    int idx = debuts.BinarySearch(m.Index);
                    int ligne = idx >= 0 ? idx + 1 : ~idx;
                    if (!res.TryGetValue(nom, out var l)) res[nom] = l = new List<int>();
                    if (!l.Contains(ligne)) l.Add(ligne);
                }
            }
            return res;
        }
    }
}
````

### `lib/Sql.ps1`

````powershell
#Requires -Version 7.2
# Étape 2 : préparation du script UpgradeScript.sql et dépôt dans le repo BD (cycle_long).

# Les traitements ligne à ligne sont faits en C# (SqlOutils.cs) : les scripts reçus peuvent dépasser 40 Mo.
if (-not ('MajFournisseur.SqlOutils' -as [type])) { Add-Type -Path (Join-Path $PSScriptRoot 'SqlOutils.cs') }

function Test-LigneCommentee([string]$Ligne) { return $Ligne -match '^\s*--' }

function ConvertTo-ScriptPrepare {
    # Applique les règles de mise en commentaire. Retourne le texte et la liste des lignes modifiées.
    param([string]$Texte)
    # (?i) : insensible à la casse, comme l'opérateur -match de PowerShell.
    $res = [MajFournisseur.SqlOutils]::Preparer(
        $Texte,
        (Get-Cfg 'database.commentPrefix' '-- '),
        '(?i)' + (Get-Cfg 'database.sysusersSectionRegex' '^\s*if\s+exists\s*\(\s*select\s+1\s+from\s+sysusers\s+where\s+name\s*='),
        [bool](Get-Cfg 'database.commentSectionGoLines' $false),
        '(?i)' + (Get-Cfg 'database.printGrantRegex' "^\s*print\s+N?'GRANTING"),
        '(?i)' + (Get-Cfg 'database.grantRegex' '^\s*grant\s+'))
    foreach ($a in $res.Avertissements) { Write-Log -Niveau WARN $a }
    return [pscustomobject]@{
        Texte         = $res.Texte
        Modifications = $res.Modifications
        Sections      = $res.Sections
        Grants        = $res.Grants
    }
}

function Get-ProchainNomScript {
    # Calcule le nom du nouveau script à partir du dernier script de cycle_long.
    param([string]$DossierCycleLong)
    $regex = Get-Cfg 'database.fileNameRegex' '^V(?<prefixe>\d+)_(?<increment>\d+)_(?<suffixe>\d+)_(?<version>.+)-UpgradeScript\.sql$'
    $modele = Get-Cfg 'database.fileNameFormat' 'V{prefixe}_{increment}_{suffixe}_{version}-UpgradeScript.sql'
    $existants = Get-ChildItem -LiteralPath $DossierCycleLong -File -ErrorAction SilentlyContinue | ForEach-Object {
        $m = [regex]::Match($_.Name, $regex)
        if ($m.Success) { [pscustomobject]@{ Nom = $_.Name; Match = $m; Increment = [long]$m.Groups['increment'].Value } }
    } | Sort-Object Increment, Nom
    $existants = @($existants)
    $dernier = if ($existants.Count) { $existants[-1] } else { $null }
    if (-not $dernier) { throw "Aucun script respectant la nomenclature ($regex) dans $DossierCycleLong : impossible de calculer l'incrément" }
    $m = $dernier.Match
    $deja = @($existants | Where-Object { $_.Match.Groups['version'].Value -eq $script:Ctx.Version })
    if ($deja) {
        Write-Log -Niveau WARN "Un script pour la version $($script:Ctx.Version) existe déjà : $($deja[-1].Nom) (il sera remplacé)"
        return $deja[-1].Nom
    }
    $largeur = $m.Groups['increment'].Value.Length
    $valeurs = @{ increment = ($dernier.Increment + 1).ToString().PadLeft($largeur, '0') }
    foreach ($g in $m.Groups) { if ($g.Name -notmatch '^\d+$' -and $g.Name -notin 'increment', 'version') { $valeurs[$g.Name] = $g.Value } }
    $nom = Format-Modele $modele $valeurs
    Write-Log "Dernier script cycle_long : $($dernier.Nom) -> nouveau : $nom"
    return $nom
}

function Test-CoherenceDelta {
    # Le script reçu est un delta depuis la version DeltaDbFrom.<n>. Le dernier script de cycle_long (hors
    # version en cours) devrait être celui de cette version <n> ; sinon une version a peut-être été sautée.
    param([string]$DossierCycleLong)
    $depart = Get-VersionDepartDelta
    if (-not $depart) { return }
    $regex = Get-Cfg 'database.fileNameRegex' '^V(?<prefixe>\d+)_(?<increment>\d+)_(?<suffixe>\d+)_(?<version>.+)-UpgradeScript\.sql$'
    $precedents = @(Get-ChildItem -LiteralPath $DossierCycleLong -File -ErrorAction SilentlyContinue | ForEach-Object {
            $m = [regex]::Match($_.Name, $regex)
            if ($m.Success -and $m.Groups['version'].Value -ne $script:Ctx.Version) {
                [pscustomobject]@{ Nom = $_.Name; Version = $m.Groups['version'].Value; Increment = [long]$m.Groups['increment'].Value }
            }
        } | Sort-Object Increment, Nom)
    if (-not $precedents.Count) { return }
    $dernier = $precedents[-1]
    if ($dernier.Version -eq $depart) {
        Write-Log -Niveau OK "Delta depuis $depart = version du dernier script cycle_long ($($dernier.Nom))"
    } else {
        Write-Log -Niveau WARN "Le script reçu est un delta depuis la version $depart, mais le dernier script de cycle_long est pour la version $($dernier.Version) ($($dernier.Nom)) : version intermédiaire manquante ou déjà appliquée ? À vérifier avant la PR"
    }
}

function Get-ObjetsSql {
    # Extrait les objets SQL créés/modifiés/supprimés/renommés : @{ nom normalisé = @(n° de lignes) }.
    # Les personnalisations étant surtout des procédures stockées, les motifs couvrent aussi :
    #   - le nom sur la ligne suivante (create procedure<retour> dbo.x) ;
    #   - les noms entre crochets ou guillemets, avec ou sans schéma ;
    #   - le DDL dynamique : exec('create procedure ...'), sp_executesql N'alter proc ...' ;
    #   - drop procedure if exists, exec sp_rename 'dbo.x'.
    # Avec -IgnorerCommentaires, le code entre /* */ ou après -- est ignoré.
    param([string]$Texte, [switch]$IgnorerCommentaires)
    $types = Get-Cfg 'database.objectTypesRegex' '(procedure|proc|view|function|trigger|table|type|synonym|sequence)'
    $nomSql = '(?<nom>((\[[^\]]+\]|"[^"]+"|[\w#@$]+)\s*\.\s*){0,2}(\[[^\]]+\]|"[^"]+"|[\w#@$]+))'
    [string[]]$motifs = @(
        "(?i)\b(create\s+or\s+alter|create|alter|drop)\s+$types\s+(if\s+exists\s+)?$nomSql"
        "(?i)\bsp_rename\s+N?'$nomSql'"
    )
    $dico = [MajFournisseur.SqlOutils]::ExtraireObjets($Texte, [bool]$IgnorerCommentaires, $motifs)
    $resultat = @{}
    foreach ($k in $dico.Keys) { $resultat[$k] = $dico[$k] }
    return $resultat
}

function Find-ConflitsPersonnalisations {
    # Compare les objets touchés par le script fournisseur aux personnalisations de cycle_court.
    param([string]$TexteScript, [string]$DossierCycleCourt, [string]$Rapport)
    if (-not (Test-Path -LiteralPath $DossierCycleCourt)) {
        Write-Log -Niveau WARN "Dossier des personnalisations introuvable : $DossierCycleCourt"
        return @()
    }
    $perso = @{}
    foreach ($f in (Get-ChildItem -LiteralPath $DossierCycleCourt -Recurse -File -Filter '*.sql')) {
        $objets = Get-ObjetsSql -Texte (Read-TexteAvecDetection $f.FullName).Texte -IgnorerCommentaires
        foreach ($o in $objets.Keys) {
            if (-not $perso.ContainsKey($o)) { $perso[$o] = [System.Collections.Generic.List[string]]::new() }
            $perso[$o].Add([System.IO.Path]::GetRelativePath($DossierCycleCourt, $f.FullName))
        }
    }
    $fournisseur = Get-ObjetsSql -Texte $TexteScript -IgnorerCommentaires
    # On parcourt les personnalisations (peu nombreuses) plutôt que les objets du script (100 000+ sur un gros script).
    $conflits = foreach ($o in ($perso.Keys | Sort-Object)) {
        if ($fournisseur.ContainsKey($o)) {
            [pscustomobject]@{ Objet = $o; LignesScript = ($fournisseur[$o] -join ', '); Personnalisations = ($perso[$o] | Sort-Object -Unique) -join ', ' }
        }
    }
    $conflits = @($conflits)
    $contenu = @(
        "Vérification des personnalisations - version $($script:Ctx.Version) - $(Get-Date -Format 'yyyy-MM-dd HH:mm')"
        "Objets personnalisés (cycle_court) : $($perso.Count) ; objets touchés par le script fournisseur : $($fournisseur.Count)"
        ''
    )
    if ($conflits.Count) {
        $contenu += 'CONFLITS POTENTIELS - merge manuel requis :'
        $contenu += ($conflits | Format-Table -AutoSize -Wrap | Out-String -Width 250)
    } else {
        $contenu += 'Aucun objet personnalisé n''est touché par le script fournisseur.'
    }
    $contenu | Set-Content -LiteralPath $Rapport -Encoding utf8
    foreach ($c in $conflits) {
        Write-Log -Niveau WARN "Personnalisation touchée : $($c.Objet) (lignes $($c.LignesScript) du script) <- $($c.Personnalisations)"
    }
    return $conflits
}

function Test-EncodageScript($Lu) {
    # Affiche les caractères accentués trouvés (contrôle visuel rapide) et alerte sur les signes
    # d'un mauvais décodage. Utile surtout quand l'encodage a été deviné (repli).
    $a = [MajFournisseur.SqlOutils]::AnalyserCaracteres($Lu.Texte, 15)
    if (-not $a.Frequents.Count) { Write-Log 'Aucun caractère accentué ou spécial dans le script : encodage sans incidence'; return }
    $liste = ($a.Frequents | ForEach-Object { '{0}×{1}' -f $_.Key, $_.Value }) -join '  '
    Write-Log "Caractères non ASCII lus (vérifier qu'ils sont corrects) : $liste"
    if ($a.Suspects) {
        Write-Log -Niveau WARN "$($a.Suspects) indice(s) de mauvais décodage (caractères de contrôle, « Ã© », « � »...) : l'encodage $($Lu.Encodage) est probablement faux"
        foreach ($e in $a.Exemples) { Write-Log -Niveau WARN "    … $e …" }
        Write-Log -Niveau WARN "    Corriger « database.sourceEncodingFallback » (ex. iso-8859-1, ibm850) ou réenregistrer le script en UTF-8, puis relancer l'étape 2"
    } elseif ($Lu.Encodage -notlike 'UTF*') {
        Write-Log -Niveau WARN "Encodage deviné ($($Lu.Encodage)) : vérifier les caractères ci-dessus avant de valider la PR"
    }
}

function Invoke-EtapeSql {
    Write-Etape 'Étape 2 - Préparation du script de base de données'
    $source = Get-ScriptUpgradeSource
    if (-not $source) { Write-Log 'Pas de UpgradeScript.sql dans la livraison : étape ignorée'; Set-EtatEtape 'sql' 'ignoree' 'pas de script'; return }

    $url = Get-Cfg 'database.repoUrl'
    if (-not $url) { throw 'database.repoUrl non configuré' }
    $base = Get-Cfg 'database.originBranch' (Get-Cfg 'defaultOriginBranch' 'develop')
    $branche = Get-NomBranche
    $depot = Sync-Depot -Url $url -Nom (Get-Cfg 'database.name')
    Switch-BrancheTravail $depot $branche $base

    $lu = Read-TexteAvecDetection $source (Get-Cfg 'database.sourceEncodingFallback' 'windows-1252')
    Write-Log "Encodage détecté du script source : $($lu.Encodage) -> converti en UTF-8"
    Test-EncodageScript $lu
    $prep = ConvertTo-ScriptPrepare $lu.Texte
    Write-Log "Lignes mises en commentaire : $(@($prep.Modifications).Count) (dont $($prep.Sections) section(s) sysusers)"
    # Sections sysusers et GRANT sont facultatives : leur absence n'est pas une anomalie.
    $nbGrants = $prep.Grants
    if ($prep.Sections -eq 0) { Write-Log 'Pas de section « if exists(select 1 from sysusers ...) » dans ce script : rien à commenter' }
    if ($nbGrants -eq 0) { Write-Log 'Pas de GRANT ni de print GRANTING dans ce script : rien à commenter' }

    $rapports = Get-DossierRapports
    Write-TexteUtf8 (Join-Path $rapports 'sql-lignes-commentees.txt') ([MajFournisseur.SqlOutils]::FormaterModifications($prep.Modifications))

    # Toute erreur avant le commit remet le clone propre : sinon la relance serait refusée (clone « sale »).
    try {
        $cycleLong = Join-Path $depot (Get-Cfg 'database.cycleLongPath' 'scripts/cycle_long/sql')
        $nom = Get-ProchainNomScript $cycleLong
        Test-CoherenceDelta $cycleLong
        $cible = Join-Path $cycleLong $nom
        Write-TexteUtf8 $cible $prep.Texte ([bool](Get-Cfg 'database.outputUtf8Bom' $false))
        Copy-Item -LiteralPath $cible -Destination (Join-Path $rapports $nom) -Force
        Write-Log -Niveau OK "Script préparé : $cible"

        $cycleCourt = Join-Path $depot (Get-Cfg 'database.cycleCourtPath' 'scripts/cycle_court/sql')
        $conflits = @(Find-ConflitsPersonnalisations -TexteScript $prep.Texte -DossierCycleCourt $cycleCourt -Rapport (Join-Path $rapports 'sql-personnalisations.txt'))
        if ($conflits.Count) {
            Write-Log -Niveau WARN "$($conflits.Count) objet(s) personnalisé(s) touché(s) par le script fournisseur : merge manuel nécessaire (voir rapports\sql-personnalisations.txt)"
        } else {
            Write-Log -Niveau OK 'Aucune personnalisation cycle_court touchée par le script'
        }

        Save-Commit $depot "Mise à jour fournisseur $($script:Ctx.Version) : script BD $nom" | Out-Null
    } catch {
        Reset-Depot $depot
        throw
    }
    Push-Branche $depot $branche
    Register-Branche -Cle 'database' -Depot (Get-Cfg 'database.name' (Get-NomDepotDepuisUrl $url)) -Url $url -Chemin $depot `
        -Branche $branche -Base $base -Fournisseur (Get-Cfg 'database.provider' (Get-Cfg 'defaultProvider' 'azuredevops'))
    $detail = "$nom ; $($conflits.Count) conflit(s) de personnalisation"
    Set-EtatEtape 'sql' $(if ($conflits.Count) { 'a_verifier' } else { 'ok' }) $detail
}
````

### `lib/Packages.ps1`

````powershell
#Requires -Version 7.2
# Étape 3 : création des paquets à déposer dans Artifactory ; étape 4 : transfert via Fx_Maintenance.

Add-Type -AssemblyName System.IO.Compression, System.IO.Compression.FileSystem

function New-ZipDepuisEntrees {
    # Crée un zip à partir d'une liste @{ Source = chemin ; Entree = 'chemin/dans/le/zip' } (séparateur '/').
    param([string]$Destination, [object[]]$Entrees)
    if (Test-Path -LiteralPath $Destination) { Remove-Item -LiteralPath $Destination -Force }
    $zip = [System.IO.Compression.ZipFile]::Open($Destination, [System.IO.Compression.ZipArchiveMode]::Create)
    try {
        foreach ($e in $Entrees) {
            [System.IO.Compression.ZipFileExtensions]::CreateEntryFromFile($zip, $e.Source, $e.Entree, [System.IO.Compression.CompressionLevel]::Optimal) | Out-Null
        }
    } finally { $zip.Dispose() }
}

function New-Paquet {
    # Types de paquet (config "packages") :
    #   zip      : fichiers sources placés dans le zip sous le dossier 'zipFolder' (ex. bin/fx_srv.exe)
    #   zipDir   : contenu d'un dossier zippé sans le dossier lui-même (ex. mqbridge)
    #   copy     : fichier copié et renommé (ex. *.war -> *.zip)
    param($Def, [string]$DossierSortie)
    $sources = @(Find-FichierLivraison $Def.source)
    $sortie = Join-Path $DossierSortie (Format-Modele $Def.output)
    switch ($Def.type) {
        'zip' {
            $dossierZip = Get-Cfg 'zipFolder' '' $Def
            $entrees = foreach ($s in $sources) {
                @{ Source = $s.FullName; Entree = (($dossierZip.Trim('/'), $s.Name) -ne '') -join '/' }
            }
            New-ZipDepuisEntrees $sortie @($entrees)
        }
        'zipDir' {
            $racine = $sources[0].FullName
            $entrees = foreach ($f in (Get-ChildItem -LiteralPath $racine -Recurse -File)) {
                @{ Source = $f.FullName; Entree = [System.IO.Path]::GetRelativePath($racine, $f.FullName).Replace('\', '/') }
            }
            if (-not $entrees) { throw "Le dossier $racine est vide" }
            New-ZipDepuisEntrees $sortie @($entrees)
        }
        'copy' {
            if ($sources.Count -gt 1) { Write-Log -Niveau WARN "$($Def.name) : plusieurs fichiers correspondent à $($Def.source), utilisation de $($sources[-1].Name)" }
            Copy-Item -LiteralPath $sources[-1].FullName -Destination $sortie -Force
        }
        default { throw "Type de paquet inconnu '$($Def.type)' pour $($Def.name)" }
    }
    $taille = '{0:N1} Mo' -f ((Get-Item -LiteralPath $sortie).Length / 1MB)
    Write-Log -Niveau OK ("{0,-38} ({1})" -f (Split-Path $sortie -Leaf), $taille)
    return $sortie
}

function Invoke-EtapePaquets {
    Write-Etape 'Étape 3 - Création des paquets Artifactory'
    $presents = @(Get-PackagesPresents)
    if (-not $presents) { Write-Log 'Aucun paquet dans cette livraison : étape ignorée'; Set-EtatEtape 'paquets' 'ignoree' 'aucun paquet'; return }
    $dossier = Get-DossierArtifactory
    Get-ChildItem -LiteralPath $dossier -File | Remove-Item -Force
    # Un paquet en échec n'empêche pas de créer les autres ; l'étape finit en erreur pour le signaler.
    $echecs = @()
    $crees = @(foreach ($p in $presents) {
        try { New-Paquet $p $dossier }
        catch { $echecs += $p.name; Write-Log -Niveau ERREUR "$($p.name) : $($_.Exception.Message)" }
    })
    $script:Ctx.Etat.paquets = @($crees | ForEach-Object { Split-Path $_ -Leaf })
    Save-Etat
    if ($echecs) {
        Set-EtatEtape 'paquets' 'erreur' "$($crees.Count) paquet(s) créé(s) ; en échec : $($echecs -join ', ')"
        throw "Paquet(s) en échec : $($echecs -join ', ') (les autres sont dans $dossier)"
    }

    if (Get-Cfg 'artifactory.enabled' $false) {
        Send-PaquetsArtifactory @($crees)
    } else {
        Write-Log -Niveau WARN "À FAIRE MANUELLEMENT : déposer les $(@($crees).Count) paquet(s) de $dossier dans Artifactory"
        $url = Get-Cfg 'artifactory.uploadPageUrl'
        if ($url) { Write-Log "Page de dépôt Artifactory : $url" }
        if (-not $script:Ctx.NonInteractif) { Invoke-Item -LiteralPath $dossier }
    }
    Set-EtatEtape 'paquets' 'ok' "$(@($crees).Count) paquet(s) dans $dossier"
}

# --------------------------------------------------------------------------- Artifactory (optionnel)

function Get-EntetesArtifactory {
    $varJeton = Get-Cfg 'artifactory.tokenEnvVar' 'ARTIFACTORY_TOKEN'
    $jeton = [Environment]::GetEnvironmentVariable($varJeton)
    if (-not $jeton) { throw "Variable d'environnement $varJeton absente (jeton Artifactory)" }
    if ((Get-Cfg 'artifactory.authMode' 'bearer') -eq 'apikey') { return @{ 'X-JFrog-Art-Api' = $jeton } }
    return @{ Authorization = "Bearer $jeton" }
}

function Get-UrlArtifactory([string]$NomFichier) {
    $base = (Get-Cfg 'artifactory.baseUrl').TrimEnd('/')
    $chemin = Format-Modele (Get-Cfg 'artifactory.targetPathFormat' '{file}') @{ file = $NomFichier }
    return "$base/$($chemin.TrimStart('/'))"
}

function Send-PaquetsArtifactory([string[]]$Fichiers) {
    $entetes = Get-EntetesArtifactory
    foreach ($f in $Fichiers) {
        $nom = Split-Path $f -Leaf
        $url = Get-UrlArtifactory $nom
        if (-not (Confirm-ActionDistante "dépôt de $nom vers $url")) { continue }
        $h = $entetes.Clone()
        $h['X-Checksum-Sha256'] = (Get-FileHash -LiteralPath $f -Algorithm SHA256).Hash.ToLower()
        $h['X-Checksum-Sha1'] = (Get-FileHash -LiteralPath $f -Algorithm SHA1).Hash.ToLower()
        Invoke-RestMethod -Method Put -Uri $url -Headers $h -InFile $f -ContentType 'application/octet-stream' `
            -SkipCertificateCheck:([bool](Get-Cfg 'artifactory.skipCertificateCheck' $false)) | Out-Null
        Write-Log -Niveau OK "Déposé dans Artifactory : $url"
    }
}

function Test-PaquetsArtifactory {
    # Vérifie (si l'accès Artifactory est configuré) que les paquets sont bien présents avant le transfert.
    if (-not (Get-Cfg 'artifactory.enabled' $false)) { return $null }
    $entetes = Get-EntetesArtifactory
    $manquants = foreach ($nom in @($script:Ctx.Etat['paquets'])) {
        if (-not $nom) { continue }
        try {
            Invoke-WebRequest -Method Head -Uri (Get-UrlArtifactory $nom) -Headers $entetes `
                -SkipCertificateCheck:([bool](Get-Cfg 'artifactory.skipCertificateCheck' $false)) | Out-Null
        } catch { $nom }
    }
    # La virgule empêche PowerShell de transformer un tableau vide en $null au retour
    # ($null signifie « Artifactory non configuré » pour l'appelant).
    return , @($manquants)
}

# --------------------------------------------------------------------------- étape 4

function Invoke-EtapeTransfert {
    Write-Etape 'Étape 4 - Transfert Artifactory (Fx_Maintenance)'
    if (-not $script:Ctx.Etat.ContainsKey('paquets') -or -not @($script:Ctx.Etat.paquets).Count) {
        Write-Log 'Aucun paquet créé pour cette version (étape 3) : transfert inutile'; Set-EtatEtape 'transfert' 'ignoree' 'aucun paquet'; return
    }
    # Un run déjà lancé pour cette version (attente interrompue, délai dépassé) : on reprend son suivi
    # sans redemander le dépôt Artifactory, sans repousser et sans relancer le pipeline.
    $run = if ($script:Ctx.Etat.ContainsKey('transfertRun')) { $script:Ctx.Etat.transfertRun } else { $null }
    if ($run -and $run.version -eq $script:Ctx.Version -and $run['resultat'] -notin 'failed', 'canceled' -and -not $script:Ctx.Simulation) {
        Complete-PipelineTransfert -UrlDepot (Get-Cfg 'transfert.repoUrl') -Branche (Get-Cfg 'transfert.branch' 'transfert_file') `
            -Detail "variable $(Get-Cfg 'transfert.variable' 'version') = $($script:Ctx.Version)"
        return
    }
    $manquants = Test-PaquetsArtifactory
    if ($null -eq $manquants) {
        $defaut = $script:Ctx.PaquetsDeposes -or $script:Ctx.Simulation -or -not $script:Ctx.NonInteractif
        if (-not (Read-Confirmation 'Les paquets ont-ils bien été déposés dans Artifactory ?' $defaut)) {
            Write-Log -Niveau WARN 'Transfert reporté : déposer les paquets puis relancer cette étape'
            Set-EtatEtape 'transfert' 'en_attente' 'paquets non déposés'
            return
        }
    } elseif ($manquants.Count) {
        Write-Log -Niveau ERREUR "Paquets absents d'Artifactory : $($manquants -join ', ')"
        Set-EtatEtape 'transfert' 'en_attente' 'paquets manquants'
        return
    }

    $url = Get-Cfg 'transfert.repoUrl'
    if (-not $url) { throw 'transfert.repoUrl non configuré' }
    $branche = Get-Cfg 'transfert.branch' 'transfert_file'
    $depot = Sync-Depot -Url $url -Nom (Get-Cfg 'transfert.name')
    Invoke-Git $depot checkout --quiet -B $branche "origin/$branche" | Out-Null

    $fichier = Join-Path $depot (Get-Cfg 'transfert.pipelineFile' 'buildscripts/azure-pipelines.yml')
    $variable = Get-Cfg 'transfert.variable' 'version'
    $ancienne = Set-VariableYaml $fichier $variable $script:Ctx.Version
    if ($null -eq $ancienne) { throw "Variable '$variable' introuvable dans $fichier" }
    Write-Log "$variable : '$ancienne' -> '$($script:Ctx.Version)'"
    Save-Commit $depot "Transfert Artifactory version $($script:Ctx.Version)" | Out-Null
    Push-Branche $depot $branche
    Complete-PipelineTransfert -UrlDepot $url -Branche $branche -Detail "variable $variable = $($script:Ctx.Version) sur $branche"
}
````

### `lib/Pipeline.ps1`

````powershell
#Requires -Version 7.2
# Pipeline de transfert Fx_Maintenance : lancement, attente de la fin, reprise de l'attente.
# Les tags (étape 6) déclenchent les pipelines projets qui lisent les paquets transférés :
# ils ne doivent partir qu'une fois ce pipeline terminé avec succès.

function Get-ProjetAzurePipeline([string]$UrlDepot) {
    # transfert.projectUrl (ex. https://dev.azure.com/ORG/PROJET) prime sur l'URL du dépôt.
    $urlProjet = Get-Cfg 'transfert.projectUrl'
    if ($urlProjet) {
        $u = $urlProjet.TrimEnd('/')
        $i = $u.LastIndexOf('/')
        return @{ Base = $u.Substring(0, $i); Projet = $u.Substring($i + 1) }
    }
    try { return Get-InfosAzureDevOps $UrlDepot } catch { return $null }
}

function Get-UrlApiRuns($Az, [string]$IdPipeline, [string]$IdRun) {
    $v = Get-Cfg 'azureDevOps.pipelinesApiVersion' '6.0-preview.1'
    $suffixe = if ($IdRun) { "/$IdRun" } else { '' }
    return "$($Az.Base)/$($Az.Projet)/_apis/pipelines/$IdPipeline/runs$suffixe`?api-version=$v"
}

function Start-PipelineTransfert {
    # Retourne @{ id; url } du run lancé, ou $null si le lancement n'est pas automatisable / en simulation.
    param([string]$UrlDepot, [string]$Branche)
    $id = Get-Cfg 'transfert.pipelineId'
    $entetes = Get-EntetesAzureDevOps
    $az = Get-ProjetAzurePipeline $UrlDepot
    if (-not $id -or -not $entetes -or -not $az) {
        $manque = @(if (-not $id) { 'transfert.pipelineId' }; if (-not $entetes) { "jeton $(Get-Cfg 'azureDevOps.patEnvVar' 'AZDO_PAT')" }; if (-not $az) { 'transfert.projectUrl' }) -join ', '
        $ou = if ($az) { " ($($az.Base)/$($az.Projet)/_build)" } else { '' }
        Write-Log -Niveau WARN "À FAIRE MANUELLEMENT : lancer le pipeline Fx_Maintenance sur la branche $Branche$ou (lancement automatique impossible : $manque)"
        return $null
    }
    if (-not (Confirm-ActionDistante "lancement du pipeline $id sur $Branche")) { return $null }
    $corps = @{ resources = @{ repositories = @{ self = @{ refName = "refs/heads/$Branche" } } } } | ConvertTo-Json -Depth 5
    $r = Invoke-RestMethod -Method Post -Uri (Get-UrlApiRuns $az $id) -Headers $entetes -Body $corps -ContentType 'application/json' `
        -SkipCertificateCheck:([bool](Get-Cfg 'skipCertificateCheck' $false))
    $lien = $r._links.web.href
    Write-Log -Niveau OK "Pipeline de transfert lancé (run $($r.id)) : $lien"
    return @{ id = [string]$r.id; url = $lien; pipelineId = [string]$id; version = $script:Ctx.Version; lance = (Get-Date -Format 'yyyy-MM-dd HH:mm:ss') }
}

function Wait-PipelineTransfert {
    # Interroge le run jusqu'à sa fin. Retourne 'succeeded', 'failed', 'canceled', 'timeout'...
    param([hashtable]$Run, [string]$UrlDepot)
    $az = Get-ProjetAzurePipeline $UrlDepot
    $entetes = Get-EntetesAzureDevOps
    if (-not $az -or -not $entetes) { throw 'Impossible de suivre le pipeline : projet Azure DevOps ou jeton manquant' }
    $intervalle = [int](Get-Cfg 'transfert.pollSeconds' 20)
    $limite = (Get-Date).AddMinutes([double](Get-Cfg 'transfert.timeoutMinutes' 60))
    $api = Get-UrlApiRuns $az $Run.pipelineId $Run.id
    $skip = [bool](Get-Cfg 'skipCertificateCheck' $false)
    $debut = Get-Date
    $erreursReseau = 0
    $dernierEtat = ''
    Write-Log "Attente de la fin du pipeline de transfert (run $($Run.id), contrôle toutes les $intervalle s, limite $(Get-Cfg 'transfert.timeoutMinutes' 60) min)"
    Write-Log "Ctrl+C pour arrêter d'attendre : relancer l'étape 4 reprendra le suivi de ce run sans le relancer"
    while ($true) {
        try {
            $r = Invoke-RestMethod -Method Get -Uri $api -Headers $entetes -SkipCertificateCheck:$skip
            $erreursReseau = 0
        } catch {
            # Coupure réseau passagère : on retente quelques fois avant d'abandonner.
            if (++$erreursReseau -ge 5) { throw "Suivi du pipeline impossible : $($_.Exception.Message)" }
            Write-Log -Niveau WARN "Suivi du pipeline : erreur ($($_.Exception.Message)), nouvel essai"
            Start-Sleep -Seconds $intervalle
            continue
        }
        $ecoule = [int]((Get-Date) - $debut).TotalSeconds
        if ($r.state -eq 'completed') {
            Write-Host ''
            return [string]$r.result
        }
        if ($r.state -ne $dernierEtat) { Write-Host ''; Write-Log "Pipeline : $($r.state)"; $dernierEtat = $r.state }
        Write-Host ("`r   … {0} ({1:mm\:ss} écoulé)   " -f $r.state, [timespan]::FromSeconds($ecoule)) -NoNewline
        if ((Get-Date) -gt $limite) { Write-Host ''; return 'timeout' }
        Start-Sleep -Seconds $intervalle
    }
}


function Get-EtatRun {
    # Lecture ponctuelle de l'état d'un run (sans attendre) : objet avec state / result.
    param([hashtable]$Run, [string]$UrlDepot)
    $az = Get-ProjetAzurePipeline $UrlDepot
    $entetes = Get-EntetesAzureDevOps
    if (-not $az -or -not $entetes) { throw 'Impossible de consulter le pipeline : projet Azure DevOps ou jeton manquant' }
    return Invoke-RestMethod -Method Get -Uri (Get-UrlApiRuns $az $Run.pipelineId $Run.id) -Headers $entetes `
        -SkipCertificateCheck:([bool](Get-Cfg 'skipCertificateCheck' $false))
}

function Test-AttendrePipeline {
    # Faut-il attendre la fin du pipeline ? Option -SansAttente > question (menu) > transfert.waitForCompletion.
    if ($script:Ctx.SansAttente) { return $false }
    $defaut = [bool](Get-Cfg 'transfert.waitForCompletion' $true)
    return (Read-Confirmation "Attendre la fin du pipeline de transfert ? (sinon l'étape 6 vérifiera son état avant les tags)" $defaut)
}

function Set-ResultatTransfert {
    # Enregistre le résultat d'un run terminé (ou du délai dépassé) dans l'état de l'étape 'transfert'.
    param([hashtable]$Run, [string]$Resultat, [string]$Detail)
    $script:Ctx.Etat.transfertRun.resultat = $Resultat
    Save-Etat
    switch ($Resultat) {
        'succeeded' {
            Write-Log -Niveau OK "Pipeline de transfert terminé avec succès : $($Run.url)"
            Set-EtatEtape 'transfert' 'ok' "$Detail ; pipeline run $($Run.id) réussi"
        }
        'timeout' {
            Write-Log -Niveau WARN "Le pipeline tourne toujours après $(Get-Cfg 'transfert.timeoutMinutes' 60) min : relancer l'étape 4 pour reprendre l'attente ($($Run.url))"
            Set-EtatEtape 'transfert' 'en_attente' "$Detail ; pipeline run $($Run.id) toujours en cours"
        }
        default {
            Set-EtatEtape 'transfert' 'erreur' "$Detail ; pipeline run $($Run.id) : $Resultat"
            throw "Le pipeline de transfert s'est terminé en '$Resultat' : $($Run.url). Corriger puis relancer l'étape 4 (un nouveau run sera lancé)"
        }
    }
}

function Complete-PipelineTransfert {
    # Lance (ou reprend) le run, puis attend sa fin si demandé ; met à jour l'état de l'étape 'transfert'.
    param([string]$UrlDepot, [string]$Branche, [string]$Detail)
    $run = if ($script:Ctx.Etat.ContainsKey('transfertRun')) { $script:Ctx.Etat.transfertRun } else { $null }
    $reprise = $run -and $run.version -eq $script:Ctx.Version -and $run['resultat'] -notin 'failed', 'canceled'

    if ($reprise -and $run['resultat'] -eq 'succeeded') {
        Write-Log -Niveau OK "Le pipeline de transfert de cette version a déjà réussi (run $($run.id))"
        Set-EtatEtape 'transfert' 'ok' "$Detail ; pipeline run $($run.id) réussi"
        return
    }
    if ($reprise) {
        Write-Log "Run $($run.id) déjà lancé le $($run.lance) : $($run.url)"
    } else {
        $run = Start-PipelineTransfert $UrlDepot $Branche
        if (-not $run) {
            if ($script:Ctx.Simulation) { Set-EtatEtape 'transfert' 'ok' $Detail; return }
            # Lancement manuel : on demande la confirmation de la fin au développeur.
            if (Read-Confirmation 'Pipeline Fx_Maintenance lancé à la main et terminé AVEC SUCCÈS ?' ([bool]$script:Ctx.TransfertTermine)) {
                Set-EtatEtape 'transfert' 'ok' "$Detail ; pipeline confirmé terminé à la main"
            } else {
                Write-Log -Niveau WARN 'Relancer cette étape (ou répondre oui) une fois le pipeline terminé : les tags attendent cette confirmation'
                Set-EtatEtape 'transfert' 'en_attente' "$Detail ; pipeline à lancer/terminer à la main"
            }
            return
        }
        $script:Ctx.Etat.transfertRun = $run
        Save-Etat
    }

    if (-not (Test-AttendrePipeline)) {
        Write-Log "Pas d'attente : le pipeline continue en arrière-plan ($($run.url)). L'étape 6 vérifiera qu'il a réussi avant de poser les tags"
        Set-EtatEtape 'transfert' 'lance' "$Detail ; pipeline run $($run.id) lancé, fin non attendue"
        return
    }
    $resultat = Wait-PipelineTransfert -Run $run -UrlDepot $UrlDepot
    Set-ResultatTransfert -Run $run -Resultat $resultat -Detail $Detail
}

function Test-TransfertTermine {
    # Utilisé avant les tags : vrai si aucun transfert n'est nécessaire ou s'il a réussi (en mode réel).
    # @( ) autour du if : sinon PowerShell « déroule » un tableau à 0 ou 1 élément en $null / scalaire.
    $paquets = @(if ($script:Ctx.Etat.ContainsKey('paquets')) { $script:Ctx.Etat.paquets })
    if (-not $paquets.Count) { return $true }
    $e = $script:Ctx.Etat.etapes['transfert']
    if ($e -and $e.statut -eq 'ok' -and (-not $e.simulation -or $script:Ctx.Simulation)) { return $true }

    # Run lancé sans attendre (ou attente interrompue) : on regarde où il en est.
    $run = if ($script:Ctx.Etat.ContainsKey('transfertRun')) { $script:Ctx.Etat.transfertRun } else { $null }
    if ($run -and $run.version -eq $script:Ctx.Version -and $run['resultat'] -notin 'failed', 'canceled' -and -not $script:Ctx.Simulation) {
        $detail = if ($e) { ($e.detail -split ' ; ')[0] } else { '' }
        $urlDepot = Get-Cfg 'transfert.repoUrl'
        try { $etat = Get-EtatRun -Run $run -UrlDepot $urlDepot } catch { $etat = $null; Write-Log -Niveau WARN "État du pipeline illisible : $($_.Exception.Message)" }
        if ($etat -and $etat.state -eq 'completed') {
            try { Set-ResultatTransfert -Run $run -Resultat ([string]$etat.result) -Detail $detail } catch { Write-Log -Niveau ERREUR $_.Exception.Message; return $false }
            return $true
        }
        if ($etat) {
            Write-Log "Le pipeline de transfert est toujours en cours ($($etat.state)) : $($run.url)"
            if (Read-Confirmation 'Attendre sa fin maintenant avant de poser les tags ?' $true) {
                $resultat = Wait-PipelineTransfert -Run $run -UrlDepot $urlDepot
                try { Set-ResultatTransfert -Run $run -Resultat $resultat -Detail $detail } catch { Write-Log -Niveau ERREUR $_.Exception.Message; return $false }
                return $resultat -eq 'succeeded'
            }
        }
    }

    $statut = if ($e) { "$($e.statut)$(if ($e.simulation) { ' en simulation' })" } else { 'non lancé' }
    Write-Log -Niveau WARN "Transfert Artifactory non confirmé terminé (étape 4 : $statut) : les pipelines déclenchés par les tags ne trouveraient pas les paquets"
    if ($script:Ctx.TransfertTermine) { Write-Log 'Option -TransfertTermine : on continue'; return $true }
    return (Read-Confirmation 'Le pipeline Fx_Maintenance est-il terminé avec succès ? Créer les tags quand même' $false)
}
````

### `lib/Projets.ps1`

````powershell
#Requires -Version 7.2
# Étape 5 : mise à jour des dépôts projets ; étape 6 : tags ; tag incrémental à la demande.

function Get-DefPaquet([string]$Nom) {
    return (Get-Cfg 'packages' @()) | Where-Object name -eq $Nom | Select-Object -First 1
}

function Get-ProjetsConcernes {
    # Projets dont le paquet est présent dans la livraison (plusieurs projets peuvent partager un paquet : mqbridge).
    $presents = @(Get-PackagesPresents | ForEach-Object name)
    return @((Get-Cfg 'projets' @()) | Where-Object { $_.package -in $presents -and -not (Get-Cfg 'disabled' $false $_) })
}

function Get-ProjetParNom([string]$Nom) {
    return (Get-Cfg 'projets' @()) | Where-Object name -eq $Nom | Select-Object -First 1
}

# --------------------------------------------------------------------------- vérification des templates (chapel)

function Compare-TemplatesPaquet {
    # Compare les fichiers du dossier template du dépôt à ceux du paquet fournisseur (zip/war).
    # Seuls les fichiers présents des deux côtés sont comparés (ajouts/suppressions ignorés).
    param($Projet, [string]$Depot)
    $verif = $Projet.templateCheck
    $dossierTemplate = Join-Path $Depot (Get-Cfg 'templateDir' 'template' $verif)
    if (-not (Test-Path -LiteralPath $dossierTemplate)) {
        Write-Log -Niveau WARN "$($Projet.name) : dossier template introuvable ($dossierTemplate)"; return @()
    }
    $def = Get-DefPaquet $Projet.package
    $archive = @(Find-FichierLivraison $def.source)[-1].FullName
    $ignorerFinsDeLigne = [bool](Get-Cfg 'ignoreLineEndings' $true $verif)
    $sousChemin = (Get-Cfg 'zipSubPath' '' $verif).Trim('/')

    $rapport = Join-Path (Get-DossierRapports) "$($Projet.name)-templates"
    if (Test-Path -LiteralPath $rapport) { Remove-Item -LiteralPath $rapport -Recurse -Force }

    $zip = [System.IO.Compression.ZipFile]::OpenRead($archive)
    try {
        $entrees = @{}
        foreach ($e in $zip.Entries) { if ($e.Name) { $entrees[$e.FullName.Replace('\', '/').ToLowerInvariant()] = $e } }
        $differences = [System.Collections.Generic.List[string]]::new()
        $nbCompares = 0
        foreach ($f in (Get-ChildItem -LiteralPath $dossierTemplate -Recurse -File)) {
            $rel = [System.IO.Path]::GetRelativePath($dossierTemplate, $f.FullName).Replace('\', '/')
            $cle = ((($sousChemin, $rel) -ne '') -join '/').ToLowerInvariant()
            if (-not $entrees.ContainsKey($cle)) { continue }
            $nbCompares++
            $ms = [System.IO.MemoryStream]::new()
            $flux = $entrees[$cle].Open(); try { $flux.CopyTo($ms) } finally { $flux.Dispose() }
            $octetsZip = $ms.ToArray()
            $octetsTpl = [System.IO.File]::ReadAllBytes($f.FullName)
            $identiques = [System.Linq.Enumerable]::SequenceEqual($octetsZip, $octetsTpl)
            if (-not $identiques -and $ignorerFinsDeLigne) {
                $a = [System.Text.Encoding]::UTF8.GetString($octetsZip) -replace '\r\n', "`n"
                $b = [System.Text.Encoding]::UTF8.GetString($octetsTpl) -replace '\r\n', "`n"
                $identiques = $a -ceq $b
            }
            if (-not $identiques) {
                $differences.Add($rel)
                $dest = Join-Path $rapport $rel
                New-Item -ItemType Directory -Force -Path (Split-Path $dest) | Out-Null
                [System.IO.File]::WriteAllBytes("$dest.fournisseur", $octetsZip)
                Copy-Item -LiteralPath $f.FullName -Destination "$dest.template"
                & git diff --no-index --no-color -- "$dest.template" "$dest.fournisseur" 2>$null | Set-Content -LiteralPath "$dest.diff" -Encoding utf8
            }
        }
    } finally { $zip.Dispose() }

    if ($nbCompares -eq 0) {
        Write-Log -Niveau WARN "$($Projet.name) : aucun fichier template retrouvé dans $(Split-Path $archive -Leaf) (vérifier templateCheck.zipSubPath)"
    }
    $mergeDir = Get-Cfg 'mergeDir' 'livrables/Common' $verif
    if ($differences.Count) {
        Write-Log -Niveau WARN "$($Projet.name) : $($differences.Count) template(s) modifié(s) par le fournisseur sur $nbCompares comparé(s). Merge manuel requis dans $mergeDir :"
        foreach ($d in $differences) { Write-Log -Niveau WARN "    $d" }
        Write-Log -Niveau WARN "    Détails (versions + diff) : $rapport"
    } else {
        Write-Log -Niveau OK "$($Projet.name) : $nbCompares template(s) comparé(s), aucun changement fournisseur"
    }
    return @($differences)
}

# --------------------------------------------------------------------------- étape 5

function Update-DepotProjet {
    param($Projet)
    $def = Get-DefPaquet $Projet.package
    $nomPaquet = Format-Modele $def.output
    $base = Get-Cfg 'originBranch' (Get-Cfg 'defaultOriginBranch' 'develop') $Projet
    $branche = Get-NomBranche
    Write-Log "--- $($Projet.name)"
    $depot = Sync-Depot -Url $Projet.repoUrl -Nom $Projet.name
    Switch-BrancheTravail $depot $branche $base

    try {
        $fichier = Join-Path $depot (Get-Cfg 'pipelineFile' 'scripts/azure-pipelines.yml' $Projet)
        if (-not (Test-Path -LiteralPath $fichier)) { throw "fichier pipeline introuvable ($fichier)" }
        $variable = Get-Cfg 'variable' 'fichierCGI' $Projet
        $ancienne = Set-VariableYaml $fichier $variable $nomPaquet
        if ($null -eq $ancienne) { throw "variable '$variable' introuvable dans $fichier" }
        Write-Log "$variable : '$ancienne' -> '$nomPaquet'"

        $diffs = @()
        if (Get-Cfg 'templateCheck' $null $Projet) { $diffs = @(Compare-TemplatesPaquet $Projet $depot) }

        Save-Commit $depot "Mise à jour fournisseur $($script:Ctx.Version) : $nomPaquet" | Out-Null
    } catch {
        Reset-Depot $depot   # clone propre pour pouvoir relancer
        throw
    }
    Push-Branche $depot $branche
    Register-Branche -Cle $Projet.name -Depot $Projet.name -Url $Projet.repoUrl -Chemin $depot -Branche $branche -Base $base `
        -Fournisseur (Get-Cfg 'provider' (Get-Cfg 'defaultProvider' 'azuredevops') $Projet)
    return @{ projet = $Projet.name; templatesModifies = $diffs.Count }
}

function Invoke-EtapeProjets {
    Write-Etape 'Étape 5 - Mise à jour des dépôts projets'
    $projets = @(Get-ProjetsConcernes)
    if (-not $projets) { Write-Log 'Aucun projet concerné par cette livraison'; Set-EtatEtape 'projets' 'ignoree' 'aucun paquet'; return }
    $erreurs = @(); $aVerifier = @()
    foreach ($p in $projets) {
        try {
            $r = Update-DepotProjet $p
            if ($r.templatesModifies) { $aVerifier += $p.name }
        } catch {
            $erreurs += $p.name
            Write-Log -Niveau ERREUR "$($p.name) : $($_.Exception.Message)"
        }
    }
    if ($aVerifier) {
        Write-Log -Niveau WARN "Merge manuel des templates à faire sur la branche $(Get-NomBranche) de : $($aVerifier -join ', ') (avant le tag)"
        if (-not $script:Ctx.NonInteractif) { Read-Host 'Faire le merge, pousser, puis Entrée pour continuer' | Out-Null }
    }
    $script:Ctx.Etat.templatesAMerger = @($aVerifier)
    $statut = if ($erreurs) { 'erreur' } elseif ($aVerifier) { 'a_verifier' } else { 'ok' }
    Set-EtatEtape 'projets' $statut "$($projets.Count) projet(s) ; erreurs : $($erreurs -join ', ') ; templates à merger : $($aVerifier -join ', ')"
}

# --------------------------------------------------------------------------- étape 6

function Invoke-EtapeTags {
    Write-Etape 'Étape 6 - Création des tags'
    $tag = Get-NomTag
    $projets = @(Get-ProjetsConcernes | Where-Object { Get-Cfg 'tag' $true $_ })
    if (-not $projets) { Write-Log 'Aucun projet à taguer'; Set-EtatEtape 'tags' 'ignoree' 'aucun projet'; return }
    if (-not (Test-TransfertTermine)) {
        Write-Log -Niveau WARN 'Tags reportés : terminer l''étape 4 (transfert) puis relancer l''étape 6'
        Set-EtatEtape 'tags' 'en_attente' 'transfert Artifactory non terminé'
        return
    }
    $branche = Get-NomBranche
    $aMerger = @(if ($script:Ctx.Etat.ContainsKey('templatesAMerger')) { $script:Ctx.Etat.templatesAMerger })
    $ignores = @(); $erreurs = @(); $poses = 0
    foreach ($p in $projets) {
        if ($p.name -in $aMerger) {
            # Le tag déclenche le déploiement : on ne tague pas tant que le merge des templates n'est pas confirmé.
            if ($script:Ctx.NonInteractif -or -not (Read-Confirmation "$($p.name) : le merge des templates est-il fait et poussé sur $branche ?" $false)) {
                Write-Log -Niveau WARN "$($p.name) : tag non posé (merge des templates à confirmer), relancer l'étape 6 après le merge"
                $ignores += $p.name
                continue
            }
            # En simulation, la confirmation ne vaut pas pour le passage réel : on ne la mémorise pas.
            if (-not $script:Ctx.Simulation) {
                $script:Ctx.Etat.templatesAMerger = @($script:Ctx.Etat.templatesAMerger | Where-Object { $_ -ne $p.name }); Save-Etat
            }
        }
        try {
            $depot = Sync-Depot -Url $p.repoUrl -Nom $p.name
            $ref = if (Test-Git $depot @('rev-parse', '--verify', '--quiet', "refs/remotes/origin/$branche")) { "origin/$branche" }
                   elseif ($script:Ctx.Simulation -and (Test-Git $depot @('rev-parse', '--verify', '--quiet', "refs/heads/$branche"))) { $branche }
                   else { throw "branche $branche absente : lancer d'abord l'étape 5" }
            $r = New-TagPousse $depot $tag $ref "Version fournisseur $($script:Ctx.Version)"
            # Mémorisé seulement s'il existe vraiment sur origin : l'étape 8 s'en sert pour les manifestes Linux.
            if ($r -in 'pousse', 'existe') { $script:Ctx.Etat.tags[$p.name] = $tag; Save-Etat }
            $poses++   # posé, simulé ou déjà présent sur origin
        } catch {
            $erreurs += $p.name
            Write-Log -Niveau ERREUR "$($p.name) : $($_.Exception.Message)"
        }
    }
    $statut = if ($erreurs) { 'erreur' } elseif ($ignores) { 'a_verifier' } else { 'ok' }
    Set-EtatEtape 'tags' $statut "$tag sur $poses projet(s) ; en attente : $($ignores -join ', ') ; erreurs : $($erreurs -join ', ')"
}

# --------------------------------------------------------------------------- tag incrémental à la demande

function Get-DernierTag([string]$Depot, [string]$Version) {
    # Avec -Version : seuls les tags de cette version sont considérés (groupe 'version' de tags.regex).
    $regex = Get-Cfg 'tags.regex' '^v(?<version>.+)-(?<n1>\d+)\.(?<n2>\d+)\.(?<n3>\d+)\.(?<n4>\d+)$'
    # Le plus récent par date ; à date égale, le plus grand numéro (n1..n4).
    $lignes = (Invoke-Git $Depot for-each-ref '--format=%(creatordate:unix) %(refname:short)' 'refs/tags') -split "`n"
    $candidats = foreach ($l in $lignes) {
        $date, $nom = $l.Trim() -split ' ', 2
        if (-not $nom) { continue }
        $m = [regex]::Match($nom, $regex)
        if ($m.Success -and (-not $Version -or $m.Groups['version'].Value -eq $Version)) {
            $cle = (1..4 | ForEach-Object { $g = $m.Groups["n$_"]; if ($g.Success) { $g.Value.PadLeft(10, '0') } else { '' } }) -join '.'
            [pscustomobject]@{ Tag = $nom; Match = $m; Date = [long]$date; Cle = $cle }
        }
    }
    # Version connue : le plus grand numéro. Sinon : la version du tag le plus récent, puis le plus grand numéro.
    # @( ) autour du if : sinon un résultat vide devient $null (et .Count échoue en mode strict).
    $tries = @(if ($Version) { $candidats | Sort-Object Cle } else { $candidats | Sort-Object Date, Cle })
    if ($tries.Count -eq 0) { return $null }
    $dernier = $tries[-1]
    return @{ Tag = $dernier.Tag; Match = $dernier.Match }
}

function Get-TagSuivant($Dernier) {
    # Incrémente le dernier segment numérique (configurable : tags.incrementGroup).
    $groupe = Get-Cfg 'tags.incrementGroup' 'n4'
    $g = $Dernier.Match.Groups[$groupe]
    $nouveau = ([long]$g.Value + 1).ToString().PadLeft($g.Value.Length, '0')
    return $Dernier.Tag.Substring(0, $g.Index) + $nouveau + $Dernier.Tag.Substring($g.Index + $g.Length)
}

function Invoke-TagIncremental {
    param([string]$NomProjet, [string]$Branche)
    Write-Etape 'Nouveau tag incrémental'
    $candidats = @((Get-Cfg 'projets' @()) | Where-Object { Get-Cfg 'tag' $true $_ })
    if (-not $NomProjet) {
        for ($i = 0; $i -lt $candidats.Count; $i++) { Write-Host ('  {0,2}. {1}' -f ($i + 1), $candidats[$i].name) }
        $choix = Read-Valeur 'Numéro du dépôt'
        if (-not ($choix -match '^\d+$') -or [int]$choix -lt 1 -or [int]$choix -gt $candidats.Count) { Write-Log -Niveau WARN 'Choix invalide'; return }
        $projet = $candidats[[int]$choix - 1]
    } else {
        $projet = Get-ProjetParNom $NomProjet
        if (-not $projet) { throw "Projet inconnu : $NomProjet" }
    }
    $depot = Sync-Depot -Url $projet.repoUrl -Nom $projet.name
    if ($script:Ctx.Version) {
        # Version connue : on incrémente dans cette version ; sans tag existant, on part du tag de base.
        $dernier = Get-DernierTag $depot $script:Ctx.Version
        $suivant = if ($dernier) { Get-TagSuivant $dernier } else { Get-NomTag }
        $precedent = if ($dernier) { $dernier.Tag } else { "(aucun tag pour $($script:Ctx.Version))" }
    } else {
        $dernier = Get-DernierTag $depot
        if (-not $dernier) { throw "$($projet.name) : aucun tag existant au format attendu" }
        $suivant = Get-TagSuivant $dernier
        $precedent = $dernier.Tag
    }
    # Le numéro suivant peut déjà être pris (tag posé ailleurs, ordre de dates trompeur) : on saute les existants.
    $existants = @((Invoke-Git $depot tag) -split "`n" | ForEach-Object Trim)
    $regexTag = Get-Cfg 'tags.regex' '^v(?<version>.+)-(?<n1>\d+)\.(?<n2>\d+)\.(?<n3>\d+)\.(?<n4>\d+)$'
    while ($suivant -in $existants) { $suivant = Get-TagSuivant @{ Tag = $suivant; Match = [regex]::Match($suivant, $regexTag) } }

    if (-not $Branche) {
        $defaut = if ($script:Ctx.Version -and (Test-Git $depot @('rev-parse', '--verify', '--quiet', "refs/remotes/origin/$(Get-NomBranche)"))) { Get-NomBranche }
                  else { Get-Cfg 'originBranch' (Get-Cfg 'defaultOriginBranch' 'develop') $projet }
        $Branche = Read-Valeur 'Branche à taguer' $defaut
    }
    if (-not (Test-Git $depot @('rev-parse', '--verify', '--quiet', "refs/remotes/origin/$Branche"))) { throw "Branche origin/$Branche introuvable" }
    $commit = (Invoke-Git $depot log -1 '--format=%h %s' "origin/$Branche")
    Write-Log "$($projet.name) : dernier tag $precedent -> nouveau $suivant sur origin/$Branche ($commit)"
    if (-not (Read-Confirmation "Créer et pousser le tag $suivant ?")) { return }
    $resultat = New-TagPousse $depot $suivant "origin/$Branche" "Tag incrémental $suivant"
    if ($resultat -eq 'existe') { throw "Le tag $suivant existe déjà sur origin : aucun nouveau tag posé" }

    $cleLinux = Get-Cfg 'linuxKey' $null $projet
    if ($cleLinux -and (Read-Confirmation "Mettre à jour le dépôt GitHub Linux ($cleLinux -> $suivant) ?")) {
        $info = Update-DepotLinux -Tags @{ $cleLinux = $suivant } -Message "Déploiement $($projet.name) $suivant"
        if ($info) {
            # PR immédiate : la branche Linux de la version peut avoir déjà été fusionnée.
            $lien = New-PullRequest 'linux' @{ url = $info.Url; branche = $info.Branche; base = $info.Base; fournisseur = (Get-Cfg 'linux.provider' 'github') }
            if ($lien) { Write-Log "PR Linux : $lien" }
        }
    }
}
````

### `lib/PullRequests.ps1`

````powershell
#Requires -Version 7.2
# Étape 7 : pull requests (Azure DevOps / GitHub / manuel) et lancement du pipeline de transfert.

function Get-InfosAzureDevOps([string]$Url) {
    # URL SSH : git@ssh.dev.azure.com:v3/ORG/PROJET/DEPOT ou ORG@vs-ssh.visualstudio.com:v3/ORG/PROJET/DEPOT
    $m = [regex]::Match($Url, '^(?:ssh://)?[^@]+@(?<hote>ssh\.dev\.azure\.com|vs-ssh\.visualstudio\.com)[:/]v3/(?<org>[^/]+)/(?<projet>[^/]+)/(?<depot>[^/?#]+?)/?$')
    if ($m.Success) {
        $base = if ($m.Groups['hote'].Value -like 'ssh.dev*') { "https://dev.azure.com/$($m.Groups['org'].Value)" } else { "https://$($m.Groups['org'].Value).visualstudio.com" }
        return @{ Base = $base; Projet = $m.Groups['projet'].Value; Depot = $m.Groups['depot'].Value; Web = "$base/$($m.Groups['projet'].Value)/_git/$($m.Groups['depot'].Value)" }
    }
    $u = $Url -replace '^(https?://)[^@/]+@', '$1'   # retire l'éventuel utilisateur
    # Dépôt du même nom que le projet : https://dev.azure.com/ORG/_git/DEPOT ou https://ORG.visualstudio.com/_git/DEPOT
    $m = [regex]::Match($u, '^(?<base>https?://(dev\.azure\.com/[^/]+|[^/]+\.visualstudio\.com))/_git/(?<depot>[^/?#]+)')
    if ($m.Success) { return @{ Base = $m.Groups['base'].Value; Projet = $m.Groups['depot'].Value; Depot = $m.Groups['depot'].Value; Web = $u } }
    $m = [regex]::Match($u, '^(?<base>https?://[^/]+(?:/.*?)?)/(?<projet>[^/]+)/_git/(?<depot>[^/?#]+)')
    if ($m.Success) { return @{ Base = $m.Groups['base'].Value; Projet = $m.Groups['projet'].Value; Depot = $m.Groups['depot'].Value; Web = $u } }
    $m = [regex]::Match($u, '^(?<base>https?://.+?)/_git/(?<depot>[^/?#]+)')
    if ($m.Success) { return @{ Base = $m.Groups['base'].Value; Projet = $m.Groups['depot'].Value; Depot = $m.Groups['depot'].Value; Web = $u } }
    throw "URL Azure DevOps non reconnue : $Url"
}

function Get-EntetesAzureDevOps {
    $var = Get-Cfg 'azureDevOps.patEnvVar' 'AZDO_PAT'
    $pat = [Environment]::GetEnvironmentVariable($var)
    if (-not $pat) { return $null }
    $b64 = [Convert]::ToBase64String([System.Text.Encoding]::ASCII.GetBytes(":$pat"))
    return @{ Authorization = "Basic $b64" }
}

function Get-InfosGitHub([string]$Url) {
    $m = [regex]::Match($Url, '^(?:https?://(?:[^@/]+@)?|git@)(?<hote>[^/:]+)[/:](?<proprio>[^/]+)/(?<depot>[^/]+?)(?:\.git)?/?$')
    if (-not $m.Success) { throw "URL GitHub non reconnue : $Url" }
    $hote = $m.Groups['hote'].Value
    $api = Get-Cfg 'github.apiUrl' $(if ($hote -eq 'github.com') { 'https://api.github.com' } else { "https://$hote/api/v3" })
    return @{ Api = $api.TrimEnd('/'); Proprio = $m.Groups['proprio'].Value; Depot = $m.Groups['depot'].Value; Web = "https://$hote/$($m.Groups['proprio'].Value)/$($m.Groups['depot'].Value)" }
}

function Get-StatutHttp($Erreur) {
    try { return [int]$Erreur.Exception.Response.StatusCode } catch { return 0 }
}

function Get-MessageHttp($Erreur) {
    # Corps de la réponse d'erreur (message de l'API), à défaut le message de l'exception.
    $corps = if ($Erreur.ErrorDetails) { $Erreur.ErrorDetails.Message } else { '' }
    if ($corps) { return $corps }
    return $Erreur.Exception.Message
}

function New-PullRequest {
    param([string]$Cle, $Info)
    $titre = Format-Modele (Get-Cfg 'pullRequests.titleFormat' 'Mise à jour fournisseur {version}')
    $description = Format-Modele (Get-Cfg 'pullRequests.description' "Mise à jour fournisseur version {version} (générée par MajFournisseur).")
    $skip = [bool](Get-Cfg 'skipCertificateCheck' $false)
    switch ($Info.fournisseur) {
        'azuredevops' {
            $az = Get-InfosAzureDevOps $Info.url
            $lienManuel = "$($az.Web)/pullrequestcreate?sourceRef=$([uri]::EscapeDataString($Info.branche))&targetRef=$([uri]::EscapeDataString($Info.base))"
            $entetes = Get-EntetesAzureDevOps
            if (-not $entetes) {
                Write-Log -Niveau WARN "$Cle : jeton Azure DevOps absent ($(Get-Cfg 'azureDevOps.patEnvVar' 'AZDO_PAT')), créer la PR à la main : $lienManuel"
                return $lienManuel
            }
            if (-not (Confirm-ActionDistante "PR $($Info.branche) -> $($Info.base) sur $($az.Depot)")) { return $null }
            $api = "$($az.Base)/$($az.Projet)/_apis/git/repositories/$($az.Depot)/pullrequests?api-version=$(Get-Cfg 'azureDevOps.apiVersion' '6.0')"
            $corps = @{ sourceRefName = "refs/heads/$($Info.branche)"; targetRefName = "refs/heads/$($Info.base)"; title = $titre; description = $description } | ConvertTo-Json
            try {
                $r = Invoke-RestMethod -Method Post -Uri $api -Headers $entetes -Body $corps -ContentType 'application/json; charset=utf-8' -SkipCertificateCheck:$skip
                $lien = "$($az.Web)/pullrequest/$($r.pullRequestId)"
                Write-Log -Niveau OK "$Cle : PR créée $lien"
                return $lien
            } catch {
                if ((Get-StatutHttp $_) -eq 409) { Write-Log -Niveau OK "$Cle : une PR active existe déjà pour $($Info.branche)"; return "$($az.Web)/pullrequests" }
                throw "HTTP $(Get-StatutHttp $_) : $(Get-MessageHttp $_)"
            }
        }
        'github' {
            $gh = Get-InfosGitHub $Info.url
            $lienManuel = "$($gh.Web)/compare/$($Info.base)...$($Info.branche)?expand=1"
            $var = Get-Cfg 'github.tokenEnvVar' 'GITHUB_TOKEN'
            $jeton = [Environment]::GetEnvironmentVariable($var)
            if (-not $jeton) {
                Write-Log -Niveau WARN "$Cle : jeton GitHub absent ($var), créer la PR à la main : $lienManuel"
                return $lienManuel
            }
            if (-not (Confirm-ActionDistante "PR $($Info.branche) -> $($Info.base) sur $($gh.Proprio)/$($gh.Depot)")) { return $null }
            $entetes = @{ Authorization = "Bearer $jeton"; Accept = 'application/vnd.github+json' }
            $corps = @{ title = $titre; head = $Info.branche; base = $Info.base; body = $description } | ConvertTo-Json
            try {
                $r = Invoke-RestMethod -Method Post -Uri "$($gh.Api)/repos/$($gh.Proprio)/$($gh.Depot)/pulls" -Headers $entetes -Body $corps -ContentType 'application/json; charset=utf-8' -SkipCertificateCheck:$skip
                Write-Log -Niveau OK "$Cle : PR créée $($r.html_url)"
                return $r.html_url
            } catch {
                # GitHub renvoie 422 pour plusieurs raisons (PR existante, branche absente, aucun commit) :
                # seule « PR déjà existante » est un succès.
                $message = Get-MessageHttp $_
                if ((Get-StatutHttp $_) -eq 422 -and $message -match 'already exists') {
                    Write-Log -Niveau OK "$Cle : une PR existe déjà pour $($Info.branche)"; return "$($gh.Web)/pulls"
                }
                throw "HTTP $(Get-StatutHttp $_) : $message"
            }
        }
        default {
            Write-Log -Niveau WARN "$Cle : créer la PR à la main ($($Info.branche) -> $($Info.base)) sur $($Info.url)"
            return $null
        }
    }
}

function Invoke-EtapePullRequests {
    Write-Etape 'Étape 7 - Pull requests'
    $branches = $script:Ctx.Etat.branches
    if (-not $branches.Count) { Write-Log 'Aucune branche enregistrée pour cette version (étapes 2, 5, 8)'; Set-EtatEtape 'pullRequests' 'ignoree' 'aucune branche'; return }
    $erreurs = 0; $sautees = @()
    foreach ($cle in (@($branches.Keys) | Sort-Object)) {
        $info = $branches[$cle]
        if (-not $info.poussee -and -not $script:Ctx.Simulation) {
            Write-Log -Niveau WARN "$cle : la branche n'a été poussée qu'en simulation, relancer son étape en mode réel"
            $sautees += $cle; continue
        }
        try {
            $lien = New-PullRequest $cle $info
            if ($lien) { $script:Ctx.Etat.pullRequests[$cle] = $lien; Save-Etat }
        } catch {
            $erreurs++
            Write-Log -Niveau ERREUR "$cle : création de la PR impossible : $($_.Exception.Message)"
        }
    }
    $statut = if ($erreurs) { 'erreur' } elseif ($sautees) { 'a_verifier' } else { 'ok' }
    Set-EtatEtape 'pullRequests' $statut "$($branches.Count) branche(s) ; non poussées : $($sautees -join ', ')"
}

````

### `lib/Linux.ps1`

````powershell
#Requires -Version 7.2
# Étape 8 : mise à jour des manifestes du dépôt GitHub de déploiement Linux (fx_app_version).

function Update-CleYaml {
    # Remplace la valeur de toutes les occurrences « cle: valeur » d'un texte YAML, en gardant guillemets
    # et commentaire de fin de ligne. Une clé suivie d'un sous-bloc (valeur vide) n'est pas touchée.
    # Retourne @{ Texte ; Anciennes = @(valeurs remplacées) }.
    param([string]$Texte, [string]$Cle, [string]$Valeur)
    $c = [regex]::Escape($Cle)
    $regex = "(?m)^(?<avant>[ \t]*$c[ \t]*:[ \t]*)(?<q>['`"]?)(?<val>[^'`"\r\n#]*?)\k<q>(?<apres>[ \t]*(#[^\r\n]*)?)(?=\r?$)"
    $anciennes = [System.Collections.Generic.List[string]]::new()
    $nouveau = [regex]::Replace($Texte, $regex, {
            param($m)
            if (-not $m.Groups['q'].Value -and -not $m.Groups['val'].Value) { return $m.Value }   # sous-bloc
            $anciennes.Add($m.Groups['val'].Value)
            $q = if ($m.Groups['q'].Value) { $m.Groups['q'].Value } else { '"' }
            return $m.Groups['avant'].Value + $q + $Valeur + $q + $m.Groups['apres'].Value
        })
    return @{ Texte = $nouveau; Anciennes = @($anciennes) }
}

function Update-DepotLinux {
    # $Tags : @{ cléLinux = 'tag' } (ex. @{ chapel = 'v4.25.42.25.B-1.0.0.0' })
    # Retourne @{ Url ; Branche ; Base ; Manquants = @(clés dont aucun manifeste n'a été mis à jour) }.
    param([hashtable]$Tags, [string]$Message)
    $url = Get-Cfg 'linux.repoUrl'
    if (-not $url) { Write-Log -Niveau WARN 'linux.repoUrl non configuré : dépôt Linux ignoré'; return $null }
    $base = Get-Cfg 'linux.originBranch' 'main'
    $branche = if ($script:Ctx.Version) { Get-NomBranche } else { Format-Modele (Get-Cfg 'linux.adHocBranchFormat' 'feature/{tag}') @{ tag = @($Tags.Values)[0] } }
    $depot = Sync-Depot -Url $url -Nom (Get-Cfg 'linux.name')
    Switch-BrancheTravail $depot $branche $base

    $dossier = Join-Path $depot (Get-Cfg 'linux.manifestDir' 'manifest')
    $cleVersion = Get-Cfg 'linux.versionKey' 'fx_app_version'
    $correspondances = Get-Cfg 'linux.manifests' $null
    $manquants = @()
    try {
        foreach ($cle in $Tags.Keys) {
            $motifs = @(Get-Cfg $cle @() $correspondances)
            if (-not $motifs) { Write-Log -Niveau ERREUR "Aucun manifeste configuré pour '$cle' (linux.manifests)"; $manquants += $cle; continue }
            $fichiers = @(foreach ($mf in $motifs) { Get-ChildItem -LiteralPath $dossier -File -Filter $mf -ErrorAction SilentlyContinue })
            if (-not $fichiers) { Write-Log -Niveau ERREUR "$cle : aucun manifeste ne correspond à $($motifs -join ', ') dans $dossier"; $manquants += $cle; continue }
            $modifies = 0
            foreach ($f in $fichiers) {
                $lu = Read-TexteAvecDetection $f.FullName
                $r = Update-CleYaml $lu.Texte $cleVersion $Tags[$cle]
                if (-not $r.Anciennes.Count) { Write-Log -Niveau WARN "$($f.Name) : clé $cleVersion introuvable"; continue }
                Write-TexteUtf8 $f.FullName $r.Texte ($lu.Encodage -eq 'UTF-8 (BOM)')
                Write-Log "$($f.Name) : '$($r.Anciennes -join "', '")' -> '$($Tags[$cle])'"
                $modifies++
            }
            if (-not $modifies) { Write-Log -Niveau ERREUR "$cle : aucun manifeste mis à jour"; $manquants += $cle }
        }
        if (-not $Message) { $Message = "Mise à jour fournisseur $($script:Ctx.Version) : versions Linux" }
        Save-Commit $depot $Message | Out-Null
    } catch {
        Reset-Depot $depot
        throw
    }
    Push-Branche $depot $branche
    if ($script:Ctx.Etat) {
        Register-Branche -Cle 'linux' -Depot (Get-Cfg 'linux.name' (Get-NomDepotDepuisUrl $url)) -Url $url -Chemin $depot `
            -Branche $branche -Base $base -Fournisseur (Get-Cfg 'linux.provider' 'github')
    }
    return @{ Url = $url; Branche = $branche; Base = $base; Manquants = $manquants }
}

function Invoke-EtapeLinux {
    Write-Etape 'Étape 8 - Dépôt GitHub Linux'
    $tag = Get-NomTag
    $tags = @{}
    $nonTagues = @()
    foreach ($p in (Get-ProjetsConcernes)) {
        $cle = Get-Cfg 'linuxKey' $null $p
        if (-not $cle) { continue }
        # En réel, on ne déploie qu'un tag qui existe vraiment (posé ou constaté à l'étape 6).
        if (-not $script:Ctx.Simulation -and $script:Ctx.Etat.tags[$p.name] -ne $tag) { $nonTagues += $p.name; continue }
        $tags[$cle] = $tag
    }
    foreach ($n in $nonTagues) { Write-Log -Niveau WARN "$n : tag $tag pas encore posé (étape 6), manifeste Linux non mis à jour" }
    if (-not $tags.Count) {
        if ($nonTagues) { Set-EtatEtape 'linux' 'en_attente' "tags non posés : $($nonTagues -join ', ')" }
        else { Write-Log 'Aucun projet déployé sous Linux dans cette livraison'; Set-EtatEtape 'linux' 'ignoree' 'aucun projet linux' }
        return
    }
    $info = Update-DepotLinux -Tags $tags
    $manquants = @(if ($info) { $info.Manquants })
    $statut = if ($manquants) { 'erreur' } elseif ($nonTagues) { 'a_verifier' } else { 'ok' }
    Set-EtatEtape 'linux' $statut "$(@($tags.Keys) -join ', ') -> $tag ; en attente de tag : $($nonTagues -join ', ') ; manifestes non trouvés : $($manquants -join ', ')"
}
````

### `MajFournisseur.ps1`

````powershell
#Requires -Version 7.2
<#
.SYNOPSIS
    Automatise une mise à jour fournisseur : script BD, paquets Artifactory, transfert, dépôts projets,
    tags, pull requests et manifestes Linux.

.DESCRIPTION
    Sans paramètre -Etapes, ouvre un menu interactif. Par défaut, le mode SIMULATION est actif :
    tout est préparé localement (clones, branches, commits, paquets, rapports) mais rien n'est poussé
    (ni push, ni tag, ni PR, ni pipeline, ni upload). Utiliser -Reel (ou la touche S du menu) pour agir.

.EXAMPLE
    ./MajFournisseur.ps1 -Livraison 'D:\Livraisons\DESJ_4.25.42.25.B'
    Menu interactif, en simulation.

.EXAMPLE
    ./MajFournisseur.ps1 -Livraison 'D:\Livraisons\DESJ_4.25.42.25.B' -Etapes 1,2,3 -Reel
    Enchaîne les étapes 1 à 3 en mode réel.

.EXAMPLE
    ./MajFournisseur.ps1 -TagIncremental chapel -Branche develop -Reel
    Pose un nouveau tag incrémental (ex. v4.25.42.25.B-1.0.0.0 -> v4.25.42.25.B-1.0.0.1) sur chapel.
#>
[CmdletBinding()]
param(
    [string]$Livraison,
    [string]$Version,
    [string]$Config = (Join-Path $PSScriptRoot 'config\config.json'),
    [string[]]$Etapes,   # ex. 1,2,3 ou tout ("1,2,3" accepté aussi via pwsh -File)
    [switch]$Reel,
    [switch]$NonInteractif,
    [switch]$PaquetsDeposes,   # confirme que les paquets sont déjà dans Artifactory (étape 4 non interactive)
    [switch]$TransfertTermine, # confirme que le pipeline Fx_Maintenance a réussi (lancé à la main)
    [switch]$SansAttente,      # étape 4 : lance le pipeline Fx_Maintenance sans attendre sa fin
    [string]$TagIncremental,
    [string]$Branche
)

$ErrorActionPreference = 'Stop'
foreach ($f in Get-ChildItem -Path (Join-Path $PSScriptRoot 'lib') -Filter '*.ps1') { . $f.FullName }

$script:Ctx.Simulation = -not $Reel
$script:Ctx.NonInteractif = [bool]$NonInteractif
$script:Ctx.PaquetsDeposes = [bool]$PaquetsDeposes
$script:Ctx.TransfertTermine = [bool]$TransfertTermine
$script:Ctx.SansAttente = [bool]$SansAttente
Import-Config $Config | Out-Null

$script:Actions = [ordered]@{
    '1' = @{ Etat = 'inventaire'; Titre = 'Analyser la livraison (inventaire, version)'; Bloc = { Show-Inventaire | Out-Null; Set-EtatEtape 'inventaire' 'ok' } }
    '2' = @{ Etat = 'sql'; Titre = 'Préparer le script SQL + vérifier les personnalisations'; Bloc = { Invoke-EtapeSql } }
    '3' = @{ Etat = 'paquets'; Titre = 'Créer les paquets Artifactory'; Bloc = { Invoke-EtapePaquets } }
    '4' = @{ Etat = 'transfert'; Titre = 'Transfert Artifactory (Fx_Maintenance)'; Bloc = { Invoke-EtapeTransfert } }
    '5' = @{ Etat = 'projets'; Titre = 'Mettre à jour les dépôts projets (branches)'; Bloc = { Invoke-EtapeProjets } }
    '6' = @{ Etat = 'tags'; Titre = 'Créer les tags'; Bloc = { Invoke-EtapeTags } }
    '7' = @{ Etat = 'pullRequests'; Titre = 'Créer les pull requests'; Bloc = { Invoke-EtapePullRequests } }
    '8' = @{ Etat = 'linux'; Titre = 'Mettre à jour le dépôt GitHub Linux'; Bloc = { Invoke-EtapeLinux } }
}
# Ordre de l'enchaînement complet : la PR du dépôt Linux doit exister avant l'étape 7.
$script:OrdreComplet = '1', '2', '3', '4', '5', '6', '8', '7'

function Initialize-Livraison([string]$Chemin, [string]$VersionImposee) {
    if (-not $Chemin) { $Chemin = Read-Valeur 'Dossier de la livraison fournisseur' }
    if (-not $Chemin -or -not (Test-Path -LiteralPath $Chemin -PathType Container)) { throw "Dossier de livraison introuvable : $Chemin" }
    # En cas d'échec (version introuvable ou invalide), on revient à la livraison précédente au complet,
    # pour ne jamais mélanger la livraison d'une version avec l'état d'une autre.
    $sauvegarde = @{}
    foreach ($k in 'Livraison', 'Version', 'DossierVersion', 'FichierLog', 'FichierAvert', 'Etat') { $sauvegarde[$k] = $script:Ctx[$k] }
    try {
        $script:Ctx.Livraison = (Resolve-Path -LiteralPath $Chemin).Path
        $script:Ctx.Version = Resolve-Version $VersionImposee
        if ($script:Ctx.Version -notmatch '^[\w.\-]+$') { throw "Numéro de version invalide : '$($script:Ctx.Version)'" }
        Initialize-DossierVersion
    } catch {
        foreach ($k in $sauvegarde.Keys) { $script:Ctx[$k] = $sauvegarde[$k] }
        throw
    }
    Write-Log "Livraison : $($script:Ctx.Livraison)"
    Write-Log "Version : $($script:Ctx.Version)  |  branche : $(Get-NomBranche)  |  tag : $(Get-NomTag)"
}

function Invoke-Action([string]$Cle) {
    # Retourne le statut final de l'étape : ok, a_verifier, ignoree, lance, en_attente ou erreur.
    $a = $script:Actions[$Cle]
    try {
        & $a.Bloc
        if ($script:Ctx.Etat.etapes.ContainsKey("etape$Cle")) { $script:Ctx.Etat.etapes.Remove("etape$Cle"); Save-Etat }   # ancien format
        # Une étape peut se terminer sans exception mais en erreur partielle (un dépôt en échec sur onze).
        $e = $script:Ctx.Etat.etapes[$a.Etat]
        return $(if ($e) { [string]$e.statut } else { 'ok' })
    } catch {
        Write-Log -Niveau ERREUR "Étape $Cle ($($a.Titre)) : $($_.Exception.Message)"
        Write-Log -Niveau ERREUR ($_.ScriptStackTrace -split "`n" | Select-Object -First 3 | Out-String).Trim()
        # Enregistré sous le nom affiché par le menu, pour ne pas laisser voir le « ok » d'un passage précédent.
        Set-EtatEtape $a.Etat 'erreur' $_.Exception.Message
        return 'erreur'
    }
}

function Test-StatutBloquant([string]$Statut) { return $Statut -in 'erreur', 'en_attente' }

function Show-Etat {
    Write-Etape "État d'avancement - version $($script:Ctx.Version)"
    $e = $script:Ctx.Etat
    foreach ($k in $e.etapes.Keys | Sort-Object) {
        $s = $e.etapes[$k]
        $mode = if ($s.simulation) { ' (simulation)' } else { '' }
        Write-Log ("{0,-14} {1,-11} {2}{3}  [{4}]" -f $k, $s.statut, $s.detail, $mode, $s.date)
    }
    foreach ($k in $e.branches.Keys | Sort-Object) { Write-Log ("Branche  {0,-24} {1} -> {2}" -f $k, $e.branches[$k].branche, $e.branches[$k].base) }
    foreach ($k in $e.tags.Keys | Sort-Object) { Write-Log ("Tag      {0,-24} {1}" -f $k, $e.tags[$k]) }
    foreach ($k in $e.pullRequests.Keys | Sort-Object) { Write-Log ("PR       {0,-24} {1}" -f $k, $e.pullRequests[$k]) }
    if (Test-Path -LiteralPath $script:Ctx.FichierAvert) { Write-Log "Avertissements cumulés : $($script:Ctx.FichierAvert)" }
}

function Show-Menu {
    while ($true) {
        $mode = if ($script:Ctx.Simulation) { 'SIMULATION (rien n''est poussé)' } else { 'RÉEL' }
        Write-Host ''
        Write-Host '================ Mise à jour fournisseur ================' -ForegroundColor Cyan
        Write-Host " Livraison : $($script:Ctx.Livraison)"
        Write-Host " Version   : $($script:Ctx.Version)     Mode : " -NoNewline
        Write-Host $mode -ForegroundColor $(if ($script:Ctx.Simulation) { 'Magenta' } else { 'Red' })
        Write-Host '----------------------------------------------------------'
        foreach ($k in $script:Actions.Keys) {
            $s = $script:Ctx.Etat.etapes
            $nomEtat = @{ '1' = 'inventaire'; '2' = 'sql'; '3' = 'paquets'; '4' = 'transfert'; '5' = 'projets'; '6' = 'tags'; '7' = 'pullRequests'; '8' = 'linux' }[$k]
            $marque = if ($s.ContainsKey($nomEtat)) { "[$($s[$nomEtat].statut)]" } else { '' }
            Write-Host (' {0}. {1,-55} {2}' -f $k, $script:Actions[$k].Titre, $marque)
        }
        Write-Host ' A. Tout enchaîner (1-6, 8, 7)'
        Write-Host ' T. Nouveau tag incrémental sur un dépôt'
        Write-Host ' E. État d''avancement'
        Write-Host ' S. Basculer simulation / réel'
        Write-Host ' L. Changer de livraison / version'
        Write-Host ' Q. Quitter'
        $choix = (Read-Host 'Choix').Trim().ToUpper()
        switch -Regex ($choix) {
            '^[1-8]$' { Invoke-Action $choix | Out-Null }
            '^A$' {
                foreach ($k in $script:OrdreComplet) {
                    $statut = Invoke-Action $k
                    if (Test-StatutBloquant $statut) {
                        $quoi = if ($statut -eq 'erreur') { 'a échoué' } else { "n'est pas terminée (en attente)" }
                        if (-not (Read-Confirmation "L'étape $k $quoi. Continuer avec les étapes suivantes ?" $false)) { break }
                    }
                }
            }
            '^T$' { try { Invoke-TagIncremental } catch { Write-Log -Niveau ERREUR $_.Exception.Message } }
            '^E$' { Show-Etat }
            '^S$' {
                if ($script:Ctx.Simulation) {
                    if (Read-Confirmation 'Passer en mode RÉEL (push, tags, PR, pipeline seront exécutés) ?' $false) { $script:Ctx.Simulation = $false }
                } else { $script:Ctx.Simulation = $true }
            }
            '^L$' { try { Initialize-Livraison $null $null } catch { Write-Log -Niveau ERREUR $_.Exception.Message } }
            '^Q$' { return }
            default { Write-Host 'Choix invalide' -ForegroundColor Yellow }
        }
    }
}

# --------------------------------------------------------------------------- point d'entrée

if ($TagIncremental) {
    # Tag à la demande : pas besoin de livraison. Journal dans <workRoot>/_tags.
    $script:Ctx.Version = if ($Version) { $Version } else { $null }
    $script:Ctx.DossierVersion = Join-Path (Get-WorkRoot) '_tags'
    New-Item -ItemType Directory -Force -Path (Join-Path $script:Ctx.DossierVersion 'logs'), (Get-DossierDepots) | Out-Null
    $script:Ctx.FichierLog = Join-Path $script:Ctx.DossierVersion "logs\tag-$(Get-Date -Format 'yyyyMMdd-HHmmss').log"
    Invoke-TagIncremental -NomProjet $TagIncremental -Branche $Branche
    return
}

Initialize-Livraison $Livraison $Version
if ($script:Ctx.Simulation) { Write-Log -Niveau SIMU 'Mode SIMULATION : aucune action distante ne sera exécutée (-Reel pour agir)' }

if ($Etapes) {
    $Etapes = @($Etapes -split '[,; ]+' | Where-Object { $_ })
    $invalides = @($Etapes | Where-Object { $_ -ne 'tout' -and -not $script:Actions.Contains($_) })
    if ($invalides) { throw "Étape(s) inconnue(s) : $($invalides -join ', ') (attendu : 1 à 8 ou tout)" }
    $liste = if ($Etapes -contains 'tout') { $script:OrdreComplet } else { $Etapes }
    $statuts = @($liste | ForEach-Object { Invoke-Action $_ })
    Show-Etat
    # Code de sortie : 1 = au moins une étape en erreur, 2 = au moins une étape en attente, 0 = sinon.
    if ($statuts -contains 'erreur') { exit 1 }
    if ($statuts -contains 'en_attente') { exit 2 }
} else {
    Show-Menu
}
````

### `tests/MockAzureDevOps.ps1`

````powershell
#Requires -Version 7.2
# Faux serveur API Azure DevOps (runs de pipeline) pour tester l'étape 4 sans vrai serveur.
param([int]$Port = 8765, [string]$Resultat = 'succeeded', [int]$PollsAvantFin = 3, [Parameter(Mandatory)][string]$Journal)
$l = [System.Net.HttpListener]::new()
$l.Prefixes.Add("http://localhost:$Port/")
$l.Start()
$polls = @{}
$n = 0
while ($l.IsListening) {
    $ctx = $l.GetContext()
    $req = $ctx.Request
    $chemin = $req.Url.AbsolutePath
    "$($req.HttpMethod) $chemin" | Add-Content $Journal
    if ($chemin -eq '/stop') { $corps = '{}' }
    elseif ($req.HttpMethod -eq 'POST' -and $chemin -match '/_apis/pipelines/(\d+)/runs$') {
        $n++; $id = 100 + $n; $polls["$id"] = 0
        $corps = @{ id = $id; state = 'inProgress'; _links = @{ web = @{ href = "http://localhost:$Port/run/$id" } } } | ConvertTo-Json -Depth 4
    }
    elseif ($req.HttpMethod -eq 'GET' -and $chemin -match '/_apis/pipelines/\d+/runs/(\d+)$') {
        $id = $Matches[1]; $polls[$id]++
        $corps = if ($polls[$id] -ge $PollsAvantFin) { @{ id = [int]$id; state = 'completed'; result = $Resultat } | ConvertTo-Json }
                 else { @{ id = [int]$id; state = 'inProgress' } | ConvertTo-Json }
    }
    else { $ctx.Response.StatusCode = 404; $corps = '{}' }
    $b = [System.Text.Encoding]::UTF8.GetBytes($corps)
    $ctx.Response.ContentType = 'application/json'
    $ctx.Response.OutputStream.Write($b, 0, $b.Length)
    $ctx.Response.Close()
    if ($chemin -eq '/stop') { $l.Stop() }
}
````

### `tests/New-EnvironnementTest.ps1`

````powershell
#Requires -Version 7.2
<#
.SYNOPSIS
    Crée un environnement de test complet et isolé : dépôts git « origin » locaux (bare), une livraison
    fournisseur factice et un config.test.json qui pointe dessus. Permet d'essayer l'outil en mode réel
    sans toucher aux vrais dépôts.

.EXAMPLE
    ./tests/New-EnvironnementTest.ps1 -Racine C:\Temp\majtest
    ../MajFournisseur.ps1 -Config C:\Temp\majtest\config.test.json -Livraison C:\Temp\majtest\livraison -Etapes tout -Reel -NonInteractif
#>
param(
    [Parameter(Mandatory)][string]$Racine,
    # Volumes réalistes : UpgradeScript.sql ~40 Mo et war chapel ~200 Mo décompressé (300 templates)
    [switch]$GrosVolumes,
    # Script SQL sans section sysusers ni GRANT (cas où ces éléments sont absents de la livraison)
    [switch]$SansGrants,
    [string]$Version = '4.25.42.25.B',
    [string]$AncienneVersion = '4.25.41.10.A'
)

$ErrorActionPreference = 'Stop'
$PSNativeCommandUseErrorActionPreference = $true
Add-Type -AssemblyName System.IO.Compression.FileSystem
if (Test-Path $Racine) { Remove-Item $Racine -Recurse -Force }
$origines = New-Item -ItemType Directory -Force (Join-Path $Racine 'origines')
$graines = New-Item -ItemType Directory -Force (Join-Path $Racine 'graines')
$livraison = New-Item -ItemType Directory -Force (Join-Path $Racine 'livraison')
$ancienne = $AncienneVersion
$nouvelle = $Version

function Write-Fichier([string]$Chemin, [string]$Contenu, [string]$Encodage = 'utf-8') {
    New-Item -ItemType Directory -Force (Split-Path $Chemin) | Out-Null
    if ($Encodage -eq 'windows-1252') {
        [System.Text.Encoding]::RegisterProvider([System.Text.CodePagesEncodingProvider]::Instance)
        [System.IO.File]::WriteAllText($Chemin, $Contenu, [System.Text.Encoding]::GetEncoding(1252))
    } else {
        [System.IO.File]::WriteAllText($Chemin, $Contenu, [System.Text.UTF8Encoding]::new($false))
    }
}

function New-DepotOrigine([string]$Nom, [hashtable]$Fichiers, [string]$Branche = 'develop', [string[]]$Tags = @(), [string]$AutreBranche) {
    $travail = Join-Path $graines $Nom
    git init --quiet -b $Branche $travail
    foreach ($k in $Fichiers.Keys) { Write-Fichier (Join-Path $travail $k) $Fichiers[$k] }
    git -C $travail add --all
    git -C $travail -c user.name=test -c user.email=test@test commit --quiet -m 'initial'
    foreach ($t in $Tags) { git -C $travail -c user.name=test -c user.email=test@test tag -a $t -m $t }
    if ($AutreBranche) { git -C $travail branch $AutreBranche }
    $bare = Join-Path $origines "$Nom.git"
    git clone --quiet --bare $travail $bare
    return ($bare -replace '\\', '/')
}

$pipeline = { param($fichier) @"
trigger:
  tags:
    include: ['v*']
variables:
  fichierCGI: '$fichier'
  autre: 'valeur'
steps:
- script: echo build
"@ }

# --- dépôt BD
$urls = @{}
$urls.database = New-DepotOrigine 'fx-database' @{
    'scripts/cycle_long/sql/V001_0040_01_090000-UpgradeScript.sql' = '-- ancien'
    "scripts/cycle_long/sql/V001_0041_01_$ancienne-UpgradeScript.sql" = '-- précédent'
    'scripts/cycle_court/sql/perso_calcul.sql' = "alter procedure [dbo].[ps_CalculTaux] as select 1`ngo`ncreate view dbo.v_PersoClient as select 1"
    'scripts/cycle_court/sql/procs/ps_multi.sql' = "CREATE OR ALTER PROCEDURE`n    [dbo].[ps_NomLigneSuivante]`nAS select 1`ngo`ncreate proc dbo.ps_Dynamique as select 1`ngo`ncreate procedure dbo.ps_SeulementCommentee as select 1"
}
# --- Fx_Maintenance (branche transfert_file)
$urls.transfert = New-DepotOrigine 'Fx_Maintenance' @{
    'buildscripts/azure-pipelines.yml' = "variables:`n  version: '$ancienne'`n  autre: 'x'`n"
} -Branche 'transfert_file'
# --- projets
$projets = 'AuthenticationServer', 'chapel', 'fxsentry', 'liquidityhub', 'fx_srv', 'open_srv', 'ratehub-server', 'sentry-ws-server', 'webswing-admin-server', 'mqbridge-a', 'mqbridge-b'
foreach ($p in $projets) {
    $paquet = switch ($p) { 'liquidityhub' { 'liquidityhub-server' } { $_ -like 'mqbridge*' } { 'mqbridge' } default { $p } }
    $chemin = if ($p -in 'fx_srv', 'open_srv') { 'azure-pipelines.yml' } else { 'scripts/azure-pipelines.yml' }
    $fichiers = @{ $chemin = (& $pipeline "$paquet-$ancienne.zip") }
    if ($p -eq 'chapel') {
        $fichiers['template/WEB-INF/config.xml'] = "<config>`n  <valeur>ancienne</valeur>`n</config>`n"
        $fichiers['template/WEB-INF/identique.properties'] = "cle=valeur`n"
        $fichiers['livrables/Common/WEB-INF/config.xml'] = "<config>`n  <valeur>personnalisee</valeur>`n</config>`n"
        if ($GrosVolumes) {
            foreach ($i in 1..300) { $fichiers["template/WEB-INF/templates/tpl$i.xml"] = "<tpl id='$i'>`n" + ("  <ligne>contenu $i</ligne>`n" * 200) + "</tpl>`n" }
        }
    }
    $urls[$p] = New-DepotOrigine $p $fichiers -Tags @("v$ancienne-1.0.0.0")
}
# --- dépôt Linux
$urls.linux = New-DepotOrigine 'fx-linux' @{
    'manifest/prd_fxtresorerie_1.yml' = "fx_app_name: chapel`nfx_app_version: `"v$ancienne-1.0.0.0`"`n"
    'manifest/prd_fxtresorerie_5.yml' = "fx_app_name: chapel`nfx_app_version: `"v$ancienne-1.0.0.0`"`n"
    'manifest/prd_fxtresorerie_2.yml' = "fx_app_version: `"v$ancienne-1.0.0.0`"`n"
    'manifest/prd_fxtresorerie_3.yml' = "fx_app_version: `"v$ancienne-1.0.0.0`"`n"
    'manifest/prd_fxtresorerie_4.yml' = "fx_app_version: `"v$ancienne-1.0.0.0`"`n"
    'manifest/prd_fxtresorerie_11.yml' = "fx_app_version: `"ne-pas-toucher`"`n"
} -Branche 'main'

# --- livraison fournisseur
$l = $livraison.FullName
Write-Fichier "$l/install.log" ("ligne de log`n" * 1000 + "INFO Release package version $nouvelle`n" + "suite`n" * 1000)
Write-Fichier "$l/install.properties" 'x=1'
Write-Fichier "$l/bin/fx_srv.exe" 'MZ-fx'
Write-Fichier "$l/bin/open_srv.exe" 'MZ-open'
Write-Fichier "$l/bin/ocharlie.exe" 'MZ-ocharlie'
Write-Fichier "$l/doc/changes.txt" 'changes'
Write-Fichier "$l/mqbridge/bin/start.sh" 'echo start'
Write-Fichier "$l/mqbridge/lib/mq.jar" 'jar'
Write-Fichier "$l/mqbridge/doc/lisezmoi.txt" 'doc'
$sql = @"
print 'Mise à jour de la base - opération spéciale éàçù'
go
alter procedure dbo.ps_CalculTaux as select 2
go
create table dbo.NouvelleTable (id int)
go
exec('create view [dbo].[v_PersoClient] as select 2')
go
alter procedure
    dbo.ps_NomLigneSuivante as select 2
go
exec sp_executesql N'ALTER PROC [dbo].[ps_Dynamique] as select 2'
go
-- alter procedure dbo.ps_SeulementCommentee as select 2
/* drop procedure dbo.ps_SeulementCommentee */
go
print 'GRANTING rights on tables'
grant select on dbo.NouvelleTable to role_lecture
GRANT EXECUTE ON dbo.ps_CalculTaux TO role_app
go
if exists(select 1 from sysusers where name = 'role_app')
begin
    exec sp_addrolemember 'role_app', 'user_x'
end
go
end
exec('--grant view definition to role_app')
go
select 'fin'
"@ -replace "\r?\n", "`r`n"   # CRLF quel que soit le format de fin de ligne de ce fichier
if ($GrosVolumes) {
    # Complète le script jusqu'à ~40 Mo avec des procédures, grants et sections sysusers
    $sb = [System.Text.StringBuilder]::new($sql)
    for ($i = 1; $sb.Length -lt 40MB; $i++) {
        [void]$sb.Append("`r`ngo`r`ncreate procedure dbo.ps_Gen$i @p int as`r`nbegin`r`n    -- commentaire éàç $i`r`n    select a, b from dbo.T$i where id = @p`r`nend`r`ngo`r`nprint 'GRANTING ps_Gen$i'`r`ngrant execute on dbo.ps_Gen$i to role_app`r`n")
        if ($i % 50 -eq 0) { [void]$sb.Append("go`r`nif exists(select 1 from sysusers where name = 'r$i')`r`nbegin`r`n    exec sp_addrolemember 'r$i', 'u'`r`nend`r`ngo`r`nend`r`nexec('--grant view definition to r$i')`r`n") }
    }
    $sql = $sb.ToString()
}
if ($SansGrants) {
    # Retire grants, print GRANTING et la section sysusers
    $sql = [regex]::Replace($sql, "(?ims)^print 'GRANTING.*?(?=^go)", '')
    $sql = [regex]::Replace($sql, "(?ims)^if exists\(select 1 from sysusers.*?^end\r?\n", '')
}
Write-Fichier "$l/database/DeltaDbFrom.$ancienne/UpgradeScript.sql" $sql 'windows-1252'
Write-Fichier "$l/database/DeltaDbFrom.$ancienne/Order.txt" 'ordre'
Write-Fichier "$l/installables/AuthenticationServer.zip" 'zip-auth'
foreach ($w in 'fxsentry', 'liquidityhub-server', 'ratehub-server', 'sentry-ws-server', 'webswing-admin-server') {
    Write-Fichier "$l/installables/$w-$nouvelle-SNAPSHOT.war" "war-$w"
}
# chapel : vraie archive, avec un template modifié par le fournisseur et un identique
$warTmp = Join-Path $Racine 'war-chapel'
Write-Fichier "$warTmp/WEB-INF/config.xml" "<config>`r`n  <valeur>nouvelle-fournisseur</valeur>`r`n</config>`r`n"
Write-Fichier "$warTmp/WEB-INF/identique.properties" "cle=valeur`r`n"
Write-Fichier "$warTmp/WEB-INF/ajout.xml" 'nouveau fichier (ignoré)'
New-Item -ItemType Directory -Force "$l/installables" | Out-Null
if ($GrosVolumes) {
    # ~200 Mo décompressé : 300 templates (3 modifiés), 4000 classes texte, 120 jars binaires de 1 Mo
    foreach ($i in 1..300) {
        $c = "<tpl id='$i'>`n" + ("  <ligne>contenu $i</ligne>`n" * 200) + "</tpl>`n"
        if ($i % 100 -eq 0) { $c = $c.Replace("contenu $i<", "contenu $i MODIFIE<") }
        Write-Fichier "$warTmp/WEB-INF/templates/tpl$i.xml" $c
    }
    $texte = 'x' * 20000
    foreach ($i in 1..4000) { [System.IO.File]::WriteAllText((New-Item -ItemType Directory -Force "$warTmp/WEB-INF/classes/p$($i % 40)").FullName + "/C$i.class", "$i$texte") }
    $alea = [byte[]]::new(1MB)
    New-Item -ItemType Directory -Force "$warTmp/WEB-INF/lib" | Out-Null
    foreach ($i in 1..120) { [System.Random]::new($i).NextBytes($alea); [System.IO.File]::WriteAllBytes("$warTmp/WEB-INF/lib/lib$i.jar", $alea) }
}
[System.IO.Compression.ZipFile]::CreateFromDirectory($warTmp, "$l/installables/chapel-$nouvelle-SNAPSHOT.war")
Remove-Item $warTmp -Recurse -Force

# --- configuration de test
$cfg = Get-Content (Join-Path $PSScriptRoot '..\config\config.example.json') -Raw | ConvertFrom-Json
$cfg.workRoot = (Join-Path $Racine 'travail')
$cfg.defaultProvider = 'manuel'
$cfg.git.userName = 'Test MajFournisseur'; $cfg.git.userEmail = 'test@exemple.local'
$cfg.database.repoUrl = $urls.database; $cfg.database.provider = 'manuel'
$cfg.transfert.repoUrl = $urls.transfert
$cfg.linux.repoUrl = $urls.linux; $cfg.linux.provider = 'manuel'
foreach ($p in $cfg.projets) { $p.repoUrl = $urls[$p.name] }
$cfg | ConvertTo-Json -Depth 10 | Set-Content (Join-Path $Racine 'config.test.json') -Encoding utf8

Write-Host "Environnement de test prêt : $Racine" -ForegroundColor Green
Write-Host "  Config    : $(Join-Path $Racine 'config.test.json')"
Write-Host "  Livraison : $l"
````

### `tests/Test-Complet.ps1`

````powershell
#Requires -Version 7.2
<#
.SYNOPSIS
    Campagne de tests complète de MajFournisseur, avec vérifications automatiques (OK / ÉCHEC).

.DESCRIPTION
    1. Tests unitaires des fonctions (encodages, SQL, YAML, nommage, tags, URL, manifestes).
    2. Scénarios de bout en bout sur des dépôts git locaux factices (aucun dépôt réel touché) :
       simulation, réel, relance, livraisons partielles, clone sale, changement de version,
       chemins avec espaces, pipeline Azure DevOps simulé, menu interactif, tag incrémental.
    Code de sortie : nombre de vérifications en échec (0 = tout est bon).

.EXAMPLE
    ./tests/Test-Complet.ps1
    ./tests/Test-Complet.ps1 -Filtre 'pipeline*' -GrosVolumes
#>
param(
    [string]$Racine = (Join-Path ([System.IO.Path]::GetTempPath()) 'MajFournisseur-tests'),
    [string]$Filtre = '*',          # ne lance que les scénarios dont le nom correspond
    [switch]$GrosVolumes,           # ajoute le scénario volumineux (SQL 40 Mo, war 200 Mo)
    [switch]$SansUnitaires
)

$ErrorActionPreference = 'Stop'
$Outil = Split-Path $PSScriptRoot -Parent
$Generateur = Join-Path $PSScriptRoot 'New-EnvironnementTest.ps1'
$V = '4.25.42.25.B'
$script:Resultats = [System.Collections.Generic.List[object]]::new()
$script:Scenario = ''

function Assert([string]$Libelle, $Condition, [string]$Detail = '') {
    $ok = [bool]$Condition
    $script:Resultats.Add([pscustomobject]@{ Scenario = $script:Scenario; Libelle = $Libelle; Ok = $ok; Detail = $Detail })
    if ($ok) { Write-Host "    ✔ $Libelle" -ForegroundColor Green }
    else { Write-Host "    ✖ $Libelle $(if ($Detail) { "-> $Detail" })" -ForegroundColor Red }
}

function Start-Scenario([string]$Nom) {
    $script:Scenario = $Nom
    Write-Host "`n=== $Nom" -ForegroundColor Cyan
}

function Test-Filtre([string]$Nom) { return $Nom -like $Filtre }

# ===================================================================================== tests unitaires

if (-not $SansUnitaires -and (Test-Filtre 'unitaires')) {
    Start-Scenario 'unitaires'
    $tmp = Join-Path $Racine 'unitaires'
    if (Test-Path $tmp) { Remove-Item $tmp -Recurse -Force }
    New-Item -ItemType Directory -Force $tmp | Out-Null

    foreach ($f in Get-ChildItem (Join-Path $Outil 'lib') -Filter '*.ps1') { . $f.FullName }
    $script:Ctx.Config = Get-Content (Join-Path $Outil 'config\config.example.json') -Raw | ConvertFrom-Json
    $script:Ctx.Version = $V
    $fbU = "feature/$V"
    $script:Logs =[System.Collections.Generic.List[string]]::new()
    function Write-Log { param([string]$Message, [string]$Niveau = 'INFO') $script:Logs.Add("$Niveau $Message") }
    [System.Text.Encoding]::RegisterProvider([System.Text.CodePagesEncodingProvider]::Instance)

    # --- encodages
    $texte = "print 'é à ç ù'`r`ngo"
    $cas = @{
        'utf8bom' = [byte[]](0xEF, 0xBB, 0xBF) + [System.Text.Encoding]::UTF8.GetBytes($texte)
        'utf8'    = [System.Text.Encoding]::UTF8.GetBytes($texte)
        'utf16le' = [byte[]](0xFF, 0xFE) + [System.Text.Encoding]::Unicode.GetBytes($texte)
        'cp1252'  = [System.Text.Encoding]::GetEncoding(1252).GetBytes($texte)
    }
    foreach ($k in $cas.Keys) {
        $f = Join-Path $tmp "enc-$k.sql"; [System.IO.File]::WriteAllBytes($f, $cas[$k])
        $lu = Read-TexteAvecDetection $f
        Assert "Encodage $k relu sans perte d'accents ($($lu.Encodage))" ($lu.Texte -ceq $texte) $lu.Texte
    }
    $f = Join-Path $tmp 'vide.sql'; [System.IO.File]::WriteAllBytes($f, [byte[]]@())
    Assert 'Fichier vide lu sans erreur' ((Read-TexteAvecDetection $f).Texte -eq '')

    # --- mise en commentaire SQL
    $sql = @(
        "print 'debut'", 'GO', "PRINT N'GRANTING droits'", 'Grant select on t to r', '-- grant deja commente',
        '  grant exec on p to r', 'go', 'if exists (select 1 from sysusers where name = ''r'')', 'begin', '   grant x on y to r', 'end',
        'go', 'end', "exec('--grant view definition to r')", 'go', 'select 1 -- grant pas en debut', 'create procedure p_grant as select 1'
    ) -join "`n"
    $p = ConvertTo-ScriptPrepare $sql
    $l = $p.Texte -split "`n"
    Assert 'SQL : fins de ligne LF conservées' (-not $p.Texte.Contains("`r"))
    Assert 'SQL : print N''GRANTING'' commenté' ($l[2] -eq "-- PRINT N'GRANTING droits'") $l[2]
    Assert 'SQL : GRANT (casse mixte) commenté' ($l[3] -eq '-- Grant select on t to r') $l[3]
    Assert 'SQL : ligne déjà commentée inchangée' ($l[4] -eq '-- grant deja commente') $l[4]
    Assert 'SQL : GRANT indenté commenté' ($l[5] -eq '--   grant exec on p to r') $l[5]
    Assert 'SQL : 1 section sysusers détectée' ($p.Sections -eq 1) "$($p.Sections)"
    Assert 'SQL : go d''ouverture de section actif' ($l[6] -eq 'go') $l[6]
    Assert 'SQL : contenu de section commenté' ($l[7].StartsWith('-- if exists') -and $l[10] -eq '-- end') "$($l[7]) / $($l[10])"
    Assert 'SQL : grant dans la section commenté une seule fois' ($l[9] -eq '--    grant x on y to r') $l[9]
    Assert 'SQL : go de fermeture actif' ($l[11] -eq 'go') $l[11]
    Assert 'SQL : end et exec(''--grant view'') intacts' ($l[12] -eq 'end' -and $l[13].StartsWith('exec(')) "$($l[12]) / $($l[13])"
    Assert 'SQL : grant en milieu de ligne non touché' ($l[15] -eq 'select 1 -- grant pas en debut') $l[15]
    Assert 'SQL : create procedure p_grant non touché' ($l[16] -eq 'create procedure p_grant as select 1') $l[16]
    Assert 'SQL : nombre de GRANT commentés = 3 (celui de la section déjà traité)' ($p.Grants -eq 3) "$($p.Grants)"

    $script:Logs.Clear()
    $p2 = ConvertTo-ScriptPrepare "go`r`nif exists(select 1 from sysusers where name = 'x')`r`nbegin`r`nselect 1"
    Assert 'SQL : section sans go de fin non commentée' ($p2.Sections -eq 0 -and -not ($p2.Texte -match '^--')) $p2.Texte
    Assert 'SQL : section sans go de fin signalée' (@($script:Logs -match 'sans .go. de fin').Count -eq 1) ($script:Logs -join ' | ')
    Assert 'SQL : CRLF conservé' ($p2.Texte.Contains("`r`n"))
    $p3 = ConvertTo-ScriptPrepare ''
    Assert 'SQL : script vide accepté' ($p3.Texte -eq '' -and $p3.Modifications.Count -eq 0)

    # --- objets SQL (personnalisations)
    $o = Get-ObjetsSql -IgnorerCommentaires -Texte @"
CREATE OR ALTER PROCEDURE
    [dbo].[ps_A]
as select 1
alter proc dbo.ps_B as
exec('create procedure [dbo].[ps_C] as select 1')
exec sp_executesql N'ALTER PROCEDURE "dbo"."ps_D" AS SELECT 1'
drop procedure if exists dbo.ps_E
exec sp_rename 'dbo.ps_F', 'ps_F2'
create table #temp (id int)
-- alter procedure dbo.ps_COMMENTEE
/* drop view dbo.v_COMMENTEE
   alter procedure dbo.ps_COMMENTEE2 */
create view [schema x].[v_G] as select 1
"@
    foreach ($n in 'ps_a', 'ps_b', 'ps_c', 'ps_d', 'ps_e', 'ps_f', 'v_g') { Assert "Objet SQL détecté : $n" ($o.ContainsKey($n)) ($o.Keys -join ',') }
    foreach ($n in '#temp', 'temp', 'ps_commentee', 'v_commentee', 'ps_commentee2') { Assert "Objet SQL ignoré : $n" (-not $o.ContainsKey($n)) }
    Assert 'Objet SQL : numéro de ligne du nom sur ligne suivante = 1' ($o['ps_a'][0] -eq 1) "$($o['ps_a'])"
    Assert 'Objet SQL : numéro de ligne ps_c = 5' ($o['ps_c'][0] -eq 5) "$($o['ps_c'])"

    # --- variables YAML
    $yaml = Join-Path $tmp 'p.yml'
    $casYaml = [ordered]@{
        "variables:`r`n  fichierCGI: 'a-1.zip'`r`n" = "  fichierCGI: 'b-2.zip'"
        "variables:`n  fichierCGI: `"a-1.zip`"  # commentaire`n" = "  fichierCGI: `"b-2.zip`"  # commentaire"
        "variables:`n  fichierCGI: a-1.zip`n" = "  fichierCGI: 'b-2.zip'"
        "variables:`n- name: fichierCGI`n  value: 'a-1.zip'`n" = "  value: 'b-2.zip'"
        "variables:`n  ancienfichierCGI: 'x'`n  fichierCGI: 'a-1.zip'`n" = "  fichierCGI: 'b-2.zip'"
    }
    $i = 0
    foreach ($k in $casYaml.Keys) {
        $i++
        [System.IO.File]::WriteAllText($yaml, $k)
        $ancien = Set-VariableYaml $yaml 'fichierCGI' 'b-2.zip'
        $nouveau = [System.IO.File]::ReadAllText($yaml)
        Assert "YAML forme $i : ancienne valeur lue" ($ancien -eq 'a-1.zip') "'$ancien'"
        Assert "YAML forme $i : nouvelle valeur écrite" ($nouveau.Contains($casYaml[$k])) ($nouveau -replace "`r", '\r' -replace "`n", '\n')
    }
    [System.IO.File]::WriteAllText($yaml, "variables:`n  ancienfichierCGI: 'x'`n")
    Assert 'YAML : variable absente -> $null (pas de faux positif sur ancienfichierCGI)' ($null -eq (Set-VariableYaml $yaml 'fichierCGI' 'b.zip'))
    [System.IO.File]::WriteAllText($yaml, "variables:`n  fichierCGI: 'a.zip'`n  autre: 'a.zip'`n")
    Set-VariableYaml $yaml 'fichierCGI' 'b.zip' | Out-Null
    Assert 'YAML : seule la variable visée est modifiée' ([System.IO.File]::ReadAllText($yaml).Contains("autre: 'a.zip'"))

    # --- nommage des scripts cycle_long
    $cl = Join-Path $tmp 'cycle_long'; New-Item -ItemType Directory -Force $cl | Out-Null
    'V001_0009_01_4.1.0.0.A-UpgradeScript.sql', 'V001_0010_01_4.2.0.0.A-UpgradeScript.sql', 'V001_0002_01_x-UpgradeScript.sql', 'README.md', 'autre.sql' |
        ForEach-Object { Set-Content (Join-Path $cl $_) 'x' }
    Assert 'Nommage : 0010 -> 0011 (tri numérique, zéros conservés)' ((Get-ProchainNomScript $cl) -eq "V001_0011_01_$V-UpgradeScript.sql") (Get-ProchainNomScript $cl)
    Set-Content (Join-Path $cl "V001_0011_01_$V-UpgradeScript.sql") 'x'
    Assert 'Nommage : script de la même version réutilisé' ((Get-ProchainNomScript $cl) -eq "V001_0011_01_$V-UpgradeScript.sql")
    $vide = Join-Path $tmp 'cycle_long_vide'; New-Item -ItemType Directory -Force $vide | Out-Null
    $err = try { Get-ProchainNomScript $vide; '' } catch { $_.Exception.Message }
    Assert 'Nommage : dossier sans script -> message clair' ($err -match 'Aucun script') $err

    # --- détection de version
    $liv = Join-Path $tmp 'livraison'; New-Item -ItemType Directory -Force "$liv\installables" | Out-Null
    $script:Ctx.Livraison = $liv
    Set-Content "$liv\install.log" "a`nINFO  Release Package Version: $V`nb"
    Set-Content "$liv\installables\chapel-$V-SNAPSHOT.war" 'x'
    $c = Get-VersionsCandidates
    Assert 'Version : install.log lu (casse et « : » tolérés)' (@($c.Keys)[0] -eq $V) (@($c.Keys) -join ',')
    Remove-Item "$liv\install.log"
    $c = Get-VersionsCandidates
    Assert 'Version : sans install.log, repli sur les noms de war' (@($c.Keys)[0] -eq $V) (@($c.Keys) -join ',')

    # --- correctifs issus de la revue de code
    # n°1 : Artifactory configuré et tous les paquets présents -> tableau vide (pas $null)
    $script:Ctx.Config.artifactory.enabled = $true; $env:ARTIFACTORY_TOKEN = 'x'
    $script:Ctx.Etat = @{ paquets = @('a.zip', 'b.zip') }
    function Invoke-WebRequest { }   # HEAD simulé : tous les paquets répondent
    $manq = Test-PaquetsArtifactory
    Assert 'Artifactory : tous présents -> liste vide, pas $null' ($null -ne $manq -and $manq.Count -eq 0) "$(if ($null -eq $manq) { 'null' } else { $manq.Count })"
    Remove-Item Function:\Invoke-WebRequest; $script:Ctx.Config.artifactory.enabled = $false; Remove-Item Env:\ARTIFACTORY_TOKEN

    # n°5 : YAML - « version: » d'une tâche avant le bloc variables, sous-bloc, bloc liste
    [System.IO.File]::WriteAllText($yaml, "steps:`n- task: X`n  inputs:`n    version: '9.9'`nvariables:`n  version: '1.0'`n")
    $anc = Set-VariableYaml $yaml 'version' '2.0'
    $t = [System.IO.File]::ReadAllText($yaml)
    Assert 'YAML : seul le bloc variables est modifié' ($anc -eq '1.0' -and $t.Contains("version: '9.9'") -and $t.Contains("  version: '2.0'")) $t
    [System.IO.File]::WriteAllText($yaml, "variables:`n  version:`n    sous: 1`n  fichierCGI: 'a'`n")
    Assert 'YAML : clé suivie d''un sous-bloc ignorée' ($null -eq (Set-VariableYaml $yaml 'version' '2.0') -and [System.IO.File]::ReadAllText($yaml).Contains("  version:`n    sous: 1"))
    [System.IO.File]::WriteAllText($yaml, "variables:`n- name: autre`n  value: 'x'`n- name: version`n  value: '1.0'`nstages:`n- stage: version`n")
    Assert 'YAML : forme liste dans le bloc variables' ((Set-VariableYaml $yaml 'version' '2.0') -eq '1.0' -and [System.IO.File]::ReadAllText($yaml).Contains("  value: '2.0'"))
    [System.IO.File]::WriteAllText($yaml, "trigger: none`npool:`n  fichierCGI: 'hors-variables'`n")
    Assert 'YAML : sans bloc variables, recherche dans tout le fichier' ((Set-VariableYaml $yaml 'fichierCGI' 'b') -eq 'hors-variables')

    # n°6 : manifestes Linux
    $r = Update-CleYaml "a: 1`nfx_app_version: v1  # garder`nfx_app_version: `"v1`"`nfx_app_version:`n  x: 1`n" 'fx_app_version' 'v2'
    Assert 'Linux : commentaire conservé, YAML valide' ($r.Texte.Contains('fx_app_version: "v2"  # garder')) $r.Texte
    Assert 'Linux : toutes les occurrences remplacées' ($r.Anciennes.Count -eq 2 -and $r.Texte.Contains("fx_app_version: `"v2`"`n")) ($r.Anciennes -join ',')
    Assert 'Linux : sous-bloc non touché' ($r.Texte.Contains("fx_app_version:`n  x: 1"))

    # n°12 / n°13 : SQL - sections consécutives, GRANT multi-lignes, GRANT sous IF
    $script:Logs.Clear()
    $p = ConvertTo-ScriptPrepare (@(
            'go', "if exists(select 1 from sysusers where name = 'a')", 'begin', 'select 1', 'end',
            'go', "if exists(select 1 from sysusers where name = 'b')", 'begin', 'select 2', 'end', 'go',
            'GRANT SELECT, INSERT', '   ON dbo.T', '   TO role_a,', '      role_b', 'select 3',
            'if @x = 1', '   grant exec on p to r', 'if @y = 1 grant exec on p to r'
        ) -join "`n")
    $l = $p.Texte -split "`n"
    Assert 'SQL : deux sections sysusers consécutives commentées' ($p.Sections -eq 2 -and $l[6].StartsWith('-- if') -and $l[10] -eq 'go') "$($p.Sections) / $($l[6])"
    Assert 'SQL : GRANT sur 4 lignes entièrement commenté' (@($l[11..14] | Where-Object { -not $_.StartsWith('--') }).Count -eq 0) ($l[11..14] -join ' | ')
    Assert 'SQL : instruction suivante intacte' ($l[15] -eq 'select 3') $l[15]
    Assert 'SQL : GRANT sous IF sans begin signalé' (@($script:Logs -match 'IF/ELSE sans begin').Count -eq 1) ($script:Logs -join ' | ')
    Assert 'SQL : IF + GRANT sur une ligne signalé et non commenté' (@($script:Logs -match 'même ligne').Count -eq 1 -and $l[18] -eq 'if @y = 1 grant exec on p to r')

    # n°14 : URL Azure DevOps sans projet et SSH
    $az = Get-InfosAzureDevOps 'https://dev.azure.com/org/_git/depot'
    Assert 'URL Azure : dépôt du même nom que le projet' ($az.Base -eq 'https://dev.azure.com/org' -and $az.Projet -eq 'depot') "$($az.Base) | $($az.Projet)"
    $az = Get-InfosAzureDevOps 'git@ssh.dev.azure.com:v3/org/Projet/depot'
    Assert 'URL Azure SSH' ($az.Base -eq 'https://dev.azure.com/org' -and $az.Projet -eq 'Projet' -and $az.Depot -eq 'depot') "$($az.Base) | $($az.Projet) | $($az.Depot)"

    # n°18 : crochets dans le chemin de livraison
    $livC = Join-Path $tmp 'livraison [v2]'
    [System.IO.Directory]::CreateDirectory("$livC\installables") | Out-Null
    [System.IO.File]::WriteAllText("$livC\installables\chapel-$V-SNAPSHOT.war", 'x')
    $script:Ctx.Livraison = $livC
    Assert 'Livraison avec [ ] dans le chemin : fichiers trouvés' (@(Find-FichierLivraison 'installables/chapel-*-SNAPSHOT.war').Count -eq 1)

    # DeltaDbFrom.<n> = version PRÉCÉDENTE : un seul dossier -> version de départ lue ; plusieurs -> on ne devine pas
    [System.IO.Directory]::CreateDirectory("$livC\database\DeltaDbFrom.4.25.41.10.A") | Out-Null
    Assert 'DeltaDbFrom : version de départ lue' ((Get-VersionDepartDelta) -eq '4.25.41.10.A') (Get-VersionDepartDelta)
    Assert 'DeltaDbFrom : pas utilisé comme nouvelle version' (-not (Get-VersionsCandidates).Contains('4.25.41.10.A'))
    [System.IO.Directory]::CreateDirectory("$livC\database\DeltaDbFrom.4.25.40.0.A") | Out-Null
    $script:Ctx.NonInteractif = $true
    $err = try { Get-DossierDeltaDb | Out-Null; '' } catch { $_.Exception.Message }
    Assert 'DeltaDbFrom : plusieurs dossiers sans menu -> arrêt avec message' ($err -match 'Plusieurs dossiers DeltaDbFrom') $err

    # Version introuvable ou ambiguë sans menu -> arrêt demandant -Version
    $vide = Join-Path $tmp 'livraison-sans-version'; New-Item -ItemType Directory -Force $vide | Out-Null
    $script:Ctx.Livraison = $vide
    $err = try { Resolve-Version | Out-Null; '' } catch { $_.Exception.Message }
    Assert 'Version introuvable sans menu -> arrêt demandant -Version' ($err -match '-Version') $err
    New-Item -ItemType Directory -Force "$vide\installables" | Out-Null
    Set-Content "$vide\installables\chapel-4.1.0.0.A-SNAPSHOT.war" 'x'; Set-Content "$vide\installables\fxsentry-4.2.0.0.A-SNAPSHOT.war" 'x'
    $err = try { Resolve-Version | Out-Null; '' } catch { $_.Exception.Message }
    Assert 'Versions contradictoires sans install.log ni menu -> arrêt' ($err -match '-Version') $err
    Assert 'Version imposée (-Version) prioritaire' ((Resolve-Version '9.9.9.9.Z') -eq '9.9.9.9.Z')
    $script:Ctx.NonInteractif = $false
    $script:Ctx.Livraison = $liv

    # n°9 : etat.json illisible / n°4 : drapeau « poussée » conservé
    $script:Ctx.DossierVersion = $tmp
    Set-Content (Join-Path $tmp 'etat.json') '{ "etapes": { "sql": '
    $e = Read-Etat
    Assert 'etat.json tronqué : état vierge, fichier mis de côté' ($e -is [hashtable] -and $e.etapes.Count -eq 0 -and (Get-ChildItem $tmp -Filter 'etat.json.illisible-*'))
    $script:Ctx.Etat = $e
    $script:Ctx.Simulation = $false
    Register-Branche -Cle 'x' -Depot 'x' -Url 'u' -Chemin 'c' -Branche $fbU -Base 'develop' -Fournisseur 'manuel'
    $script:Ctx.Simulation = $true
    Register-Branche -Cle 'x' -Depot 'x' -Url 'u' -Chemin 'c' -Branche $fbU -Base 'develop' -Fournisseur 'manuel'
    Assert 'Branche poussée en réel reste « poussée » après une relance en simulation' ($script:Ctx.Etat.branches.x.poussee)
    Assert 'etat.json réécrit et relisible' ((Get-Content (Join-Path $tmp 'etat.json') -Raw | ConvertFrom-Json).branches.x.poussee)

    # Encodage : UTF-16 sans BOM, détection d'un mauvais décodage
    $f = Join-Path $tmp 'utf16-sans-bom.sql'; [System.IO.File]::WriteAllBytes($f, [System.Text.Encoding]::Unicode.GetBytes($texte))
    $lu = Read-TexteAvecDetection $f
    Assert "UTF-16 sans BOM détecté ($($lu.Encodage))" ($lu.Texte -ceq $texte) $lu.Encodage
    $a = [MajFournisseur.SqlOutils]::AnalyserCaracteres('créé à Montréal', 5)
    Assert 'Analyse : caractères accentués comptés, aucun suspect' ($a.Suspects -eq 0 -and ($a.Frequents | Where-Object Key -eq ([char]'é')).Value -eq 3)
    $mauvais = [System.Text.Encoding]::GetEncoding(1252).GetString([System.Text.Encoding]::UTF8.GetBytes('créé à Montréal'))
    $a = [MajFournisseur.SqlOutils]::AnalyserCaracteres($mauvais, 5)
    Assert "Analyse : UTF-8 relu en 1252 repéré ($mauvais)" ($a.Suspects -ge 3) "$($a.Suspects)"

    # --- tags
    $m = [regex]::Match("v$V-1.0.0.9", (Get-Cfg 'tags.regex'))
    Assert 'Tag : 1.0.0.9 -> 1.0.0.10' ((Get-TagSuivant @{ Tag = "v$V-1.0.0.9"; Match = $m }) -eq "v$V-1.0.0.10")
    Assert 'Tag : format de base' ((Get-NomTag) -eq "v$V-1.0.0.0") (Get-NomTag)
    Assert 'Branche : format' ((Get-NomBranche) -eq "feature/$V") (Get-NomBranche)

    # --- URL Azure DevOps / GitHub
    $az = Get-InfosAzureDevOps 'https://user@dev.azure.com/org/Mon%20Projet/_git/depot'
    Assert 'URL Azure (dev.azure.com + utilisateur)' ($az.Base -eq 'https://dev.azure.com/org' -and $az.Projet -eq 'Mon%20Projet' -and $az.Depot -eq 'depot') "$($az.Base) | $($az.Projet) | $($az.Depot)"
    $az = Get-InfosAzureDevOps 'https://tfs.interne/tfs/Collection/Projet/_git/depot'
    Assert 'URL Azure Server (collection)' ($az.Base -eq 'https://tfs.interne/tfs/Collection' -and $az.Projet -eq 'Projet') "$($az.Base) | $($az.Projet)"
    $az = Get-InfosAzureDevOps 'https://org.visualstudio.com/Projet/_git/depot'
    Assert 'URL visualstudio.com' ($az.Base -eq 'https://org.visualstudio.com' -and $az.Depot -eq 'depot') "$($az.Base) | $($az.Depot)"
    $gh = Get-InfosGitHub 'git@github.com:org/depot.git'
    Assert 'URL GitHub SSH' ($gh.Api -eq 'https://api.github.com' -and $gh.Proprio -eq 'org' -and $gh.Depot -eq 'depot') "$($gh.Api) | $($gh.Depot)"
    $gh = Get-InfosGitHub 'https://github.entreprise.local/org/depot'
    Assert 'URL GitHub Enterprise' ($gh.Api -eq 'https://github.entreprise.local/api/v3') $gh.Api
    Assert 'Nom de dépôt depuis URL' ((Get-NomDepotDepuisUrl 'https://x/org/_git/Fx_Maintenance') -eq 'Fx_Maintenance' -and (Get-NomDepotDepuisUrl 'git@github.com:o/d.git') -eq 'd')

    # Les bibliothèques chargées ci-dessus activent le mode strict dans ce script : on le coupe pour la
    # suite (les scénarios lancent l'outil dans des processus séparés, qui ont leur propre mode strict).
    Set-StrictMode -Off
    Remove-Item Function:\Write-Log -ErrorAction SilentlyContinue
}

# ===================================================================================== scénarios de bout en bout

function New-Env([string]$Nom, [string[]]$Options = @()) {
    $r = Join-Path $Racine $Nom
    $sortie = & pwsh -NoProfile -File $Generateur -Racine $r @Options 2>&1
    if ($LASTEXITCODE -ne 0) { throw "Génération de l'environnement $Nom impossible : $($sortie -join "`n")" }
    return $r
}

function Set-ConfigTest([string]$R, [scriptblock]$Modif) {
    $f = Join-Path $R 'config.test.json'
    $c = Get-Content $f -Raw | ConvertFrom-Json
    & $Modif $c
    $c | ConvertTo-Json -Depth 10 | Set-Content $f
}

function Invoke-Outil {
    param([string]$R, [string[]]$Arguments, [string]$Entree, [string]$Livraison)
    if (-not $Livraison) { $Livraison = Join-Path $R 'livraison' }
    $base = @('-NoProfile', '-File', (Join-Path $Outil 'MajFournisseur.ps1'), '-Config', (Join-Path $R 'config.test.json'))
    if ($Arguments -notcontains '-TagIncremental') { $base += @('-Livraison', $Livraison) }
    if ($Entree) { $sortie = $Entree | & pwsh @base @Arguments 2>&1 }
    else { $sortie = & pwsh @base @Arguments 2>&1 }
    $code = $LASTEXITCODE
    $texte = ($sortie | ForEach-Object { "$_" }) -join "`n"
    $fEtat = Join-Path $R "travail\$V\etat.json"
    $etat = if (Test-Path $fEtat) { Get-Content $fEtat -Raw | ConvertFrom-Json -AsHashtable } else { $null }
    return [pscustomobject]@{ Code = $code; Texte = $texte; Etat = $etat }
}

function Get-StatutEtape($Res, [string]$Etape) {
    if (-not $Res.Etat -or -not $Res.Etat.etapes.ContainsKey($Etape)) { return '(absent)' }
    return $Res.Etat.etapes[$Etape].statut
}

function Get-Origine([string]$R, [string]$Depot) { Join-Path $R "origines\$Depot.git" }
function Get-Branches([string]$R, [string]$Depot) { @(git -C (Get-Origine $R $Depot) branch --list --format='%(refname:short)') }
function Get-Tags([string]$R, [string]$Depot) { @(git -C (Get-Origine $R $Depot) tag) }
function Get-FichierOrigine([string]$R, [string]$Depot, [string]$Ref, [string]$Chemin) { (git -C (Get-Origine $R $Depot) show "${Ref}:$Chemin" 2>$null) -join "`n" }
function Get-NbCommits([string]$R, [string]$Depot, [string]$Ref) { [int](git -C (Get-Origine $R $Depot) rev-list --count $Ref 2>$null) }
function Get-Erreurs($Res) { @($Res.Texte -split "`n" | Where-Object { $_ -match '✖' }) }

$projets = 'AuthenticationServer', 'chapel', 'fxsentry', 'liquidityhub', 'fx_srv', 'open_srv', 'ratehub-server', 'sentry-ws-server', 'webswing-admin-server', 'mqbridge-a', 'mqbridge-b'
$fb = "feature/$V"

# ---------------------------------------------------------------- simulation puis réel puis relance
if (Test-Filtre 'complet') {
    Start-Scenario 'complet : simulation, réel, relance'
    $r = New-Env 'complet'
    $res = Invoke-Outil $r @('-Etapes', 'tout', '-NonInteractif', '-PaquetsDeposes')
    Assert 'Simulation : aucune erreur' ((Get-Erreurs $res).Count -eq 0) ((Get-Erreurs $res) -join ' | ')
    Assert 'Simulation : aucune branche feature poussée' (-not (@($projets + 'fx-database') | Where-Object { (Get-Branches $r $_) -contains $fb }))
    Assert 'Simulation : aucun tag poussé' (-not ($projets | Where-Object { (Get-Tags $r $_) -contains "v$V-1.0.0.0" }))
    Assert 'Simulation : Fx_Maintenance inchangé' ((Get-FichierOrigine $r 'Fx_Maintenance' 'transfert_file' 'buildscripts/azure-pipelines.yml') -match "version: '4.25.41.10.A'")
    Assert 'Simulation : paquets créés quand même' ((Get-ChildItem "$r\travail\$V\artifactory").Count -eq 10)

    $res = Invoke-Outil $r @('-Etapes', 'tout', '-Reel', '-NonInteractif', '-PaquetsDeposes', '-TransfertTermine')
    Assert 'Réel : aucune erreur' ((Get-Erreurs $res).Count -eq 0) ((Get-Erreurs $res) -join ' | ')
    Assert 'Réel : code de sortie 0' ($res.Code -eq 0) "$($res.Code)"
    foreach ($p in $projets) {
        $pipeline = if ($p -in 'fx_srv', 'open_srv') { 'azure-pipelines.yml' } else { 'scripts/azure-pipelines.yml' }
        $paquet = switch -Wildcard ($p) { 'liquidityhub' { 'liquidityhub-server' } 'mqbridge*' { 'mqbridge' } default { $p } }
        Assert "Réel : $p fichierCGI = $paquet-$V.zip" ((Get-FichierOrigine $r $p $fb $pipeline) -match "fichierCGI: '$([regex]::Escape("$paquet-$V.zip"))'")
        if ($p -ne 'chapel') { Assert "Réel : $p tagué" ((Get-Tags $r $p) -contains "v$V-1.0.0.0") }
    }
    Assert 'Réel : chapel NON tagué (templates à merger)' (-not ((Get-Tags $r 'chapel') -contains "v$V-1.0.0.0"))
    Assert 'Réel : script SQL poussé dans cycle_long' ((Get-FichierOrigine $r 'fx-database' $fb "scripts/cycle_long/sql/V001_0042_01_$V-UpgradeScript.sql") -match '-- grant select')
    Assert 'Réel : script SQL en UTF-8 (accents)' ((Get-FichierOrigine $r 'fx-database' $fb "scripts/cycle_long/sql/V001_0042_01_$V-UpgradeScript.sql") -match 'opération spéciale éàçù')
    Assert 'Réel : Fx_Maintenance version mise à jour' ((Get-FichierOrigine $r 'Fx_Maintenance' 'transfert_file' 'buildscripts/azure-pipelines.yml') -match "version: '$([regex]::Escape($V))'")
    foreach ($n in 2..4) { Assert "Réel : manifeste Linux _$n mis à jour" ((Get-FichierOrigine $r 'fx-linux' $fb "manifest/prd_fxtresorerie_$n.yml") -match "v$([regex]::Escape($V))-1.0.0.0") }
    foreach ($n in 1, 5) { Assert "Réel : manifeste Linux _$n (chapel non tagué) NON modifié" ((Get-FichierOrigine $r 'fx-linux' $fb "manifest/prd_fxtresorerie_$n.yml") -match 'v4.25.41.10.A-1.0.0.0') }
    Assert 'Réel : étape Linux « à vérifier » (chapel en attente de tag)' ((Get-StatutEtape $res 'linux') -eq 'a_verifier') (Get-StatutEtape $res 'linux')
    Assert 'Réel : manifeste _11 non touché' ((Get-FichierOrigine $r 'fx-linux' $fb 'manifest/prd_fxtresorerie_11.yml') -match 'ne-pas-toucher')
    Assert 'Réel : rapport personnalisations (4 objets)' ((Get-Content "$r\travail\$V\rapports\sql-personnalisations.txt" -Raw) -match 'ps_calcultaux[\s\S]*ps_dynamique[\s\S]*ps_nomlignesuivante[\s\S]*v_persoclient')
    Assert 'Réel : rapport templates chapel' (Test-Path "$r\travail\$V\rapports\chapel-templates\WEB-INF\config.xml.diff")
    Assert 'Réel : delta depuis la version précédente reconnu (cohérent avec cycle_long)' ($res.Texte -match 'Delta depuis 4\.25\.41\.10\.A = version du dernier script')
    Assert 'Réel : 13 branches enregistrées pour les PR' ($res.Etat.branches.Count -eq 13) "$($res.Etat.branches.Count)"

    $avant = @{}; foreach ($p in $projets + 'fx-database', 'fx-linux') { $avant[$p] = Get-NbCommits $r $p $fb }
    $avantFx = Get-NbCommits $r 'Fx_Maintenance' 'transfert_file'
    $res = Invoke-Outil $r @('-Etapes', 'tout', '-Reel', '-NonInteractif', '-PaquetsDeposes', '-TransfertTermine')
    Assert 'Relance : aucune erreur' ((Get-Erreurs $res).Count -eq 0) ((Get-Erreurs $res) -join ' | ')
    $nouveaux = @($avant.Keys | Where-Object { (Get-NbCommits $r $_ $fb) -ne $avant[$_] })
    Assert 'Relance : aucun nouveau commit (idempotence)' ($nouveaux.Count -eq 0) ($nouveaux -join ', ')
    Assert 'Relance : Fx_Maintenance sans nouveau commit' ((Get-NbCommits $r 'Fx_Maintenance' 'transfert_file') -eq $avantFx)
    Assert 'Relance : tags existants ignorés' ($res.Texte -match 'existe déjà sur origin')

    # Relance d'une étape en simulation après le réel : les branches restent « poussées » (PR possibles)
    $res = Invoke-Outil $r @('-Etapes', '5', '-NonInteractif')
    Assert 'Simulation après réel : branche toujours marquée poussée' ($res.Etat.branches['fxsentry'].poussee)
    $res = Invoke-Outil $r @('-Etapes', '7', '-Reel', '-NonInteractif')
    Assert 'PR après simulation : aucune branche sautée' ($res.Texte -notmatch "poussée qu'en simulation" -and (Get-StatutEtape $res 'pullRequests') -eq 'ok') (Get-StatutEtape $res 'pullRequests')

    # Merge chapel confirmé puis étapes 6 et 8 : chapel tagué et son manifeste mis à jour
    $res = Invoke-Outil $r @('-Etapes', '6,8', '-Reel') -Entree "`no`n"
    Assert 'Merge confirmé : chapel tagué' ((Get-Tags $r 'chapel') -contains "v$V-1.0.0.0")
    Assert 'Merge confirmé : manifeste chapel mis à jour' ((Get-FichierOrigine $r 'fx-linux' $fb 'manifest/prd_fxtresorerie_1.yml') -match "v$([regex]::Escape($V))-1.0.0.0")
}

# ---------------------------------------------------------------- livraisons partielles
if (Test-Filtre 'partiel') {
    $casPartiels = [ordered]@{
        'partiel-bd-seule'    = { param($l) Remove-Item "$l\installables", "$l\bin", "$l\mqbridge" -Recurse }
        'partiel-sans-bd'     = { param($l) Remove-Item "$l\database" -Recurse }
        'partiel-chapel'      = { param($l) Get-ChildItem "$l\installables" | Where-Object Name -notlike 'chapel-*' | Remove-Item; Remove-Item "$l\bin", "$l\mqbridge", "$l\database" -Recurse }
        'partiel-mqbridge-vide' = { param($l) Get-ChildItem "$l\mqbridge" | Remove-Item -Recurse }
        'partiel-vide'        = { param($l) Get-ChildItem $l -Exclude 'install.log' | Remove-Item -Recurse }
    }
    foreach ($nom in $casPartiels.Keys) {
        Start-Scenario $nom
        $r = New-Env $nom
        & $casPartiels[$nom] (Join-Path $r 'livraison')
        $res = Invoke-Outil $r @('-Etapes', 'tout', '-Reel', '-NonInteractif', '-PaquetsDeposes', '-TransfertTermine')
        Assert 'Aucune erreur' ((Get-Erreurs $res).Count -eq 0) ((Get-Erreurs $res) -join ' | ')
        $codeAttendu = if ($nom -eq 'partiel-chapel') { 2 } else { 0 }   # 2 = une étape en attente
        Assert "Code de sortie $codeAttendu" ($res.Code -eq $codeAttendu) "$($res.Code)"
        switch ($nom) {
            'partiel-bd-seule' {
                Assert 'Seule la branche BD existe' ((@($res.Etat.branches.Keys) -join ',') -eq 'database') ($res.Etat.branches.Keys -join ',')
                Assert 'Étapes 3 à 6 ignorées' (((('paquets', 'transfert', 'projets', 'tags', 'linux') | ForEach-Object { Get-StatutEtape $res $_ }) -join ',') -eq 'ignoree,ignoree,ignoree,ignoree,ignoree')
            }
            'partiel-sans-bd' {
                Assert 'Étape SQL ignorée' ((Get-StatutEtape $res 'sql') -eq 'ignoree')
                Assert 'Pas de branche BD' (-not ((Get-Branches $r 'fx-database') -contains $fb))
            }
            'partiel-chapel' {
                Assert 'Seul chapel a une branche (Linux attend le tag chapel)' (((@($res.Etat.branches.Keys) | Sort-Object) -join ',') -eq 'chapel') ($res.Etat.branches.Keys -join ',')
                Assert 'Étape Linux en attente' ((Get-StatutEtape $res 'linux') -eq 'en_attente')
                Assert 'Un seul paquet' ((Get-ChildItem "$r\travail\$V\artifactory").Name -eq "chapel-$V.zip")
            }
            'partiel-mqbridge-vide' {
                Assert 'mqbridge signalé vide' ($res.Texte -match 'présent mais vide')
                Assert 'Pas de branche mqbridge' (-not ($res.Etat.branches.Keys -match 'mqbridge'))
            }
            'partiel-vide' {
                Assert 'Aucune branche' ($res.Etat.branches.Count -eq 0)
            }
        }
    }
}

# ---------------------------------------------------------------- cas d'erreur et de reprise
if (Test-Filtre 'robustesse') {
    Start-Scenario 'robustesse : clone sale, branche absente, version modifiée, espaces'
    $r = New-Env 'robustesse avec espaces'
    Set-ConfigTest $r { param($c) ($c.projets | Where-Object name -eq 'ratehub-server').originBranch = 'inexistante' }
    $res = Invoke-Outil $r @('-Etapes', '5', '-Reel', '-NonInteractif')
    Assert 'Chemin avec espaces : dépôts traités' ((Get-Branches $r 'fxsentry') -contains $fb)
    Assert 'Branche d''origine absente : erreur sur ce dépôt seulement' (($res.Texte -match "ratehub-server : La branche d'origine 'inexistante'") -and (Get-StatutEtape $res 'projets') -eq 'erreur')
    Assert 'Branche d''origine absente : code de sortie 1' ($res.Code -eq 1) "$($res.Code)"

    Add-Content "$r\travail\_depots\fxsentry\sale.txt" 'modif locale'
    $res = Invoke-Outil $r @('-Etapes', '5', '-Reel', '-NonInteractif')
    Assert 'Clone sale : signalé' ($res.Texte -match 'modifications non commitées')
    Assert 'Clone sale : fichier local préservé' (Test-Path "$r\travail\_depots\fxsentry\sale.txt")
    Assert 'Clone sale : autres dépôts traités' ((Get-Branches $r 'fx_srv') -contains $fb)
    Remove-Item "$r\travail\_depots\fxsentry\sale.txt"

    $res = Invoke-Outil $r @('-Etapes', '9', '-NonInteractif')
    Assert 'Étape inconnue refusée' ($res.Code -ne 0 -and $res.Texte -match 'inconnue')
    $res = Invoke-Outil $r @('-Etapes', '1') -Livraison (Join-Path $r 'inexistante')
    Assert 'Livraison introuvable : message clair' ($res.Code -ne 0 -and $res.Texte -match 'introuvable')

    # Nouvelle livraison (autre version) avec les mêmes clones
    $l2 = Join-Path $r 'livraison2'
    Copy-Item (Join-Path $r 'livraison') $l2 -Recurse
    $V2 = '4.25.43.1.C'
    (Get-Content "$l2\install.log" -Raw).Replace($V, $V2) | Set-Content "$l2\install.log"
    Get-ChildItem $l2 -Recurse | Where-Object Name -like "*$V*" | Sort-Object { $_.FullName.Length } -Descending | ForEach-Object { Rename-Item $_.FullName ($_.Name.Replace($V, $V2)) }
    $res = Invoke-Outil $r @('-Etapes', '5', '-Reel', '-NonInteractif') -Livraison $l2
    Assert 'Nouvelle version : version lue' ($res.Texte -match "Version : $([regex]::Escape($V2))")
    Assert 'Nouvelle version : branche créée depuis develop' ((Get-FichierOrigine $r 'fxsentry' "feature/$V2" 'scripts/azure-pipelines.yml') -match "fxsentry-$([regex]::Escape($V2)).zip")
    Assert 'Nouvelle version : ancienne branche conservée' ((Get-Branches $r 'fxsentry') -contains $fb)
}

# ---------------------------------------------------------------- tag incrémental
if (Test-Filtre 'tag-incremental') {
    Start-Scenario 'tag incrémental'
    $r = New-Env 'tag-incremental'
    Invoke-Outil $r @('-Etapes', '1,3,5,6,8', '-Reel', '-NonInteractif', '-PaquetsDeposes', '-TransfertTermine') | Out-Null
    # Tag léger 1.0.0.1 posé à la main sur un commit plus ancien : il doit être pris en compte.
    git -C (Get-Origine $r 'fxsentry') tag "v$V-1.0.0.1" develop
    $base = @('-TagIncremental', 'fxsentry', '-Branche', $fb, '-Version', $V, '-Reel', '-NonInteractif')
    Invoke-Outil $r $base | Out-Null
    $res = Invoke-Outil $r $base
    Assert 'Deux incréments après un 1.0.0.1 existant : 1.0.0.2 puis 1.0.0.3' ((Get-Tags $r 'fxsentry') -contains "v$V-1.0.0.3") ((Get-Tags $r 'fxsentry') -join ',')
    Assert 'Manifeste Linux _3 suit le dernier tag' ((Get-FichierOrigine $r 'fx-linux' $fb 'manifest/prd_fxtresorerie_3.yml') -match "1\.0\.0\.3")
    $res = Invoke-Outil $r @('-TagIncremental', 'chapel', '-Branche', $fb, '-Version', $V, '-Reel', '-NonInteractif')
    Assert 'Sans tag de la version : tag de base posé' ((Get-Tags $r 'chapel') -contains "v$V-1.0.0.0") ((Get-Tags $r 'chapel') -join ',')
    $res = Invoke-Outil $r @('-TagIncremental', 'inconnu', '-Reel', '-NonInteractif')
    Assert 'Projet inconnu : erreur claire' ($res.Code -ne 0 -and $res.Texte -match 'Projet inconnu')
    $res = Invoke-Outil $r @('-TagIncremental', 'open_srv', '-Branche', 'develop', '-Reel', '-NonInteractif')
    Assert 'Sans -Version : incrément du dernier tag existant' ((Get-Tags $r 'open_srv') -contains "v$V-1.0.0.1") ((Get-Tags $r 'open_srv') -join ',')
}

# ---------------------------------------------------------------- pipeline de transfert (faux serveur)
if (Test-Filtre 'pipeline*') {
    $casPipeline = [ordered]@{
        'pipeline-succes'      = @{ Resultat = 'succeeded'; Polls = 3; Etapes = '1,3,4,5,6'; Opts = @() }
        'pipeline-echec'       = @{ Resultat = 'failed'; Polls = 2; Etapes = '1,3,4,5,6'; Opts = @() }
        'pipeline-sansattente' = @{ Resultat = 'succeeded'; Polls = 3; Etapes = '1,3,4,5'; Opts = @('-SansAttente') }
        'pipeline-reprise'     = @{ Resultat = 'succeeded'; Polls = 8; Etapes = '1,3,4'; Opts = @(); Timeout = 0.05 }
    }
    $env:AZDO_PAT = 'jeton-de-test'
    foreach ($nom in $casPipeline.Keys) {
        $cas = $casPipeline[$nom]
        Start-Scenario $nom
        $r = New-Env $nom
        Set-ConfigTest $r {
            param($c)
            $c.transfert.pipelineId = 7; $c.transfert.projectUrl = 'http://localhost:8765/org/proj'; $c.transfert.pollSeconds = 1
            if ($cas.Timeout) { $c.transfert.timeoutMinutes = $cas.Timeout }
        }
        $journal = Join-Path $r 'mock.log'
        $serveur = Start-Process pwsh -ArgumentList '-NoProfile', '-File', (Join-Path $PSScriptRoot 'MockAzureDevOps.ps1'), '-Resultat', $cas.Resultat, '-PollsAvantFin', $cas.Polls, '-Journal', "`"$journal`"" -PassThru -WindowStyle Hidden
        Start-Sleep -Seconds 2
        try {
            $res = Invoke-Outil $r (@('-Etapes', $cas.Etapes, '-Reel', '-NonInteractif', '-PaquetsDeposes') + $cas.Opts)
            $posts = @(Get-Content $journal -ErrorAction SilentlyContinue | Where-Object { $_ -like 'POST*' }).Count
            switch ($nom) {
                'pipeline-succes' {
                    Assert 'Pipeline lancé une fois' ($posts -eq 1) "$posts"
                    Assert 'Transfert ok' ((Get-StatutEtape $res 'transfert') -eq 'ok')
                    Assert 'Tags posés' ((Get-Tags $r 'fxsentry') -contains "v$V-1.0.0.0")
                }
                'pipeline-echec' {
                    Assert 'Transfert en erreur' ((Get-StatutEtape $res 'transfert') -eq 'erreur')
                    Assert 'Tags NON posés' (-not ((Get-Tags $r 'fxsentry') -contains "v$V-1.0.0.0"))
                    Assert 'Code de sortie 1' ($res.Code -eq 1)
                }
                'pipeline-sansattente' {
                    Assert 'Transfert « lance »' ((Get-StatutEtape $res 'transfert') -eq 'lance')
                    $res = Invoke-Outil $r @('-Etapes', '6', '-Reel', '-NonInteractif')
                    Assert 'Étape 6 : attend puis tague' ((Get-StatutEtape $res 'transfert') -eq 'ok' -and (Get-Tags $r 'fxsentry') -contains "v$V-1.0.0.0")
                }
                'pipeline-reprise' {
                    Assert 'Délai dépassé : en attente' ((Get-StatutEtape $res 'transfert') -eq 'en_attente')
                    Set-ConfigTest $r { param($c) $c.transfert.timeoutMinutes = 1 }
                    $res = Invoke-Outil $r @('-Etapes', '4', '-Reel', '-NonInteractif')
                    $posts = @(Get-Content $journal | Where-Object { $_ -like 'POST*' }).Count
                    Assert 'Reprise : même run, pas de nouveau lancement' ($posts -eq 1) "$posts"
                    Assert 'Reprise : transfert ok' ((Get-StatutEtape $res 'transfert') -eq 'ok')
                }
            }
        } finally {
            try { Invoke-RestMethod 'http://localhost:8765/stop' -TimeoutSec 2 | Out-Null } catch { }
            Stop-Process -Id $serveur.Id -ErrorAction SilentlyContinue
        }
    }
    Remove-Item Env:\AZDO_PAT
}

# ---------------------------------------------------------------- menu interactif
if (Test-Filtre 'menu') {
    Start-Scenario 'menu interactif'
    $r = New-Env 'menu'
    # Entrée (valide la version), 1 (inventaire), E (état), X (choix invalide), Q
    $res = Invoke-Outil $r @() -Entree "`n1`nE`nX`nQ`n"
    Assert 'Menu affiché' ($res.Texte -match 'Mise à jour fournisseur' -and $res.Texte -match 'Tout enchaîner')
    Assert 'Inventaire lancé depuis le menu' ((Get-StatutEtape $res 'inventaire') -eq 'ok')
    Assert 'Choix invalide signalé' ($res.Texte -match 'Choix invalide')
    Assert 'Sortie propre' ($res.Code -eq 0) "$($res.Code)"
    # S puis o : passage en réel, puis 2 (SQL), Q
    $res = Invoke-Outil $r @() -Entree "`nS`no`n2`nQ`n"
    Assert 'Menu : passage en réel puis étape 2 poussée' ((Get-Branches $r 'fx-database') -contains $fb)
    # L avec un mauvais dossier : erreur, et la livraison/version en cours sont conservées
    $res = Invoke-Outil $r @() -Entree "`nL`nC:\dossier\inexistant`nE`nQ`n"
    Assert 'Menu L : dossier invalide signalé' ($res.Texte -match 'introuvable')
    Assert 'Menu L : version en cours conservée' ($res.Texte -match "État d'avancement - version $([regex]::Escape($V))")

    # Ni install.log ni noms concordants : le numéro est demandé avant de continuer
    $r = New-Env 'menu-version'
    Remove-Item "$r\livraison\install.log"
    Rename-Item "$r\livraison\installables\fxsentry-$V-SNAPSHOT.war" 'fxsentry-4.99.0.0.Z-SNAPSHOT.war'
    $res = Invoke-Outil $r @() -Entree "$V`nQ`n"
    Assert 'Version ambiguë : signalée avant la saisie' ($res.Texte -match 'pas de install.log pour trancher')
    Assert 'Version ambiguë : numéro saisi utilisé' ($res.Texte -match "Version : $([regex]::Escape($V))")
    $res = Invoke-Outil $r @('-Etapes', '1', '-NonInteractif')
    Assert 'Version ambiguë sans menu : arrêt demandant -Version' ($res.Code -ne 0 -and $res.Texte -match '-Version')
    $res = Invoke-Outil $r @('-Etapes', '1', '-NonInteractif', '-Version', $V)
    Assert 'Version ambiguë avec -Version : poursuite' ($res.Code -eq 0 -and $res.Texte -match "Version : $([regex]::Escape($V))")
}

# ---------------------------------------------------------------- volumes
if ($GrosVolumes -and (Test-Filtre 'volumes')) {
    Start-Scenario 'volumes : SQL 40 Mo, war 200 Mo'
    $r = New-Env 'volumes' @('-GrosVolumes')
    $t = [Diagnostics.Stopwatch]::StartNew()
    $res = Invoke-Outil $r @('-Etapes', 'tout', '-Reel', '-NonInteractif', '-PaquetsDeposes', '-TransfertTermine')
    Assert 'Aucune erreur' ((Get-Erreurs $res).Count -eq 0) ((Get-Erreurs $res) -join ' | ')
    Assert "Durée < 3 min ($([int]$t.Elapsed.TotalSeconds) s)" ($t.Elapsed.TotalMinutes -lt 3)
    Assert '4 templates chapel détectés' ($res.Texte -match '4 template\(s\) modifié')
}

# ===================================================================================== bilan

$echecs = @($script:Resultats | Where-Object { -not $_.Ok })
Write-Host ''
Write-Host ("Bilan : {0} vérification(s), {1} échec(s)" -f $script:Resultats.Count, $echecs.Count) -ForegroundColor $(if ($echecs) { 'Red' } else { 'Green' })
foreach ($e in $echecs) { Write-Host "  ✖ [$($e.Scenario)] $($e.Libelle) $(if ($e.Detail) { "-> $($e.Detail)" })" -ForegroundColor Red }
exit $echecs.Count
````

### `README.md`

````markdown
# MajFournisseur

Automatise la mise à jour fournisseur : script BD, paquets Artifactory, transfert Fx_Maintenance,
dépôts projets, tags, pull requests et manifestes du dépôt Linux.

## Prérequis

- PowerShell 7.2 ou plus (`pwsh`) et git, avec un accès git déjà configuré (Git Credential Manager).
- Optionnel, à mettre en **variables d'environnement** (jamais dans la config) :
  - `AZDO_PAT` : PAT Azure DevOps (droits *Code: Read & Write* et *Build: Read & execute*). Il sert aux PR, ainsi qu'au lancement et au suivi du pipeline Fx_Maintenance.
  - `GITHUB_TOKEN` : sert aux PR sur le dépôt GitHub Linux.
  - `ARTIFACTORY_TOKEN` : sert au dépôt automatique dans Artifactory (`artifactory.enabled: true`).

  Sans jeton, l'outil affiche le lien ou l'action à faire à la main.

## Installation

```powershell
Copy-Item config\config.example.json config\config.json
# Adapter les URL des dépôts, les branches d'origine et la liste des mqbridge
```

Chaque paramètre est expliqué en commentaire dans `config.example.json`. Les commentaires `//` sont acceptés,
et le dossier `.vscode` fait reconnaître ces fichiers par VS Code comme du JSON avec commentaires.
La branche d'origine se règle **dépôt par dépôt** (`originBranch`) ; `defaultOriginBranch` ne sert que si un dépôt ne la précise pas.

## Utilisation

```powershell
# Menu interactif, en SIMULATION (par défaut : rien n'est poussé)
./MajFournisseur.ps1 -Livraison 'D:\Livraisons\DESJ_4.25.42.25.B'

# Tout enchaîner en réel
./MajFournisseur.ps1 -Livraison 'D:\Livraisons\DESJ_4.25.42.25.B' -Etapes tout -Reel

# Quelques étapes seulement
./MajFournisseur.ps1 -Livraison 'D:\Livraisons\DESJ_4.25.42.25.B' -Etapes 2,3

# Nouveau tag incrémental (v4.25.42.25.B-1.0.0.0 -> v4.25.42.25.B-1.0.0.1) et mise à jour du manifeste Linux associé
./MajFournisseur.ps1 -TagIncremental chapel -Branche feature/4.25.42.25.B -Version 4.25.42.25.B -Reel
```

La nouvelle version est lue dans `install.log`, sur la ligne `Release package version 4.25.42.25.B`. À défaut, elle
est tirée des noms des fichiers livrés (`*-<version>-SNAPSHOT.war`…). **Si elle reste introuvable ou ambiguë, l'outil
la demande avant de continuer.** Sans menu, il s'arrête et demande de la fournir avec `-Version`. `-Version` permet
aussi de l'imposer.

`database/DeltaDbFrom.<n>` porte le numéro de la version **précédente** : il ne sert pas à détecter la nouvelle
version. L'étape 2 vérifie qu'il correspond au dernier script de `cycle_long`, et signale sinon une version
intermédiaire peut-être sautée. S'il y a plusieurs dossiers `DeltaDbFrom.*`, l'outil demande lequel utiliser.

**Le mode simulation** prépare tout en local : clones, branches, commits, paquets et rapports. Il ne fait
ni push, ni tag, ni PR, ni pipeline, ni upload. Il permet de relire le résultat avant de passer en réel
(touche `S` du menu ou option `-Reel`).

## Étapes

| # | Étape | Ce que fait l'outil |
|---|-------|---------------------|
| 1 | Inventaire | Détecte la version, les paquets présents et les dépôts concernés. Seuls les éléments présents dans la livraison sont traités. |
| 2 | Script SQL | Convertit le script en UTF-8. Met en commentaire les `print 'GRANTING…'`, les `GRANT` et les sections `go / if exists(select 1 from sysusers…) … go`. Le fichier est nommé d'après le dernier script de `cycle_long` (incrément + 1). L'outil signale les objets aussi présents dans `cycle_court` (personnalisations), puis crée la branche `feature/<version>`. |
| 3 | Paquets | Crée `fx_srv`, `open_srv` et `mqbridge` en zip, renomme `AuthenticationServer` et les `.war` en `-<version>.zip` dans `travail/<version>/artifactory`. |
| 4 | Transfert | Met à jour `version:` dans Fx_Maintenance (branche `transfert_file`) et pousse. L'outil lance ensuite le pipeline et **attend sa fin**, si `transfert.pipelineId` et `AZDO_PAT` sont fournis. Voir [Pipeline de transfert](#pipeline-de-transfert). |
| 5 | Projets | Met à jour `fichierCGI` dans chaque dépôt concerné, sur la branche `feature/<version>`. Pour chapel, compare `template/` au paquet. |
| 6 | Tags | Pose `v<version>-1.0.0.0` sur chaque branche feature et le pousse. Un projet dont les templates restent à merger n'est **pas** tagué tant que le merge n'est pas confirmé. |
| 8 | Linux | Met à jour `fx_app_version` dans les manifestes correspondants, sur la branche `feature/<version>`. |
| 7 | Pull requests | Crée une PR pour chaque branche poussée (BD, projets, Linux) vers sa branche d'origine. |

Avec `A` (tout enchaîner), l'ordre est 1 à 6, puis 8, puis 7. La PR Linux est ainsi créée avec les autres.

## Pipeline de transfert

Les tags (étape 6) déclenchent les pipelines projets, qui vont chercher les paquets transférés par
Fx_Maintenance. **L'étape 6 refuse donc de poser les tags tant que le transfert n'est pas terminé avec succès.**

- **Lancement automatique** (`transfert.pipelineId` + `AZDO_PAT`) : l'outil lance le run, puis interroge son
  état toutes les `pollSeconds` secondes (20 par défaut), avec une limite de `timeoutMinutes` minutes (60 par défaut).
  - Succès : l'étape 4 passe à `ok` et la suite continue.
  - Échec ou annulation : l'étape 4 passe en `erreur` et donne le lien du run. Relancer l'étape 4 lance un nouveau run.
  - Limite atteinte, ou Ctrl+C pendant l'attente : relancer l'étape 4 **reprend le suivi du même run**,
    sans le relancer et sans repousser.
- **L'attente est facultative**. Valeur par défaut : `transfert.waitForCompletion` (`true`). Dans le menu, l'outil
  pose la question à chaque lancement. `-SansAttente` force le lancement sans attente.
  Sans attente, le pipeline continue en arrière-plan et l'étape 4 passe à `lance`. Ensuite, **l'étape 6 consulte
  l'état du run** avant de poser les tags :
  - terminé avec succès : les tags partent ;
  - en échec : les tags ne partent pas ;
  - toujours en cours : l'outil propose d'attendre maintenant.
- **Lancement manuel** (sans id de pipeline ni jeton) : l'outil donne le lien du pipeline, puis demande
  « terminé avec succès ? ». Tant que la réponse est non, les tags restent en attente. En mode non interactif,
  l'option `-TransfertTermine` sert à confirmer.
- `transfert.projectUrl` (ex. `https://dev.azure.com/ORG/PROJET`) : à renseigner seulement si le pipeline est
  dans un autre projet que le dépôt Fx_Maintenance.

L'id du pipeline se lit dans son URL : `…/_build?definitionId=NN`.

## Ce qui reste manuel (l'outil le signale en ⚠)

- **Merge des personnalisations SQL** : voir `rapports/sql-personnalisations.txt`. L'outil repère surtout les procédures stockées de `cycle_court`, mais aussi les vues, fonctions et tables, que le script fournisseur crée, modifie, supprime ou renomme. Il gère aussi le nom écrit sur la ligne suivante, le SQL dynamique `exec('…')` / `sp_executesql`, et ignore le code mis en commentaire.
- **Merge des templates chapel** dans `livrables/Common` : le rapport `rapports/chapel-templates/` contient, pour chaque fichier, la version template, la version fournisseur et le diff.
- **Dépôt dans Artifactory** si `artifactory.enabled` vaut `false`.

## Fichiers produits (`travail/<version>/`)

- `logs/maj-*.log` : journal complet. `logs/avertissements.log` : avertissements et erreurs seulement.
- `etat.json` : avancement. Les étapes peuvent être relancées : une branche déjà poussée est reprise, et un tag existant est ignoré.
- `rapports/` : script SQL final, lignes mises en commentaire, personnalisations, diffs des templates.
- `artifactory/` : paquets à déposer.

Les clones sont conservés dans `travail/_depots/` et réutilisés d'une version à l'autre.

## Codes de sortie (mode `-Etapes`)

`0` : tout est fait, ou il reste des points à vérifier (`a_verifier`). `1` : au moins une étape est en erreur.
`2` : au moins une étape est en attente (transfert pas terminé, tag pas encore posé…).

## Suite de tests automatisée

```powershell
./tests/Test-Complet.ps1                 # unitaires + scénarios de bout en bout (~8 min)
./tests/Test-Complet.ps1 -GrosVolumes    # + SQL 40 Mo / war 200 Mo
./tests/Test-Complet.ps1 -Filtre 'pipeline*'
```

La suite vérifie automatiquement plus de 200 points :
- encodages, règles SQL, YAML, nommage, tags, URL ;
- simulation, réel et relance sans doublon ;
- livraisons partielles, clone sale, branche absente, changement de version, chemins avec espaces ou crochets ;
- pipeline Azure DevOps simulé (succès, échec, sans attente, reprise) ;
- menu interactif, tag incrémental, gros volumes.

Elle s'exécute sur des dépôts git locaux factices et ne touche aucun vrai dépôt. Le code de sortie vaut le nombre d'échecs.
**À relancer après toute modification de l'outil.**

## Test sans risque

```powershell
./tests/New-EnvironnementTest.ps1 -Racine C:\Temp\majtest
./MajFournisseur.ps1 -Config C:\Temp\majtest\config.test.json -Livraison C:\Temp\majtest\livraison -Reel
```

Ces commandes créent des dépôts git locaux factices et une livraison d'exemple : tout peut être testé en réel sans rien toucher.
Avec `-GrosVolumes`, la livraison est aux tailles réelles : `UpgradeScript.sql` de 40 Mo et war chapel de 200 Mo décompressé.

## Volumes

Mesures sur ce poste avec `-GrosVolumes` :

| Traitement | Volume | Durée |
|---|---|---|
| Étape 2 complète (UTF-8, mise en commentaire, personnalisations, commit) | 40 Mo, ~390 000 lignes commentées | ~10 s |
| Comparaison des templates chapel | war de 200 Mo décompressé, 300 templates | ~2 s |
| Étapes 1, 2, 3 et 5 enchaînées (11 dépôts) | | ~25 s |

- Le traitement ligne à ligne du SQL est écrit en C# (`lib/SqlOutils.cs`, compilé au lancement via `Add-Type`), car la même boucle en PowerShell dépassait 10 minutes. Le pic mémoire est d'environ 1,2 Go pour 40 Mo.
- Le war chapel n'est jamais décompressé sur disque. Seules les entrées qui correspondent à un fichier du dossier `template` sont lues, directement dans l'archive.
- La version est lue en flux dans `install.log`, avec arrêt à la première occurrence. Un fichier de 50 Mo n'est donc pas chargé en mémoire.

## Points de configuration à valider

- `database.fileNameRegex` / `fileNameFormat` : nomenclature `V001_0042_01_<version>-UpgradeScript.sql` ; seul le 2e nombre est incrémenté, avec le même nombre de zéros.
- `database.commentSectionGoLines` : `false` (valeur par défaut, validée) laisse actifs les `go` qui encadrent la section sysusers ; seul son contenu est mis en commentaire.
- `projets[].templateCheck.zipSubPath` : vide, car les templates sont à la racine du war (validé).
- `tags.incrementGroup` : segment incrémenté par le tag incrémental (`n4` par défaut).
````

## 5. Vérification de la reconstruction

Nombre de lignes attendu par fichier (`wc -l`) :

```text
     2  .gitignore
     6  .vscode/settings.json
   244  config/config.example.json
   274  lib/Commun.ps1
   111  lib/Git.ps1
   164  lib/Livraison.ps1
   216  lib/SqlOutils.cs
   208  lib/Sql.ps1
   173  lib/Packages.ps1
   192  lib/Pipeline.ps1
   269  lib/Projets.ps1
   131  lib/PullRequests.ps1
    90  lib/Linux.ps1
   190  MajFournisseur.ps1
    30  tests/MockAzureDevOps.ps1
   201  tests/New-EnvironnementTest.ps1
   600  tests/Test-Complet.ps1
   164  README.md
```

Après reconstruction : `./tests/Test-Complet.ps1` doit se terminer avec le code de sortie `0` (aucun échec).
