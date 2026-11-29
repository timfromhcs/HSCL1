# HSCL1 — Agent handoff / continuation plan

**Stand:** 2026-11-29 · Branch `kilo/active-sequoia-71c` (fork of `main` @ `3cf4820`) · Release `v1.0.0` (stable, published)
**Zweck:** Diese Datei ist die einzige autoritative „wie weiter“-Datei für Folge-Agenten. Sie ersetzt keine der
Veritätsquellen [`AGENTS.md`](../AGENTS.md), [`CLAIMS.md`](CLAIMS.md), [`KNOWN_LIMITATIONS.md`](KNOWN_LIMITATIONS.md),
[`AUTONOMOUS_QUEUE.md`](AUTONOMOUS_QUEUE.md) und [`BUILD_LOG.md`](BUILD_LOG.md) — sie zeigt nur, wo diese übereinstimmen
und wo Lücken sind.

---

## 1. Was real existiert (nicht neu extrapolieren)

| Ebene | Stand | Evidenz |
|---|---|---|
| Basis | Ubuntu 26.04 LTS `resolute` + Kubuntu Plasma 6.6 LTS, amd64 | [`BUILD_LOG.md`](BUILD_LOG.md), Phase 0/9 |
| ISO | `HSCL1-1.0.0-amd64.iso`, 5 027 201 024 B, SHA256 `d23a0bbee06c3fdb54ca3a39e2e9659e26cbaf9de0f4d8d89666e0c3bef6d5bc`, Quelle `6664491`, xz, 3 Split-Parts | [`README.md`](../README.md) Download-Sektion; `SHA256SUMS` im Release |
| Boot | UEFI/QEMU 4 GB → Desktop in 194 s, `qa_report.py` exit 0; Install 8 GB „All done“ (1719 s), Boot des installierten Disks in 338 s mit echtem HSCL1-SDDM-Avatar | `v1.0.0`-Phase in [`BUILD_LOG.md`](BUILD_LOG.md), Q-77 |
| Encryption | LUKS2/Argon2id install + unlock + falsches Passwort abgelehnt (8 GB, disposable qcow2) | Q-11, Q-77, [`CLAIMS.md`](CLAIMS.md) |
| Security Lab | rootless Podman, Digest-gepinnter Kali-Pull, `lab install/commit/run` → `Nmap version 7.991`, alle Steps exit 0 | Q-18, Q-59 |
| Privacy | Live-Session mit RAM-Overlay, kein Swap auf Platte, keine internen Disk-Mounts, `core dumps: disabled`; **kein** Tor-Egress-Filter, keine Anonymitätsgarantie | Q-65, Q-17, [`PRIVACY_MODE.md`](PRIVACY_MODE.md) |
| Control Center | 11 echte QML-Seiten, gemeinsamer Frame, CLI-Allowlist, 0 qmllint-Warnungen; 6 dieser Seiten **nur** per QML-Test, nicht im gebooteten Gast | Q-70, Q-73 |
| Website | 15 Seiten EN/DE/FR, `https://hscl1.vercel.app`, `vercel.json` baut `python3 scripts/build_website.py` | Q-77 |
| Release | `https://github.com/timfromhcs/HSCL1/releases/tag/v1.0.0`, 8 Assets, `verify_release_consistency.py --github`: 24/0 | Q-77 |

**Nicht erreicht:** positives Secure-Boot-Booten (Host kann SMM nicht: WHPX `System Management Mode not supported`,
KVM `KVM: entry failed, hardware error 0xffffffff`), physische Hardware, USB-Medien-Boot, TPM, signierte Releases,
Tor-geroutete Privacy-Session, Recovery-Key-Flow, Installer-Fault-Injection. Siehe Q-16/Q-17 und
[`KNOWN_LIMITATIONS.md`](KNOWN_LIMITATIONS.md). Diese Aussagen dürfen **nicht** nach oben korrigiert werden, ohne neue Messung.

---

## 2. Was in diesem Durchgang (2026-11-29) tatsächlich geändert wurde

1. **Vier offene Dependabot-PRs (#64–#67) lokal angewendet** — alle vier Patches waren `git apply --check`-sauber
   und hatten je 8/8 grüne CI-Checks (Rust fmt/clippy/tests, cargo audit, cargo deny, Python, QML, HCSUDA ×2):
   `anyhow 1.0.104→1.0.105`, `clap 4.6.7→4.6.9`, `clap_complete 4.6.11→4.6.12`, `clap_mangen 0.3.3→0.3.4`
   (inkl. `syn 3.0.10` und `clap_derive`). Damit ist `Cargo.lock` auf dem Stand der vier PRs; die PRs selbst
   bleiben auf GitHub offen, weil dieses Token keine Schreibrechte hat (siehe §4).
2. **README-Ehrlichkeits-Korrekturen:** „pre-alpha live ISO“ → „stable 1.0.0 live ISO“; verkürzter Hash
   `d23a0bbe.` → `d23a0bbee06c…`; „Pre-release assets“ → „Stable and prerelease assets“ plus expliziter Hinweis,
   dass nur SHA-256, **keine** Signatur vorhanden ist; „pre-alpha boundaries“ → „verified scope and remaining gaps“;
   veralteter „Roadmap to v1.0.0“-Link als historisch markiert; Link auf diesen Handoff ergänzt.

3. **Integriert:** PR [#68](https://github.com/timfromhcs/HSCL1/pull/68) mit Squash-Commit `6d3da28` in `main` gemergt (2026-11-29). PR-CI 8/8 grün, main-CI 12/12 grün, 0 Fehler.
4. **Dependabot-Follow-up:** PR [#66](https://github.com/timfromhcs/HSCL1/pull/66) (clap `4.6.9` → `4.6.10`, inkl. `clap_builder`) nach 8/8 grünen Checks angewendet. #64/#65/#67 sind durch den Lockfile-Stand obsolet; weitere Dependabot-PRs folgen demselben Muster: erst Patches prüfen, dann CI, dann mergen.

---

## 3. Offene Arbeiten, in sinnvoller Reihenfolge

| Prio | Item | Gate (nicht verhandelbar) | Status |
|---|---|---|---|
| 1 | Die vier Dependabot-PRs auf GitHub schliessen, nachdem der lokale Lockfile-Commit auf `main` liegt | PR #64–#67 closed/merged, CI auf `main` grün | **DONE/OBSOLETE** — #64/#65/#67 superseded by PR #68; #66 applied with 8/8 green checks; future Dependabot PRs use the same review→CI→merge loop |
| 2 | Einen neuen Release-Kandidaten **nur** mit Build-Host bauen (≥100 GB frei, Python 3.14, Rust 1.93, KVM/SMM-fähig) | `scripts/verify-image.sh` + `qa_report.py` exit 0 + 8-GB-Install + Installed-Boot | **BLOCKED** (§4) |
| 3 | Positiven Secure-Boot-Nachweis auf einem Linux-Host mit KVM+SMM oder CI mit Nested Virtualization | `HSCL_OVMF_VARS_MS` gesetzt, Guest bestätigt `SecureBoot=1` | **BLOCKED** (Host) |
| 4 | Signierte Releases (Detached Signature + dokumentierter Public Key + Key-Rotation) | `SHA256SUMS.sig`, `verify_release_consistency.py` um Signaturcheck erweitert | **PLANNED** |
| 5 | Die seiten (Display/Network/Users/Applications) des Control Centers, die heute nur QML-Tests haben, im gebooteten Gast beweisen oder als read-only ehrlich benennen | Boot-Captures + QML-Gate | **PLANNED** |
| 6 | Recovery-Key-Flow des Installers und Fault-Injection (Q-66/Q-6) messen | VM-Protokolle ohne Passwörter in Logs | **PLANNED** |
| 7 | Tor-Privacy-Boot-Target mit Killswitch — **nur** wenn es messbar ist; sonst „Experimental Privacy Session“ lassen | Paket-Capture DNS/IPv4/IPv6/Tor-unavailable | **PLANNED** |
| 8 | Physische Hardware + USB-Boot-Matrix | `HARDWARE-VERIFIED`-Einträge mit Geräteliste | **BLOCKED** (Hardware) |

---

## 4. Blockaden dieses Durchgangs — mit Beweisen, nicht als Vermutung

- **Kein Python** (`python3: command not found`) und **kein Rust** (`cargo/rustc: command not found`) im Cloud-Container.
  Dadurch nicht ausführbar: `scripts/forge.py`, `scripts/build_website.py`, `pytest`-Gates, `cargo test --all`.
  Die 8/8-CI-Checks der vier PRs sind der Ersatz-Evidenz für die Lockfile-Änderung; für README/Doku-Änderungen
  gibt es hier **keine** lokale Gate-Ausführung → nach dem Push den CI-Lauf ablesen.
- **Keine Kapazität für ISO/VM:** 15 GB freie Disk, 2 vCPU, 8 GB RAM. Das veröffentlichte ISO allein ist 5,03 GB;
  ein Remaster plus zwei 40-GB-qcow2-Tests passt nicht. Nicht versuchen, hier ein ISO zu bauen.
- **GitHub-Token ohne Schreibrechte:** `gh api user` → 403, `gh api repos/timfromhcs/HSCL1 --jq .permissions`
  → `{"admin":false,"maintain":false,"pull":false,"push":false,"triage":false}`; `gh auth status` meldet
  `token in GH_TOKEN is invalid`. `git push --dry-run` meldet zwar einen neuen Branch, darf aber **nicht** als
  erlaubter Push oder als Release-Berechtigung interpretiert werden. Vor jedem echten Push erneut prüfen.
- **Release-Workflow-Trigger:** `.github/workflows/release.yml` läuft bei `release: published` und lädt zwingend
  `*.part*` + `SHA256SUMS` herunter. Eine Source-only-Release würde diesen Job **rot** machen. Deshalb wurde
  **keine** neue GitHub-Release erstellt. Sobald ein echtes ISO gebaut und geprüft ist: Parts + SHA256SUMS + SBOM +
  Manifest hochladen, dann `scripts/verify_release_consistency.py --github` (24/0) verlangen.
- **Web-Suche:** `websearch` liefert in dieser Umgebung HTTP 403. Für Upstream-Fakten `webfetch` auf die
  offiziellen Seiten nutzen (siehe §5).

---

## 5. Upstream-Research (nachgeprüft 2026-11-29, URLs live)

- Ubuntu 26.04 LTS: offizielle Release-Notes bestätigen Release 23.04.2026, 5 Jahre Support bis April 2031,
  26.04.1 Point Release, **6 GB RAM / 25 GB** als komfortable Desktop-Minima. HSCL1s 4-GB-Live-Minimum ist also
  eine produkt-spezifische, gemessene Zahl und darf nicht als Ubuntu-Empfehlung ausgegeben werden.
  <https://documentation.ubuntu.com/release-notes/26.04/>
- Kubuntu 26.04 LTS: Plasma 6.6, Qt 6.10.2, KDE Frameworks 6.24.0, Kernel 7.0, KDE Gear 25.12.3,
  Sicherheitsupdates bis April 2029 (kürzer als Ubuntus LTS-Fenster — explizit dokumentieren).
  <https://www.kubuntu.org/news/kubuntu-26-04-release-notes/>
- Kali: offizielle OCI-Images `kalilinux/kali-rolling` / `kali-last-release` enthalten **nicht** das Default-Metapaket;
  nur gezielt installieren, Digest pinnnen, keine Kali-Repos auf dem Host.
  <https://www.kali.org/docs/containers/official-kalilinux-docker-images/>
- Tails: explizite Warnung, dass kein OS vor Hardware-/Firmware-Kompromittierung oder End-to-End-Korrelation schützt;
  HSCL1 ist **kein** Tails-Ersatz. <https://tails.net/doc/about/warnings/index.en.html>

---

## 6. Arbeitsregeln für den nächsten Agent

1. **Zuerst lesen:** `git status --short --branch`, `git log --oneline -10`, `docs/AUTONOMOUS_QUEUE.md` (Tabellen
   „Now“/„Next“), `docs/CLAIMS.md`, `docs/KNOWN_LIMITATIONS.md`. Keine fremden Änderungen überschreiben.
2. **Ein Item pro Tick.** Kleinster beweisbarer Patch. Erst den engen Gate laufen lassen, dann
   `python scripts/forge.py check`, bei `cli/`-Änderungen `cargo test --all`.
3. **Status never ohne Output hochsetzen.** `skipped` ist kein Pass. Drei Fehlversuche pro Item → Blocker
   schreiben und zum nächsten unabhängigen Item gehen (AGENTS.md §15).
4. **Destruktives nie auf echter Hardware:** Installer-Tests nur auf disposable qcow2, keine `dd`/`wipefs` auf
   Physisch, kein `force-push`, keine History-Rewrites.
5. **Release erst nach Evidence:** ISO von einem Commit auf `main`, sauberer Tree, Boot + Install + Installed-Boot,
   SBOM, `SHA256SUMS`, Parts, Tag, `verify_release_consistency.py --github` 24/0, dann Website-Metadaten syncen.
6. **Branch:** auf dem von der Session vorgegebenen Branch bleiben. Ein Merge in `main` nur, wenn der Nutzer das
   explizit verlangt und die Gates grün sind — nie einen erforderlichen Check umgehen.
7. **Sprache:** EN/DE/FR für alle kritischen Strings; Übersetzungen menschlich gegenlesen, keine
   Machine-Translation-Entschuldigung für Sicherheitswarnungen.

---

## 7. Kurz: wie ein vollständiger Release-Zyklus aussehen muss

```console
# 1. Ancestry + sauberer Tree (docs/RELEASE_PROCESS.md Schritt 1)
git merge-base --is-ancestor HEAD origin/main && test -z "$(git status --porcelain)"
# 2. Alle Gates (auf einem echten Build-Host mit Python+Rust+QEMU)
python scripts/forge.py check && cargo test --all && bash scripts/dev/qml-gate.sh
# 3. ISO bauen + Image-Gate + UEFI-Boot + 8-GB-Install + Installed-Boot
bash scripts/remaster-iso.sh ...        # siehe docs/BUILDING.md
bash scripts/verify-image.sh <iso>
python scripts/qa_report.py <report>
# 4. SBOM, Manifest, Split, Tag, Release, Consistency
python scripts/gen_sbom.py ... && bash scripts/release-split.sh ...
python scripts/make_release.py ... && python scripts/verify_release_consistency.py --github timfromhcs/HSCL1
```
</think:6124c78e><tool_call:6124c78e>edit<arg_key:6124c78e>path</arg_key:6124c78e><arg_value:6124c78e>/workspace/app/docs/BUILD_LOG.md