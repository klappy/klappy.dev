---
title: "MCP Tool Surface Ceiling — Three Tools by Default, Four at Most"
kind: canon
tier: 1
status: proposed
date: 2026-09-02
audience: [builders, agents]
tags: [mcp, constraints, tool-surface, vodka-architecture]
see_also:
  - klappy://canon/methods/reframe-before-trimming
  - klappy://canon/patterns/docs-proxy-canon-as-tool
  - klappy://docs/promotions/P0006-vodka-boundary-enumeration-as-spec-convention
  - klappy://canon/principles/mcp-as-universal-interface
  - klappy://canon/meta/enforceable-policy-anatomy
  - klappy://canon/constraints/policy-precedes-build
  - klappy://canon/constraints/telemetry-governance
---

# MCP Tool Surface Ceiling — Three Tools by Default, Four at Most

> An MCP server exposes at most four tools, and by default three: `docs` (the
> server explains itself and its domain, live), `execute` (one verb that routes
> to the capability underneath — an API, a CLI, a schema), and `telemetry` (the
> same numbers the maintainer sees). A fourth tool needs a written reason. A
> fifth is a frame error, not a feature.

## WHAT — The Rule, Precisely

1. **Default surface is three.** `docs`, `execute`, `telemetry`. Names may vary
   by domain; roles may not.
2. **Ceiling is four.** The fourth tool is admitted only when a written reason
   in the server's spec says why `execute` cannot carry it.
3. **The underlying capability's breadth lives in `execute`'s parameters and
   in `docs`, never in the tool list.** A 300-endpoint API is one `execute`
   tool with a `path`, a `method`, and a `body` — and a `docs` tool that serves
   the live reference so the caller can find the path.
4. **`docs` serves live documentation**, fetched at call time from the source
   of truth (the upstream API's own reference, the sibling canon), never a
   bundled snapshot that can rot.

## WHAT — The Execute Contract (amended 2026-12-11)

Collapsing the surface into one `execute` verb hides the real operation inside
the arguments. Every record and every check must pull it back out. These
three rules apply to every server that adopts this surface.

5. **The action name is a first-class field everywhere a call is recorded.**
   Telemetry rows (every channel: the sampled mirror and the channel of
   record), logs, and traces carry the routed action (`search`, `get`,
   `time`, ...) in its own named field, next to the tool name. A legacy or
   alias tool name that routes into `execute` records the action it routed
   to. A call that is rejected before it runs is recorded too, with its
   action and an error outcome. Permissions, rate limits and dashboards key
   on that field, never on parsing the arguments again.
6. **Each action's input is validated strictly against that action's own
   schema before it runs.** The schema is the same one `docs {capability}`
   serves, so the check and the documentation cannot drift. Wrong types,
   missing required fields, and fields that belong to a different action are
   rejected. Fields that apply to every action (for example a trace opt-in or
   conversation state) are declared once and accepted everywhere. Use a
   community-maintained schema library (Zod, or the server's existing
   validator); never a hand-rolled checker. MCP SDKs validate before the
   handler runs and silently drop unknown keys, so the server must check the
   raw arguments itself while still advertising the real schema in
   `tools/list`. Three narrow allowances, each reported in the response
   rather than silent: the shared primary `input` sent to an action that
   takes none is ignored (older unified tools required it on every call);
   legacy tool names in their deprecation window drop unknown fields instead
   of rejecting them, as they did before; and an operator switch may relax
   rule 6 to drop-and-report during a migration. Strict is the default.
7. **A rejection names the action and points back to the docs.** The error
   says which action was called, lists each field and what is wrong with it,
   and gives the exact `docs {capability: "<action>"}` call that returns the
   schema. The result is flagged as an error (`isError: true` in MCP), so
   clients and telemetry both see a failure, not a success with odd content.

## WHY — Rationale and the Motivating Failure

Tool lists are the agent's first read of a server. Every tool is a decision the
caller has to make before doing anything, and a decision the model has to hold
in context for the whole session. Servers that mirror an upstream API's
endpoint list one-tool-per-endpoint push the upstream's whole shape into the
model's working set — seventeen domain-leaking tools where six clean ones did
the same work (`klappy://writings/reverse-engineer-the-future`). The failure is
not the count; it is the frame the count implies
(`klappy://canon/methods/reframe-before-trimming`). Fixing the frame to
"explain, act, observe" makes the trim mechanical.

The Execute Contract exists because of a real regression. On 2026-12-11,
oddkit 0.31.0 moved every capability under `execute`, and legacy calls were
all logged as tool name `oddkit`: the per-action breakdown the maintainer
relies on disappeared overnight (fixed in klappy/oddkit#250). The cause was
structural, not a typo: once one verb carries every operation, anything that
keys on the tool name sees one bucket. Naming the action as its own field
removes the whole class of bug. Strict per-action validation is the same idea
on the input side: a single permissive schema for every action accepts
arguments that the chosen action silently ignores, so a caller's mistake
looks like a success.

## ENFORCEMENT — The Named Enforcer, Honestly Graded

Spec review. A server spec that lists more than four tools is returned with
this constraint cited. Grade: **advisory at PR time**, because nothing
mechanical counts tools yet. Promotion to a mechanical gate is queued, not
promised.

The Execute Contract (rules 5 to 7) is enforced per server by tests in that
server's repo: one test that every recorded row carries the action, and one
that a wrong-action field, a wrong type and a missing required field each
return an error naming the action and its `docs` call. Grade: **mechanical
where those tests exist** (oddkit first), advisory elsewhere until each
server adds them.

## SCOPE — The Governed Surface

Every MCP server published under a klappy.dev namespace or built under
vodka-architecture. Adopters outside this house are invited, not bound.

## VERIFICATION — How Compliance Is Proven

`tools/list` on the deployed server returns ≤ 4 entries. For the Execute
Contract: one `execute` call per action produces telemetry rows whose action
field equals that action; one deliberately wrong call per rule (wrong type,
missing required field, another action's field) returns `isError: true` with
the action named and the `docs {capability}` pointer present. The spec's vodka
boundary sections ("knows / does not know / is NOT") exist and are consistent
with the tool list. The server's `docs()` boarding pass cites this constraint's
URI — code points back at the policy that governs it, closing the policy-first
loop (`policy-precedes-build`).

## Retraction Condition

Retract or raise the ceiling if two servers built under it each need a fifth
tool for a reason their specs document and `execute` demonstrably cannot absorb.
One such case is a spec exception; two is evidence the frame is wrong.

## Failure Modes

- **Endpoint mirroring.** One tool per upstream route. Response: collapse into
  `execute` + `docs`.
- **Docs as a bundle.** A `docs` tool serving a snapshot copied at build time.
  Response: fetch live; cache with a TTL you can name.
- **Fourth tool without a reason.** Response: the reason goes in the spec or
  the tool goes into `execute`.
- **One bucket for every action.** Telemetry or logs record only the tool
  name, so every `execute` call looks the same. Response: record the action
  as its own field (rule 5).
- **One permissive schema for every action.** `execute` accepts any field for
  any action, and the action ignores what it does not use. Response:
  validate against the action's own schema and reject with a pointer to
  `docs` (rules 6 and 7).

## When This Does Not Apply

A server whose upstream has no coherent "execute" verb — pure event streams,
pure storage — may argue for a different trio. The argument is still written.

## See Also

Lineage: this constraint is written to the anatomy in `canon/meta/enforceable-policy-anatomy`
(klappy.dev#289) and is the kind of governing policy `canon/constraints/policy-precedes-build`
(klappy.dev#290) requires before a build opens.

`klappy://canon/methods/reframe-before-trimming` ·
`klappy://canon/patterns/docs-proxy-canon-as-tool` ·
`klappy://canon/principles/mcp-as-universal-interface` ·
`klappy://docs/promotions/P0006-vodka-boundary-enumeration-as-spec-convention`
