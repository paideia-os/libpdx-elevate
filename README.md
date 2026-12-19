# libpdx-elevate

paideia-os shared library: client-side elevate protocol helper.

## Purpose

PaideiaOS has no `sudo` and no setuid bit. A tool that needs to touch a
system path does not *become* privileged; it asks a broker for a
**bounded-lifetime capability**, uses it, and lets it self-invalidate.
`libpdx-elevate` is the client half of that exchange: it mirrors the
R48.M7 `ElevateChannel` wire schema, resolves the broker by name,
assembles and publishes the request frame, waits for the approval frame
under a deadline, checks that what was granted is a subset of what was
asked, journals both halves to the audit trail, mints and expires the
resulting `Cap<KIND_ELEVATE_CHANNEL = 0x191>`, and retries the transport
when the broker is transiently unavailable.

The server half is `svc.elevate-broker` — a paideia-os kernel component
(`src/kernel/core/ipc/elevate_broker.pdx`) fronting the authoritative
`ElevatePolicy` table. This library neither implements nor substitutes
for it: the broker stays the sole enforcement point for auto-approval and
the sole minter of grants. The policy table this library carries
(`elevate_client_policy.pdx`) is a **cached pre-classification only**,
used to pick a recv deadline — a hit selects the fast timeout (500 ms,
the auto-approve expectation), a miss the human timeout (30 s, the
founder-in-the-loop expectation). A hit never skips the broker hop, and
drift is safe in both directions: a rule here but not in the kernel means
the client tries the fast path and the broker falls back to human
approval; a rule in the kernel but not here means the client
pessimistically assumes human approval.

Wire constants are redeclared here rather than linked from the kernel
`.o` graph, so a downstream tool can link this library without linking
every `ipc/*.o`. Each redeclaration names its kernel origin in-source,
and the M4 smoke matrix compares packer output against `elv_pack_req`.

## API surface

`src/*.pdx` is the ring-3 client a tool links, raw syscalls and seeded caps only: `ElevateUser` (`elevate_user_request(kind, key, window_ns, seed, grant)`, `elevate_user_require(grant, kind, key)`, `elevate_user_release(grant)`), `ElevateUserSys` and `ElevateRequest`. `src/kernel/` is the kernel-side set the boot witnesses use; it calls kernel-only symbols.

### `src/elevate_request.pdx` — module `ElevateRequest`

REQ-frame builder and the client-side mirrors of the kernel validators.

| Signature | Purpose |
| --- | --- |
| `elevate_request_cap_mask_valid(mask) -> u64 !{} @{}` | `1` iff `mask != 0` and no reserved bits (8..63) set; mirror of kernel `elv_mask_valid`. |
| `elevate_request_duration_valid(dur) -> u64 !{} @{}` | `1` iff `dur ∈ [1 s, 1 h]`; mirror of kernel `elv_dur_valid`. **Deprecated at LE.M4-001 (#29)** for new pre-packer client-side use; kept for source-compat + still called by the packer for the `ELV_ERR_BAD_DUR` specific return. New callers should use `elevate_request_duration_valid_for`. |
| `elevate_request_duration_valid_for(caps, dur) -> u64 !{} @{}` | **LE.M4-001 (#29).** `1` iff `dur` is `<=` the per-bit ceiling for every set bit in `caps` (combined ceiling = `min(_elv_bit_ceiling_ns[i])` over set bits). Returns `ELV_ERR_DUR_EXCEEDS_CEILING = 0xFFFFE5E9` on refusal. Named category ceilings: `ELV_CAP_R_ENUMERATE` / `_READ` = 1 h, `ELV_CAP_R_WRITE` = 60 s, `ELV_CAP_R_UNLINK` / `_MOUNT` = 30 s. |
| `elevate_request_pack_op_word(caps, dur) -> u64 !{} @{}` | Pack `op \| (caps << 8)`; three gates in sequence: `cap_mask_valid` → `ELV_ERR_BAD_MASK`, `duration_valid` → `ELV_ERR_BAD_DUR`, `duration_valid_for` → `ELV_ERR_DUR_EXCEEDS_CEILING` (LE.M4-001). Mirror of `elv_pack_req` extended with the ceiling gate. |
| `elevate_request_write_frame(buf, kind, key, window_ns, req_id) -> u64 !{mem} @{}` | Write svc.elevate-broker's request (`ELEVATE_REQ_*`) into `buf`; `buf` is left untouched on any error. |
| `elevate_request_reply_check(req_buf, reply_buf, reply_len) -> u64 !{mem} @{}` | `ELV_OK` for a grant to this request, `ELV_ERR_DENIED` for a refusal, `ELV_ERR_STALE` for a reply to another request. |

### `src/kernel/elevate_client.pdx` — module `ElevateClient`

Broker name binding, client stats, and the M1 send-and-block skeleton.

| Signature | Purpose |
| --- | --- |
| `elevate_client_stats_reset() -> () !{mem} @{}` | Zero the eight-slot client counter table. Boot/teardown only. |
| `elevate_client_note(which) -> () !{mem} @{}` | Bounded increment of counter slot `which`; out-of-range is a no-op. |
| `elevate_client_stat(which) -> u64 !{mem} @{}` | Bounded read of counter slot `which`; out-of-range returns `0`. |
| `elevate_client_lookup_broker() -> u64 !{mem} @{}` | Resolve `"svc.elevate-broker"` via `svc_lookup`; returns the endpoint id or `SVC_LOOKUP_NONE`. |
| `elevate_client_request_norealize(caps, dur, req_buf, reply_buf) -> u64 !{mem} @{}` | **Never dispatches.** Gate buffers, assemble REQ, resolve broker, stop and return `ELVC_NOT_DISPATCHED`. Renamed at ENH-005 (#12) from `elevate_client_request` — that name is gone; do not gate a privileged operation on this return. Use `elevate_client_request_ex` or `elevate_client_acquire` instead. |

### `src/kernel/elevate_client_policy.pdx` — module `ElevateClientPolicy`

16-row × 48-byte cached policy table; mirror of the kernel `ElevatePolicy`
match semantics.

| Signature | Purpose |
| --- | --- |
| `elevate_client_policy_reset() -> () !{mem} @{}` | Scrub the 96-slot table and the 8-slot stats. Idempotent. |
| `elevate_client_policy_count() -> u64 !{mem} @{}` | Installed row count (stats slot 0). |
| `elevate_client_policy_stat(which) -> u64 !{mem} @{}` | Bounded stats read; out-of-range returns `0`. |
| `elevate_client_policy_row_va(idx) -> u64 !{mem} @{}` | Byte address of row `idx` (stride 48); `0` when out of range. |
| `elevate_client_policy_install(target_fp_lo, caps, max_dur, rate_per_hour) -> u64 !{mem} @{}` | Append a rule; returns the assigned index or `ELCP_ERR_BAD_CAPS` / `_BAD_DUR` / `_ENOSPC`. |
| `elevate_client_policy_check(target_fp_lo, caps, dur) -> u64 !{mem} @{}` | First matching row index, or `ELCP_ERR_NO_MATCH`. Match = enabled ∧ (target 0 or equal) ∧ `caps ⊆ row.caps` ∧ `dur ≤ row.max_dur`. |
| `elevate_client_policy_hit(idx) -> u64 !{mem} @{}` | Register a hit on a matched row; refuses `ELCP_ERR_RATE_LIMIT` past the row's cap (`rate_per_hour == 0` means unlimited). |

### `src/kernel/elevate_client_send.pdx` — module `ElevateClientSend`

The real transport half: header packing, publish, bounded recv, grant
validation, and the M2 full-flow entry point.

| Signature | Purpose |
| --- | --- |
| `elevate_client_set_human_timeout(ns) -> () !{mem} @{}` / `elevate_client_set_fast_timeout(ns) -> () !{mem} @{}` | Set the human-approve / fast-path default; `0` restores 30 s resp. 500 ms. |
| `elevate_client_get_human_timeout() -> u64 !{mem} @{}` | Read the human-approve default, resolving the constant when unset. |
| `elevate_client_get_fast_timeout() -> u64 !{mem} @{}` | Read the fast-path default, resolving the constant when unset. |
| `elevate_client_set_target_fp_lo(fp) -> () !{mem} @{}` | Bind the process-global user fingerprint used by the policy consult and the audit actor field. |
| `elevate_client_get_target_fp_lo() -> u64 !{mem} @{}` | Read that process-global fingerprint. |
| `elevate_client_pack_hdr(reply_ep_id, payload_len) -> u64 !{} @{}` | Pack the 8-byte IPC frame header, byte-identical to `frame_encode`. |
| `elevate_client_send_req(broker_ep_id, reply_ep_id, req_buf) -> u64 !{mem} @{}` | Publish the 32-byte REQ via `endpoint_write_pending`; any refusal collapses to `ELVC_ERR_SEND_FAIL`. |
| `elevate_client_recv_reply(reply_ep_id, reply_buf, timeout_ns, req_buf) -> u64 !{mem} @{boot}` | Bounded poll of `endpoint_take_pending` against an `hpet_now_ns` deadline; drops replies to other requests, `ELVC_ERR_DENIED` on a refusal. |
| `elevate_client_check_grant(reply_buf, kind) -> u64 !{mem} @{}` | The granted kind is the kind asked. |
| `elevate_client_request_ex(caps, dur, req_buf, reply_ep_id, reply_buf, timeout_ns) -> u64 !{mem} @{boot}` | Full M2 flow: policy consult → REQ assemble (its key `elevate_client_set_key`'s) → broker lookup → send → recv → grant check. `timeout_ns == 0` selects fast/human by policy classification. |
| `elevate_client_request_ex_ctx(caps, dur, req_buf, reply_ep_id, reply_buf, ctx_buf) -> u64 !{mem} @{boot}` | ENH-006: explicit-context twin of `elevate_client_request_ex` — reads `target_fp_lo` / fast / human / explicit-timeout / key from a caller-owned `ELVC_CTX_BYTES` `ctx_buf` instead of the process-global singletons, so concurrent flows in one process (e.g. a shell brokering several jobs) do not race each other. `ELVC_ERR_BAD_CTX` if `ctx_buf == 0`. |
| `_elevate_client_build_default_ctx(ctx_buf_out, explicit_timeout_ns) -> () !{mem} @{}` | LE.M1-002 (private-by-convention): shared "hidden default-context helper" used by the three legacy-wrapper entry points (`_ex_j`, `_ex_r`, `_acquire`). Snapshots the three process-global mutables into a caller-owned 32-byte ctx buffer (fast / human default sentinels stay 0; the ctx variant's own timeout resolution substitutes the constants). |
| `elevate_client_cap_drain_broker_exp(reply_ep_id) -> u64 !{mem} @{cap}` | LE.M7-002 (#36): non-blocking single-sweep drain of `reply_ep_id` for pending `ELV_OP_EXP` frames, forwarding each to `elevate_client_cap_revoke_cascade` by row_id and summing the returns. Kernel does not emit `ELV_OP_EXP` today (client-side scaffolding; see the file header). Reuses `ELVC_ERR_BAD_REPLY_EP` for the `[1..127]` gate. |

### `src/kernel/elevate_client_acquire.pdx` — module `ElevateClientAcquire`

Composed flow returning a grant **handle** (`row_id`) instead of a bare
status — ENH-001 (#11), the structural answer to "the elevate gate is
advisory, not a credential." Callers thread the returned `row_id` into
the privileged operation and re-assert it per-op via
`elevate_client_require` (below); omitting the gate now becomes a
missing argument, not a skipped statement.

| Signature | Purpose |
| --- | --- |
| `elevate_client_acquire(caps, dur, req_buf, reply_ep_id, reply_buf, mint_ctx_buf) -> u64 !{mem} @{boot, cap}` | Full `request_ex_r` flow, then mint + shadow-bind (expire + granted caps). Returns `row_id` (`< 16`) on success; every failure passes through the ORIGINAL band from whichever layer refused, or `ELCA_ERR_BAD_BUF` if `mint_ctx_buf == 0`. `mint_ctx_buf` is a 40-byte, 5-word caller buffer: `parent_ep_slot`, `request_id`, `requester_pid`, `target_cap_kind`, `target_cap_rights` (see the file header for the exact layout). LE.M1-002 refactor: this is now a thin wrapper over `elevate_client_acquire_ctx` via `_elevate_client_build_default_ctx` (globals snapshot → 7-arg delegation); public 6-arg signature and byte-identical behaviour preserved. |
| `elevate_client_acquire_ctx(caps, dur, req_buf, reply_ep_id, reply_buf, mint_ctx_buf, ctx_buf) -> u64 !{mem} @{boot, cap}` | LE.M1-002 (#20): explicit-context twin of `elevate_client_acquire`. SEVEN-argument SysV call (7th arg on stack) — the first in this library to use paideia-as's 7-arg support. Dispatches step 2 through `elevate_client_request_ex_r_ctx` so `ctx_buf` (32-byte, ENH-006 layout) carries target_fp_lo/fast/human/explicit_timeout end-to-end; `mint_ctx_buf` layout is unchanged. Gate priority: `ctx_buf==0` (widest surface) → `ELVC_ERR_BAD_CTX`; then `mint_ctx_buf==0` → `ELCA_ERR_BAD_BUF`; then `reply_buf==0` → `ELCA_ERR_BAD_REPLY_BUF`. |

### `src/kernel/elevate_client_require.pdx` — module `ElevateClientRequire`

Per-op re-assert against an `elevate_client_acquire` handle — ENH-002
(#13). No broker hop: a bounded local freshness check plus a
kind check against the shadow grant map. A recursive walk over
N objects calls this once per item; the cost is a clock read.

| Signature | Purpose |
| --- | --- |
| `elevate_client_require_reset() -> () !{mem} @{}` | Scrub the 8-slot require stats. Boot/teardown only. |
| `elevate_client_require_note(which) -> () !{mem} @{}` / `elevate_client_require_stat(which) -> u64 !{mem} @{}` | Bounded stats increment / read; out of range is a no-op resp. `0`. |
| `elevate_client_require(row_id, kind) -> u64 !{mem} @{cap, boot}` | Freshness (`elevate_client_cap_check_and_revoke`) then `kind == granted` against the shadow grant map. `ELCA_ERR_EXPIRED` / `ELCA_ERR_WRONG_KIND` on refusal; `ELCC_ERR_BAD_ROW` / `_NO_DEADLINE` / `_NO_GRANT` pass through as caller-usage errors. |
| `elevate_client_require_j(actor_fp_lo, row_id, kind) -> u64 !{mem} @{cap, boot}` | ENH-004: audit-wrapped `elevate_client_require` — journals one per-op record (`elevate_client_journal_op`) on every AUTHORIZED use, none on a refusal. The per-op record count against one REQ/APR pair is the grant-amplification signal. |
| `elevate_client_require_scoped(row_id, kind, scope_fp) -> u64 !{mem} @{cap, boot}` | ENH-003: `elevate_client_require` plus a scope match (`elevate_client_cap_get_scope`) and a budget consume (`elevate_client_cap_consume_budget`), both no-ops when never bound. `ELCA_ERR_SCOPE_MISMATCH` / `ELCC_ERR_BUDGET_EXHAUSTED` on refusal. |

### `src/kernel/elevate_client_cap.pdx` — module `ElevateClientCap`

`Cap<KIND_ELEVATE_CHANNEL>` mint plus client-side bounded-lifetime
self-invalidation.

| Signature | Purpose |
| --- | --- |
| `elevate_client_cap_reset() -> () !{mem} @{}` | Scrub the 16-slot shadow deadline map and the stats table. |
| `elevate_client_cap_note(which) -> () !{mem} @{}` / `elevate_client_cap_stat(which) -> u64 !{mem} @{}` | Bounded stats increment / read; out of range is a no-op resp. `0`. |
| `elevate_client_cap_bind_expire(row_id, dur_ns) -> u64 !{mem} @{boot}` | Record `hpet_now_ns() + dur_ns` as the row's shadow deadline; `dur_ns == 0` clears it. |
| `elevate_client_cap_get_expire(row_id) -> u64 !{mem} @{}` | Read the shadow deadline; `0` means unbound or out of range. |
| `elevate_client_cap_bind_expire_abs(row_id, deadline_ns) -> u64 !{mem} @{}` | ENH-001: store an ABSOLUTE deadline (no `hpet_now_ns` addition) — the counterpart `elevate_client_acquire` uses to shadow a broker-supplied `expire_ns` without re-deriving it against a later clock read. |
| `elevate_client_cap_bind_grant(row_id, granted_caps) -> u64 !{mem} @{}` / `elevate_client_cap_get_grant(row_id) -> u64 !{mem} @{}` | ENH-001: shadow / read the APR's `granted_caps` for `row_id`, so `elevate_client_require` can re-check caps coverage with no broker hop. `0` means never bound (`ELCC_ERR_NO_GRANT`). |
| `elevate_client_cap_bind_scope(row_id, scope_fp) -> u64 !{mem} @{}` / `elevate_client_cap_get_scope(row_id) -> u64 !{mem} @{}` | ENH-003: shadow / read an opaque scope fingerprint for `row_id`; `0` = unscoped (matches any `scope_fp`). |
| `elevate_client_cap_bind_budget(row_id, max_ops) -> u64 !{mem} @{}` / `elevate_client_cap_get_budget_remaining(row_id) -> u64 !{mem} @{}` / `elevate_client_cap_consume_budget(row_id) -> u64 !{mem} @{}` | ENH-003: bind / read / consume a per-handle op budget. `max_ops == 0` clears (unbounded). Stored as `remaining + 1` internally so a bound-and-exhausted row stays distinguishable from an unbound one; `consume_budget` refuses `ELCC_ERR_BUDGET_EXHAUSTED` forever once spent, not just once. |
| `elevate_client_cap_narrow_stub(rights_in) -> u64 !{} @{}` | **Legacy stub**, retained for source compatibility. See `cap_narrow_rights` below for the current swap site. |
| `cap_narrow_rights(cap_id, rights_mask) -> u64 !{} @{}` | LE.M2-001 (#23): **WEAK stub** matching libpdx-cap's real `cap_narrow_rights` signature one-for-one; no libpdx-cap satellite resolves at this workspace HEAD, so the body ANDs `rights_mask` against a dummy full-rights mask (discarded) and returns `cap_id` unchanged. Swap is one function body when libpdx-cap M1-002 lands. |
| `elevate_audit_sink_append(kind, seq, actor_fp_lo, body0, body1, body2) -> u64 !{} @{}` (`src/kernel/elevate_audit_sink.pdx`) | LE.M6-001 (#33): **WEAK stub**; `elevate_client_journal.pdx`'s private `_elevate_client_audit_file_append` delegates here. No line is written to `/system/audit/elevate.log` — returns `0` unconditionally — pending libpdx-audit#32's `audit_file_append`. |
| `elevate_client_last_audit_seq(h) -> u64 !{mem} @{}` / `elevate_client_last_audit_kind(h) -> u64 !{mem} @{}` | LE.M6-002 (#34): client-facing attribution getters over the per-handle shadow fields, thin wrappers over `elevate_client_cap_get_last_audit_seq` / `_kind`. `elevate_client_journal_op`'s success path now also stamps these (previously only `elevate_client_cap_attest` did). |
| `elevate_client_cap_mint(parent_ep_slot, rights, request_id, requester_pid, target_cap_kind, target_cap_rights) -> u64 !{mem} @{cap}` | Wrapper over the kernel `elevate_channel_cap_mint_inner`; returns `row_id` (< 16) or `ELCC_ERR_MINT_FAIL`. |
| `elevate_client_cap_expired(row_id) -> u64 !{mem} @{boot}` | `1` expired / `0` live, or `ELCC_ERR_BAD_ROW` / `ELCC_ERR_NO_DEADLINE`. |
| `elevate_client_cap_check_and_revoke(row_id) -> u64 !{mem} @{cap, boot}` | Self-invalidation: live → `ELCC_STATE_LIVE`; expired → kernel revoke → `ELCC_STATE_REVOKED` (idempotent; `REVOKE_ALREADY` collapses in). |
| `elevate_client_cap_bind_last_audit(row_id, seq, kind) -> u64 !{mem} @{}` / `elevate_client_cap_get_last_audit_seq(row_id) -> u64 !{mem} @{}` / `elevate_client_cap_get_last_audit_kind(row_id) -> u64 !{mem} @{}` | LE.M5-001 (#31): shadow the seq/kind of the most recent audit event stamped against `row_id`, written by `elevate_client_cap_attest`. `0` in the kind map means "never attested" (no real `ELVJ_EVT_*` kind is 0). |
| `elevate_client_cap_bind_attestation_required(row_id) -> u64 !{mem} @{}` / `elevate_client_cap_get_attestation_required(row_id) -> u64 !{mem} @{}` | LE.M5-002 (#32): set (no clear path by design) / read the per-row flag that makes `elevate_client_cap_derive` refuse `ELCA_ERR_UNATTESTED` unless the row's `last_audit_kind == ELVJ_EVT_ATTEST`. Inherited by derived children. |
| `elevate_client_cap_scrub_row(row_id) -> () !{mem} @{}` | LE.M7-001 (#35): zero all eight per-row shadow maps for `row_id`. Factored out of `_check_and_revoke` / `_derive`'s own inline scrubs as the third call site (`revoke_cascade`, below). Out-of-range `row_id` is a silent no-op. |
| `elevate_client_cap_revoke_cascade(row_id) -> u64 !{mem} @{cap}` | LE.M7-001 (#35): force-revokes `row_id` and every transitive parent-map descendant (LE.M3-002), deepest generation first. Returns the revoked count (self + descendants); a kernel refusal other than "already revoked" aborts immediately with `ELCC_ERR_CASCADE_FAIL = 0xFFFFEA74`. Idempotent — a second call on an already-swept chain returns `0`. Best-effort journals each revoke via `elevate_client_journal_revoke_cascade`. |

### `src/kernel/elevate_client_journal.pdx` — module `ElevateClientJournal`

Audit-first REQ/APR journaling through the kernel user-events journal.

| Signature | Purpose |
| --- | --- |
| `elevate_client_journal_reset() -> () !{mem} @{}` | Scrub the 8-slot journal stats. Boot/teardown only. |
| `elevate_client_journal_note(which) -> () !{mem} @{}` / `elevate_client_journal_stat(which) -> u64 !{mem} @{}` | Bounded stats increment / read; out of range is a no-op resp. `0`. |
| `elevate_client_journal_req(actor_fp_lo, caps, dur_ns) -> u64 !{mem} @{}` | Append a REQ record via `uej_append`; returns the seq (< 256) or `ELVJ_ERR_BAD_ACTOR` / `_REQ_JOURNAL_FAIL`. |
| `elevate_client_journal_apr(actor_fp_lo, granted_caps, expire_ns) -> u64 !{mem} @{}` | Append an APR record; returns the seq or `ELVJ_ERR_BAD_ACTOR` / `_APR_JOURNAL_FAIL`. |
| `elevate_client_request_ex_j(caps, dur, req_buf, reply_ep_id, reply_buf, timeout_ns) -> u64 !{mem} @{boot}` | Audit-wrapped flow: journal REQ (failure aborts *before* the wire hop) → `request_ex` → journal APR. An APR-journal failure after a grant surfaces so the caller can revoke. LE.M1-002 refactor: now a thin wrapper over `elevate_client_request_ex_j_ctx` via `_elevate_client_build_default_ctx`; public signature and byte-identical behaviour preserved. |
| `elevate_client_request_ex_j_ctx(caps, dur, req_buf, reply_ep_id, reply_buf, ctx_buf) -> u64 !{mem} @{boot}` | LE.M1-002 (#20): explicit-context twin of `_ex_j`. Reads `target_fp_lo` from `ctx_buf[+0]` and dispatches through `elevate_client_request_ex_ctx` so the same ctx (32-byte, ENH-006 layout) carries target_fp_lo / timeouts end-to-end -- one shell brokering N concurrent jobs races nothing. `ELVC_ERR_BAD_CTX` if `ctx_buf == 0`. |
| `elevate_client_journal_op(actor_fp_lo, row_id, needed_caps) -> u64 !{mem} @{}` | ENH-004 (#16): append a per-op record (`ELVJ_EVT_OP = 3`) for one authorized use of an acquired handle; returns the seq or `ELVJ_ERR_BAD_ACTOR` / `_OP_JOURNAL_FAIL`. This is the grant-amplification signal: N of these against one REQ/APR pair. |
| `elevate_client_cap_attest(row_id, actor_fp_lo, reason_fp_lo) -> u64 !{mem} @{}` | LE.M5-001 (#31): append an `ELVJ_EVT_ATTEST = 4` record (`body1 = actor_fp_lo`, `body2 = reason_fp_lo`) and stamp `row_id`'s shadow `last_audit_seq` / `last_audit_kind` (`elevate_client_cap.pdx`) so `elevate_client_cap_derive` can gate on it (LE.M5-002, #32). Returns the seq or `ELVJ_ERR_BAD_ACTOR` / `_ATTEST_JOURNAL_FAIL`. |
| `elevate_client_journal_revoke_cascade(actor_fp_lo, row_id, cascade_root_row_id) -> u64 !{mem} @{}` | LE.M7-001 (#35): append an `ELVJ_EVT_REVOKE_CASCADE = 5` record per row `elevate_client_cap_revoke_cascade` revokes (`body1 = row_id` just revoked, `body2 = cascade_root_row_id`). Returns the seq or `ELVJ_ERR_BAD_ACTOR` / `_REVOKE_CASCADE_JOURNAL_FAIL`; the caller treats this as best-effort. |

### `src/kernel/elevate_client_retry.pdx` — module `ElevateClientRetry`

Bounded retry-with-backoff over the audit-wrapped flow.

| Signature | Purpose |
| --- | --- |
| `elevate_client_retry_reset() -> () !{mem} @{}` | Scrub retry stats and clear the configured attempt cap. |
| `elevate_client_retry_note(which) -> () !{mem} @{}` / `elevate_client_retry_stat(which) -> u64 !{mem} @{}` | Bounded stats increment / read; out of range is a no-op resp. `0`. |
| `elevate_client_retry_set_max_attempts(n) -> u64 !{mem} @{}` | Set attempts, `n ∈ [1, 8]`; otherwise `ELVR_ERR_BAD_ARG`. |
| `elevate_client_retry_get_max_attempts() -> u64 !{mem} @{}` | Read attempts; an unset slot resolves to the default `3`. |
| `elevate_client_retry_backoff_ns_for_attempt(attempt) -> u64 !{mem} @{}` | Delay after 1-indexed `attempt` failed: 100 ms, 400 ms, then 1.6 s saturated. Out of range returns `0`. |
| `elevate_client_retry_delay(dur_ns) -> () !{mem} @{boot}` | Bounded busy-poll on `hpet_now_ns`; collapses to a no-op when the clock is unarmed. |
| `elevate_client_request_ex_r(caps, dur, req_buf, reply_ep_id, reply_buf, timeout_ns) -> u64 !{mem} @{boot}` | Retry-wrapped full flow. Retriable set is exactly `{ELVC_ERR_TIMEOUT, ELVC_ERR_SEND_FAIL, ELVC_ERR_LOOKUP_FAIL}`; everything else passes through. Exhaustion returns `ELVR_ERR_EXHAUSTED`. LE.M1-002 refactor: now a thin wrapper over `elevate_client_request_ex_r_ctx` via `_elevate_client_build_default_ctx`; public signature and byte-identical behaviour preserved. |
| `elevate_client_request_ex_r_ctx(caps, dur, req_buf, reply_ep_id, reply_buf, ctx_buf) -> u64 !{mem} @{boot}` | LE.M1-002 (#20): explicit-context twin of `_ex_r`. Each retry attempt fires through `elevate_client_request_ex_j_ctx` so actor identity + timeout classification stay stable across retries (a per-attempt globals read cannot race the retry loop). `ELVC_ERR_BAD_CTX` if `ctx_buf == 0`; the bad-arg return does NOT charge a retry attempt (`ELVR_ST_ATTEMPTS` unchanged). |

### `src/kernel/elevate_client_outcome.pdx` — module `ElevateClientOutcome`

Client-side ALLOW / DENY / TIMEOUT reconciliation (R90-XREPO.011.M1-006,
#18). Reduces the open-ended `ELV*_ERR_*` taxonomy the transport /
retry layers speak in to the three variants a consumer gating a
privileged operation must act on. Applies the org-wide fail-closed
policy (paideia-os#2121, `.011.M1-007`) at the client boundary: only
`ELVC_OK` surfaces as `ELVC_OUTCOME_ALLOW`, only `ELVC_ERR_TIMEOUT` and
`ELVR_ERR_EXHAUSTED` surface as `ELVC_OUTCOME_TIMEOUT`, and every other
status — broker DENY (whichever `ELVC_ERR_*` shape the wire encodes it
as: `_BAD_EXPIRE` for `granted=0`/`expire=0`, `_GRANT_INVALID` for
subset failure, `_BAD_REPLY` for a non-APR op), packer / journal /
policy failures, unknown values — folds to `ELVC_OUTCOME_DENY`.

| Signature | Purpose |
| --- | --- |
| `elevate_client_classify_outcome(status) -> u64 !{} @{}` | Pure reduction. `0` → `ALLOW (0)`, `ELVC_ERR_TIMEOUT` or `ELVR_ERR_EXHAUSTED` → `TIMEOUT (2)`, anything else → `DENY (1)`. Leaf; no memory touched. |
| `elevate_client_request_outcome(caps, dur, req_buf, reply_ep_id, reply_buf, timeout_ns) -> u64 !{mem} @{boot}` | Convenience composition: `elevate_client_request_ex` + `classify_outcome`. A caller who wants retry composes `classify_outcome` over `elevate_client_request_ex_r` directly (two-CALL idiom). |

## Schemas exposed

**REQ payload — 32 bytes** (`ElevateRequest`, mirror of the kernel
`ElevateChannel` wire schema):

| Offset | Field | Type | Notes |
| --- | --- | --- | --- |
| `+0` | `op_word` | `u64` | `[7:0] = ELV_OP_REQ (1)`, `[23:8] = caps`, `[63:24] = 0` |
| `+8` | `caps` | `u64` | Authoritative bitmask; valid bits `0..7` (`ELV_CAP_MASK_VALID = 0x00FF`) |
| `+16` | `duration_ns` | `u64` | Must lie in `[1_000_000_000, 3_600_000_000_000]` |
| `+24` | `reserved` | `u64` | Always `0` |

Caps appear in both the op word and body word 0 by design: the op-word
copy lets a fast-path approver classify without decoding the body; the
body copy is the canonical source for the audit journal.

**APR payload — 32 bytes**, same shape, read out of `reply_buf`:
`[+0]` op word whose low byte must equal `ELV_OP_APR (2)`, `[+8]`
`granted_caps` (must satisfy `granted ⊆ requested`), `[+16]` `expire_ns`
(refused when `0`), `[+24]` reserved. Wire ops are `ELV_OP_REQ = 1`,
`ELV_OP_APR = 2`, `ELV_OP_EXP = 3`.

**IPC frame header — 8 bytes**, packed inline by
`elevate_client_pack_hdr`: `[7:0]` op, `[15:8]` ver (`ELVS_FRAME_VER = 1`),
`[31:16]` `reply_endpoint_id` (`0` = reply-on-source, else `1..127`),
`[63:32]` `payload_len` (32 for REQ and APR alike).

**Policy row — 48 bytes, six words** (`ElevateClientPolicy`):

| Offset | Field | Notes |
| --- | --- | --- |
| `+0` | `magic(32) \| version(16) \| flags(16)` | `ELCP_MAGIC = 0x50585044` (`'PDXP'`), `ELCP_VERSION = 1`, `ELCP_FLAG_ENABLED = 0x0001` |
| `+8` | `target_user_fp_lo` | `0` = any user |
| `+16` | `caps_mask` | Matches when `REQ.caps ⊆ this` |
| `+24` | `max_duration_ns` | Requested duration must not exceed it |
| `+32` | `rate_per_hour(32) \| window_hits(32)` | Rate in the low 32 bits; `0` = unlimited |
| `+40` | `reserved` | `0` |

The magic matches the kernel `ElevatePolicy` magic, so a boot-time loader
reading one on-disk policy file can feed the same row bytes to both
`ep_install` and `elevate_client_policy_install`.

**Audit record** — via `uej_append` with `UEJ_KIND_ELEVATE = 5`,
`subject_fp_lo = 0`, and three body words: `body0` is the discriminator
(`ELVJ_EVT_REQ = 1` / `ELVJ_EVT_APR = 2`, chosen to overlap the wire op
codes; `ELVJ_EVT_OP = 3` for a per-op re-assert; `ELVJ_EVT_ATTEST = 4`
for a delegation-with-attestation record, LE.M5-001 #31), `body1` is
`caps` (REQ) / `granted_caps` (APR) / `actor_fp_lo` (ATTEST), `body2` is
`duration_ns` (REQ) / `expire_ns` (APR) / `reason_fp_lo` (ATTEST). An
ATTEST record additionally stamps the row's shadow `last_audit_seq` /
`last_audit_kind` (`elevate_client_cap_bind_last_audit`), which
`elevate_client_cap_derive`'s attestation-required gate (LE.M5-002,
#32) reads back.

**Result bands** — each layer owns a distinct range, so one return value
says which layer refused: `ELV_ERR_*` `0xFFFFE5E0..EF` (request could not
be built), `ELVC_*` `0xFFFFEA00..0F` (transport), `ELCP_ERR_*`
`0xFFFFEA10..1F` (client policy), `ELVR_ERR_*` `0xFFFFEA20..2F` (retry),
`ELCC_*` `0xFFFFEA30..3F` (cap lifecycle), `ELVJ_ERR_*` `0xFFFFEA40..4F`
(journal — now 6 members with `ELVJ_ERR_ATTEST_JOURNAL_FAIL`, LE.M5-001
#31, and `ELVJ_ERR_REVOKE_CASCADE_JOURNAL_FAIL`, LE.M7-001 #35),
`ELCA_*` `0xFFFFEA50..5F` (acquire, ENH-001), `ELCA_ERR_*`
require-side `0xFFFFEA60..6F` (per-op re-assert, ENH-002/003 — now 4
members with `ELCA_ERR_UNATTESTED`, LE.M5-002 #32, which is actually
*raised* by `elevate_client_cap_derive` in `elevate_client_cap.pdx`,
not by any entry point in `elevate_client_require.pdx` — it shares
this band because the issue that named it treats it as the same
per-op-refusal family as `ELCA_ERR_EXPIRED` / `_CAPS_INSUFFICIENT`),
and an `ELCC_*` extension band `0xFFFFEA70..7F` (LE.M3 + LE.M7-001:
`ERR_CYCLE_DETECTED`, `ERR_BAD_CTX`, `ERR_ZERO_GRANT`, `ERR_CASCADE_FAIL`
— see the "EXTENSION BAND" header in `src/kernel/elevate_client_cap.pdx` for
why these four sit outside the base `0x30..3F` band). `0` is success
in every band. The boot witness
`tests/elevate_client_bands_test.pdx` (LE.M1-005, #37) asserts these
nine ranges never overlap and that every currently-defined status
constant falls inside its own band.

**Outcome enum** (`ElevateClientOutcome`, R90-XREPO.011.M1-006) — a
separate three-valued namespace, distinct from every `ELV*_ERR_*` band
above. `ELVC_OUTCOME_ALLOW = 0` (matches `ELVC_OK`), `ELVC_OUTCOME_DENY
= 1`, `ELVC_OUTCOME_TIMEOUT = 2`. None collide with any status-band
value (all ≥ `0xFFFFEA00`), so a caller that accidentally passes an
`OUTCOME_*` value back into a status-shaped entry point trips a
bounded-value check somewhere down-chain rather than silently
proceeding.

## Callers

- **[rm](https://github.com/paideia-os/rm)** — *STILL needs migration
  (unchanged since 2026-08-25).* Re-verified 2026-09-11 against
  `rm@main` `src/elevate.pdx` (13302 bytes, `rm_check_and_request`,
  rm.M3-004): the file still emits `call elevate_client_request;` at
  the dispatch site (grep count: 4 mentions in the module; one live
  `call` instruction), and still treats `ELVC_OK` or `ELVC_STUB` as
  proceed. That entry-point name no longer exists in this library as
  of ENH-005 (#12), so `rm`'s build breaks against v1.1.0 until it
  either renames to `elevate_client_request_norealize` (if it wants
  the non-dispatching probe) or, recommended, migrates to
  `elevate_client_request_ex` / `elevate_client_acquire` (see the
  v1.1.0 example below). Blocker is tracked in `rm`'s own repo per
  the enhancement plan §6, not here.
- **[pkg](https://github.com/paideia-os/pkg)** — *MIGRATED (name
  rename only, disposition unchanged).* Re-verified 2026-09-11
  against `pkg@main` `src/pkg_elevate.pdx` (14331 bytes,
  `pkg_elevate_request_pdxfs_write_pkgs`, now tagged
  pkg.ENH-008 / #33): the file now emits
  `call elevate_client_request_norealize;` (the renamed probe from
  ENH-005 / #12) with `caps = 0x01` and a 60 s duration. Return
  disposition unchanged — every non-zero return still routes to
  `pi_err_parent`, so this is a name-only migration. Not yet on the
  credential-shaped API (`elevate_client_acquire` /
  `elevate_client_require`); tracked in pkg's own repo.
- **[shell](https://github.com/paideia-os/shell)** — *likely caller,
  STILL not linked (unchanged since 2026-08-25).* Re-verified
  2026-09-11 against `shell@main` across the six most-likely modules
  (`src/broker_bind.pdx`, `src/shell.pdx`, `src/exec.pdx`,
  `src/session.pdx`, `src/dispatch.pdx`, `src/syscall.pdx`): grep
  count for `elevate_client` = 9, but ZERO of them are a `call`
  instruction into any entry point of this library — every hit is a
  documentation comment naming this library as the shape reference
  (`shell.pdx` mirrors `elevate_client_stats_reset` / `_note` /
  `_stat` idioms; `session.pdx` cites `elevate_client_lookup_broker`
  as its SysV prologue template). `broker_bind.pdx` still names
  `svc.elevate-broker` in its service list without dispatching.
  Blocker: `shell` has not yet wired its own broker-endpoint cap slot
  — track under shell's own issue tracker.
  `elevate_client_request_ex_ctx` (ENH-006, #17) and the LE.M1-002
  (#20) `_ex_j_ctx` / `_ex_r_ctx` / `_acquire_ctx` twins exist for
  exactly this caller's eventual multi-job concurrency need.

### Structural consumers (fail-closed today, awaiting broker-cap plumbing)

Three R50 filesystem tools name `libpdx-elevate` explicitly in their
source as the target API but ship fail-closed stubs today — the
broker-endpoint cap plumbing they need (a real
`Cap<KIND_IPC_ENDPOINT>` over `svc.elevate-broker` installed at a
known cap-table slot) is not yet available at their call sites, so
the stubs return refusals rather than half-request against a null
broker.  When broker-cap plumbing lands (paideia-os side — the same
kernel primitive `elevate_client_acquire`'s `mint_ctx_buf` already
depends on), swap the stub bodies for real
`elevate_client_acquire` + `elevate_client_require` calls; the entry
points and their disposition logic are already in place.

- **[mount.pdxfs](https://github.com/paideia-os/mount)** — call site
  `mount_elev_require_system` (mount.M3-002 fail-closed stub, `src/
  mount_elev.pdx`).  Target API: `elevate_client_acquire` for the
  mount capability + `elevate_client_require` at each mount-table
  write.  Fingerprint on the fail-closed branch names this library
  as the planned dispatch target.
- **[umount.pdxfs](https://github.com/paideia-os/umount)** — call
  site `elevate_request_force_unmount` (umount.M3-002 fail-closed
  stub, `src/umount_elev.pdx`).  Target API:
  `elevate_client_request_ex_r` for the force-unmount grant, then
  `elevate_client_require` for the per-mount-point unmount op.  Same
  fingerprint discipline as mount.
- **[mkfs.pdxfs](https://github.com/paideia-os/mkfs)** — call site
  `mkfs_elev_require_device_write` (mkfs.M2-001 fail-closed stub,
  `src/mkfs_elev.pdx`).  Target API: `elevate_client_acquire` for
  the device-write capability + `elevate_client_require` at each
  raw-block write in the format loop.  Distinct from mount / umount
  in that mkfs uses a longer duration budget (device-format may take
  minutes for a large volume).

None of these three is *migrated* yet; they are architecturally
committed callers whose refusal-path already routes through
`libpdx-elevate`'s taxonomy.  Re-verified 2026-09-11 against each
repo's `@main` `src/`:

- `mount.pdxfs@main` `src/elevate.pdx` (477 lines): still returns
  `MOUNT_ELEV_DENY` unconditionally (`mov rax, 0; ret`); every
  `elevate_client_acquire` mention is a comment describing the
  future landing. Unchanged.
- `umount.pdxfs@main` `src/elevate.pdx` (203 lines): two fail-closed
  stub entry points now — the existing `elevate_request_force_unmount`
  (umount.M3-002) plus a NEW `elevate_request_system_unmount`
  landing tagged `umount.pdxfs.LE-001 (#22)`. Both return
  `ELEV_DENY (0)` unconditionally; still no dispatch into this
  library. Discovered this pass — added to the structural-consumer
  set.
- `mkfs.pdxfs@main` `src/elevate_wire.pdx` (314 lines): still
  fail-closed. Every `elevate_client_acquire` /
  `elevate_client_cap_bind_scope` / `elevate_client_require_scoped`
  mention is a header-comment planning note for the M3 landing.
  Unchanged.

A cross-repo change list matching broker-cap plumbing to their call
sites is filed on the paideia-os side.

### Candidate callers (org-wide scan, 2026-09-11)

A grep for `elev` filenames across every `paideia-os/*` src/ turned
up ONE additional module not previously catalogued:

- **[mv](https://github.com/paideia-os/mv)** — *architecturally
  committed, not yet linking libpdx-elevate.* `mv@main`
  `src/elevate.pdx` (367 lines, `mv.M3-004`, mv#11) opens the
  elevate hop for cross-user-boundary moves by going DIRECTLY to
  `sys_svc_lookup("svc.elevate-broker")` + `sys_ipc_send` rather
  than through any `elevate_client_*` entry point (grep count for
  `elevate_client` in the file: 0). Its own module header names
  `libpdx-elevate.M3` as the intended eventual dispatch target
  ("A future libpdx-elevate landing will swap to the full
  protocol"). Tracked as a v1.1.x follow-up: file an mv-side
  issue analogous to shell's when broker-cap plumbing is available
  in mv's caps.decl.

All other repos scanned (`cat`, `cp`, `doc`, `edit`, `fetch`, `line`,
`ls`, `mkdir`, `pdxclock`, `pdxcurl`, `pdxdig`, `pdxpaint`, `remote`)
carry no `elev*.pdx` module in their `src/` and no `elevate_client`
symbol was surfaced by the file-listing scan.

**What "verified" means above:** confirmed against each repo's source
at the pass timestamp (2026-09-11) by fetching raw file content from
`raw.githubusercontent.com/paideia-os/<repo>/main/src/` and grepping
locally (GitHub's `search/code` API returned zero results across the
whole org for the query, an index freshness artefact rather than a
truthful zero — verified against known non-zero live occurrences).
A caller repo's own issue tracker remains authoritative for whether
it has migrated since this timestamp.

## Version

**v1.0.0** — R49 shared library, first signed release (2026-08-22). M1–M5
closed. `manifest.pdxsig` is the dual-signed release manifest for THIS
tag, its signature blocks carrying the
`<MLDSA65-SIG:STUB-PENDING-V0.33-CRYPTO-KDF>` sentinel until the
toolchain crypto tag is reachable. `doc/libpdx-elevate.pdxdoc` is the I7
reference, with a §POSIX DIFFERENCES five-axis contrast against `sudo` /
`setuid`. Milestone breakdown and cross-repo dependencies: see
`design/tooling/r49-r50-plan.md` §5.14 in
[paideia-os](https://github.com/paideia-os/paideia-os).

**v1.1.0 (in progress, unreleased)** — the post-1.0.0 hardening wave
(`.plans/enhancement-plan.md`), issues #11–#17. The 1.0.0 client half
was defensible as a *protocol helper* but not as *the elevate gate*:
its one entry point every real caller reached for
(`elevate_client_request`) never dispatched, and the library's own
docs sanctioned reading its return either way. v1.1.0 adds a
credential-shaped surface (`elevate_client_acquire` →
`elevate_client_require[_scoped|_j]`) alongside the pre-existing
status-shaped one (`elevate_client_request_ex[_j|_r|_ctx]`), retires
the ambiguous stub name, and makes grant amplification auditable. See
`STATUS.md`'s M6 section for the full per-issue breakdown and what
remains explicitly deferred (kernel broker daemon body, full
singleton retirement, libpdx-cap.M2 / libpdx-audit.M2 swaps).
`CHANGELOG.md` carries the running Unreleased entry; `caps.decl` and
`deps.list` are updated per-entry-point as each issue lands, but the
NEXT signed manifest/tag is a separate release step (`.plans/
mirror-push.md`) not yet run.

## Examples

**A credential-shaped grant, not a status to misread (v1.1.0,
recommended for any new caller — ENH-001/002).** One call assembles,
sends, journals-with-retry, mints, and shadow-binds; the return is
either a `row_id` handle (`< 16`) or an error — never a sentinel that
could be misread as "proceed" the way the retired `ELVC_STUB` was (see
`elevate_client.pdx`'s WHY THE RENAME note). The privileged operation
then re-asserts the SAME handle before every mutating step, so omitting
the gate is a missing argument, not a skipped `cmp`.

```
mov rdi, 0x01;                     // caps
mov rsi, 60000000000;              // dur = 60 s
lea rdx, [rip + _req_buf];         // 32-byte scratch
mov rcx, 7;                        // reply_ep_id, must be in [1..127]
lea r8,  [rip + _reply_buf];       // 32-byte scratch
lea r9,  [rip + _mint_ctx];        // 40-byte: parent_ep_slot, request_id,
                                    // requester_pid, target_cap_kind,
                                    // target_cap_rights
call elevate_client_acquire;
cmp rax, 16;                       // row_id always < 16; every error >= 0xFFFFEA00
jae handle_error;
mov r13, rax;                      // r13 = row_id (the HANDLE)

// ... later, once per mutating step of the privileged operation:
mov rdi, r13;                      // row_id
mov rsi, 0x01;                     // needed_caps for THIS step
call elevate_client_require;       // no broker hop -- one clock read
cmp rax, 0;                        // ELCA_OK -> proceed with this step
jne handle_refused;                // ELCA_ERR_EXPIRED / _CAPS_INSUFFICIENT
```

**The lower-level status-shaped surface `elevate_client_acquire` is
built on (M2) still exists** for a caller that only wants a validated
APR and no handle/mint. Seed the client policy with
the same rule the founder signed into the kernel table, bind the caller
identity, then let `timeout_ns = 0` pick the deadline by classification.

```
mov rdi, 0;                        // target_fp_lo = 0 (any user)
mov rsi, 0x01;                     // caps mask
mov rdx, 60000000000;              // max_duration_ns = 60 s
mov rcx, 5;                        // rate_per_hour
call elevate_client_policy_install;

mov rdi, r14;                      // caller fingerprint (low 64 bits)
call elevate_client_set_target_fp_lo;

mov rdi, 0x01;                     // caps
mov rsi, 60000000000;              // dur = 60 s
lea rdx, [rip + _req_buf];         // 32-byte scratch
mov rcx, 7;                        // reply_ep_id, must be in [1..127]
lea r8,  [rip + _reply_buf];       // 32-byte scratch
mov r9,  0;                        // 0 -> fast (hit) or human (miss)
call elevate_client_request_ex;
cmp rax, 0;                        // ELVC_OK: reply_buf holds the APR
jne handle_error;
```

**Audited, retried, lifetime-bounded (M3).** `_ex_r` journals every
attempt and retries only the three transport symptoms; the caller then
binds the shadow deadline and self-invalidates at expiry.

```
mov rdi, 3;                        // attempts in [1..8]
call elevate_client_retry_set_max_attempts;
mov rdi, 0x01;
mov rsi, 60000000000;
lea rdx, [rip + _req_buf];
mov rcx, 7;
lea r8,  [rip + _reply_buf];
mov r9,  0;
call elevate_client_request_ex_r;  // ELVR_ERR_EXHAUSTED if the broker
cmp rax, 0;                        // never recovered
jne handle_error;

// Bind the granted lifetime, then later self-invalidate.
mov rdi, r13;                      // row_id from elevate_client_cap_mint
mov rsi, 60000000000;              // dur_ns
call elevate_client_cap_bind_expire;

mov rdi, r13;
call elevate_client_cap_check_and_revoke;
// ELCC_STATE_LIVE (0xFFFFEA34) | ELCC_STATE_REVOKED (0xFFFFEA36)
```

## License

MIT — see LICENSE.
