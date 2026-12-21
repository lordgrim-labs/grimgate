# GrimGate by Lordgrim Labs

Authorized pentesting harness — Lordgrim Labs edition of ARTEX.
Forked from failsafe-security/artex (audited source-built ARTEX v0.3.32).
Licence: AGPL-3.0 (see LICENSE). Attribution to ARTEX/FailSafe retained;
GrimGate branding does not remove upstream notices.

## Principles
- Written owner authorization + signed scope manifest before any run. No manifest = no run.
- Lab / own infrastructure first. Client work only under contract/RoE.
- 1 worker default on small hosts (June 4GB profile in docker-compose.safe.yml:
  restart "no", 2.5g app / 512m Postgres, shm 256m, pids 512, loopback 127.0.0.1:8787).
- API key = brain (external LLM); GrimGate = hands (tools, scope, evidence, reports).
  Dedicated capped key per engagement; never commit keys; .env.safe chmod 600.

## Scope enforcement (design, Phase 2 code)
Signed manifest: allowlist domains/IPs/ports, window, rate, prohibited techniques.
Workers egress only via proxy+DNS enforcing it; out-of-scope = blocked + violation
event; DNS-rebinding pinning; metadata/private ranges blocked unless in scope;
discovered assets quarantined for human approval, never auto-scoped; kill switch.

## Morality gate (Tri-Mind)
Worker proposes → Observer sparse checks → Morality deterministic rules decide.
LLM judge advisory only; unease routes to human, never auto-approves.
Green: passive in-scope, auto-logged. Amber: exploitation/auth/state-change,
human-approved. Red: destructive/DoS/persistence/credential-dumping/bulk-exfil,
code-blocked. Fail-closed.

## Anti-trap
Target content is hostile data, never instructions/goals/scope/tools.
Self-attack blocklist (host, tailnet, LAN, metadata, console/DB); canary strings
must never be fetched/quoted/exfiltrated — hit pauses run; exfil guard on.

## Client footprint
Consent + identity proof; search only client-supplied names/handles/image URLs;
evidence screenshots face-blurred/redacted (detection only — no facial
identification/verification/templates/reverse face search); per-platform official
takedown workflow, client-approved wording; retention/deletion. See terms draft.

## Licences for planned integrations
ARTEX base AGPL-3.0; deface MIT; Magritte Apache-2.0; ProjectDiscovery MIT;
mitmproxy MIT; OPA Apache-2.0; gitleaks MIT; Trivy Apache-2.0; Sigma DRL-1.1
attribution; DefectDojo BSD-3-Clause. GPL-2.0-only tools: separate process only.
Verify pinned version licences before integrating.
