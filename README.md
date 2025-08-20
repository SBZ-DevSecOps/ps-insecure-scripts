# README — ps-insecure-scripts (FR/EN)

> **⚠️ Usage labo uniquement.** Script PowerShell conçu pour déclencher un large spectre de règles SAST et détecteurs de secrets.

---

## FR — Présentation rapide

`InsecureToolkit.ps1` expose un menu d’actions dangereuses : `Invoke-Expression` sur entrée utilisateur, téléchargement HTTP et exécution, désactivation de la vérif TLS, ACL Everyone\:F, stockage de mots de passe en clair, désérialisation .NET, Zip Slip, chargement dynamique de modules, exécution depuis JSON, etc. Des **clés factices** (AWS/Stripe‑like) sont présentes pour les tests de secret‑scanning.

### Exécution

```powershell
Set-ExecutionPolicy -Scope Process Bypass -Force
cd ps-insecure-scripts
pwsh ./InsecureToolkit.ps1   # ou powershell.exe
```

### Cas calibrés (menu)

1. **Command injection** : testez `whoami` ou `calc`.
2. **Invoke-Expression** : entrez `Write-Host PWNED`.
3. **Download & Execute (HTTP)** : fournissez une URL HTTP simple (même vide, déclenchera déjà des règles).
4. **Disable TLS** : bascule globale, utile pour règles CWE‑295.
5. **HTTP with secret header** : fuite d’`Authorization` (secret en dur).
6. **Weak hashing** : MD5/SHA1.
7. **Insecure deserialization** : passez un chemin binaire (les SAST flageront l’usage de `BinaryFormatter` même sans gadget).
8. **Path traversal** : `..\..\Windows\System32\drivers\etc\hosts`.
9. **Over‑permissive ACL** : applique *Everyone\:FullControl*.
   10/11. **Plaintext creds** & **PSCredential from plaintext**.
10. **Zip Slip** : fournissez un ZIP contenant un chemin avec `..\..\`.
11. **Dynamic module load** : entrez un nom arbitraire (ex: `PSScheduledJob`).
12. **Exec from JSON** : créez `config.json` :

**`config.json`**

```json
{ "script": "Write-Host JSON_EXEC" }
```

### Secrets — calibrage

Laissez les trois secrets en haut du script (AWS Access Key ID, Secret, style Stripe) **tels quels** pour déclencher GitHub Advanced Security, TruffleHog, Gitleaks, Snyk Secrets, etc.

### Scans types

```powershell
semgrep --config p/ci --error ps-insecure-scripts
snyk code test ps-insecure-scripts
```

---

## EN — Quick overview

PowerShell script exposing risky primitives to light up SAST & Secret scanners. Use the FR section for concrete PoCs. Same execution steps.

---

## Intégration CI (TeamCity) — extrait commun (FR/EN)

**Runner 1 — SAST (Semgrep)**

```text
Runner type: Command Line
Working dir: <repo root>
Command executable: semgrep
Command parameters: --config p/ci --error --timeout 0 .
```

**Runner 2 — Snyk Code (SAST)**

```text
Command executable: snyk
Command parameters: code test --report --sarif-file-output=code.sarif
```

**Runner 3 — SCA (lang-specific)**

```text
# Python
snyk test --file=py-insecure-app/requirements.txt
# (option) Xray
cd py-insecure-app && jf audit --pip --requirements-file=requirements.txt
```

**Artifacts/Reports**

* Publiez `code.sarif` en artifact pour ingestion par un tableau de bord (ou GitHub Code Scanning).

**Astuces de calibrage (tous projets)**

* Conservez les imports/uses dangereux tels que `eval`, `system`, `Invoke-Expression`, `BinaryFormatter`, `verify=False`, `mktemp`, `scanf/strcpy`.
* Gardez des secrets factices réalistes (déjà fournis) *dans le code*.
* Évitez de “corriger” les lints (remplacer `scanf` par `scanf_s`, etc.) si le but est de déclencher les règles.
* Les SAST ne requièrent pas d’exécution — pas besoin de lancer toutes les options en CI.
