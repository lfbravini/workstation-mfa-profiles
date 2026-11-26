# Workstation MFA — public connection profile catalog

Non-secret connection profiles for the Workstation MFA Console / CLI.

## Live URL (app default)

`https://cdn.jsdelivr.net/gh/lfbravini/workstation-mfa-profiles@main/v1/catalog.json`

Also mirrored at repo root `catalog.json` and under `v1/`.

## Org keys vs profile ids

| Concept | Field | Example |
|---------|-------|---------|
| Organization key (Console Fetch) | `org` | `grupoalfarero` → all Alfarero branches |
| Branch / site label | `displayName` | `Arcillas La Victoria` |
| Unique profile id (CLI `--profile-id`) | `id` | `grupoalfarero-alv` |
| Show everything | org key `global` | entire catalog |

Org keys in this catalog: `grupoalfarero`, `importplastic`, `gruporichie`, `candaladvisors`.

CLI unattended onboard requires a concrete `--profile-id` (unique `id`). An org key is only accepted if it matches **exactly one** profile.

## Publish / update

1. Edit `catalog.json` (keep LF line endings).
2. Bump `version` / `updatedAt`.
3. Regenerate SHA-256 from LF bytes:

   ```powershell
   $text = (Get-Content -Raw .\catalog.json) -replace "`r`n","`n" -replace "`r","`n"
   [IO.File]::WriteAllText((Resolve-Path .\catalog.json), $text, [Text.UTF8Encoding]::new($false))
   $bytes = [IO.File]::ReadAllBytes((Resolve-Path .\catalog.json))
   $hash = ([BitConverter]::ToString([Security.Cryptography.SHA256]::Create().ComputeHash($bytes))).Replace("-","").ToLowerInvariant()
   [IO.File]::WriteAllText((Join-Path (Resolve-Path .) "catalog.json.sha256"), $hash, [Text.UTF8Encoding]::new($false))
   ```

4. Copy to `v1/` as well, commit, push.
5. Purge jsDelivr: `https://purge.jsdelivr.net/gh/lfbravini/workstation-mfa-profiles@main/v1/catalog.json` (and `.sha256`).

## Rules

- **Non-secret only** — no passwords, API keys, or tokens.
- Prefer public DNS Horizon brokers (no RFC1918) in this public catalog.
- Unique `id`; unique `(org, displayName)` pair.
- Optional sibling `catalog.json.sha256`; if present, the app verifies it.

## Schema

```json
{
  "version": "3",
  "updatedAt": "YYYY-MM-DD",
  "profiles": [
    {
      "id": "grupoalfarero-alv",
      "org": "grupoalfarero",
      "displayName": "Arcillas La Victoria",
      "privacyIdeaBaseUrl": "https://mfa.example.com",
      "realm": "grupoalfarero.net",
      "validateTls": true,
      "horizonBroker": "alv.grupoalfarero.net",
      "totp": { "digits": 6, "hash": "sha1", "period": 30 }
    }
  ]
}
```

## Adding a branch

1. Append a profile with a new unique `id`, shared `org`, and distinct `displayName`.
2. Bump `version` / `updatedAt`, regenerate hashes, push, purge CDN.
