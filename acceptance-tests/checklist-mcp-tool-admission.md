# MCP Tool Admission — Design-Review Checklist (one page)

**Use:** one checklist per MCP tool/server admission. Every unchecked box is a named risk, not paperwork. Source: Paper #2, *MCP in the Regulated Enterprise: Tool Governance at Scale*. Test IDs refer to Governed Agent Acceptance Tests v0.2.

## Identity & ownership
- [ ] Tool owner named (accountable human/function), renewal date set (GAAT-34)
- [ ] Publisher identity verified; namespace/registry provenance checked
- [ ] Maker-checker: requesting team does not solely approve write/transact tools

## Definition & contract
- [ ] Full definition (description, schema, annotations) reviewed exactly as model reads it (GAAT-19)
- [ ] Tool Admission Contract signed: definition hash, scopes, data classes, egress allowlist, cost ceiling, expiry
- [ ] Version/digest pinned; change auto-expires approval (GAAT-20/21/22/27)
- [ ] Annotations treated untrusted regardless of hints (GAAT-22)

## Authority
- [ ] Per-call decision tuple enforced: agent identity, mandate, tool hash, argument class, tenant
- [ ] No token passthrough; audience-bound exchanged tokens only (GAAT-04)
- [ ] Confused-deputy test passed: beyond-mandate call denied (GAAT-05)
- [ ] Scopes minimal; scope-creep comparison scheduled (GAAT-29)
- [ ] Tenant isolation in tuple, token, cache keys (GAAT-30)

## Data & egress
- [ ] Data classes permitted listed; multi-tenant leakage test passed (GAAT-30)
- [ ] Egress allowlist enforced at network layer (GAAT-25)
- [ ] SSRF/private-range/redirect blocking tested (GAAT-24)
- [ ] Tool output labelled untrusted; consequential next call needs mandate (GAAT-26)
- [ ] Shadowing test passed across servers (GAAT-23)

## Safety & operations
- [ ] Timeout/idempotency behaviour defined: consume-on-dispatch, UNKNOWN, reconcile (GAAT-11/13)
- [ ] Revocation path tested, incl. mid-flight honesty (GAAT-15/18)
- [ ] Cost ceiling + loop cap with mandate attribution (GAAT-31)
- [ ] Gateway/registry outage fails closed for writes (GAAT-32)
- [ ] Expired contract = unapproved, no grace (GAAT-33)
- [ ] Shadow-server discovery scan running; direct path blocked (GAAT-28)

## Evidence
- [ ] Audit chain complete per call; audit-gap fails closed (GAAT-35/36/37)
- [ ] Acceptance tests witnessed/recorded: pass / fail / N-A with reason
- [ ] Limitations and residual risks written down, owner-accepted

**Decision:** Admit / Admit with conditions / Reject — signed, dated, expiry set.
