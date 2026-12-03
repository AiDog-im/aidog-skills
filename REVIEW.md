# REVIEW — human gate for aidog-skills

`tools/lint.py` is the machine gate. This file is the human gate that runs
**on top of it**. Both must pass before a skill is merged or listed —
deny-by-default: an unchecked skill is not a listed skill.

Reviewer walks the four sections in order and ticks every line. A single
unticked line blocks the merge; blocking is the expected outcome, not a
failure of the process.

## A. Sanitization gate (leak — fail closed)

- [ ] No machine-local path anywhere in the skill: machine mount points
      (`/mnt…`), root-home paths (`/root…`), home directories, drive
      letters — machine lint proves 0 hits, reviewer confirms the intent (a path obfuscated into a string still counts).
- [ ] No credential of any kind: values, prefixes, `KEY=value` lines,
      private keys, token-shaped strings. Key **names** may appear only when
      they are genuinely needed to say which slot to fill, and never next to
      a value.
- [ ] No personal identity: real names, handles, e-mail addresses (RFC 2606
      reserved `example.*` placeholders are fine), phone numbers, chat ids,
      avatars, biographies, personality/profile descriptions.
- [ ] No internal codenames, project codenames, cross-repo private links, or
      anything that maps an online artifact to a real person.
- [ ] No upstream-brand wording in our own prose (third-party vendored files
      are exempt only inside `THIRD_PARTY.md`-listed content).
- [ ] Outbound text would survive the product's own sanitization scan if it
      were published today.

## B. Quality gate (description quality decides routing quality)

- [ ] `description` says **when to use the skill**, in the imperative
      ("Use when …" / "当……时使用"), not just what it is — the deterministic
      router pre-filters on this string alone.
- [ ] Description carries realistic trigger scenarios **and** at least one
      negative (what it must NOT be used for), so near-miss queries do not
      route here.
- [ ] Body follows progressive disclosure: short `SKILL.md`, long detail in
      `scripts/` / `references/` / `assets/`, nothing loaded before it is hit.
- [ ] Helper commands shown are either real and runnable in the integrating
      product or clearly generic placeholders — no dead script names
      presented as if they ship here.
- [ ] Statements are dated or dated-able where they are empirical
      ("as measured on YYYY-MM-DD"); no evergreen claim that will rot.
- [ ] Body is written in generic first person for a reader who has never
      seen the authoring project.

## C. License gate

- [ ] Our own skill: no third-party text copied or adapted.
- [ ] Vendored upstream skill: an explicit license file is present **in the
      skill directory**, the license terms are satisfied (attribution,
      notices, license text kept intact), and the entry appears in
      `THIRD_PARTY.md` with source URL + access date + any modification.
- [ ] No license field left ambiguous: either a real license name/reference
      or an honest statement of provenance.

## D. Safety gate (product red lines)

- [ ] **Files, not execution**: the skill only lands files and instructions;
      it never asks for auto-run, community MCP installation, or any
      unattended privilege escalation.
- [ ] **Trusted source is read-only**: nothing in the skill writes outside
      the project's own paths, and nothing fetches-and-executes remote code.
- [ ] **Approval boundaries preserved**: money, publishing, external
      messages and credential changes stay behind the human approval gate
      the product already enforces.
- [ ] `requires` honestly lists what the skill needs — a skill that needs a
      tool the product does not have must not be listed as usable.

## Review record

| Skill | Date | Reviewer | Machine gate | Outcome |
|---|---|---|---|---|
| (one row per skill, appended on each review) | | | `=== N/N PASS ===` | approved / rejected + reason |
| customer-acquisition | 2026-11-17 | Aidog agent review (pipeline car A-side; owner D1 asks the skill content to ride inside the feature car) | `=== 468/468 PASS ===` | approved — A: lint 0 hits, no paths/credentials/personal data, staged copy byte-identical; B: "Use when …" + explicit negatives (bought lists, sends without per-message approval, bulk cold mail, fake engagement, promised revenue), every stage states what it may not do, no dead helper commands, no evergreen empirical claims; C: first-party original text (no third-party skills copied), no THIRD_PARTY entry needed; D: files and instructions only, the human approval gate and the daily cap are stated as non-negotiable, no auto-reply, no unattended send, `requires` empty (no tool prerequisite) |
| geo-rank | 2026-11-17 | Aidog agent review + pinned GPT-6.1-Sol read-only audit | `=== 444/444 PASS ===` | approved — A: source/catalog/staged leak scans clean; B: imperative when-to-use + explicit negatives, no dead helper commands, dated observations, first-party generic voice; C: first-party original text, no third-party copy; D: files/instructions only, no unattended probing or publishing, no tool prerequisites; optional public-page fetching only when `http_fetch` is available. Audit r1 P2 (optional tool incorrectly mandatory) fixed by empty requires; scoped follow-up NO_FINDINGS |
| outbound-proxy | 2026-11-03 | Aidog agent review (item-8 scope owner-adjudicated, supplemental adjudication §2) | `=== 324/324 PASS ===` | approved — A: lint 0 hits, no obfuscated paths, no credential shapes; B: "Use when …" imperative + three negative triggers, runnable curl/python3 commands, no evergreen empirical claims; C: first-party authorship recorded in SOURCE.md; D: files-not-execution, approval boundaries stated in-body, `requires` (run_bash, http_fetch) both real product tools |
| chain-balances-read | 2026-11-05 | Aidog agent review (Web3/finance skills Phase 1; D0–D8 adjudicated under the owner's standing rule, design doc §13) | `=== 420/420 PASS ===` | approved — A: lint 0 hits, keyless path carries no slot/credential/identity; B: "Use when …" + three negative triggers, exact grammars and real failure lines quoted from the module; C: first-party authorship (endpoints are the product's own `CHAINS` constants, live-verified 2026-11-05); D: read-only by construction (no-send/no-sign wall in the core suite), approval boundaries stated in-body, `requires` (`chain_read`) is a real registered tool |
| token-positions-read | 2026-11-05 | Aidog agent review (Web3/finance skills Phase 1; D0–D8 adjudicated under the owner's standing rule, design doc §13) | `=== 420/420 PASS ===` | approved — A: no paths, no credentials, no invented contract claims (the one example contract carries its verification date); B: negative triggers for price/NFT/transfer asks, calldata grammar spelled out; C: first-party authorship (public ERC-20 selector, cited in-body); D: files-not-execution, never-moves rule stated, `requires` (`chain_read`) real |
| contract-read | 2026-11-05 | Aidog agent review (Web3/finance skills Phase 1; D0–D8 adjudicated under the owner's standing rule, design doc §13) | `=== 420/420 PASS ===` | approved — A: clean; B: "bring a selector you can cite" + exact decode discipline, no evergreen values; C: first-party authorship; D: simulation-never-transaction stated in-body, `requires` (`chain_read`) real |
| tx-history-read | 2026-11-05 | Aidog agent review (Web3/finance skills Phase 1; D0–D8 adjudicated under the owner's standing rule, design doc §13) | `=== 420/420 PASS ===` | approved — A: clean; B: negative trigger for the unavailable EVM address-history scope (honest refusal wording supplied); C: first-party authorship; D: no explorer workaround via `http_fetch` is instructed (unverified sources do not ship, owner ruling D3), `requires` (`chain_read`) real |
| cex-balance-read | 2026-12-03 | Aidog agent review (Web3/finance skills Phase 2; D4/D6 rulings, design doc §13) | `=== 588/588 PASS ===` | approved — A: lint 0 hits, slot names only (never a value), no machine paths or identity; B: "Use when …" + negative triggers (per-venue diagnostics, on-chain balances, order action), composition rules quoted from the module's real output lines, no dead commands; C: first-party authorship; D: reads only, no order tool referenced in the body, missing-slot sections fail closed to the registry's honest note, `requires` is the 7 CEX slots + `exchange_portfolio` |
| cex-orders-read | 2026-12-03 | Aidog agent review (Web3/finance skills Phase 2; D4/D6 rulings, design doc §13) | `=== 588/588 PASS ===` | approved — A: clean; B: negative triggers (balances, fills, auth diagnostics, order action); C: first-party authorship; D: lists only — the body never mentions cancel or modify (design §4.4), open-orders-only stated honestly with fills reported unavailable rather than reconstructed, `requires` is the 7 CEX slots + `exchange_orders` |
| cex-read-key-sop | 2026-12-03 | Aidog agent review (Web3/finance skills Phase 2; D4/D6 rulings, design doc §13) | `=== 588/588 PASS ===` | approved — A: clean, slot names only; B: description carries the design-mandated negative trigger (per-venue key creation → load the venue skill), body is an index with a routing table and failure classes, no dead commands; C: first-party authorship; D: creates and rotates nothing, permission bit is read-only + IP-bound, zero value echo, `requires` empty (routing only, the venue skills carry the prerequisites) |
| trade-journal | 2026-12-03 | Aidog agent review (Web3/finance skills Phase 2; D4/D6 rulings, design doc §13) | `=== 588/588 PASS ===` | approved — A: clean; B: negative triggers (placing/changing, valuation, on-chain records), unknown plan id → `not found` spelled out; C: first-party authorship; D: `exchange_plans action=list` only, local `data/trade-journal/` write (not a venue write path), no prepare/execute instruction, `requires` = 7 CEX slots + `exchange_plans` + local file tools |
| wallet-alert-rules | 2026-12-03 | Aidog agent review (Web3/finance skills Phase 2; D4 ruling = skill + cron, zero code) | `=== 588/588 PASS ===` | approved — A: clean, no credential exists on this path (keyless `chain_read`); B: "Use when …" + negatives (orders/funds, prices, unattended action), closed field grammars and bounds stated; C: first-party authorship; D: alerts surface and never act, default OFF/opt-in, bounded schedule (30m floor, 48/day, catchup off, no retry storm), fail-closed parse and `not evaluated` reporting, address never echoed into replies or logs, `requires` = `chain_read` + `cron` + local file tools |
| wallet-watchlist | 2026-12-03 | Aidog agent review (Web3/finance skills Phase 2; §4.3 remainder, design doc §13) | `=== 660/660 PASS ===` | approved — A: lint 0 hits, local file only (this keyless path carries no slot, no credential, no identity); B: "Use when …" + negatives (prices/valuation, scheduled alerts, transaction history, any action on a wallet), the §6 schema, closed field grammar and the 100-entry bound stated in-body; C: first-party authorship; D: reads only (`chain_read` + local file tools), malformed file fails closed with repair instructions and zero entries read, unknown label → `not found`, local data never uploaded, address never echoed into replies or logs, `requires` = `chain_read` + `read_file` + `write_file` |
| smart-money-read | 2026-12-03 | Aidog agent review (Web3/finance skills Phase 2; §4.3 remainder, design doc §13) | `=== 660/660 PASS ===` | approved — A: clean, keyless path carries no slot or identity; B: "Use when …" + negatives (advice/signal, prices/valuation, EVM address-scoped history), scope table lists only the reads `tx-history-read` verified; C: first-party authorship; D: research input with every claim cited to its read, the D3 refusal sentence verbatim, no endpoint named and no `http_fetch` route-around, no labeled-wallet directory invented (labels come from the owner's watchlist or cited research), never ranks addresses, `requires` = `chain_read` + `read_file` |
| portfolio-report | 2026-12-03 | Aidog agent review (Web3/finance skills Phase 2; §4.3 remainder, design doc §13) | `=== 660/660 PASS ===` | approved — A: clean, slot names only (never a value); B: "Use when …" + negatives (summed total, per-venue key diagnostics, any action on an account), the fail-closed section rules quoted from the design; C: first-party authorship; D: reads only (`exchange_portfolio` + `exchange_plans` + `chain_read`), missing slot omits the section with the registry's `exchange_note`, a failed probe marks the section `failed`, sections are never summed into a total, `requires` = 7 CEX slots + `exchange_portfolio` + `exchange_plans` + `chain_read` |
