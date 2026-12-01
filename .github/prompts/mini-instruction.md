# Prompt de reconstruction — MajFournisseur

> À donner à GitHub Copilot (mode Agent) avec le fichier `compile.md` joint au contexte (`#file:compile.md`).

---

Tu vas reconstruire **à l'identique** le projet PowerShell `MajFournisseur` décrit dans `#file:compile.md`.
Ce fichier contient l'arborescence et le contenu **complet et exact** de chacun des 18 fichiers du projet.

## Règles impératives

1. **Recopie, ne réécris pas.** Le contenu de chaque fichier se trouve sous un titre `### \`chemin\``, entre
   une ligne d'ouverture ```` ````langage ```` et une ligne de fermeture ```` ```` ```` (quatre accents graves).
   Recopie tout ce qui se trouve entre ces deux lignes, caractère pour caractère. Les blocs ``` (trois accents) à
   l'intérieur, par exemple dans le README, font partie du fichier.
2. **N'omets rien** : pas de `...`, pas de « reste du code inchangé », pas de résumé, pas de « à compléter ».
   Les gros fichiers (ex. `tests/Test-Complet.ps1`, 600 lignes) doivent être écrits en entier. Si ta sortie est
   limitée, écris le fichier en plusieurs passes (création puis ajouts successifs) jusqu'à la dernière ligne.
3. **Ne corrige, ne renomme, ne traduis, ne reformate et n'« améliore » rien** : noms de fonctions en français,
   commentaires, accents, alignements, regex et chaînes restent tels quels.
4. **Encodage** : UTF-8 **sans BOM**, fins de ligne **LF**, une fin de ligne en fin de fichier.
5. Crée les fichiers dans un dossier racine `MajFournisseur/`, aux chemins exacts indiqués, dans l'ordre de la
   section 4 de `compile.md` (configuration → `lib/` → `MajFournisseur.ps1` → `tests/` → `README.md`).
   N'ajoute aucun fichier (pas de `config/config.json`, pas de `travail/`).

## Vérification finale (obligatoire)

1. Compare le nombre de lignes de chaque fichier avec le tableau de la section 5 de `compile.md` :
   ```powershell
   Get-ChildItem MajFournisseur -Recurse -File -Force | ForEach-Object { '{0,6}  {1}' -f (Get-Content -LiteralPath $_.FullName).Count, $_.FullName }
   ```
   Tout écart signifie un fichier tronqué ou modifié : reprends-le depuis `compile.md`.
2. Lance la suite de tests (≈ 8 min, dépôts git factices, aucun vrai dépôt touché) :
   ```powershell
   pwsh ./MajFournisseur/tests/Test-Complet.ps1
   ```
   Le code de sortie doit valoir `0`. Sinon, ne modifie pas la logique : cherche l'écart de recopie avec `compile.md`.
3. Termine par un bilan : liste des fichiers créés, nombre de lignes, résultat des tests.

---

## Plan B — extraction automatique (recommandé si Copilot tronque les gros fichiers)

Ce script PowerShell 7 recrée tous les fichiers directement depuis `compile.md`, à l'octet près.
Le placer à côté de `compile.md`, puis lancer `pwsh ./Extraire-Compile.ps1` :

```powershell
param([string]$Compile = (Join-Path $PSScriptRoot 'compile.md'),
      [string]$Destination = (Join-Path $PSScriptRoot 'MajFournisseur'))
$ErrorActionPreference = 'Stop'
$utf8 = [System.Text.UTF8Encoding]::new($false)
$fichier = $null; $lignes = $null; $nb = 0
foreach ($l in [System.IO.File]::ReadAllLines($Compile, $utf8)) {
    if ($null -eq $lignes) {
        if ($l -match '^### `(.+)`$') { $fichier = $Matches[1] }
        elseif ($fichier -and $l -match '^````[a-z]+$') { $lignes = [System.Collections.Generic.List[string]]::new() }
    } elseif ($l -eq '````') {
        $cible = Join-Path $Destination $fichier
        New-Item -ItemType Directory -Force -Path (Split-Path $cible) | Out-Null
        [System.IO.File]::WriteAllText($cible, (($lignes -join "`n") + "`n"), $utf8)
        Write-Host "OK  $fichier ($($lignes.Count) lignes)"
        $fichier = $null; $lignes = $null; $nb++
    } else { $lignes.Add($l) }
}
Write-Host "$nb fichiers recréés dans $Destination"
```
