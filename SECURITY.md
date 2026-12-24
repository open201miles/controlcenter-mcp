# Security Policy / Sicherheitsrichtlinie

> **Response times:** This is a small open-source project. All response times named in this repository are goals, not commitments.
>
> **Antwortzeiten:** Dies ist ein kleines Open-Source-Projekt. Alle in diesem Repository genannten Antwortzeiten sind Ziele, keine Zusagen.

[English](#english) | [Deutsch](#deutsch)

---

<a name="english"></a>
## English

### Alpha Status

`ellmos-controlcenter-mcp` is currently an alpha-stage Model Context Protocol (MCP) administration server and control plane. It inspects local profiles, prepares generated MCP configs, catalogs local MCP servers, resolves capability bundles, and provides a policy-gated gateway to invoke tools on unloaded backend servers.

### Zero-Egress & Local-First Guarantees

- **100% Local-First Execution:** All profile resolution, catalog indexing, and bundle evaluations run entirely on the local host machine.
- **Zero-Egress by Default:** ControlCenter sends zero telemetry, analytics, or background outbound network calls.
- **Loopback Dashboard Binding:** The local administration dashboard strictly binds to `127.0.0.1:3737` by default. It is not exposed to the local network or internet.
- **Non-Elevation (User-Mode Only):** The server operates strictly in unprivileged user space. It never requests or requires administrative/root privileges (`sudo` / UAC elevation).

### Gateway Safety Model & Eigendark Invariants

Since version 0.5.0, ControlCenter includes a policy-gated gateway (`controlcenter_invoke` and `controlcenter_list_available_tools`):

1. **Policy-Gated Dispatch:** All forwarded invocations are checked against `data/gateway-policy.json` (or `ELLMOS_GATEWAY_POLICY`). Deny rules with wildcard matching always take precedence. Malformed or missing policy files fail closed (refuse all calls).
2. **Connect-per-Call Isolation:** Backend processes are spawned per invocation and terminated immediately upon completion in a `finally` block, preventing lingering zombie processes.
3. **Recursive Credential Redaction:** Forwarded outputs undergo recursive secret scrubbing across all nesting levels. Known secret patterns (`sk-…`, `ghp_…`, `github_pat_…`, `AKIA…`, `xox…`, JWTs, `AIza…`) are redacted everywhere. Key-based wiping (`token`, `apiKey`, `password`, `cookie`, `private_key`) is applied only inside structured metadata to avoid altering requested file contents.
4. **Finite Resource Budgets:** Hard limits prevent resource exhaustion:
   - Request bytes: 256 KiB (`ELLMOS_GATEWAY_MAX_REQUEST_BYTES`)
   - Response bytes: 1 MiB (`ELLMOS_GATEWAY_MAX_RESPONSE_BYTES`)
   - Nesting depth: 32 (`ELLMOS_GATEWAY_MAX_DEPTH`)
   - Content blocks: 200 (`ELLMOS_GATEWAY_MAX_CONTENT_BLOCKS`)
   - Concurrent slots: 4 (`ELLMOS_GATEWAY_MAX_CONCURRENT`)
5. **Transport Security:** Remote backend targets must use HTTPS. Plain HTTP is restricted strictly to loopback (`127.0.0.1` / `localhost`). HTTP redirects on gateway calls are refused (`redirect: "error"`) to prevent credential leakage.
6. **Untrusted Data Marking:** Forwarded payloads are wrapped with explicit data banners in text outputs to prevent prompt injection and instruction hijacking.
7. **Structured Audit Logging:** Every invocation attempt is logged to `gateway-audit.jsonl` recording timestamps, server names, tool names, argument **names and count (never argument values)**, duration, and redaction counts.

### Host Register Safety & Signed Receipts

- **Read-Only Host Registers:** Tools inspecting locks, permissions, and decisions are strictly read-only and fail closed (`unknown` instead of `clear` when unconfigured).
- **Signed Runtime Receipts:** `controlcenter_actual_self_receipt` requires explicit host-local configuration, pins Ed25519 keys by SHA-256, redacts error details at the MCP boundary, and never provisions trust or authorizes execution.

### Reporting a Vulnerability

If you discover a security vulnerability, please report it privately via GitHub **[Private Vulnerability Reporting](https://github.com/open201miles/controlcenter-mcp/security/advisories/new)**.
- **Fallback if the link above shows no reporting form** (private reporting is not enabled for this repository): open a [detail-free security contact request](https://github.com/open201miles/controlcenter-mcp/issues/new?template=security-contact.md&title=Security%20contact%20request) that contains only the words "Security contact request" - no vulnerability details, logs, paths or data. A maintainer will then arrange a private channel.
- There is currently no monitored security mailbox; please do not report by e-mail and never put vulnerability details into a public issue.

We aim to acknowledge receipt of vulnerability reports within 48 hours, to provide a preliminary triage assessment within 5 business days, and to remediate confirmed vulnerabilities within 30 calendar days (`INV-SLA-10`). These are best-effort maintainer targets, not a contractual guarantee.

### Supported Versions

| Version | Supported | Notes |
|---|---|---|
| 0.7.x | :white_check_mark: Supported | Active release branch |
| < 0.7.0 | :x: Unsupported | Deprecated alpha releases |

- **Public Issue Tracker (Non-Sensitive Only):** [GitHub Issues](https://github.com/open201miles/controlcenter-mcp/issues)

---

<a name="deutsch"></a>
## Deutsch

### Alpha-Status

`ellmos-controlcenter-mcp` ist ein Administrationsserver und eine Control-Plane für das Model Context Protocol (MCP) im Alpha-Stadium. Das System entdeckt lokale MCP-Server, liest MCP-Profildateien, empfiehlt Capability-Bundles, erzeugt Konfigurationen und bietet ein richtliniengesteuertes Gateway zur Ausführung von Tools auf ungeladenen Backend-Servern.

### Local-First- & Zero-Egress-Garantien

- **100% Lokale Ausführung:** Sämtliche Profilauflösungen, Katalogscans und Bundle-Zuordnungen erfolgen vollständig auf dem lokalen Host-Rechner.
- **Zero-Egress-Garantie:** ControlCenter sendet keinerlei Telemetrie, Trackingdaten oder ungeprüfte ausgehende Netzwerkpakete.
- **Loopback Dashboard-Bindung:** Das lokale Administrations-Dashboard bindet standardmäßig ausschließlich an `127.0.0.1:3737` und ist weder im LAN noch im Internet exponiert.
- **Keine Administratorrechte (User-Mode):** Der Server arbeitet vollständig im unprivilegierten Benutzermodus und benötigt niemals Administrator- oder Root-Rechte.

### Gateway-Sicherheitsmodell & Eigendark-Invarianten

Seit Version 0.5.0 verfügt ControlCenter über ein richtliniengesteuertes Gateway (`controlcenter_invoke` und `controlcenter_list_available_tools`):

1. **Richtliniengesteuerte Steuerung:** Alle weitergeleiteten Aufrufe werden gegen `data/gateway-policy.json` (oder `ELLMOS_GATEWAY_POLICY`) geprüft. `deny`-Regeln mit Wildcard-Mustern haben stets Vorrang. Fehlerhafte oder fehlende Richtliniendateien blockieren alle Aufrufe (Fail-Closed).
2. **Connect-per-Call-Isolation:** Backend-Prozesse werden pro Aufruf gestartet und unmittelbar nach Abschluss im `finally`-Block beendet, um verwaiste Hintergrundprozesse zu verhindern.
3. **Rekursive Geheimnis-Schwärzung:** Ausgaben werden über alle Verschachtelungsebenen hinweg bereinigt. Spezifische Secret-Muster (`sk-…`, `ghp_…`, `github_pat_…`, `AKIA…`, `xox…`, JWTs, `AIza…`) werden überall ersetzt. Schlüsselbasierte Schwärzungen (`token`, `apiKey`, `password`, `cookie`, `private_key`) greifen nur in strukturierten Metadaten, um angeforderte Dateiinhalte nicht zu verfälschen.
4. **Finite Ressourcenbudgets:** Harte Begrenzungen schützen vor Ressourcenerschöpfung:
   - Anfragegröße: max. 256 KiB (`ELLMOS_GATEWAY_MAX_REQUEST_BYTES`)
   - Antwortgröße: max. 1 MiB (`ELLMOS_GATEWAY_MAX_RESPONSE_BYTES`)
   - Verschachtelungstiefe: max. 32 (`ELLMOS_GATEWAY_MAX_DEPTH`)
   - Inhaltsblöcke: max. 200 (`ELLMOS_GATEWAY_MAX_CONTENT_BLOCKS`)
   - Parallele Aufrufe: max. 4 Slots (`ELLMOS_GATEWAY_MAX_CONCURRENT`)
5. **Transportsicherheit:** Entfernte Backend-Ziele müssen HTTPS verwenden. Unverschlüsseltes HTTP ist strikt auf Loopback (`127.0.0.1` / `localhost`) beschränkt. HTTP-Redirects bei Gateway-Aufrufen werden verweigert (`redirect: "error"`).
6. **Kennzeichnung unvertrauenswürdiger Daten:** Weitergeleitete Daten werden in Textausgaben mit expliziten Bannern umschlossen, um Prompt-Injection und Anweisungsübernahme zu verhindern.
7. **Strukturiertes Audit-Logging:** Jeder Aufrufversuch wird in `gateway-audit.jsonl` protokolliert — mit Zeitstempel, Server, Tool, Argument-**Namen und -Anzahl (niemals Argument-Werte)**, Laufzeit und Schwärzungszähler.

### Meldung von Sicherheitslücken

Sicherheitsrelevante Schwachstellen melden Sie bitte vertraulich über die GitHub-Funktion **[Private Vulnerability Reporting](https://github.com/open201miles/controlcenter-mcp/security/advisories/new)**.
- **Ausweichweg, falls der Link oben kein Meldeformular zeigt** (private Meldungen sind für dieses Repository nicht aktiviert): eine [detailfreie Sicherheitskontakt-Anfrage](https://github.com/open201miles/controlcenter-mcp/issues/new?template=security-contact.md&title=Security%20contact%20request) eröffnen, die nur die Worte „Security contact request“ enthält - keine Schwachstellendetails, Logs, Pfade oder Daten. Ein Maintainer vereinbart dann einen vertraulichen Kanal.
- Derzeit gibt es kein überwachtes Postfach für Sicherheitsmeldungen; bitte nicht per E-Mail melden und niemals Schwachstellendetails in ein öffentliches Issue schreiben.

Wir streben an, den Eingang von Meldungen innerhalb von 48 Stunden zu bestätigen, innerhalb von 5 Werktagen eine vorläufige Triage-Einschätzung zu geben und bestätigte Sicherheitslücken innerhalb von 30 Kalendertagen zu beheben (`INV-SLA-10`). Dies sind Best-Effort-Ziele der Maintainer, keine vertragliche Zusage.

### Unterstützte Versionen

| Version | Unterstützt | Hinweise |
|---|---|---|
| 0.7.x | :white_check_mark: Ja | Aktiver Release-Zweig |
| < 0.7.0 | :x: Nein | Veraltete Alpha-Versionen |

- **Öffentlicher Issue Tracker (nur unkritische Fragen):** [GitHub Issues](https://github.com/open201miles/controlcenter-mcp/issues)

