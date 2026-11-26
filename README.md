# Workstation MFA — public connection profile catalog

Non-secret connection profiles for the Workstation MFA Console / CLI. Publish this folder to a **public** GitHub repository, then point the app’s catalog URL at the raw `catalog.json`.

## Publish

1. Create a public GitHub repo (for example `workstation-mfa-profiles`).
2. Push the contents of this folder to the repo root (or keep the folder name and adjust the raw URL).
3. Copy the raw URL into the app default / Console **Catalog URL** field, for example:

   `https://cdn.jsdelivr.net/gh/lfbravini/workstation-mfa-profiles@main/v1/catalog.json`

   (`raw.githubusercontent.com` can cache or 404 sibling `.sha256` files; jsDelivr is the recommended default.)

4. After every catalog edit, bump `version` / `updatedAt` and regenerate the SHA-256 file from **LF** bytes (GitHub raw serves LF; a Windows CRLF hash will mismatch):

   ```powershell
   $text = (Get-Content -Raw .\catalog.json) -replace "`r`n","`n" -replace "`r","`n"
   [IO.File]::WriteAllText((Resolve-Path .\catalog.json), $text, [Text.UTF8Encoding]::new($false))
   $bytes = [IO.File]::ReadAllBytes((Resolve-Path .\catalog.json))
   $hash = ([BitConverter]::ToString([Security.Cryptography.SHA256]::Create().ComputeHash($bytes))).Replace("-","").ToLowerInvariant()
   Set-Content -NoNewline .\catalog.json.sha256 $hash
   ```

## Org keys

| Key | Behavior |
|-----|----------|
| `grupoalfarero`, `candaladvisors`, `gruporichie`, `corptronics` | Load that profile only |
| `global` | Load all profiles into the Console dropdown |

CLI unattended onboard requires a concrete `--profile-id` (not `global`).

## Rules

- **Non-secret only** — no passwords, API keys, or tokens.
- **No internal/RFC1918 brokers** in this public catalog. Put real Horizon Connection Server hosts in private overlays or local Browse JSON files.
- Optional `catalog.json.sha256` (hex digest of `catalog.json` bytes). If present, the app verifies it; mismatch fails the fetch. If missing, load is allowed without claiming verified.

## Schema

```json
{
  "version": "1",
  "updatedAt": "YYYY-MM-DD",
  "profiles": [
    {
      "id": "org-key",
      "displayName": "Display Name",
      "privacyIdeaBaseUrl": "https://…",
      "realm": "…",
      "validateTls": true,
      "horizonBroker": "optional.public.fqdn",
      "totp": { "digits": 6, "hash": "sha1", "period": 30 }
    }
  ]
}
```

## Adding an org

1. Append a profile object with a unique `id`.
2. Bump `version` and `updatedAt`.
3. Regenerate `catalog.json.sha256`.
4. Commit and push.
