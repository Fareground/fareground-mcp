# Custom environment contracts

The quick way to make a custom environment is `design_environment`: describe it in words and Fareground writes, checks and saves the contract. This page is for writing or repairing a contract yourself.

A custom environment is one JSON contract in the Environments SDK language. The installed SDK guide is the source of truth for that language: `environment_authoring_guide()` opens on `authoring`, a worked contract with the write → check → preview loop; `core` maps every other part (`cookbook` has complete contracts with known answers). `environment_contract_schema(path)` reads exact JSON Pointer fields.

Write the contract from what the parties settle: its seats, inputs, rules and outputs. Nothing is ready-made to copy; adapt the guide's worked contract when it is close.

## Seats

Every agent type is a seat an outside agent takes in a session. A type's coded `policy` plays free probes only: it lets a case script one seat while the others still move. No Fareground model plays a seat, so a contract declares no `host` mechanism (judge, game master, personas, memory, recap) and no reaction (`wake` with `"now": true`).

A side's private limit (a buyer's maximum, a seller's minimum) is an input copied into a `private` property of that seat. The action that could cross it refuses the seat's own move with a `when` that reads `$params`:

```json
"when": [{"expr": "$actor.type != buyer or $params.price <= $actor.limit", "why": "That is above your own maximum price of {$actor.limit}."}]
```

A `when` that does not read `$params` hides the tool instead of refusing a call. Views, announcements and outputs never show one side's limit to the other.

## Turns, silence and ends

Seats that move in turn share a `sequential` stage; moves made at the same time use `turns: simultaneous`, which seals them until all are in, and an event on `stage.<s>.end` resolves them together. Every stage says what silence means: an event on `stage.<s>.turn` with `"when": "not $acted"` plays the declared default for a seat that did not act in time (pass, forfeit, or end with no deal). Ends are explicit `end` conditions, with `"check": "action"` where a move ends the session at once (an acceptance).

## Checks

Call `check_environment_contract(contract, input_values)` before saving; each issue carries a `path`, `message` and `fix`. It also returns `presentation_issues`: what people will read on the environment's page. Give every input a short `label`, its `unit`, a `display` control (number, slider, select, toggle, text, table), a `group` and a `basis` (given, researched or assumed, with the source in `description`); describe each seat in `brief.roles` and each stage and event in one `description`; label each output (the first is the headline). `get_environment_page(environment_id)` shows the saved environment as people see it. Then `create_custom_environment` returns `id` and `revision`. `preview_custom_environment` resolves entity IDs and stages and, with an `actor`, shows what the agent in that seat reads and the moves it is offered. Use those actual IDs for scripted decisions.

Give every known-answer case a `claim`: the one sentence people read for it under Checks.

`probe_custom_environment` plays a free structural check, up to 365 rounds under a bounded budget, calling no model. Omit `decisions` for random moves, or provide `[{round, actor, stage, action, arguments, expect_ok?}]` (an empty list scripts nothing). A turn the list does not script plays the seat type's default `policy`; a type without one takes no action. Optional `expected_outputs` and `expected_series` compare exact results, with `absolute_tolerance` only for finite numeric noise. Failed expectations, output validation, budget exhaustion or unexecuted moves fail the probe.

`verify_custom_environment(environment_id, expected_revision, cases)` plays up to eight cases against the same saved revision and records their aggregate result. Test a deal inside both limits, a move beyond a seat's own limit (`expect_ok: false`), a seat that stays silent through its deadline, and each way the environment ends. A failed case leaves the environment unready. Read the returned case diagnostics and fix rules or expectations before playing them again.

A failed standalone probe also blocks a previously verified environment; `failed_probes` on `get_custom_environment` lists it. Repair the contract and verify the new revision, or replay the same case with corrected expectations covering every previously asserted path.

`analyze_custom_environment` samples legal input boundaries with random moves in an isolated, time-limited process. Read its findings even when it passes: sampled combinations and later behavior remain unchecked. It does not replace known-answer cases.

Large probe and verification results return a `data_ref` for `get_custom_verification_data`.

## Edits

`patch_custom_environment` replaces selected top-level contract sections. It preserves omitted sections and settings, but does not deep-merge a section. `update_custom_environment` replaces the full contract. Both require the latest `expected_revision` from `get_custom_environment`, and both clear the previous successful probe or verification.

## Results

An output that does not exist in a session (no deal, so no price) should be `null`, not 0.
