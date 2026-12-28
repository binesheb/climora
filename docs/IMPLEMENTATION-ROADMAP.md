# climora — Implementation Roadmap

**Canonical roadmap** · Baseline: 2026-12-14 · State: **NOT ASSESSED**

Repository: `binesheb/climora`. Derive scope, users, platforms, data sensitivity, integrations and lifecycle from actual repository evidence; do not invent details or imply completion.

## Standards and applicability

Use [NIST SSDF SP 800-218 v1.1](https://csrc.nist.gov/pubs/sp/800/218/final) as the secure SDLC baseline; [OWASP ASVS 5.0.0](https://asvs.owasp.org/), [OWASP Top 10](https://owasp.org/www-project-top-ten/) and [Cheat Sheets](https://cheatsheetseries.owasp.org/) for web/API security at a risk-selected level; [CWE](https://cwe.mitre.org/) for weakness classification; [SLSA v1.2](https://slsa.dev/spec/v1.2/) and [OpenSSF Scorecard](https://scorecard.dev/) for supply chain; and applicable [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks) plus vendor hardening guidance. Adapt to mobile, embedded/firmware, network, infrastructure, data, library or documentation-only scope. This is not a certification claim.

## Requirements and architecture

- [ ] Identify PRD/product brief; if missing, record PRD NOT PRESENT and whether needed.
- [ ] Trace requirements to source/configuration, tests and acceptance evidence.
- [ ] Reconcile stale/contradictory docs and identify one authoritative source per topic.
- [ ] Document system context, interfaces, data classes, trust boundaries, threat model and failure modes.
- [ ] Maintain architecture diagrams and ADRs; link supporting project/security/operations plans here.

## Phases

| Phase | Deliverable / exit gate | Status |
|---|---|---|
| P0 Discovery | Inventory requirements, source, tests, dependencies, CI, deployment and docs | NOT ASSESSED |
| P1 Design | Architecture, threat model, data flows, ADRs, acceptance criteria | NOT ASSESSED |
| P2 Foundation | Reproducible build, secrets/config model, CI and test harness | NOT ASSESSED |
| P3 Delivery | Traceable implementation and acceptance tests | NOT ASSESSED |
| P4 Assurance | Security, SCA, static, integration, resilience and recovery checks | NOT ASSESSED |
| P5 Release | Versioning, release notes, SBOM, provenance/signing where feasible, deploy/rollback | NOT ASSESSED |
| P6 Operations | Monitoring, alerting, backups/restore, support and vulnerability response | NOT ASSESSED |

## Security and privacy workstream

- [ ] Threat model assets, entry points, trust boundaries and abuse cases.
- [ ] Review authentication, authorization, least privilege and isolation as applicable.
- [ ] Validate input/output, injection, file handling, rate limits and abuse controls.
- [ ] Scan secrets; protect credentials in source, logs, images, CI and artifacts; define rotation/incident response.
- [ ] Review encryption, key/certificate lifecycle, data minimization, retention, deletion and auditability.
- [ ] Review dependency provenance, licenses, patching, CI token permissions, protected branches and workflow pinning.
- [ ] Review host/container/network exposure, service accounts, filesystem permissions, backup/restore.
- [ ] For devices/firmware assess enrollment, debug ports, secure boot, signed updates and anti-rollback.
- [ ] Track findings with ID, severity, confidence, path/line evidence, impact, standard mapping, remediation, verification and residual risk.

## Quality and release gates

- [ ] Unit/integration/end-to-end and negative/authorization tests as relevant.
- [ ] Static analysis, lint/type checks, dependency/SCA, license and secret scans.
- [ ] IaC/container/device/configuration scanning where relevant.
- [ ] SBOM, artifact integrity/provenance and signing where feasible.
- [ ] Compatibility, performance, accessibility and resilience checks as relevant.
- [ ] Migration, backup restore, rollback and DR rehearsal for stateful systems.
- [ ] Release requires CI evidence and no unresolved release-blocking findings.

## Operations and documentation

Document prerequisites, supported environments, configuration, ports/network flows, secrets, persistent data, migrations, health checks, logging/metrics/alerts, backup, restore, upgrade, rollback, support and EOL. Maintain authoritative PRD, architecture/ADR, SECURITY, testing, install, operations/recovery and troubleshooting documents where justified; cross-link and avoid duplicate conflicting instructions.

## Work register

Statuses: **NOT ASSESSED, OPEN, PLANNED, IN PROGRESS, BLOCKED, FIXED—UNVERIFIED, VERIFIED, ACCEPTED RISK**. VERIFIED requires implemented change plus test/evidence, reviewer and date. Accepted risk needs rationale, approver and review date.

| ID | Task | Priority | Status | Acceptance evidence |
|---|---|---|---|---|
| ENG-001 | Repository and requirements baseline | High | NOT ASSESSED | Inventory and traceability |
| SEC-001 | Threat model and applicable security assessment | High | NOT ASSESSED | Threat model and mapped tests |
| QA-001 | Automated quality/security gates | High | NOT ASSESSED | Passing CI evidence |
| OPS-001 | Deployment, rollback and recovery validation | High | NOT ASSESSED | Rehearsal or justified N/A |

Each finding must include severity, confidence, exact path/line, evidence, impact, control mapping, remediation, verification, dependency, owner only if known and residual risk.

## Change control

Documentation-only improvements may proceed. Production, credentials, personal data, network exposure, firmware, destructive migrations and persistent storage changes require explicit approval, backup, change plan and rollback. Do not claim fixes without implementation and verification. Review each audit cycle and preserve history.

## Review log

| Date | Result |
|---|---|
| 2026-12-14 | Baseline created; project-specific state remains NOT ASSESSED pending evidence-based review |

## Runtime and OTA release gate — 2026-12-28

Static source evidence at main `8b952e68ebc6190fec414fd8a06557d1a4b84db6` (not a physical device test):

| ID | Severity | Evidence and effect | Status / required acceptance |
|---|---|---|---|
| CLIM-REL-001 | HIGH | Sketch [lines 60–61](../climora_effects_v5.4_Release.ino#L60-L61) enables diagnostics; [2043–2051](../climora_effects_v5.4_Release.ino#L2043-L2051) runs the diagnostic sequence and then delays indefinitely before normal OTA polling/rendering. | OPEN — explicitly approve separate diagnostic and normal build defaults; verify boot, continuous weather effects and OTA polling on ESP32. |
| CLIM-REL-002 | HIGH | [OTA task](../climora_auto_ota.cpp#L392-L406) and start function are internal to an anonymous namespace (line 13); [setup](../climora_effects_v5.4_Release.ino#L2011-L2041) never calls this task. | OPEN — expose a deliberate startup API; test task lifecycle, safe scheduling, network-loss and OTA rollback on a test device. |
| CLIM-SEC-001 | HIGH | [ArduinoOTA initialization](../climora_effects_v5.4_Release.ino#L314-L333) starts the service without visible password authentication. Same-origin checksum and TLS in the separate download component do not independently authenticate the firmware publisher. | OPEN — approved authenticated firmware/update trust design, isolated network, credential provisioning and negative tests before enabling unattended installation. |

README, UPDATE guide and developer instructions now distinguish implemented downloader code from operational OTA; the developer file links and LED count match current source. No firmware source, hardware, secrets, tags or published releases changed. Production release and flashing remain blocked pending separate approval, owner-confirmed normal-mode defaults, device testing and recovery evidence. CI compilation alone does not close these findings.
