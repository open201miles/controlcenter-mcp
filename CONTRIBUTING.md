# Contributing to ellmos-controlcenter-mcp / Mitwirken an ellmos-controlcenter-mcp

[English](#english) | [Deutsch](#deutsch)

---

<a id="english"></a>
## English

Thank you for your interest in contributing to **ellmos-controlcenter-mcp** (`open201miles/controlcenter-mcp`), the authoritative Model Context Protocol (MCP) control plane and policy-gated gateway server for local-first MCP stack discovery, profile management, capability bundle composition, and on-demand tool routing.

### 1. Architectural Principles & 10 Governance Invariants

All contributions must strictly uphold our core architectural invariants:

1. **Local-First Administration & Explicit Egress (`INV-LOCAL-01`)**: Discovery, profile resolution, and local dashboard interfaces operate strictly on local loopback (`127.0.0.1`) with zero telemetry or background egress. Explicit gateway calls may target remote HTTPS backends; redirects are refused and an optional host allowlist narrows destinations.
2. **Fail-Closed Gateway Policy Guard (`INV-GATE-02`)**: Gateway tool invocation (`controlcenter_invoke`) is strictly bounded by pattern-based policy rules (`data/gateway-policy.json`). Missing, inaccessible, or unparseable policy manifests unconditionally deny every call.
3. **Ephemeral Stdio Child Process Boundaries (`INV-SUB-03`)**: Connect-per-call stdio lifecycle. Subprocesses for tool inspection and tool execution terminate immediately upon delivery of results, leaving zero lingering background daemons or zombie processes.
4. **Recursive Secret Redaction & Finite Budgets (`INV-SCRUB-04`)**: Automated secret scrubbing across input arguments and response payloads. Pattern scrubbing applies everywhere; key-based wiping is confined to structured metadata so requested file contents are never silently modified. Bounded by 256 KiB request, 1 MiB response, and recursion depth limits.
5. **Non-Elevation User Mode (`INV-PRIV-05`)**: Pure `RunAsInvoker` standard user mode execution. The server and its scripts require zero administrative elevation, zero root/sudo privileges, and zero background system services.
6. **Canonical Multi-Agent Lock Awareness (`INV-LOCK-06`)**: Full introspection of canonical multi-agent project locks (`LOCK*.txt`, `LOCK.user.*`, `LOCK.until.*`, `LOCK.condition.*`). Active lock areas fail closed (read-only enforcement).
7. **Nearest Permission Register Introspection (`INV-PERM-07`)**: Hierarchical, recursive discovery and evaluation of `LOCK.permissions.json` up directory trees to enforce granular role-based tool and file permissions.
8. **Read-Only Host Governance Federation (`INV-GOV-08`)**: Transparent read-only mirroring of host-level decisions, policy registries, and system/software inventories (`.SYNC/_inventory/inventory.db`) without mutating authority.
9. **Cloud-Sync Conflict Hardening (`INV-SYNC-09`)**: Hardened `.gitignore` defense preventing cloud-sync collisions (`*-WORKSTATION*`, `*-IDEAPAD*`, `*conflicted copy*`) and multi-agent coordination locks (`LOCK*`, `LOCK.user.*`, `LOCK.until.*`, `LOCK.condition.*`).
10. **Bilingual Security Policy (`INV-SLA-10`)**: Best-effort 48-hour acknowledgment target, 5-business-day triage target, and coordinated vulnerability remediation via GitHub Private Vulnerability Reporting (see `SECURITY.md`; detail-free fallback if the form is unavailable).

### 2. Community Standards & Code of Conduct

We are committed to providing a friendly, safe, and welcoming environment for all participants. All contributors are expected to adhere to our [Code of Conduct](CODE_OF_CONDUCT.md). Please report unacceptable behavior through a [detail-free conduct contact request](https://github.com/open201miles/controlcenter-mcp/issues/new?template=conduct-contact.md&title=Conduct%20contact%20request) (no details in the public issue); a maintainer will then arrange a private channel.

### 3. Local Development Workflow

The GitHub repository linked above is the authoritative source. Work in your own clone or fork, build and run the test suite locally, and open a pull request from a topic branch.

```bash
# Clone the repository
git clone https://github.com/open201miles/controlcenter-mcp.git
cd ellmos-controlcenter-mcp

# Install dependencies
npm install

# Build TypeScript sources
npm run build

# Run automated vitest test suite
npm test
```

### 3. Version Freeze Discipline

`ellmos-controlcenter-mcp` operates under strict version-freeze discipline. Version `0.7.4` in `package.json`, `package-lock.json`, `server.json`, `glama.json`, and documentation badges must not be incremented without explicit release authorization. All technical hygiene, documentation updates, and workflow additions are documented under `## [Unreleased]` in `CHANGELOG.md`.

### 4. Quality Gates

Before submitting a pull request, verify that all quality gates pass:
1. `npm run build`: Zero TypeScript compilation errors.
2. `npm test`: 100% green test execution across all unit, integration, and metadata contract suites.
3. `git diff --check`: Zero whitespace anomalies.
4. `git diff -G"version"`: Zero unauthorized version modifications.

### 5. Statutory Notice (§ 521 BGB) & Liability Disclaimer

This software is provided free of charge as open-source software under the MIT License. In accordance with statutory German law (§ 521 BGB - Gefälligkeitsrecht), liability for defects in quality and title is strictly limited to intentional misconduct (*Vorsatz*) and gross negligence (*grobe Fahrlässigkeit*).

### 6. Security Contact & Vulnerability Reporting

Please report security issues privately:
- GitHub Private Vulnerability Reporting: <https://github.com/open201miles/controlcenter-mcp/security/advisories/new>; if that form is unavailable, use the detail-free fallback described in [SECURITY.md](SECURITY.md). There is no monitored security mailbox.
- Best-effort response targets (`INV-SLA-10`) are detailed in [SECURITY.md](SECURITY.md).

---

<a id="deutsch"></a>
## Deutsch

Vielen Dank für dein Interesse an einer Mitwirkung bei **ellmos-controlcenter-mcp** (`open201miles/controlcenter-mcp`), dem maßgeblichen Model Context Protocol (MCP) Control-Plane- und Policy-Gated Gateway-Server für lokale MCP-Stack-Erkennung, Profilverwaltung, Capability-Bundle-Komposition und dynamisches Tool-Routing.

### 1. Architektur-Prinzipien & 10 Governance-Invarianten

Alle Beiträge müssen unsere verbindlichen Kern-Invarianten strikt einhalten:

1. **Lokale Administration & Expliziter Egress (`INV-LOCAL-01`)**: Entdeckung, Profilauflösung und lokales Dashboard laufen ausschließlich über Loopback (`127.0.0.1`) ohne Telemetrie oder Hintergrundübertragungen. Explizite Gateway-Aufrufe können konfigurierte HTTPS-Endpunkte ansprechen; Weiterleitungen werden abgewiesen und eine optionale Allowlist grenzt Ziele ein.
2. **Fail-Closed Gateway Policy Guard (`INV-GATE-02`)**: Gateway-Werkzeugaufrufe (`controlcenter_invoke`) werden strikt durch deklarative Regeln (`data/gateway-policy.json`) beschränkt. Fehlende oder fehlerhafte Policy-Dateien verweigern jeden Aufruf ausnahmslos.
3. **Ephemere Stdio Kindprozess-Grenzen (`INV-SUB-03`)**: Connect-per-Call Stdio-Lebenszyklus. Kindprozesse zur Tool-Erkundung und Tool-Ausführung werden unmittelbar nach der Ergebnisrückgabe beendet; keine verbleibenden Zombie-Prozesse oder Hintergrund-Daemons.
4. **Rekursive Secret-Bereinigung & Endliche Budgets (`INV-SCRUB-04`)**: Automatische Bereinigung sensibler Secrets in Argumenten und Antworten. Musterbasierte Erkennung gilt global; schlüsselbasierte Maskierung ist auf strukturierte Metadaten beschränkt. Harte Obergrenzen von 256 KiB Anfrage, 1 MiB Antwort und begrenzter Rekursionstiefe.
5. **Rechtefreier Benutzermodus (`INV-PRIV-05`)**: Reiner `RunAsInvoker`-Standardbenutzermodus. Der Server und seine Skripte erfordern keinerlei administrative Rechte, kein root/sudo und keine System-Daemon-Registrierungen.
6. **Kanonische Multi-Agenten Lock-Beachtung (`INV-LOCK-06`)**: Vollständige Introspektion kanonischer Multi-Agenten-Sperren (`LOCK*.txt`, `LOCK.user.*`, `LOCK.until.*`, `LOCK.condition.*`). Gesperrte Bereiche werden strikt read-only geschützt.
7. **Hierarchische Rechteprüfung (`INV-PERM-07`)**: Rekursive Erkennung und Auswertung von `LOCK.permissions.json` entlang des Verzeichnisbaums zur Durchsetzung rollenbasierter Werkzeug- und Dateiberechtigungen.
8. **Schreibgeschützte Host-Governance-Spiegelung (`INV-GOV-08`)**: Transparente Read-Only-Spiegelung von Host-Entscheidungen, Richtlinien und System-/Software-Inventaren (`.SYNC/_inventory/inventory.db`) ohne schreibende Hoheit.
9. **Cloud-Sync Konflikt- & Lock-Schutz (`INV-SYNC-09`)**: Gehärtete `.gitignore` gegen Cloud-Sync-Konfliktdateien (`*-WORKSTATION*`, `*-IDEAPAD*`, `*conflicted copy*`) und Multi-Agenten-Locks (`LOCK*`, `LOCK.user.*`, `LOCK.until.*`, `LOCK.condition.*`).
10. **Zweisprachige Sicherheitsrichtlinie (`INV-SLA-10`)**: Best-Effort-Ziel für die Bestätigung innerhalb von 48 Stunden, Triage-Ziel von 5 Werktagen und koordinierte Behebung von Sicherheitsmeldungen über GitHub Private Vulnerability Reporting (siehe `SECURITY.md`; detailfreier Ausweichweg, falls das Formular nicht verfügbar ist).

### 2. Community-Standards & Verhaltenskodex

Wir setzen uns für ein offenes, sicheres und einladendes Umfeld für alle Teilnehmenden ein. Alle Beitragenden verpflichten sich zur Einhaltung unseres [Verhaltenskodex](CODE_OF_CONDUCT.md). Bitte melden Sie inakzeptables Verhalten über eine [detailfreie Kontaktanfrage](https://github.com/open201miles/controlcenter-mcp/issues/new?template=conduct-contact.md&title=Conduct%20contact%20request) (keine Details im öffentlichen Issue); ein Maintainer vereinbart dann einen vertraulichen Kanal.

### 3. Lokaler Entwicklungsworkflow

Maßgeblich ist das oben verlinkte GitHub-Repository. Arbeite in deinem eigenen Klon oder Fork, baue und teste lokal und stelle den Pull Request aus einem Themenbranch.

```bash
# Repository klonen
git clone https://github.com/open201miles/controlcenter-mcp.git
cd ellmos-controlcenter-mcp

# Abhängigkeiten installieren
npm install

# TypeScript-Quellcode kompilieren
npm run build

# Vitest-Testsuite ausführen
npm test
```

### 3. Version Freeze Discipline

`ellmos-controlcenter-mcp` unterliegt einer strikten Versions-Freeze-Disziplin. Die Version `0.7.4` in `package.json`, `package-lock.json`, `server.json`, `glama.json` und Dokumentations-Badges darf ohne ausdrückliche Freigabe nicht erhöht werden. Alle technischen Hygiene-Änderungen und Dokumentationserweiterungen werden unter `## [Unreleased]` in `CHANGELOG.md` erfasst.

### 4. Qualitäts-Tore (Quality Gates)

Vor jedem Pull Request müssen alle lokalen Prüfschritte erfolgreich sein:
1. `npm run build`: Null TypeScript-Kompilierungsfehler.
2. `npm test`: 100% grüne Tests über alle Testsuiten hinweg.
3. `git diff --check`: Keine Whitespace- oder Zeilenumbruchfehler.
4. `git diff -G"version"`: Keine unautorisierten Versionsänderungen.

### 5. Gesetzlicher Hinweis (§ 521 BGB) & Haftungsausschluss

Diese Software wird unentgeltlich als Open-Source-Software unter den Bedingungen der MIT-Lizenz bereitgestellt. Gemäß § 521 BGB (Gefälligkeitsrecht) ist die Haftung für Sach- und Rechtsmängel auf Vorsatz und grobe Fahrlässigkeit beschränkt.

### 6. Sicherheitskontakt & Meldung von Schwachstellen

Sicherheitsrelevante Befunde bitte vertraulich melden an:
- GitHub Private Vulnerability Reporting: <https://github.com/open201miles/controlcenter-mcp/security/advisories/new>; ist das Formular nicht verfügbar, gilt der detailfreie Ausweichweg aus [SECURITY.md](SECURITY.md). Es gibt kein überwachtes Sicherheitspostfach.
- Best-Effort-Reaktionsziele (`INV-SLA-10`) stehen in [SECURITY.md](SECURITY.md).
