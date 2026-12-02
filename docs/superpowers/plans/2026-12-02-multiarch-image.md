# Overpass-Image für amd64 und arm64 – Implementierungsplan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `ghcr.io/serverkraken/openstreetmap-overpass` erscheint bei jedem Release als Multi-Arch-Image (amd64, arm64), gebaut über den Katalog auf eigenen Runnern.

**Architecture:** Statt `update.py` zur Bauzeit gibt es ein festes `Dockerfile` mit der Overpass-Version als `ARG`. Der Release-Workflow ruft nach release-please `docker-build.yml` und `trivy-image.yml` aus `serverkraken/reusable-workflows@v4` auf, wie im Repo `strassenfuchs-map-station-generator`.

**Tech Stack:** Docker/Buildx, GitHub Actions (Katalog `@v4`), release-please, Renovate.

**Spec:** `serverkraken/homelab-study`, `docs/superpowers/specs/2026-12-02-openstreetmap-kartendienste-design.md`, Abschnitt 6.5; ADR 0006 dort.

## Global Constraints

- Plattformen `linux/amd64,linux/arm64`; Runner nur über den Katalog (eigene Runner), kein `ubuntu-latest`, kein QEMU.
- Overpass-Version `0.7.62` (heute im Cluster genutzt).
- Basis-Images mit Tag **und** Digest; nach Grundsätzen Debian trixie: `nginx:1.29-trixie-otel@sha256:<digest>` für Builder und Laufzeit.
- Kein toter Code: `update.py`, `Dockerfile.template`, `build.sh`, `requirements.txt` (falls nur von `update.py` genutzt), `.github/workflows/build-arm64.yml` entfallen.
- Image-Tag = Release-Tag von release-please (`v0.1.0` …), entkoppelt von der Overpass-Version; die Overpass-Version steht als Label `de.serverkraken.overpass.version` im Image. Abnehmer pinnen per Digest.
- Commits nur über `wb repo commit`, Push über `wb repo push`. Arbeitsverzeichnis: `/Users/msoent/SourceCode/serverkraken/openstreetmap-overpass/.worktrees/feat-multiarch-image`.
- Lokale Builds mit `podman` (kein `docker` installiert): `podman build --platform linux/<arch>`.

## Review Focus

1. Trixie-Build kompiliert nicht (neuerer GCC): Fallback auf `nginx:1.29-bookworm-otel@sha256:…`, im PR begründet (Task 1, Step 4).
2. Laufzeit-Image findet osmium nicht mehr (OSRM-Filterschritt in `homelab-study` hängt daran): Rauchtest `osmium --version` (Task 1).
3. Renovate erkennt den Overpass-`ARG` nicht und der Pin hat keinen Update-Weg: Custom-Manager mit eigener Datenquelle, geprüft per `renovate-config-validator` (Task 2).
4. Release-Workflow baut bei jedem Push auf `main` statt nur bei Release: Bedingung `release_created == 'true'` (Task 3).
5. `.dockerignore` schließt Dateien aus, die das neue Dockerfile per `COPY` braucht (`etc/`, `bin/`, `docker-entrypoint.sh`): Build in Task 1 deckt das ab.

---

### Task 1: Festes Dockerfile auf trixie (Modell: haiku)

**Files:**
- Create: `Dockerfile` (Inhalt von `Dockerfile.template` mit `{version}` → `${OVERPASS_VERSION}`, `ARG OVERPASS_VERSION=0.7.62` vor dem ersten `ADD` im Builder; `FROM` beider Stufen auf `nginx:1.29-trixie-otel@sha256:<digest>`; `LABEL de.serverkraken.overpass.version=${OVERPASS_VERSION}` in der Laufzeitstufe mit erneutem `ARG`)
- Delete: `Dockerfile.template`, `update.py`, `build.sh`, `.github/workflows/build-arm64.yml`, `requirements.txt` nur wenn `rg -n requirements.txt` außerhalb von `update.py`/Template keine Treffer hat (das Template kopiert es nach `/app/` – dann bleibt es)
- Modify: `docker-compose.yml` (`image:` → `build: .`), `README.md` (Bauabschnitt: `podman build .` statt `build.sh`)

- [ ] **Step 1: Index-Digest holen:** `podman pull docker.io/library/nginx:1.29-trixie-otel && podman image inspect --format '{{.Digest}}' docker.io/library/nginx:1.29-trixie-otel` – Erwartet: `sha256:` + 64 Hex.
- [ ] **Step 2: Dockerfile schreiben** wie oben; Paketnamen im `apt-get install` gegen trixie prüfen (`liblz4-1` heißt in trixie `liblz4-1`, `expat` bleibt).
- [ ] **Step 3: Bauen und Rauchtest amd64:** `podman build --platform linux/amd64 -t overpass-test:amd64 .` dann `podman run --rm --entrypoint osmium overpass-test:amd64 --version` und `podman run --rm --entrypoint /app/bin/osm3s_query overpass-test:amd64 --version`. Erwartet: beide Versionsausgaben, Exit 0. Auf dem Mac (arm64) zusätzlich `--platform linux/arm64` nativ bauen und dieselben zwei Rauchtests.
- [ ] **Step 4: Fallback nur bei Kompilierfehler** auf trixie: `FROM` auf `nginx:1.29-bookworm-otel@sha256:<digest>`, Grund als Kommentar über dem `FROM` (Compiler-Meldung in einer Zeile), Steps 3 wiederholen.
- [ ] **Step 5:** `rg -n "update.py|Dockerfile.template|build.sh|build-arm64" .` – Erwartet: keine Treffer außer im CHANGELOG.
- [ ] **Step 6: Commit** – `wb repo commit -a feat -s image festes Dockerfile auf trixie, Version als ARG`

### Task 2: Renovate (Modell: haiku)

**Files:**
- Create: `renovate.json`

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>serverkraken/renovate-config"],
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
      "matchStrings": ["ARG OVERPASS_VERSION=(?<currentValue>\\d+\\.\\d+\\.\\d+)"],
      "depNameTemplate": "overpass-api",
      "datasourceTemplate": "custom.overpass",
      "extractVersionTemplate": "^osm-3s_v(?<version>\\d+\\.\\d+\\.\\d+)\\.tar\\.gz$",
      "versioningTemplate": "semver-coerced"
    }
  ]
}
```

- [ ] **Step 1:** Datei anlegen.
- [ ] **Step 2:** `npx --yes --package renovate@latest renovate-config-validator renovate.json` – Erwartet: `Config validated successfully`. (Einmaliges Werkzeug, kein Teil des Repos.)
- [ ] **Step 3: Commit** – `wb repo commit -a chore -s renovate Preset und Datenquelle für die Overpass-Version`

### Task 3: Release baut Multi-Arch über den Katalog (Modell: haiku)

**Files:**
- Modify: `.github/workflows/release.yml` (Jobs `docker-build` und `scan` nach dem Muster von `serverkraken/strassenfuchs-map-station-generator/.github/workflows/release.yml`: `if: needs.release-please.outputs.release_created == 'true'`, `dockerfile: Dockerfile`, `image_name: serverkraken/openstreetmap-overpass`, `tag: ${{ needs.release-please.outputs.tag_name }}`, `platforms: linux/amd64,linux/arm64`, `sign/attest/sbom` aus `vars` wie dort, `timeout_minutes_build: 120` falls der Input existiert – sonst weglassen)
- Modify: `.github/workflows/prerelease.yml` (`dockerfile: Dockerfile`, `image_name: serverkraken/openstreetmap-overpass`, `platforms: linux/amd64,linux/arm64`)

- [ ] **Step 1:** Inputs von `docker-build.yml` nachlesen: `gh api repos/serverkraken/reusable-workflows/contents/.github/workflows/docker-build.yml --jq .content | base64 -d | sed -n '/workflow_call:/,/^jobs:/p'` – nur dort genannte Inputs verwenden.
- [ ] **Step 2:** Workflows anpassen.
- [ ] **Step 3:** `uvx --from zizmor zizmor .github/workflows/` und `actionlint` (falls per `mise exec -- actionlint` verfügbar) – Erwartet: keine Fehler.
- [ ] **Step 4: Commit** – `wb repo commit -a ci -s release Multi-Arch-Image über docker-build aus dem Katalog`
- [ ] **Step 5:** `wb repo push`; Entwurfs-PR mit `gh pr create --draft` (Body: Zweck, Verweis auf ADR 0006 in homelab-study, Rauchtests mit Ausgabe; Schlusszeile `🤖 Generated with [Claude Code](https://claude.com/claude-code)`). Danach einmal `prerelease.yml` per `gh workflow run prerelease.yml --ref feat/multiarch-image` starten und mit dem Skill `pr-waechter` beobachten – Erwartet: Image-Index mit `linux/amd64` und `linux/arm64`.

## Abhängigkeiten

Task 1 → 2 und 3 (2 und 3 unabhängig voneinander, aber gleicher Branch: nacheinander). Branch-Review durch Opus, dann Merge über grüne CI; der Release-PR von release-please erzeugt `v0.1.0`, dessen Digest Plan C in `homelab-study` pinnt.
