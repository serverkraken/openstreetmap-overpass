# Overpass-Image für amd64 und arm64 – Implementierungsplan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `ghcr.io/serverkraken/openstreetmap-overpass` erscheint bei jedem Release als Multi-Arch-Image (amd64, arm64), gebaut über den Katalog auf eigenen Runnern.

**Architecture:** Statt `update.py` zur Bauzeit gibt es ein festes `Dockerfile` mit der Overpass-Version als `ARG`. Der Release-Workflow ruft nach release-please `docker-build.yml` und `trivy-image.yml` aus `serverkraken/reusable-workflows@v4` auf (Vorbild `strassenfuchs-map-station-generator/.github/workflows/release.yml`). `docker-build.yml` statt `docker-build-multi`, weil nur `docker-build` `image_ref` für den Scan ausgibt (Abweichung von Spec 6.5, im PR genannt).

**Tech Stack:** Docker/Buildx (lokal podman), GitHub Actions (Katalog `@v4`), release-please, Renovate.

**Spec:** `serverkraken/homelab-study`, `docs/superpowers/specs/2026-12-02-openstreetmap-kartendienste-design.md`, Abschnitt 6.5; ADR 0006 dort. Plan-Review (Opus, 2026-12-02) eingearbeitet.

## Global Constraints

- Plattformen `linux/amd64,linux/arm64`; Runner nur über den Katalog (eigene Runner), kein `ubuntu-latest`, kein QEMU.
- Overpass-Version **`0.7.62.11`** (neuester Patch von 0.7.62), Quelle per **https**.
- Basis: **`nginx:1.30-trixie-otel@sha256:<Index-Digest>`** für Builder und Laufzeit (stable, Debian trixie).
- Python-Abhängigkeiten in `requirements.txt` mit `==` gepinnt; `oauth_cookie_client.py` auf einen Commit-SHA statt `master`.
- Kein toter Code: `update.py`, `Dockerfile.template`, `build.sh`, `.github/workflows/build-arm64.yml` entfallen; `requirements.txt` **bleibt** (venv, `pyosmium-get-changes` in `bin/update_overpass.sh`).
- **Versionierung (offen bis Soenne entscheidet, Empfehlung eingetragen):** erste Version `0.1.0` über `"initial-version": "0.1.0"` und `"bootstrap-sha": "4702e98d9ed40c7cb966a32311125e3b0bfca936"` in `release-please-config.json`; offener Release-PR #2 („release 1.0.0“, Upstream-Historie im Changelog) wird geschlossen. Image-Tag = Release-Tag (`v0.1.0`); Overpass-Version als Label `de.serverkraken.overpass.version`. Abnehmer pinnen per Digest.
- Offener Onboarding-PR #3 wird geschlossen; das neue `Dockerfile` trägt in den ersten 5 Zeilen `# onboard:release=true`, damit spätere Onboard-Läufe `docker-build` im Release behalten.
- Commits nur über `wb repo commit`, Push über `wb repo push`. Arbeitsverzeichnis: `/Users/msoent/SourceCode/serverkraken/openstreetmap-overpass/.worktrees/feat-multiarch-image`. `gh` immer mit `-R serverkraken/openstreetmap-overpass` (Fork: ohne `-R` landet `gh` beim Upstream).
- Lokal `podman` (kein `docker`).

## Review Focus

1. Escapes aus dem Python-Template (`${{…}}`) bleiben im Dockerfile stehen → falsche ENV-Werte (Task 1, Step 2/5).
2. Image baut, aber Overpass beantwortet keine Abfrage (Dispatcher, nginx, fcgiwrap, supervisord) → Funktionstest je Architektur (Task 1, Step 4).
3. `pyosmium-get-changes` fehlt oder venv kaputt → Updates im Cluster scheitern still (Task 1, Step 4).
4. Renovate öffnet nie einen PR (vierstellige Versionen, fehlende Zeitstempel bei `minimumReleaseAge`) → Validator plus Abgleich der Muster gegen die echte Release-Seite (Task 2).
5. Release-Workflow baut den Stand vor dem Versionssprung (fehlendes `ref`) oder bei jedem Push → `ref` und `if` geprüft (Task 3).

---

### Task 1: Festes Dockerfile auf trixie (Modell: haiku)

**Files:**
- Create: `Dockerfile` (aus `Dockerfile.template`, Änderungen unten)
- Modify: `requirements.txt` (`osmium==<neueste 4.x>`, `requests==<neueste>`; Versionen per `pip index versions osmium` / `pip index versions requests`)
- Modify: `docker-compose.yml` (`image:` → `build: .`, Kommentar dazu entfernen)
- Modify: `README.md`: neuer Abschnitt „## Building“ mit `podman build -t overpass .` und Hinweis „Image: `ghcr.io/serverkraken/openstreetmap-overpass`, Releases per release-please“
- Delete: `Dockerfile.template`, `update.py`, `build.sh`, `.github/workflows/build-arm64.yml`

Änderungen gegenüber dem Template:
- Zeile 1: `# onboard:release=true`
- Beide `FROM`: `nginx:1.30-trixie-otel@sha256:<Index-Digest>`
- Vor dem Quell-`ADD`: `ARG OVERPASS_VERSION=0.7.62.11`; `ADD https://dev.overpass-api.de/releases/osm-3s_v${OVERPASS_VERSION}.tar.gz /app/src.tar.gz`
- Laufzeitstufe: `ARG OVERPASS_VERSION=0.7.62.11` und `LABEL de.serverkraken.overpass.version=${OVERPASS_VERSION}`
- `oauth_cookie_client.py`: `master` → SHA aus `gh api repos/geofabrik/sendfile_osm_oauth_protector/commits/master --jq .sha`
- **Alle** `${{` → `${` und `}}` → `}` (drei `ENV`-Zeilen am Ende)

- [ ] **Step 1: Index-Digest holen:** `podman pull docker.io/library/nginx:1.30-trixie-otel && podman image inspect --format '{{.Digest}}' docker.io/library/nginx:1.30-trixie-otel` – Erwartet: `sha256:` + 64 Hex.
- [ ] **Step 2: Dockerfile, requirements, compose, README** wie oben.
- [ ] **Step 3: Bauen**, nativ je Architektur auf dem Mac (arm64) und – falls verfügbar – per `--platform linux/amd64`: `podman build --platform linux/arm64 -t overpass-test:arm64 .` Erwartet: Exit 0.
- [ ] **Step 4: Funktionstest je gebauter Architektur:**
  - `podman run -d --name ovp -p 12345:80 -e OVERPASS_MODE=init -e OVERPASS_META=no -e OVERPASS_PLANET_URL=http://download.geofabrik.de/europe/monaco-latest.osm.bz2 -e OVERPASS_DIFF_URL= -e OVERPASS_USE_AREAS=false -e OVERPASS_STOP_AFTER_INIT=false overpass-test:arm64`
  - warten, bis `curl -gfsS 'http://localhost:12345/api/interpreter?data=[out:json];node(43.73,7.41,43.74,7.42);out%201;' | jq -e '.elements | length > 0'` Exit 0 liefert (Import dauert wenige Minuten; Schleife mit `sleep 10`, höchstens 15 min)
  - `podman run --rm --entrypoint /app/venv/bin/pyosmium-get-changes overpass-test:arm64 --help` – Exit 0
  - `podman run --rm --entrypoint osmium overpass-test:arm64 --version` – Exit 0
  - `podman rm -f ovp`
- [ ] **Step 5: Reste prüfen:** `rg -n '\$\{\{|\}\}' Dockerfile` – keine Treffer; `rg -n "update.py|Dockerfile.template|build.sh|build-arm64" --glob '!CHANGELOG.md' .` – keine Treffer.
- [ ] **Step 6: Fallback nur bei Kompilierfehler auf trixie:** `FROM` auf `nginx:1.30-bookworm-otel@sha256:…`, darüber Kommentar mit der Compiler-Meldung in einer Zeile; Steps 3–5 wiederholen.
- [ ] **Step 7: Commit** – `wb repo commit -a feat -s image festes Dockerfile auf trixie, Overpass 0.7.62.11` (gelöschte Dateien vorher `git rm`).

### Task 2: Renovate (Modell: haiku)

**Files:**
- Create: `renovate.json`

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>serverkraken/renovate-config"],
  "forkProcessing": "enabled",
  "customDatasources": {
    "overpass": {
      "defaultRegistryUrlTemplate": "https://dev.overpass-api.de/releases/",
      "format": "html"
    }
  },
  "customManagers": [
    {
      "customType": "regex",
      "managerFilePatterns": ["/^Dockerfile$/"],
      "matchStrings": ["ARG OVERPASS_VERSION=(?<currentValue>\\d+(?:\\.\\d+){2,3})"],
      "depNameTemplate": "overpass-api",
      "datasourceTemplate": "custom.overpass",
      "extractVersionTemplate": "^osm-3s_v(?<version>\\d+(?:\\.\\d+){2,3})\\.tar\\.gz$",
      "versioningTemplate": "loose"
    }
  ],
  "packageRules": [
    {
      "matchDepNames": ["overpass-api"],
      "minimumReleaseAgeBehaviour": "timestamp-optional"
    }
  ]
}
```

- [ ] **Step 1:** Datei anlegen.
- [ ] **Step 2:** `npx --yes --package renovate@44.257.9 renovate-config-validator renovate.json` – Erwartet: `Config validated successfully`.
- [ ] **Step 3: Muster gegen die echte Seite:** `curl -fsS https://dev.overpass-api.de/releases/ | rg -o 'osm-3s_v\d+(?:\.\d+){2,3}\.tar\.gz' | sort -uV | tail -3` – Erwartet: `…0.7.62.11.tar.gz` unter den Treffern; `rg -o 'ARG OVERPASS_VERSION=\d+(?:\.\d+){2,3}' Dockerfile` – Erwartet: `ARG OVERPASS_VERSION=0.7.62.11`.
- [ ] **Step 3b:** Nach dem Merge (Task-übergreifend, Claude selbst): binnen 24 h erscheint im Repo das Issue „Dependency Dashboard“. Fehlt es, `serverkraken/openstreetmap-overpass` in `DEFAULT_REPOS` von `homelab-study/.github/workflows/renovate.yaml` aufnehmen (eigener PR dort).
- [ ] **Step 4: Commit** – `wb repo commit -a chore -s renovate Preset und Datenquelle für die Overpass-Version`

### Task 3: Release und Prerelease über den Katalog (Modell: haiku)

**Files:**
- Modify: `.github/workflows/release.yml` – Jobs `docker-build` (`needs: [release-please]`, `if: needs.release-please.outputs.release_created == 'true'`, `uses: serverkraken/reusable-workflows/.github/workflows/docker-build.yml@v4`, `with: dockerfile: Dockerfile, image_name: serverkraken/openstreetmap-overpass, tag: ${{ needs.release-please.outputs.tag_name }}, ref: ${{ needs.release-please.outputs.tag_name }}, timeout_minutes_build: 120, sign/attest/sbom wie im Vorbild`, `secrets: inherit`) und `scan` (`trivy-image.yml@v4`, `image_ref: ${{ needs.docker-build.outputs.image_ref }}`, Severity aus `vars` wie im Vorbild).
- Modify: `.github/workflows/prerelease.yml` – `on: workflow_dispatch` **und** `pull_request: {types: [opened, reopened, ready_for_review, synchronize]}` mit Job-Bedingung `if: github.event_name == 'workflow_dispatch' || (!github.event.pull_request.draft && !endsWith(github.actor, '[bot]'))` (Bot-PRs bauen nur auf Wunsch per `workflow_dispatch`, schont die Runner); `dockerfile: Dockerfile`, `image_name: serverkraken/openstreetmap-overpass`, `timeout_minutes_build: 120`.
- Modify: `release-please-config.json` – `"bootstrap-sha": "4702e98d9ed40c7cb966a32311125e3b0bfca936"` als **Schlüssel auf oberster Ebene** (unter `packages` wird er ignoriert), `"initial-version": "0.1.0"` unter `packages."."`; `.release-please-manifest.json` bleibt `0.0.0` (Versionierung laut Global Constraints; falls Soenne v1.0.0 wählt, entfällt diese Änderung).

- [ ] **Step 1:** Inputs prüfen: `gh api repos/serverkraken/reusable-workflows/contents/.github/workflows/docker-build.yml --jq .content | base64 -d | sed -n '/workflow_call:/,/^jobs:/p'` – Erwartet: `ref`, `tag`, `platforms`, `dockerfile`, `image_name`, `timeout_minutes_build` vorhanden.
- [ ] **Step 2:** Workflows und Config anpassen.
- [ ] **Step 3:** `uvx zizmor .github/workflows/` und `mise exec -- actionlint` falls in `mise.toml`, sonst `uvx --from actionlint-py actionlint` – Erwartet: keine Fehler.
- [ ] **Step 4: Commit** – `wb repo commit -a ci -s release Multi-Arch-Image über docker-build aus dem Katalog`
- [ ] **Step 5:** `wb repo push`; `gh pr create -R serverkraken/openstreetmap-overpass --draft --title "feat(image): Multi-Arch-Image für amd64 und arm64"` (Squash-Merge: der Titel ist der Commit für release-please; Body: Zweck, ADR 0006 in homelab-study, Abweichungen von Spec 6.5 – `docker-build` statt `docker-build-multi`, Release-Tag statt Overpass-Version –, Testausgaben aus Task 1 Step 4 mit Hinweis, dass der Funktionstest lokal nur arm64 abdeckt und amd64 über das Prerelease-Image geprüft wird; Schlusszeile `🤖 Generated with [Claude Code](https://claude.com/claude-code)`).
- [ ] **Step 6:** PR #2 und #3 schließen: `gh pr close 2 -R serverkraken/openstreetmap-overpass --comment "Ersetzt durch Versionierung ab 0.1.0 (bootstrap-sha), siehe PR <neu>"`; `gh pr close 3 -R … --comment "Release-Workflow kommt mit PR <neu>; Dockerfile trägt # onboard:release=true"`.

## Abhängigkeiten

Task 1 → 2 → 3 (gleicher Branch, nacheinander). Nach dem Branch-Review (Opus): PR bereit markieren → Prerelease-Lauf baut beide Architekturen (Prüfung mit `gh run watch -R …` und `podman manifest inspect ghcr.io/serverkraken/openstreetmap-overpass:<prerelease-tag>` → amd64 und arm64) → Merge über grüne CI → Release-PR von release-please mergen → `v0.1.0`, dessen Digest Plan C in homelab-study pinnt.
