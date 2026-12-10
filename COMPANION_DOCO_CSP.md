# ServiceCraft: Craft Sharing Protocol (CSP v0.19) Companion Procedure

> **Purpose:** Concise, command-first procedure for running a two-machine Craft Sharing Protocol (CSP) collaboration loop across **Windows (Antigravity + local open-weights QLoRA)** and **macOS (Claude Agent)**, feeding human-approved Crafts back into **SN-Memer v2** (local Ollama + Vertex AI + ServiceNow).

- **Public CSP Store URI:** `csp+https://github.com/leojacinto/open-weights-memer-crafts`
- **Public CSP Store Web URL:** https://github.com/leojacinto/open-weights-memer-crafts
- **Main Fluent App & Walkthrough Repo:** https://github.com/leojacinto/open-weights-memer
- **Official CSP Repository:** https://github.com/craftsharingprotocol/craftsharingprotocol

---

## Architecture Loop

```mermaid
flowchart LR
    WIN["Windows PC\n(Antigravity + RTX 3080)"] -->|"1. Publish 3 Starter Crafts"| GH["GitHub CSP Store\nopen-weights-memer-crafts"]
    GH -->|"2. Fresh Pull + Verify"| MAC["macOS\n(Claude Agent)"]
    MAC -->|"3. Human-Approved Craft #4"| GH
    GH -->|"4. Pull Crafts -> train_v2.jsonl"| WIN
    WIN -->|"5. Re-tune SN-Memer v2"| V2["Ollama ($0) +\nVertex AI (~$1.30) +\nServiceNow"]
```

---

## Step 1: Author & Publish Starter Crafts (Windows PC, Completed)

### 1.1 Install Prerequisites & Authenticate GitHub
```powershell
# Install portable GitHub CLI (gh 2.106.1) and authenticate via device login
gh auth login --hostname github.com --git-protocol https --web --scopes "repo,read:org,admin:repo_hook"
gh auth status --hostname github.com

# Clone official CSP v0.19 repo and install CLI + GitHub backend via uv
git -c http.sslBackend=schannel clone --depth 1 https://github.com/craftsharingprotocol/craftsharingprotocol.git
uv tool install --force --editable craftsharingprotocol/implementations/clients/cli
uv tool install --force --editable craftsharingprotocol/implementations/backends/github
csp --version  # 0.19.0
```

### 1.2 Create Public GitHub CSP Store & Publish 3 Audited Crafts
Executed via official `csp-backend-github serve --stdio --host github.com` and `csp-sdk 0.19.0` (`scripts/csp_bootstrap_store.py`):

- **Store URI:** `csp+https://github.com/leojacinto/open-weights-memer-crafts`
- **Store Metadata Digest:** `sha256:94bd74e8ff1a1a5d861d6fc273f9f3a10be482da6a36e843f856c7709e5dc6ee`
- **Secret Audit:** 0 credentials, 0 instance hostnames, 0 billing/project IDs.

| # | Craft Name | Craft ID | Revision Digest (Prefix) |
| :---: | :--- | :--- | :--- |
| 1 | `qlora-3-slice-coding-agent-dataset` | `craft_5y2g6z1mwm8wg81fv2sv1qbsvh` | `sha256:e375dc648200411d...` |
| 2 | `vertex-ai-tuned-gemini3-us-rep-minimal-thinking` | `craft_0k4hpfm9z898fah027awknc486` | `sha256:6f3968d7c2ffdbb1...` |
| 3 | `servicenow-zero-secret-multimodal-attachment-tool` | `craft_7xqpn1ppkv8kaspwjebvnfrrmp` | `sha256:6d238d45c2f13138...` |

### 1.3 Baseline Test on SN-Memer v1 (Unseen Prompt)
```powershell
ollama run sn-memer "In a ServiceNow Transform Map, should I check 'Coalesce empty fields' on a CMDB Serial Number field map? Honest take?"
```
- **Observed v1 Result (`1.07s`):** Confidently **wrong** (`"**Yes!** ... Checking 'Coalesce empty fields' on a CMDB Serial Number field map: One click, zero data loss."`).

---

## Step 2: Collaborator Pull & Contribute New Craft (macOS + Claude Agent)

### 2.1 Install Unmodified CSP Plugin & CLI on macOS
```bash
# Prerequisites: uv installed + gh auth login --hostname github.com
claude plugin marketplace add craftsharingprotocol/craftsharingprotocol --sparse .claude-plugin
claude plugin install csp@craft-sharing-protocol

# Or standalone CLI:
git clone --depth 1 https://github.com/craftsharingprotocol/craftsharingprotocol.git /tmp/csp
bash /tmp/csp/implementations/plugins/csp/scripts/install_csp_cli.sh

csp init workspace
csp init workspace --check
```

### 2.2 Connect Public Store & Pull Windows Crafts
```bash
csp servers add github
csp store sources add csp+https://github.com/leojacinto/open-weights-memer-crafts --alias memer
csp craft search "ServiceNow"
csp craft show <craft_uri_from_search>
```
- **[MAC PLACEHOLDER - Pull Verification]:** `Paste exact csp craft search / csp craft show output and verified revision digest here.`

### 2.3 Capture, Audit & Publish Craft #4 (`servicenow-transform-map-coalesce-empty-fields-trap`)
```bash
# In Claude Code (with human review/approval before publish):
/csp:connect Add csp+https://github.com/leojacinto/open-weights-memer-crafts as a publishing destination with alias memer.
/csp:capture servicenow-transform-map-coalesce-empty-fields-trap
/csp:share
```
- **[MAC CONFIRMED - Craft #4 Published Live from macOS (`csp 0.19.0` CLI)]:**
  - Craft Name: `servicenow-transform-map-coalesce-empty-fields-trap`
  - Craft URI: `csp+https://github.com/leojacinto/open-weights-memer-crafts#craft_0mwdse38fa90m9ysvcn83nfwhr`
  - Revision Digest: `sha256:9d74d052722fd302244ab04e34f954da169493de5d7c98ceb0f57a97497633c5`
  - Published Commit: `7e0cbf89` (`2026-12-10T06:48:43Z`, `csp.client.name=cli`, `0.19.0`)
  - Audit Status: Passed (0 secrets, 0 em-dashes)
- **[MAC PLACEHOLDER - Media Files]:**
  - `mac_01_csp_search_pull.png`
  - `mac_02_csp_publish_new_craft.png`
  - `mac_03_github_store_updated.png`
  - `mac_csp_collaborator_2048.mp4` (`2048x2048`, 30 fps H.264, zero overlay text)

---

## Step 3: Close the Flywheel into SN-Memer v2 (Windows PC + Vertex AI, Completed)

### 3.1 Pull All 4 Verified Crafts & Compile v2 Training Data
```powershell
python scripts\crafts_to_jsonl.py
# Pulled 4 verified Crafts (including Mac Craft #4 craft_0mwdse38fa90m9ysvcn83nfwhr)
# Compiled data/train_v2.jsonl (164 base + 9 CSP Craft rows = 173 rows)
# Compiled data/vertex_train_v2.jsonl (173 rows)
```

### 3.2 Re-Tune Local Open-Weights `sn-memer:v2` on RTX 3080 ($0)
```powershell
python scripts\train_delta_v2_local.py
# Replay-balanced delta QLoRA from v1 adapter: 45 replay + 36 CSP Craft rows (81 rows, 4 epochs)
# Exported outputs/sn-memer-v2-q8_0.gguf (3.3 GB) -> ollama create sn-memer:v2 (repeat_penalty 1.12)
```
- **Observed Local v1 vs. v2 Flip (`Coalesce empty fields` prompt):**
  - **v1 (`sn-memer:latest`):** Wrong (`"**Yes!** ... One click, zero data loss."`).
  - **v2 (`sn-memer:v2`, 3.60s):** Spot-on (`"**No. Do NOT check 'Coalesce empty fields'.** ... Leave Coalesce empty fields unchecked, skip empty keys cleanly with gs.nil()... Checking 'Coalesce empty fields' in a Transform Map is like telling the database that two strangers with blank name tags must be the same person."`).

### 3.3 Graduate v2 to Google Cloud Vertex AI (~$1.38 USD) & Update Live ServiceNow Gateway
```powershell
python scripts\launch_vertex_sft_v2.py
# Tuning Job : projects/<PROJECT_NUMBER>/locations/us-central1/tuningJobs/<JOB_ID>
# State      : JOB_STATE_SUCCEEDED (1360.0s / 22.6 min, 0% local GPU)
# Endpoint   : projects/<PROJECT_NUMBER>/locations/us/endpoints/<V2_ENDPOINT_ID>

gcloud run services update sn-memer-byok-gateway --region=us-central1 \
  --update-env-vars="VERTEX_ENDPOINT_ID=<V2_ENDPOINT_ID>"
# Deployed revision sn-memer-byok-gateway-00004-6s5 serving 100% live ServiceNow traffic
```
- **Observed Vertex AI v2 Live Result (`4.39s`, `thinkingLevel: MINIMAL`):** `"No. Never. If you check Coalesce empty fields on serial_number, any incoming record with a blank serial number will match against the first CI in your CMDB that also has a blank serial number... One blank serial number to rule them all."`
- **Final Stitched 3-Act Video (`2048x2048`, 30 fps H.264, `1m 19s`, animated ServiceCraft intro + official ServiceNow Sans Act I to III overlays):**
  - `servicecraft_csp_full_2048.mp4` (combines `servicecraft-dark-2048.mp4`, `win_csp_part1_2048.mp4`, `mac_csp_collaborator_2048.mp4`, and `win_csp_part2_v2_2048.mp4`)

---

## Brief FAQ

- **Why is the CSP store a separate GitHub repo instead of a folder in `open-weights-memer`?**
  Per CSP ADR 0001/0002/0003, `csp-backend-github` maps a store 1-to-1 to a repo root (`.csp_store/csp_store.json`), disables PRs/Issues/Wikis/Discussions, refuses occupied repos (`AlreadyExists`), and rewrites default-branch git history on revision deletion.
- **Why not copy Craft lessons into `README.md`?**
  Crafts live strictly under `.csp_store/crafts/` and are indexed in `.csp_store/crafts_catalog.json`. Duplicating them in `README.md` causes immediate drift and breaks CSP deletion/revocation guarantees.
- **Can anyone pull these Crafts right now?**
  Yes. Run `csp store sources add csp+https://github.com/leojacinto/open-weights-memer-crafts --alias memer` and `csp craft search "ServiceNow"`.

---

## Failures & Fixes (Quick Reference)

| Failure Hit | Root Cause | Clean Fix |
| :--- | :--- | :--- |
| `git clone` SSL certificate error on Windows | Windows corporate/local Root CA not trusted by Git's bundled OpenSSL | `git -c http.sslBackend=schannel clone ...` |
| `ModuleNotFoundError: No module named 'fcntl'` on Windows | CSP v0.19.0 reference CLI/backends target POSIX (macOS/Linux) | Native macOS/Linux works unmodified; on Windows add a minimal `fcntl.py` shim in the `uv` tool `site-packages` |
| `os.O_DIRECTORY` / `os.fchmod` / `os.utime(follow_symlinks=False)` errors on Windows | POSIX-only filesystem locking/metadata flags in CSP v0.19.0 | Guarded with `hasattr`/`getattr` + `follow_symlinks=(os.name == 'nt')` in local Windows checkout |
| `httpx` TLS verification error in `csp-backend-github` on Windows | Windows Root CA not in `certifi` bundle | Export Windows Root CAs to PEM and pass via `SSL_CERT_FILE` |
| `SearchQuery("")` rejected when listing all Crafts | CSP `crafts/search` requires a non-empty query string | Use `client.lister.list(CraftListRequest(store=store))` to enumerate all Crafts |
| 6 new Craft rows diluted inside 164 old rows blurred 3B explanation | Low gradient share (~3.4%) + missing `repeat_penalty` in Ollama Modelfile | Run fast replay-balanced delta QLoRA from v1 adapter (45 replay + 4x oversampled Crafts) and set `PARAMETER repeat_penalty 1.12` |
