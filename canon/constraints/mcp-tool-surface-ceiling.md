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
   to. Each row also records the outcome of the argument check (rule 6):
   `ok`, `ignored` (the call ran, some fields were ignored) or `rejected`
   (the call did not run). A rejected call is recorded with its action; when
   the action itself was missing or unknown, the action field is empty.
   Permissions, rate limits and dashboards key on these fields, never on
   parsing the arguments again.
6. **Each action's input is checked against that action's own schema before
   it runs, and only a call the action cannot run fails.** The schema is the
   same one `docs {capability}` serves, so the check and the documentation
   cannot drift. Fields that apply to every action (for example a trace
   opt-in or conversation state) are declared once and accepted everywhere.
   - *Fails, with rule 7's error:* a missing or unknown action, a missing
     required field, or a value of the wrong type. The action cannot run as
     asked, and guessing would change what it does without saying so.
   - *Runs, with a warning:* a field the action does not take (misspelled,
     belonging to another action, or simply extra). The field is ignored,
     the call runs, and the response names each ignored field, suggests the
     declared field it most likely meant when one is close, and gives the
     `docs {capability}` call. The warning is in the structured result and
     in the human-readable text, so neither a client nor a model can miss it.
     A warning never fails the call.
   Use a community-maintained schema library (Zod, or another such library
   the server already uses); never a hand-rolled checker. MCP SDKs validate
   before the handler runs and silently drop unknown keys, so the server must
   check the raw arguments itself while still advertising the real schema in
   `tools/list`. Warn-and-run is the default for every tool name, legacy
   names included. An operator switch may make ignored fields fail instead
   (strict mode); it is off unless set, and the server reports which mode it
   runs in, in its capability index (`docs {}`). The switch may leave legacy
   names on warn-and-run for their remaining deprecation window. Either way,
   an empty or placeholder value for a shared primary field on an action that
   takes none (for example `input` on a clock action) is ignored, never
   failed: callers of the old single-tool surface had to send it.
7. **A failure names the action and points back to the docs.** The error
   says which action was called, lists each field and what is wrong with it
   (with the likely intended action or field when one is close), and gives
   the exact `docs {capability: "<action>"}` call that returns the schema.
   The result is flagged as an error (`isError: true` in MCP), so clients and
   telemetry both see a failure, not a success with odd content.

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

The Execute Contract exists because of a real regression. Once oddkit
0.31.0 moved every capability under `execute`, legacy calls were all logged
as tool name `oddkit`, and the per-action breakdown the maintainer relies on
disappeared; it was found and fixed on 2026-12-11 (klappy/oddkit#250). The cause was
structural, not a typo: once one verb carries every operation, anything that
keys on the tool name sees one bucket. Naming the action as its own field
removes the whole class of bug. Per-action checking is the same idea on the
input side: a single permissive schema for every action accepts arguments
that the chosen action silently ignores, so a caller's mistake looks like a
success. The fix is to make the mistake visible, not to break the call. The
captain's ruling on the 2026-12-11 call: ignore what is extra or misspelled,
still respond, and surface the problem in the response instead of failing.
Silence was the defect; a hard failure on a harmless extra field only trades
one cost for another.

## ENFORCEMENT — The Named Enforcer, Honestly Graded

Spec review. A server spec that lists more than four tools is returned with
this constraint cited. Grade: **advisory at PR time**, because nothing
mechanical counts tools yet. Promotion to a mechanical gate is queued, not
promised.

The Execute Contract (rules 5 to 7) is enforced per server by tests in that
server's repo: one test that every recorded row carries the action and the
argument-check outcome; one that a wrong type and a missing required field
each return an error naming the action and its `docs` call; and one that a
field the action does not take still runs and returns a warning naming the
field and the `docs` call. Grade: **mechanical
where those tests exist** (oddkit first), advisory elsewhere until each
server adds them.

## SCOPE — The Governed Surface

Every MCP server published under a klappy.dev namespace or built under
vodka-architecture. Adopters outside this house are invited, not bound.

## VERIFICATION — How Compliance Is Proven

`tools/list` on the deployed server returns ≤ 4 entries. For the Execute
Contract: one `execute` call per action produces telemetry rows whose action
field equals that action and whose argument-check field is `ok`; a
deliberately wrong type and a missing required field each return
`isError: true` with the action named and the `docs {capability}` pointer
present, recorded as `rejected`; a misspelled or foreign field returns a normal
result carrying a warning that names the field, its likely intended field, and
the same pointer, recorded as `ignored` (default mode); and the capability
index reports the mode. The spec's vodka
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
  any action, and the action silently ignores what it does not use. Response:
  check against the action's own schema; fail only what the action cannot
  run, and warn about every ignored field with its likely intended field and
  a pointer to `docs` (rules 6 and 7).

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
