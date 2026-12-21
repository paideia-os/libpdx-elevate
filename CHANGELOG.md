# libpdx-elevate — CHANGELOG

All notable changes to `libpdx-elevate` are recorded here.  The format
follows the paideia-os manifest convention: one section per released
version, newest first, dated by release-tag day.  Every entry is
authoritative for what the corresponding signed `manifest.pdxsig`
covers.

---

## Unreleased

_No pending entries._

---

## [5.1.0] — 2026-12-20

- `elevate_user_sys` names `SYS_IPC_SEND`, `SYS_IPC_RECV` and `SYS_CLOCK_READ_NS` from paideia-os's `KernelIface` (paideia-os#2814). Needs `kernel_iface.o` in the image's link.

---

## [5.0.0] — 2026-12-19

- The seed's send entry is the broker's kernel row, `KSVC_REF | ELVU_BROKER_KSVC` (paideia-os per-task-cspace step 5); a raw endpoint id is refused before the send. `ELVU_BROKER_ENDPOINT` is gone.

---

## [4.0.0] — 2026-12-19

- `elevate_user_request` sends a 32-byte IPC v2 header whose xfer[0] is `ELVU_XFER_REPLY` of the seeded reply slot, so the broker answers the handle it receives rather than a reply id (paideia-os per-task-cspace step 4, #2791). The seed check accepts a badged send cap (the broker reads the badge as the asker) and a reply endpoint with any id, so a fresh endpoint passes.

---

## [3.1.0] — 2026-12-19

- `ElevateUser` names the broker's policy kinds its callers ask for, `ELVU_KIND_MOUNT_ROOT` and `ELVU_KIND_PDXFS_ADMIN`, so rm, mkfs.pdxfs, mount.pdxfs and umount.pdxfs reach the broker through `elevate_user_*` (paideia-os #2797).

---

## [3.0.0] — 2026-12-19

- Split (paideia-os #2785, #2788): `src/*.pdx` is a ring-3 client over raw syscalls and seeded caps (`elevate_user_request/_require/_release`), `src/kernel/` the kernel-side set; `elevate_client_require` and `_check_grant` compare kinds for equality (`ELCA_ERR_WRONG_KIND`), and `request_ex` sends `elevate_client_set_key`'s key (`ELVC_CTX_KEY_OFF` for the ctx variants). The kernel-side reply and EXP takes pass their buffer's size as `endpoint_take_pending`'s `dst_max` (paideia-os #2789).

---

## [2.0.0] — 2026-12-19

- Requests use svc.elevate-broker's layout (kind, key, window, reserved, id; paideia-os #2781): `elevate_request_write_frame(buf, kind, key, window_ns, req_id)`; `elevate_client_recv_reply` takes `req_buf`, drops a reply whose id is not the request's (`elevate_request_reply_check`) and returns `ELVC_ERR_DENIED` for a refusing verdict.

---

## [1.2.0] — 2026-09-13 — Wave R cohort (#23, #24, #25, #33, #34)

Five-issue landing closing out the M2 / M6 follow-up wave opened at
v1.1.0's cut. Both PENDING cross-repo dependencies (`libpdx-cap`,
`libpdx-audit`) stay PENDING, but every call site that was blocked on
them now has a real, named, WEAK-stubbed swap site instead of a
passthrough placeholder or a bare `ret`.

| ID | # | Landing |
| --- | --- | --- |
| M2-001 | 23 | `cap_narrow_rights(cap_id, rights_mask) -> cap_id` (`src/elevate_client_cap.pdx`) -- WEAK stub matching libpdx-cap's real API signature one-for-one (AND rights_mask against a dummy full-rights mask, discard, return cap_id unchanged). `elevate_client_cap_narrow_stub` (the pre-existing rights-only shape) is retained byte-for-byte for source compatibility. |
| M2-003 | 24 | `tests/elevate_broker_witness.pdx` (`Module ElevateBrokerWitness`) -- acquire -> require -> cap_narrow -> check_and_revoke -> revoke_cascade sequence against the client library's own broker-facing surface, gated by a module-level `BROKER_AVAILABLE` constant (0 today; no live daemon reachable from this repo's boot-witness harness) that no-ops the sequence to a SKIP-success. |
| M2-004 | 25 | `tests/elevate_fail_closed_audit.pdx` (`Module ElevateFailClosedAudit`) -- dedicated audit-first / fail-closed regression witness, carved out of `tests/elevate_client_journal_test.pdx` stage 9: a staged wire-hop failure yields a non-zero caller-visible error, a durable REQ audit record written BEFORE that error propagates, and no partial-success state (no APR record; reply_buf byte-for-byte unchanged from its pre-call poison pattern). |
| M6-001 | 33 | `src/elevate_audit_sink.pdx` (new file, `Module ElevateAuditSink`) -- `elevate_audit_sink_append(kind, seq, actor_fp_lo, body0, body1, body2) -> u64`, the named public sink entry point. `elevate_client_journal.pdx`'s private `_elevate_client_audit_file_append` (unchanged 5-arg signature; all four call sites untouched) now delegates here instead of a bare `ret`. Still fail-CLOSED / WEAK: libpdx-audit exports no `audit_file_append` at any version reachable from this workspace, so the body accepts every argument and returns 0 (success) without writing a line. |
| M6-002 | 34 | `elevate_client_last_audit_seq(h)` / `elevate_client_last_audit_kind(h)` (`elevate_client_journal.pdx`) -- client-facing attribution getters over the per-handle shadow fields LE.M5-001 (#31) already introduced. `elevate_client_journal_op`'s success path now also stamps `elevate_client_cap_bind_last_audit(row_id, seq, kind=ELVJ_EVT_OP)`, matching what `elevate_client_cap_attest` already did for ATTEST records; `journal_req` / `journal_apr` are documented exclusions (no row exists yet at either point in the flow). |

Dependency status (unchanged, both still PENDING -- see `deps.list`):

- `libpdx-cap >= 0.2.0` PENDING -- `cap_narrow_rights` is a WEAK local
  stub pending libpdx-cap.M1-002.
- `libpdx-audit >= 1.2.0` PENDING -- `elevate_audit_sink_append` is a
  WEAK local stub pending libpdx-audit#32's `audit_file_append`.

---

## [1.1.0] — 2026-09-11 — signed release cut (LE.M1-003, #21)

First signed release since v1.0.0 (2026-08-22). This v1.1.0 tag
subsumes the two retired unsigned landing markers v1.1.1 (LE.M3-001
real-mint-args fix on top of the M6 enhancement wave + LE.M1-M3
multilevel-chain foundations, 2026-09-02) and v1.1.2 (LE.M1-polish +
LE.M2-hardening, 2026-09-02), plus the LE.M4-M7 follow-up landings
that arrived on `main` between 2026-09-02 and 2026-09-11. Both marker
tags were annotated-but-unsigned per the mirror-push runbook's
"landing marker" convention; v1.1.0 is the first tag both `paideia-as
release --sign` and the `pkgs.paideia-os` re-sign gate treat as a real
release. Manifest body under `manifest.pdxsig` is hash-stable and
signature-ready; the two `[signature.*]` blocks carry the
`<MLDSA65-SIG:STUB-PENDING-V0.33-CRYPTO-KDF>` sentinel until the
`paideia-as v0.33-crypto-kdf` tag becomes reachable through the
toolchain (unchanged from the v1.0.0 discipline).

Semver rationale (backward step 1.1.2 → 1.1.0): both prior 1.1.x
labels were landing markers, never signed and never mirrored. v1.1.0
is the AUTHORITATIVE first minor after v1.0.0. `.plans/mirror-push.md`
was rewritten to bind `$VERSION` to whatever HEAD carries (rather
than hard-coding `1.0.0`) precisely to accommodate this consolidation
window.

Coverage — every landing since v1.0.0 the manifest body hashes:

| Wave | Issues | Content |
| --- | --- | --- |
| M6 enhancement wave | #11-#17 | Credential-shaped surface (`elevate_client_acquire`, `_require`, `_require_j`, `_require_scoped`); `_journal_op` per-op audit; `_request_ex_ctx` explicit-context primitive; `elevate_client_request` renamed to `_request_norealize` (source-breaking). |
| R90-XREPO.011 client-side outcome | #18 | `elevate_client_classify_outcome` / `_request_outcome` — ALLOW/DENY/TIMEOUT enum over the ELV*_ERR_* taxonomy. |
| LE.M1 unit-test coverage | #19 | Four new witnesses (send / acquire / journal / retry). |
| LE.M1 ctx expansion | #20 | `_ex_j_ctx` / `_ex_r_ctx` / `_acquire_ctx` ctx-carrying twins; legacy `_ex_j` / `_ex_r` / `_acquire` refactored to thin wrappers over the ctx variants via `_elevate_client_build_default_ctx`. |
| LE.M1 caller-list re-verification | #22 | README/STATUS Callers section refreshed against every downstream repo at HEAD (2026-09-11 timestamp). |
| LE.M1 band collision defence | #37 | `tests/elevate_client_bands_test.pdx` witness — telescoping-band assertions over all nine status bands. |
| LE.M2 audit mirror | #38 | `elevate_client_journal_req/_apr/_op` + `_cap_attest` + `_journal_revoke_cascade` mirror through `libpdx-audit`'s `!{mem} @{}` `audit_append_leaf` — additive; effect set preserved (no v2.0 cap-manifest ripple). |
| LE.M3 multilevel-chain foundations | #26-#28 | `elevate_client_cap_derive` (v1.1.1 mint_ctx_ptr real-mint-args fix); parent-row shadow map (`_bind_parent`, `_get_parent`, `_get_depth`); `MAX_DELEGATION_DEPTH = 4`. |
| LE.M4-001 per-cap-mask duration ceilings | #29 | `elevate_request_duration_valid_for(caps, dur)` + per-bit ceiling table + `ELV_ERR_DUR_EXCEEDS_CEILING`. |
| LE.M4-002 idle-time reap | #30 | `elevate_client_cap_reap_expired` + `elevate_client_shutdown` + `ELVJ_EVT_REAP = 7`. |
| LE.M5 attestation | #31, #32 | `elevate_client_cap_attest` + `ELVJ_EVT_ATTEST = 4`; `_bind_attestation_required` + `_get_attestation_required` + derive-gate. |
| LE.M6-001 audit-sink call sites (STUB) | #33 | Four call sites wired to a bare-`ret` `_elevate_client_audit_file_append` helper; fail-CLOSED. Real transport swap when libpdx-audit#32 lands. Issue #33 STAYS OPEN. |
| LE.M7-001/002 revoke cascade | #35, #36 | `elevate_client_cap_revoke_cascade` + `elevate_client_cap_drain_broker_exp` + `ELVJ_EVT_REVOKE_CASCADE = 5`. |
| LE.M7 cascade-fail marker | #53 | `ELVJ_EVT_CASCADE_ABORT = 6` + `elevate_client_journal_cascade_abort`. |
| LE.M1-polish | #40-#47 | Alignment fix in `_request_norealize`; test-fingerprint newline strip; `.pdxdoc` refresh; LE.M3 witness; `elcq_rs_/sc_` label collision fix; README callers subsection; STATUS followups rewrite; `ELCC_ERR_ZERO_GRANT` distinct sentinel. |
| LE.M2-hardening | #48-#52 | `recv_reply` rdx clobber; `check_and_revoke` shadow-map scrub; `derive` bind-return propagation; `recv_reply` upper-bound gate; `acquire` `reply_buf` null gate. |

Dependency status at v1.1.0 cut (both stay PENDING; see `deps.list`
for the LE.M2-001 / LE.M2-002 swap sites):

- `libpdx-cap >= 0.2.0` PENDING — `elevate_client_cap_narrow_stub`
  swap awaits libpdx-cap.M2 `cap_narrow_rights`.
- `libpdx-audit >= 1.2.0` PENDING (LE.M6-001, added 2026-09-11) —
  file-sink `audit_file_append` awaits libpdx-audit#32; the four
  LE.M6-001 call sites are wired to a STUB helper that fail-closes.
- `libpdx-audit >= 1.1.2` PENDING (LE.M2-002) — the leaf-shape
  `audit_append_leaf` mirror is source-compatible; the wider
  `audit_begin` / `_record_output` / `_commit` swap would ripple
  `!{mem, sysreg} @{cap, sched}` up through this library's public
  surface and force a v2.0 cap-manifest break on every downstream
  tool, so it stays deferred.

Kernel substrate: unchanged from v1.0.0 (KIND_ELEVATE_CHANNEL = 0x191
per paideia-os#1626; broker registration #1627; wire codec #1549;
policy table #1550; user_events_journal #1544). Additionally consumes
the post-v1.0.0 landings paideia-os#2117 (`sched_wait`), #2118
(`elevate_channel_row_set_expire`), #2119 (`/system/policy` format +
seed), #2121 (fail-closed policy), #2122 (broker daemon dispatch body)
— all reachable at paideia-os HEAD.

`caps.decl` v1.1.0 grants (union of v1.0.0's five entries plus the
following, added incrementally through this window): `elevate_client_
journal_op`, `elevate_client_cap_attest`, `elevate_client_cap_revoke_
cascade`, `elevate_client_cap_reap_expired`, `elevate_client_shutdown`,
`elevate_client_cap_drain_broker_exp`, `elevate_client_request_ex`,
`elevate_client_request_ex_j`, `elevate_client_request_ex_r`,
`elevate_client_require`, `elevate_client_require_j`, `elevate_client_
require_scoped`, `elevate_client_request_ex_ctx` /
`_request_ex_j_ctx` / `_request_ex_r_ctx`, `elevate_client_acquire` /
`_acquire_ctx`. No `KIND_SUPERVISOR` anywhere; every cap either
narrowed to a specific object (`broker_ep_id`, `reply_ep_id`,
`row_id`, `uej`) or opaquely brokered through `svc.*` lookup.

The remainder of this v1.1.0 section (below) preserves the per-wave
landing prose verbatim from the pre-cut CHANGELOG state, so an
auditor can walk from "what the tag covers" to "why each landing
went in" without leaving the file.

---

### #33 — LE.M6-001 signed audit sink to `/system/audit/elevate.log` (PARTIAL, STUB — 2026-09-11)

- Named gap partially closed: every audit record today flows via
  `uej_append(UEJ_KIND_ELEVATE=5, ...)` into the kernel user-events
  journal, and (since LE.M2-002 / #38) additionally mirrors through
  `libpdx-audit`'s in-memory `audit_append_leaf`.  Neither path
  produces a userspace-file-form of the audit trail -- a tool like
  `cat /system/audit/elevate.log` cannot enumerate historical grants.
  The R90-XREPO.011 wave established `/system/audit/*.log` as the
  canonical userspace-visible sink; issue #33 wires this sink into
  the four elevate audit-emitting sites (`elevate_client_journal_
  req/_apr/_op` + `elevate_client_cap_attest`).
- **Dep status: `libpdx-audit#32` filed (2026-09-11), not yet resolved.**
  The proposed `audit_file_append(path_ptr, path_len, line_ptr,
  line_len) -> u64` does not exist at any `libpdx-audit` version --
  see the newly-added first `libpdx-audit >= 1.2.0` PENDING line in
  `deps.list` for the cascade note.
- **STUB body landed** in `src/elevate_client_journal.pdx`:
  ```
  _elevate_client_audit_file_append : (u64, u64, u64, u64, u64) -> ()
    !{mem} @{}
    // STUB(libpdx-audit#32).  Bare `ret`.  Fail-CLOSED.
  ```
  Five params (seq, actor_fp_lo, body0, body1, body2); kind is
  hardcoded to `UEJ_KIND_ELEVATE` (5) inside the helper when the swap
  lands, staying at 5 params to reserve headroom under the paideia-as
  0.36+ 6-param unsafe-body cap.  Effect tail `!{mem} @{}` matches
  the four calling bodies precisely so this stub's presence does NOT
  widen any downstream effect signature -- exactly the property
  LE.M2-002 (#38) landed by adopting `audit_append_leaf`'s
  `!{mem} @{}` leaf over the `audit_begin/_record_output/_commit`
  trio's wider tail.
- **Four call sites wired** (STUB is invoked at each; no line reaches
  disk today):
    - `elevate_client_journal_req` (body0 = `ELVJ_EVT_REQ` = 1)
    - `elevate_client_journal_apr` (body0 = `ELVJ_EVT_APR` = 2)
    - `elevate_client_journal_op`  (body0 = `ELVJ_EVT_OP`  = 3)
    - `elevate_client_cap_attest`  (body0 = `ELVJ_EVT_ATTEST` = 4)
  Each site inserts the stub call inside its existing post-`uej_
  append` success block, using the live seq (stashed under the
  alignment pad at `[rsp+8]`) + the actor + the three body words the
  matching `uej_append` call already received.
- **Path constant** landed:
  `LE_AUDIT_SINK_PATH : [u8; 26] = "/system/audit/elevate.log\0"`
  (25 chars + `\0`).  Reserved for the swap's first arg to
  `audit_file_append`.
- **Line format** (documented in the source header, deferred to the
  swap for actual marshalling):
  ```
  <seq>  <kind>  <actor_fp_lo:016x>  <body0:016x>  <body1:016x>  <body2:016x>
  ```
  Six whitespace-delimited fields, one line per record.
  `awk '{print NF}' == 6` verification (issue #33 AC) becomes
  actionable once the swap lands; the four call sites are in place
  today so no caller-side wire-up is needed at the swap.
- New witness `tests/elevate_client_audit_sink_test.pdx`, fingerprint
  `LIBPDX-ELEVATE LE.M6 AUDIT-SINK OK`.  Four stages verify the
  seq-return contract of `journal_req/_apr/_op` under the newly-wired
  stub call site (proves fail-closed = "no line written" NOT
  "seq path broken").  The four-arg attest site is transparent to the
  stub and its seq path is already exercised by
  `tests/elevate_client_attest_test.pdx`; a duplicate stage here
  would re-run the same no-op stub without adding a distinct
  assertion.  Stages 5-8 (actual line inspection + `awk` verification)
  land alongside the stub-to-real swap under the LE.M6-001 follow-up.
- `caps.decl` unchanged today (the stub body writes nothing).  When
  `libpdx-audit#32` resolves, a `KIND_PDXFS(write, "/system/audit/
  elevate.log")` line (or whatever cap-kind `libpdx-audit#32` settles
  on) is added under each of the four wired entries in one edit.
  The manifest change is documented in the file for reviewer clarity.
- **Issue #33 stays OPEN.**  This landing wires the four call sites
  (fail-closed) so the follow-up ticket is a one-function-body swap
  rather than a repo-wide grep.  The runtime AC ("REQ+APR pair
  produces two new lines; `awk '{print NF}' == 6`") is unmet until
  the swap lands.

Semver posture: patch (`1.1.2` -> `1.1.3`). Purely additive -- no
existing signature, effect set, wire header, or payload byte moves.
The five-arg helper `_elevate_client_audit_file_append` is
private-by-convention (leading underscore) and is not a caller-visible
API surface.

### #30 — LE.M4-002 elevate_client_cap_reap_expired idle-time sweep (2026-09-11)

- Named gap closed: today the shadow deadline map at
  `src/elevate_client_cap.pdx` (`_elevate_client_cap_expire_map`, 16
  slots) is only consulted when a caller explicitly invokes
  `elevate_client_cap_check_and_revoke(row_id)` or
  `elevate_client_require(row_id, caps)`. A row minted and never
  re-checked (caller returned early, caller crashed post-mint, caller
  lost its `row_id` reference) stayed live in the kernel table until
  its cap slot was reclaimed by other means. No idle-time sweep
  existed.
- New entry point in `src/elevate_client_cap.pdx`:
  ```
  elevate_client_cap_reap_expired() -> reaped_count : u64
    !{mem} @{cap, boot}
  ```
  Walks all 16 shadow slots; for each slot whose deadline is non-zero
  and past `hpet_now_ns()`, calls `elevate_channel_cap_revoke` and
  scrubs the row's shadow state via `elevate_client_cap_scrub_row`.
  Returns the count of rows freshly revoked this call (kernel
  `ELVC_OK`).  Rows the kernel reports already revoked
  (`ELVC_REVOKE_ALREADY`), or that never made it into the kernel
  table (`ELVC_ERR_BAD_SLOT` / other refusal), are STILL scrubbed
  so the shadow stays coherent, but are NOT counted and NOT audited
  -- exactly the OK-vs-ALREADY discrimination
  `elevate_client_cap_revoke_cascade` already runs.  Idempotent: a
  back-to-back second call returns 0 by construction (every row the
  first call touched has its deadline slot scrubbed to 0 regardless
  of the kernel revoke's outcome, so the second pass skips it at the
  "deadline == 0 -> not bound" gate before any kernel touch).
- New optional teardown helper in the same file:
  ```
  elevate_client_shutdown() -> reaped_count : u64
    !{mem} @{cap, boot}
  ```
  Composes `elevate_client_cap_reap_expired` +
  `elevate_client_cap_reset` + `elevate_client_journal_reset` for
  tools whose exit path is "just stop"; returns the reap count so a
  caller can log "shut down with N grants reaped" without a separate
  call.  Tools with their own explicit revoke discipline may skip
  this helper and call `elevate_client_cap_reset` directly.
- New audit event kind in `src/elevate_client_journal.pdx`:
  `ELVJ_EVT_REAP = 7`.  Issue #30's AC text names this constant as
  "= 5" -- an apparent slip: 5 is already firmly assigned to
  `ELVJ_EVT_REVOKE_CASCADE` (LE.M7-001, #35) and 6 to
  `ELVJ_EVT_CASCADE_ABORT` (#53).  Following #35's own precedent
  exactly (#35's AC text named its constant "= 6" but landed at 5,
  the next contiguous free slot at that time), REAP lands at 7, the
  next contiguous free slot today.
- New audit sink in the same file:
  `elevate_client_journal_reap(actor_fp_lo, row_id, deadline_ns)
   -> seq | ELVJ_ERR_*` (shape mirrors
  `elevate_client_journal_revoke_cascade`; only `body0` and `body1/2`
  meanings differ).  `body1 = row_id`, `body2 = deadline_ns` -- an
  auditor can subtract wall-clock time on the surrounding uej seq
  to learn how long the row lingered past its bound, which is the
  "return early after mint" pattern issue #30 names as the reap's
  motivating case.  Best-effort discipline: `reap_expired` ignores
  the return, matching how `revoke_cascade` treats its own per-row
  audit records.
- New error code `ELVJ_ERR_REAP_JOURNAL_FAIL = 0xFFFFEA47` (slot 7
  in the shared B4 band 0xFFFFEA40..4F).  Declared for completeness /
  band coverage even though `reap_expired` deliberately ignores it.
- Journal stats table widened from 13 to 15 slots for the two new
  counters `ELVJ_ST_REAP_WRITES = 13` and `ELVJ_ST_REAP_FAILS = 14`.
  `elevate_client_journal_reset` / `_note` / `_stat` bound updated
  accordingly (13 -> 15 in all three loops / gates).  A healthy
  long-running process shows the writes counter growing SLOWLY (a
  fast-growing reap counter signals a caller that repeatedly leaks
  grants past their deadline instead of revoking them itself).
- `caps.decl` gains a stanza for the two new entry points:
  `KIND_ELEVATE_CHANNEL(revoke, row_id) +
   KIND_IPC_ENDPOINT(write, uej)`.  Union of `_check_and_revoke`'s
  cap and the audit-fanout cap the other `journal_*` entries already
  declare -- no new cap kind introduced.
- New witness `tests/elevate_client_reap_test.pdx`, fingerprint
  `LIBPDX-ELEVATE LE.M4 REAP OK`.  Eight stages: empty-map -> 0
  (stage 2), 3 injected past-deadline rows accept a count in [0, 3]
  in the boot environment (stage 3; same tolerant pattern
  `elevate_client_revoke_cascade_test.pdx`'s stages 7-8 already
  establish for their kernel-touching branch, because a boot witness
  has no live broker and `elevate_channel_cap_revoke` typically
  returns `ELVC_ERR_BAD_SLOT` for a never-minted row), shadow-scrub
  invariant on those three slots (stage 4), unconditional
  idempotency on the second call (stage 5, gated by the invariant),
  `journal_reap` OK-path + stats bump (stage 6), `journal_reap`
  bad-actor gate (stage 7), and `shutdown` clean teardown (stage 8).
  Labels prefixed `ecrpw_`.  The `ELVJ_EVT_REAP == 7` constant is
  verified by source inspection + this CHANGELOG entry rather than
  by the witness; a runtime check would need the LE.M2-002 audit
  sink, whose population depends on libpdx-audit's `audit_append_leaf`
  being resolved at boot (a PENDING dep) -- deliberately kept out of
  this witness so a boot regression in libpdx-audit does not mask a
  genuine reap regression.
- Scaffolding note for the "3 past-deadline rows" case: the witness
  injects deadlines by direct `mov [_elevate_client_cap_expire_map +
  N*8], 1` writes (value `1` sits unambiguously earlier than any
  `hpet_now_ns` reading; no arithmetic on `now_ns` needed), sandwiched
  between a full reset and the reap call.  Same idiom
  `tests/elevate_client_revoke_cascade_test.pdx`'s stage 2 already
  uses to poke non-zero values into the shadow maps.
- No caller migration required: `reap_expired` / `shutdown` are
  additive entry points.  A boot-idle wire-up (paideia-os boot
  cascade calls `reap_expired` once every ~10 s in a low-priority
  slot) is noted in this ticket for the kernel side but lives
  outside this repo.



- Named gap: `elevate_request_duration_valid` in
  `src/elevate_request.pdx` accepted any duration in `[1 s, 1 h]`
  regardless of the cap mask.  A destructive `/system` write cap was
  indistinguishable from a read-only `SIG_VERIFY_ROOT` verify at the
  packer's second gate; both slid through with a 1 h hold.  Per-cap
  ceilings restore the differentiation without breaking the
  source-compat surface (the flat validator stays; every existing
  caller is unaffected until it stops satisfying the tighter gate).
- New wire constant: `ELV_ERR_DUR_EXCEEDS_CEILING = 0xFFFFE5E9`
  (LE.M4-001 slot in the shared B1 band 0xFFFFE5E0..EF; the
  0xFFFFE5E0..0xFFFFE5E8 range that stayed reserved when B1 was
  documented at M1-001 shrinks to 0xFFFFE5E0..0xFFFFE5E8).
- New category ceiling constants (values in ns):
  - `ELV_CAP_R_ENUMERATE = 3_600_000_000_000` (1 h)
  - `ELV_CAP_R_READ      = 3_600_000_000_000` (1 h)
  - `ELV_CAP_R_WRITE     =    60_000_000_000` (60 s)
  - `ELV_CAP_R_UNLINK    =    30_000_000_000` (30 s)
  - `ELV_CAP_R_MOUNT     =    30_000_000_000` (30 s)
- New per-bit ceiling table `_elv_bit_ceiling_ns : [u64; 8]`.  Each
  of the 8 defined cap bits (0..7 per `elevate_channel.pdx §2 CAP
  BITMASK LAYOUT`) is classified into one of the five categories:
  - bit 0 PDXFS_WRITE_PKGS -> WRITE (60 s)
  - bit 1 NETWORK_FETCH_PKGS -> WRITE (60 s; fetch mutates the
    pkgs-mirror cache -- treated as write-shaped)
  - bit 2 SIG_VERIFY_ROOT -> READ (1 h; pure verify)
  - bit 3 PDXFS_WRITE_SYSTEM -> UNLINK (30 s; issue AC "destructive")
  - bit 4 USER_CREATE -> WRITE (60 s)
  - bit 5 USER_REVOKE -> UNLINK (30 s; irreversible principal delete)
  - bit 6 HW_MINT -> WRITE (60 s; unknown-category default per AC)
  - bit 7 DRIVER_MINT -> WRITE (60 s; unknown-category default per AC)
- New validator
  `elevate_request_duration_valid_for(caps, dur) -> u64 !{} @{}`
  walks bits 0..7 of `caps`; for each set bit it looks up the
  per-bit ceiling in the read-only `_elv_bit_ceiling_ns` table and
  keeps a running min.  Returns `1` when `dur <= running_min`, or
  `ELV_ERR_DUR_EXCEEDS_CEILING` otherwise.  No callee-save push and
  no alignment pad -- straight-line leaf function; loop uses SIB
  addressing `[rcx + rax * 8]` for the per-iter table load and
  right-shifts the caps working copy by 1 each iteration.
- Packer wire-in: `elevate_request_pack_op_word` now runs three
  gates in sequence -- (1) `cap_mask_valid` -> BAD_MASK, (2)
  `duration_valid` -> BAD_DUR (flat range, unchanged), (3)
  `duration_valid_for` -> DUR_EXCEEDS_CEILING (per-bit ceiling).
  The two callee-save pushes (r12=caps, r13=dur) already in the
  packer suffice for the third nested call.  `elevate_request_
  write_frame` inherits the ceiling gate transparently: its
  existing `shr rax, 24; jnz elreq_wf_pack_err` propagation clause
  treats the new error the same as every other 0xFFFF-band ELV_
  ERR_* and returns it unchanged with `buf` UNMODIFIED (partial-
  write invariant preserved).
- `elevate_request_duration_valid` is now documented DEPRECATED
  for pre-packer client-side gating.  It stays available for
  source-compat and is still called by the packer as its second
  gate for the specific ELV_ERR_BAD_DUR return; new callers should
  use `elevate_request_duration_valid_for`, which subsumes the flat
  gate's semantic for any non-empty cap mask (every per-bit
  ceiling is `<= ELV_DUR_MAX_NS` by construction).
- New witness `tests/elevate_request_ceiling_test.pdx` --
  fingerprint `LIBPDX-ELEVATE LE.M4 CEILING OK`.  Eleven stages
  exercise (i) the validator on read-only-passes, destructive-
  refuses, mixed-mask-min-wins, and boundary-at-ceiling cases;
  (ii) the packer's third gate propagating the ceiling error;
  (iii) `elevate_request_write_frame`'s pack-err clause carrying
  the new error through unchanged with `buf` untouched; (iv) the
  named-category equality invariants (ENUMERATE == READ,
  UNLINK == MOUNT); (v) B1 band membership + neighbor-slot
  distinctness for the new error.  Every ceiling value (60e9,
  30e9, 3600e9) exceeds imm32 signed and is staged in a scratch
  register before compare; the 0xFFFFE5E9 error literal is
  likewise staged.  Labels prefixed `erctw_` (disjoint from every
  other witness prefix in this library).
- No caller migration required: the only caller of the packer
  today is `elevate_request_write_frame`, which propagates the
  ceiling error through its existing pack-err clause unchanged.
  Downstream `elevate_client_*` entry points that dispatch through
  `write_frame` (elevate_client / elevate_client_send / elevate_
  client_journal / elevate_client_retry / elevate_client_acquire)
  observe the new error at their own return sites without a source
  edit; a consumer requesting a destructive cap for `> 60 s` now
  fails at the packer instead of at the broker, matching issue
  #29's consumer-impact paragraph.
- File header §"ERROR BAND" and §"LE.M4-001: PER-CAP-MASK DURATION
  CEILINGS" refreshed; `elevate_request_write_frame`'s return-code
  table extended with the new error; `STATUS.md` gains an
  LE.M4-001 section under M4 (see companion entry).

### #22 — LE.M1-004 README/STATUS Callers list accuracy re-verification (2026-09-11)

- Doc-only pass. No source, test, `caps.decl`, `deps.list`, or
  `manifest.pdxsig` change. Refreshes the README Callers section and
  the STATUS M6 close-out so the v1.1.0 signed release tag is not
  cut over stale caller claims (ENH-007 timestamp was 2026-08-25).
- Verification method: `raw.githubusercontent.com/paideia-os/<repo>/main/src/`
  fetch + local grep per caller. GitHub's own `search/code` API
  returned zero across the whole org for `elevate_client` (index
  freshness artefact vs. known non-zero live occurrences), so this
  pass avoids relying on it.
- Result per caller:
  - `rm@main` `src/elevate.pdx:234` — STILL emits
    `call elevate_client_request;` (retired name per ENH-005 / #12).
    UNCHANGED since 2026-08-25; blocker is in `rm`'s own repo.
  - `pkg@main` `src/pkg_elevate.pdx:213` — now emits
    `call elevate_client_request_norealize;` (pkg.ENH-008 / #33).
    MIGRATED (name-only rename; disposition logic unchanged).
  - `shell@main` — zero `call` instructions into any
    `elevate_client_*` entry point across
    `broker_bind.pdx`/`shell.pdx`/`session.pdx`/`exec.pdx`/
    `dispatch.pdx`/`syscall.pdx`; every `elevate_client` mention
    is a shape-reference comment. STILL NOT LINKED.
  - `mount.pdxfs@main` `src/elevate.pdx` — fail-closed stub,
    unchanged.
  - `umount.pdxfs@main` `src/elevate.pdx` — existing
    `elevate_request_force_unmount` stub unchanged, plus new
    `elevate_request_system_unmount` stub landed (umount.LE-001 /
    #22). Both fail-closed.
  - `mkfs.pdxfs@main` `src/elevate_wire.pdx` — fail-closed stub,
    unchanged.
- Newly discovered caller: `mv@main` `src/elevate.pdx` (mv.M3-004 /
  mv#11) opens the elevate hop by going DIRECTLY to
  `sys_svc_lookup("svc.elevate-broker")` + `sys_ipc_send` rather
  than through any `elevate_client_*` entry point (grep count in
  the file: 0). Architecturally committed to a future
  `libpdx-elevate.M3` swap per its own module header. Added to
  README under a new "Candidate callers" subsection.
- README Callers section now carries a 2026-09-11 verification
  timestamp on every row plus a "candidate callers" subsection for
  the mv discovery.
- STATUS.md gains an `LE.M1-004 caller-list re-verification pass`
  section under M6 close-out that mirrors the README table.
- Unblocks LE.M1-003 (v1.1.0 signed release tag): YES. Tag itself
  is a separate mirror-push step (`.plans/mirror-push.md`).

### #20 — LE.M1-002 explicit-context (ctx) variants for `_ex_j`, `_ex_r`, `acquire`

- Three new ctx-carrying entry points -- structural extension of the
  ENH-006 (#17) discipline (which had scoped `elevate_client_request_
  ex_ctx` to the core primitive only) up through the whole audit +
  retry + acquire stack:
  - `elevate_client_request_ex_j_ctx(caps, dur, req_buf, reply_ep_id,
    reply_buf, ctx_buf) -> u64 !{mem} @{boot}`
    (`src/elevate_client_journal.pdx`). Byte-for-byte the same
    audit-first flow as `_ex_j` (journal REQ → dispatch → journal APR)
    with two coupled swaps: actor_fp_lo read from `ctx_buf[+0]`
    instead of the process-global via `elevate_client_get_target_fp_
    lo`, and step 3 dispatches through `elevate_client_request_ex_ctx`
    so the same ctx carries `target_fp_lo` / fast / human /
    explicit_timeout end-to-end. Labels prefixed `elcj_xc_`.
  - `elevate_client_request_ex_r_ctx(caps, dur, req_buf, reply_ep_id,
    reply_buf, ctx_buf) -> u64 !{mem} @{boot}`
    (`src/elevate_client_retry.pdx`). Same retry loop as `_ex_r`; each
    attempt fires through `_ex_j_ctx` instead of `_ex_j` so actor
    identity + timeout classification stay stable across retries.
    Labels prefixed `elcr_xc_`.
  - `elevate_client_acquire_ctx(caps, dur, req_buf, reply_ep_id,
    reply_buf, ctx_buf) -> u64 !{mem} @{boot, cap}`
    (`src/elevate_client_acquire.pdx`). SIX-argument SysV call --
    initially drafted as a 7-arg call (targeting paideia-as's
    stack-passed 7th-arg support in `tests/build-emit/sysv_x64_
    7arg_callee_stack_read.pdx`), but paideia-as's unsafe-body encoder
    refused at build time with `error[B1708]: a @no_frame (or unsafe-
    bodied) lambda cannot accept more than 6 parameters` -- the 7-arg
    support applies to SAFE lambdas only; every asm block in this
    library uses `unsafe { ... }` and demoting one function to a safe
    body would break the inline-asm composed flow. Fix folds
    `mint_ctx_buf` into `ctx_buf` at `[+32]`: the ctx buffer grows
    from 4 words / 32 bytes (ENH-006 layout) to 5 words / 40 bytes.
    `_ex_ctx`, `_ex_j_ctx`, and `_ex_r_ctx` never read `[+32]` and
    are unchanged -- a caller composing only those may pass a 32-byte
    buffer; a caller feeding `_acquire_ctx` MUST own a 40-byte buffer
    with a non-zero mint_ctx pointer at `[+32]`. Same composed acquire
    flow as `_acquire` with step 2 dispatched through `_ex_r_ctx`.
    Gate priority: `ctx_buf==0` fires FIRST (widest surface), then
    `[ctx_buf+32]==0` (mint_ctx_buf) via `ELCA_ERR_BAD_BUF`, then
    `reply_buf==0` via `ELCA_ERR_BAD_REPLY_BUF`. Labels prefixed
    `elca_aqc_`.
- Every ctx variant returns `ELVC_ERR_BAD_CTX (0xFFFFEA06)` on
  `ctx_buf == 0`, before any state mutation -- the same code
  `elevate_client_request_ex_ctx` already uses, so a caller sees
  ONE band-B2 code across all four ctx entry points.
- Three process-global-singleton legacy entry points (`_ex_j`,
  `_ex_r`, `_acquire`) are REFACTORED into THIN WRAPPERS over the ctx
  twins via a shared helper:
  - New private-by-convention helper `_elevate_client_build_default_
    ctx(ctx_buf_out, explicit_timeout_ns) -> ()`
    (`src/elevate_client_send.pdx`, near the `ELVC_CTX_*_OFF`
    constants). Snapshots the three process-global mutables
    (`_elevate_client_target_fp_lo`, plus 0-means-default sentinels
    for `_fast_timeout_ns` / `_human_timeout_ns` -- the ctx variant's
    own timeout-resolution block already substitutes the constant
    defaults for a 0 slot, matching the getter behaviour byte-for-
    byte) into a caller-owned 32-byte ctx buffer (writes words 0..3;
    the acquire-only 5th slot at `[+32]` is unwritten by the helper
    and is populated inline by `_acquire`'s wrapper after the build
    call). Leaf; four qword stores + one bss read. `!{mem} @{}`.
  - `_ex_j` / `_ex_r` wrappers: 6 callee-save pushes to preserve args
    across the build helper + `sub rsp, 40` (32-byte stack-local ctx
    at `[rsp+0..+32)` + 8-byte alignment pad) + build call + delegate
    call to their ctx twin.
  - `_acquire` wrapper: 6 callee-save pushes + `sub rsp, 40` for a
    40-byte stack-local ctx at `[rsp+0..+40)` (5 words -- the full
    LE.M1-002-build-fix layout). Build helper writes words 0..3; the
    wrapper writes `[rsp+32] = rbp` (the caller's mint_ctx_buf
    pointer) itself, then calls `_acquire_ctx` (6-arg) with r9=ctx.
    Total frame is still 88 bytes off entry rsp -- pre-CALL alignment
    unchanged. No stack-passed 7th arg (was one in the initial
    draft; removed alongside the `_acquire_ctx` cap change).
  - Byte-identity in the single-threaded-of-intent case (the common
    case): audit journal, wire hop, cap grant, shadow binds are all
    identical to the pre-refactor implementations. Public signatures
    unchanged: no source break for any downstream caller (rm, pkg,
    mkfs.pdxfs, umount.pdxfs, mount.pdxfs).
- File-header note in `src/elevate_client_send.pdx` above the
  `ELVC_CTX_*_OFF` constants now records that FOUR consumers agree
  on the ctx layout (40 bytes / 5 words after the build-fix; the 5th
  slot at `[+32]` is acquire-only and unused by the other three):
  the ENH-006 primitive plus the three LE.M1-002 twins. New public
  layout constant `ELVC_CTX_MINT_CTX_BUF_OFF = 32`. The three legacy
  globals-based entry points are documented as thin wrappers over
  the ctx variants via `_elevate_client_build_default_ctx`.
- Regression witness: `tests/elevate_client_ctx_expansion_test.pdx`
  (8 stages, fingerprint `LIBPDX-ELEVATE LE.M1 CTX-EXPANSION OK`,
  label prefix `ecxw_`). Covers: `_elevate_client_build_default_ctx`
  byte layout (`ctx[+0]=target_fp_lo`, `+8`=`+16`=0, `+24`=explicit_
  timeout_ns; the acquire-only `+32` slot is NOT written by the
  helper and is not part of this stage's byte-identity check);
  `_ex_j_ctx(ctx_buf=0)` → `ELVC_ERR_BAD_CTX` with no journal side-
  effect (`ELVJ_ST_REQ_WRITES` stays 0); `_ex_r_ctx(ctx_buf=0)` →
  same code with no retry-budget charge (`ELVR_ST_ATTEMPTS` stays
  0); `_acquire_ctx(ctx_buf=0)` → `ELVC_ERR_BAD_CTX` via the 6-arg
  SysV call (no more hand-marshalled 7th arg after the build-fix
  reduced the arity); `_acquire_ctx` second-gate coverage --
  ctx_buf points to a REAL 40-byte buffer with `[ctx+32]=0` →
  `ELCA_ERR_BAD_BUF` (0xFFFFEA50), proves the mint-slot gate fires
  when a caller composes `_acquire_ctx` without populating the 5th
  ctx slot; `_ex_j` (legacy wrapper) audit-first invariant preserved
  (`ELVJ_ST_REQ_WRITES == 1` after a 1ns-timeout call, matching pre-
  refactor `_ex_j` behaviour); `ELVC_ERR_BAD_CTX` sits in band B2.
- Stretch AC deferred (per issue #20): the "two concurrent flows
  under a single-threaded scheduler" witness requires user-space
  threading scaffolding this library does not expose today. Filed as
  follow-up; the byte-identity regression witness (above) plus the
  ctx==0 gate coverage lands the load-bearing structural checks.
- `caps.decl` updated: `_ex_j_ctx` and `_ex_r_ctx` grouped with
  `_request_ex_ctx` under the same cap-set entry (they compose the
  same three underlying ops); `_acquire_ctx` grouped with `_acquire`.

### #19 — LE.M1-001 unit tests for send/acquire/journal/retry modules

- Four new witness files under `tests/`, closing the named gap that
  left four of the ten source modules (the largest, `elevate_client_
  send.pdx` at 40 KB, plus `_acquire.pdx`, `_journal.pdx`, `_retry.
  pdx`) without dedicated `tests/`-tree coverage alongside their
  ENH-* landings:
  - `tests/elevate_client_send_test.pdx` (12 stages, fingerprint
    `LIBPDX-ELEVATE LE.M1 SEND OK` / `... FAIL stage=<n>`, label
    prefix `ecsw_`). Covers: `pack_hdr` byte-identity vs the
    hand-computed `Frame.frame_encode` u64 (three vectors +
    field-width mask proofs for `reply_ep >0xFFFF` and `payload_len
    >0xFFFFFFFF`); `check_grant` subset semantics (equal, subset,
    superset); bounded-recv timeout via `recv_reply(reply_ep=127,
    timeout=0)`; client-side `send_req(broker_ep=200)` gate;
    `request_ex_ctx(ctx_buf=0)` full-flow entry point's client-side
    gate (isolated-unit-test analogue of the "_ex full flow against
    a stubbed broker endpoint" clause); band-membership audit for
    every `ELVC_ERR_*` in `[0xFFFFEA00..0F]`.
  - `tests/elevate_client_acquire_test.pdx` (12 stages, fingerprint
    `LIBPDX-ELEVATE LE.M1 ACQUIRE OK`, label prefix `ecaw_`).
    Covers: `mint_ctx_buf==0 -> ELCA_ERR_BAD_BUF (0xFFFFEA50)`;
    `reply_buf==0 -> ELCA_ERR_BAD_REPLY_BUF (0xFFFFEA51)`; gate
    order (both bad -> `BAD_BUF` wins); happy-path shape via the
    `ELCC_MAX_ROWS=16` invariant the acquire's `cmp rax, 16; jae`
    gate uses to discriminate `row_id` vs mint-fail passthrough;
    underlying-layer error-passthrough witnesses for B2 (`ELVC_ERR_
    LOOKUP_FAIL`), B4 (`ELVR_ERR_EXHAUSTED`), B5 (`ELCC_ERR_BAD_
    ROW`), B6 (`ELVJ_ERR_BAD_ACTOR`); B7 band-boundary check.
  - `tests/elevate_client_journal_test.pdx` (10 stages, fingerprint
    `LIBPDX-ELEVATE LE.M1 JOURNAL OK`, label prefix `ecjw_`).
    Covers: REQ / APR / OP record shapes; seq monotonicity (two
    consecutive `journal_req` calls yield strictly increasing seq
    values); `ELVJ_ERR_BAD_ACTOR (0xFFFFEA40)` gate on all three
    record entry points when `actor_fp_lo==0`; `request_ex_j`
    audit-first ordering (with `target_fp_lo` set, `REQ_WRITES==1
    AND APR_WRITES==0` after a `request_ex_j` call whose downstream
    wire hop fails on a 1 ns timeout — proves the REQ record is
    written BEFORE the wire hop per the M3-001 audit contract at
    `design/tooling/r49-r50-plan.md §5.14`); B6 band-membership
    audit for every `ELVJ_ERR_*` and discriminator ordering
    (`ELVJ_EVT_REQ<APR<OP<4`).
  - `tests/elevate_client_retry_test.pdx` (11 stages, fingerprint
    `LIBPDX-ELEVATE LE.M1 RETRY OK`, label prefix `ecrw_`). Covers:
    `set_max_attempts` `BAD_ARG` gate (0 and 9 refused); `get_max_
    attempts` default resolves to 3 after `retry_reset`; backoff-ns
    table full lookup (slots 1..8 + OOR at 0 and 9); backoff-ns
    monotone-nondecreasing over all seven adjacent pairs (1,2) ..
    (7,8); retriable-set membership + alias equality (`ELVR_
    RETRIABLE_TIMEOUT` == `ELVC_ERR_TIMEOUT`, likewise for `_SEND_
    FAIL` and `_LOOKUP_FAIL`); non-retriable representative (`ELVC_
    ERR_BAD_REPLY` distinct from every retriable code); `ELVR_ERR_
    EXHAUSTED` / `_BAD_ARG` band membership in B4 [0xFFFFEA20..2F];
    `request_ex_r` attempt-count invariant (with `max_attempts=1`,
    `ELVR_ST_ATTEMPTS==1` after one call regardless of terminal
    arm); `retry_delay(0)` hang-safety (dur=0 short-circuits before
    `hpet_now_ns`).
- Stub discipline: every test uses module-local `.bss` scratch
  buffers (`_ec[sarj]w_req_buf` / `_reply_buf` / `_mint_ctx`) for
  broker-side payloads rather than invoking `sys_ipc_send_body` /
  `sys_ipc_recv_body` on live endpoints; the two witnesses that DO
  drive the wire path (`ecjw_` stage 9 for audit-first,
  `ecrw_` stage 11 for attempt-count) use `timeout_ns=1` so
  `recv_reply` returns `ELVC_ERR_TIMEOUT` after one iteration
  regardless of broker registration state. `_ex full flow against a
  stubbed broker endpoint` is realised by driving `request_ex_ctx`'s
  client-side `ctx_buf==0` gate (ELVC_ERR_BAD_CTX arm), which
  exercises the entry point's prologue + epilogue end-to-end while
  refusing before any nested `sys_ipc_*` call fires — matching the
  isolated-unit-test constraint the task lays out.
- All four fingerprints emit via the shared `klog_s1` / `klog_s1_d1`
  wrappers with `SUBSYS_BOOT`, matching every existing sibling
  witness in this repo (`ecpw_`, `eccw_`, `ecow_`, `ecqw_`, `ecbw_`,
  `eatw_`, `eaqw_`, `ercw_`, `edbw_`). Label prefixes `ecsw_` /
  `ecaw_` / `ecjw_` / `ecrw_` are disjoint from every existing
  prefix in this library and from `elvbw_` (the kernel-side elevate-
  broker synth witness in paideia-os, a different repo).
- Fingerprint-coverage integration: paideia-os's tools/verify-
  fingerprint-coverage.sh explicitly excludes tools/user/* per its
  own scoping comment at L2791 (`libpdx-volume, libpdx-elevate ...
  don't carry paideia-os fingerprints — their own fingerprint
  coverage is tracked in their own repos`). The four new markers
  are documented here in the CHANGELOG entry above; there is no
  equivalent grep-set script inside this repo today (the M1 close
  audit noted this as a follow-up).

### #53 — LE.M7 cascade-fail: explicit abort-marker journal record

- New journal discriminator `ELVJ_EVT_CASCADE_ABORT = 6` and entry
  point `elevate_client_journal_cascade_abort(actor_fp_lo,
  packed_rows, kernel_err_code) -> seq | ELVJ_ERR_*`
  (`src/elevate_client_journal.pdx`). `body1` packs
  `(cascade_root_row_id << 32) | failing_row_id`; `body2` is the raw
  kernel error code (the `elevate_channel_cap_revoke` return that was
  neither `ELVC_OK` nor `ELVC_REVOKE_ALREADY`). New error
  `ELVJ_ERR_CASCADE_ABORT_JOURNAL_FAIL = 0xFFFFEA46`; journal stats
  table widened 11→13 slots (`ELVJ_ST_CASCADE_ABORT_WRITES = 11`,
  `ELVJ_ST_CASCADE_ABORT_FAILS = 12`).
- `elevate_client_cap_revoke_cascade`'s `elcc_rc_cascade_fail` branch
  now emits exactly one such record before returning
  `ELCC_ERR_CASCADE_FAIL`, using the still-live `r13` / `r14` / `r15`
  (actor / failing row / cascade root) plus the preserved `rax`
  kernel error code — four instructions of arg setup on the failure
  path only, zero cost on the happy path. Best-effort: the journal
  call's return is deliberately ignored, same discipline as the
  per-row `ELVJ_EVT_REVOKE_CASCADE` records.
- Closes the audit-trail gap identified by the LE.M7 debugger audit:
  before this landing, an auditor reading N `REVOKE_CASCADE` rows
  could not tell "cascade completed with N revokes" from "cascade
  partially revoked N rows then aborted at row N+1" — both streams
  were bit-for-bit identical.

### LE.M7-001/002 (#35, #36) — revoke cascade over the child chain + broker-triggered propagation

- **#35 LE.M7-001** — `elevate_client_cap_revoke_cascade(row_id) -> u64`
  (`src/elevate_client_cap.pdx`): force-revokes row_id and every
  transitive LE.M3-002 parent-map descendant, deepest generation first,
  then row_id itself last. No reverse child-index exists in this
  library; the walk builds the descendant set via a bounded (≤16-pass)
  BFS scan of the flat 16-slot parent map, then orders the revoke by
  each member's cached `elevate_client_cap_get_depth` (strictly
  increasing per generation, so no separate leaf-detection pass is
  needed). A kernel revoke of `ELVC_REVOKE_ALREADY` is treated as
  idempotent (scrubbed, not counted, not journaled); any OTHER kernel
  refusal aborts the whole walk immediately with new extension-band
  code `ELCC_ERR_CASCADE_FAIL = 0xFFFFEA74` — rows revoked before the
  refusal stay revoked and audited, everything queued behind it
  (including row_id itself, if not yet reached) is left untouched. A
  second call on an already-swept chain returns 0. New helper
  `elevate_client_cap_scrub_row(row_id) -> ()` factors the eight-map
  shadow scrub already inlined at `_check_and_revoke` and `_derive`'s
  bind-fail cleanup — this is the third call site, factored rather
  than copied again. New journal discriminator
  `ELVJ_EVT_REVOKE_CASCADE = 5` and entry point
  `elevate_client_journal_revoke_cascade(actor_fp_lo, row_id,
  cascade_root_row_id) -> u64` (`src/elevate_client_journal.pdx`) —
  body1 = the row just revoked, body2 = the cascade's root row_id, so
  an auditor can join "this row was revoked" to "because this
  cascade". New error `ELVJ_ERR_REVOKE_CASCADE_JOURNAL_FAIL =
  0xFFFFEA45`; journal stats table widened 10→11 slots
  (`ELVJ_ST_REVOKE_CASCADE_WRITES = 9`,
  `ELVJ_ST_REVOKE_CASCADE_FAILS = 10`). Actor for the journal call is
  read once from the process-global `_elevate_client_target_fp_lo`
  (revoke_cascade's own signature takes only row_id); the journal call
  is best-effort and its return is ignored — a failed revoke-audit does
  not gate the revoke the way a failed grant-audit gates a grant
  elsewhere in this library. `caps.decl` gained an
  `elevate_client_cap_revoke_cascade` entry (same
  `KIND_ELEVATE_CHANNEL(revoke, row_id)` cap as `_check_and_revoke`).
- **#36 LE.M7-002** —
  `elevate_client_cap_drain_broker_exp(reply_ep_id) -> u64`
  (`src/elevate_client_send.pdx`): non-blocking single-sweep drain of
  reply_ep_id for pending `ELV_OP_EXP` (0x03) frames; each one found is
  forwarded to `elevate_client_cap_revoke_cascade` by row_id, and the
  returns are summed into `propagated_count`. Reuses
  `ELVC_ERR_BAD_REPLY_EP` for the `[1..127]` endpoint-id gate rather
  than minting a new code; any `ELCC_ERR_*` from a forwarded cascade
  aborts the sweep and is propagated as-is. **Kernel-side note:**
  paideia-os does not emit `ELV_OP_EXP` frames today — no reaper exists
  yet (tracked as paideia-os #2122); this is client-side scaffolding
  for when it does, the same posture `elevate_client_cap_derive`
  already takes toward a not-yet-real kernel mint primitive. The only
  documented EXP body layout (`elevate_channel.pdx`'s wire-shape
  comment) names its row-identifying field `request_id`, not `row_id`;
  this implementation reads body word 0 as row_id per #36's literal
  acceptance criteria and documents the naming gap for whoever lands
  the real emitter. `caps.decl` gained an
  `elevate_client_cap_drain_broker_exp` entry (union of
  `_recv_reply`'s read-reply-endpoint cap and `_revoke_cascade`'s
  cap above).
- Both new extension-band / B6 members added to
  `tests/elevate_client_bands_test.pdx`'s collision-defense witness
  (B6 now 6 members, B9 now 4).
- New tests: `tests/elevate_client_revoke_cascade_test.pdx`
  (`LIBPDX-ELEVATE LE.M7 CASCADE OK` / `... EXP-DRAIN OK`). Per the
  same no-live-broker constraint LE.M3's / LE.M5's own witnesses
  document, the kernel-revoke happy path (no row in this library is
  ever really minted in a boot witness) and the EXP-frame-triggers-
  cascade path (no established self-produced endpoint round-trip
  pattern exists in this test suite) are not exercised end-to-end
  here — deferred to an end-to-end broker witness alongside those.
- **Note on `ELVJ_EVT_REVOKE_CASCADE`'s value:** #35's own
  acceptance-criteria text names this constant as "= 6"; the value
  actually landed is 5 (the correct next-contiguous body0
  discriminator after `ELVJ_EVT_ATTEST = 4` — no `ELVJ_EVT_*` value was
  reserved at 5, and the "6" appears to conflate it with the unrelated
  `ELVJ_UEJ_KIND_ELEVATE = 5` wire-kind constant declared nearby).
- `#30` (`elevate_client_cap_reap_expired`, LE.M4-002) stays open per
  the reporter's own deferral comment, even though this landing removes
  its stated dependency on revoke_cascade.

### LE.M5-001/002 (#31, #32) — delegation-with-attestation record + attestation-required gate

- **#31 LE.M5-001** — `ELVJ_EVT_ATTEST = 4` (`src/elevate_client_journal.pdx`)
  and its entry point `elevate_client_cap_attest(row_id, actor_fp_lo,
  reason_fp_lo) -> seq | ELVJ_ERR_*`. Appends one `uej_append` record
  (`body0 = 4`, `body1 = actor_fp_lo`, `body2 = reason_fp_lo`) and, on
  success, stamps two new shadow maps in `src/elevate_client_cap.pdx`
  — `last_audit_seq` / `last_audit_kind` — via the new
  `elevate_client_cap_bind_last_audit` (paired with read accessors
  `_get_last_audit_seq` / `_get_last_audit_kind`).
  `actor_fp_lo == 0` refuses `ELVJ_ERR_BAD_ACTOR` before any append.
  New error `ELVJ_ERR_ATTEST_JOURNAL_FAIL = 0xFFFFEA44`; journal stats
  table widened 8→10 slots (`ELVJ_ST_ATTEST_WRITES = 7`,
  `ELVJ_ST_ATTEST_FAILS = 8`). `caps.decl` gained an
  `elevate_client_cap_attest` entry (same `uej` write cap as
  `journal_req`/`_apr`/`_op`).
- **#32 LE.M5-002** — `elevate_client_cap_bind_attestation_required(row_id)`
  / `_get_attestation_required(row_id)` (`src/elevate_client_cap.pdx`):
  a per-row flag, no clear path by design. `elevate_client_cap_derive`
  gains a gate, checked after the existing depth check and before any
  kernel mint: a flagged parent whose shadow `last_audit_kind !=
  ELVJ_EVT_ATTEST` refuses `ELCA_ERR_UNATTESTED = 0xFFFFEA63` (declared
  in `elevate_client_require.pdx`'s `ELCA_ERR_*` 0xFFFFEA60..6F band —
  see that constant's comment for why it is declared there but raised
  from `elevate_client_cap.pdx`). A set flag is copied onto a
  successfully-derived child so a require-attest delegation chain
  stays require-attest at every depth. `elevate_client_cap_reset`,
  `_check_and_revoke`, and derive's own bind-failure cleanup path all
  scrub the three new shadow maps (`last_audit_seq`, `last_audit_kind`,
  `attestation_required`) alongside the pre-existing five.
- New boot witness `tests/elevate_client_attest_test.pdx`:
  `elevate_client_attest_witness` (fingerprint `LIBPDX-ELEVATE LE.M5
  ATTEST OK`) covers #31's attest/stamp/bad-actor paths;
  `elevate_client_attest_required_witness` (fingerprint `LIBPDX-ELEVATE
  LE.M5 REQ-ATTEST OK`) covers #32's refuse / gate-passes / unaffected
  paths. Both new status-band constants also added to
  `tests/elevate_client_bands_test.pdx` (B6 now 5 members, B8 now 4).
  Derive's post-gate mint success and the child-inherits-the-flag
  half of #32 are NOT exercised here — no live broker in a boot
  witness, same documented deferral `tests/elevate_client_cap_m3_test.
  pdx` already carries for LE.M3's derive gates.

### LE.M1-005 (#37) — result-band collision defence witness

- **#37** — `tests/elevate_client_bands_test.pdx` (13-stage boot
  witness, fingerprint `LIBPDX-ELEVATE LE.M1 BANDS OK`): asserts the
  library's nine status bands (`ELV_ERR_*`, `ELVC_*`, `ELCP_ERR_*`,
  `ELVR_ERR_*`, `ELCC_*`, `ELVJ_ERR_*`, `ELCA_*`, `ELCA_ERR_*`
  require-side, and the `ELCC_*` extension band at `0xFFFFEA70..7F`)
  telescope with no gap or overlap, that every currently-declared
  status constant falls inside its own band in strictly increasing
  order (O(n) membership + uniqueness per band, no O(n^2) all-pairs
  pass needed), that the three `ELVR_RETRIABLE_*` aliases equal their
  canonical `ELVC_*` counterparts, and that `ELVC_OUTCOME_*` (0/1/2)
  stays strictly below the lowest band boundary. Test-only; no
  `libpdx-elevate` production `.pdx` changed — the paideia-as encoder
  already refuses duplicate `pub let` symbol names at emit time, so
  the class of bug this guards against is a VALUE collision under
  DIFFERENT names, which only a value-level check like this one can
  catch. README §"Result bands" also fixed alongside this witness: it
  was missing `ELCA_*` (acquire), `ELCA_ERR_*` (require-side), and the
  `ELCC_*` extension band entirely (it stopped at `ELVJ_ERR_*`) despite
  all three already being live production surface and already
  documented in `doc/libpdx-elevate.pdxdoc`'s STATUS CODES section.

### v1.1.2 marker wave (retired, folded into v1.1.0) — 2026-09-02 — LE.M1-polish + LE.M2-hardening (13 fixes across encoder, tests, docs, correctness gaps)

_This section documents the wave that landed on `main` under the
unsigned annotated tag `v1.1.2` on 2026-09-02.  The tag was a landing
marker per `.plans/mirror-push.md`'s convention, never dual-signed and
never mirrored.  The v1.1.0 signed release (above) supersedes it; the
prose is retained verbatim so an auditor can trace individual issue
landings without leaving the file._

v1.1.2 bundles two follow-up waves on top of v1.1.1 into a single
patch bump.  The polish wave (LE.M1-polish, issues #40-#47, eight
fixes) closes documentation / diagnostics / test-tag / encoder-
correctness gaps without changing the overall shape; the hardening
wave (LE.M2-hardening, issues #48-#52, five fixes) closes correctness
gaps found by an adversarial audit of the v1.1.1 send + acquire +
derive paths.  None of the fixes is source-breaking to a correctly-
written v1.1.1 consumer.  Everything from the v1.1.1-unreleased state
carries forward unchanged.

#### LE.M1-polish — eight fixes (issues #40-#47)

- **#40 (G1)** — Alignment fix in
  `elevate_client_request_norealize` (`src/elevate_client.pdx`
  L294-372).  Four callee-save pushes leave rsp%16==8 (still
  misaligned); added `sub rsp, 8` after the pushes + `add rsp, 8`
  before every pop, matching the shape every other 4-push wrapper in
  this library uses (e.g. `elevate_client_send_req` L326-330).
  Behavior: nested calls to `elevate_request_write_frame`,
  `elevate_client_lookup_broker`, and `elevate_client_note` now see
  aligned rsp on both entry and exit.  Justification comment updated
  to state "keeps rsp%16 aligned across nested calls" instead of the
  misleading "keeps rsp%16 stable".

- **#41 (G5)** — Stripped embedded `\n\0` from every test-fingerprint
  string in favor of just `\0`.  `klog_s1` frames the newline itself
  (paideia-os#2226 pattern), so the tests were duplicating it.  Four
  files touched, eight strings shrunk by 1 byte each:
  `tests/elevate_client_cap_test.pdx` (`eccw_ok` / `eccw_fail`,
  L59-60), `tests/elevate_client_policy_test.pdx` (`ecpw_ok` /
  `ecpw_fail`, L42-43),
  `tests/elevate_client_outcome_test.pdx` (`ecow_ok` / `ecow_fail`,
  L86-87), `tests/elevate_client_require_test.pdx` (`ecqw_ok` /
  `ecqw_fail`, L67-68).  Array sizes updated to match (each shrunk
  by 1).

- **#42 (G6)** — `doc/libpdx-elevate.pdxdoc` refreshed from v1.0.0 to
  v1.1.2.  Added every missing SYNOPSIS entry: renamed
  `elevate_client_request_norealize`, `_ex_ctx`, `_acquire`,
  `_require` / `_require_scoped` / `_require_j`, `_journal_op`, every
  `elevate_client_cap_*` extension (`bind_expire_abs`, `bind_grant`,
  `get_grant`, `bind_scope`, `get_scope`, `bind_budget`,
  `get_budget_remaining`, `consume_budget`, `derive`, `bind_parent`,
  `get_parent`, `get_depth`), and `elevate_client_classify_outcome`
  / `_request_outcome`.  STATUS CODES section rewritten to cover
  every current band (base 0xFFFFEA00..0xFFFFEA4F, ELCA_
  0xFFFFEA50..0xFFFFEA6F, extension 0xFFFFEA70..0xFFFFEA7F including
  the new ELCC_ERR_ZERO_GRANT from #47) and the ELVC_OUTCOME_* enum
  namespace.

- **#43 (G7)** — New test file
  `tests/elevate_client_cap_m3_test.pdx` (`ElevateClientCapM3Test`
  module, fingerprint `LIBPDX-ELEVATE LE.M3 CAP OK`).  Twelve stages
  covering the LE.M3 client-side refusal paths that had no witness
  before: BAD_CTX (null `mint_ctx_ptr`), BAD_ROW (parent >= 16),
  PARENT_EXPIRED (unbound parent), NO_GRANT (parent grant unbound),
  CHILD_CAPS_ESCALATION (bit-wise superset), depth walker sanity
  (root == depth 0, chain 4->3->2->1 == depth 3),
  DELEGATION_TOO_DEEP (parent depth == 3 refuses the derive),
  ELCC_ERR_CYCLE_DETECTED (poked 5<->6 cycle triggers the walker's
  bounded-hop defense), ELCC_ERR_ZERO_GRANT sanity vs.
  ELCC_ERR_BAD_ROW discrimination (#47 witness), and parent-map
  cleanup on revoke (asserts stage-12 that the parent slot is 0 after
  `check_and_revoke` on a past-deadline row; enabled by the G3 fix in
  the LE.M2-hardening wave, #49 below).  Post-mint state (clamped
  deadline, child grant binding) is NOT asserted — those need a live
  kernel row and belong in the deferred LE.M4 end-to-end broker
  witness.  Labels prefixed `em3w_`, disjoint from every other
  witness prefix.

- **#44 (G10)** — Renamed `elcq_rs_*` labels to `elcq_sc_*` in
  `elevate_client_require_scoped` (`src/elevate_client_require.pdx`
  L370).  Both `elevate_client_require_reset` (L111) and
  `elevate_client_require_scoped` (L370) had claimed the `elcq_rs_`
  prefix and both defined `elcq_rs_out`, which compiled today only
  because paideia-as label scope is function-scope; a future scope-
  tightening to file-scope would have broken the build.  Renamed the
  scoped function's prefix to `elcq_sc_` (mnemonic: "scoped").
  Reset's `elcq_rs_*` labels are unchanged.

- **#45 (G11)** — README.md Callers section gained a new "Structural
  consumers (fail-closed today, awaiting broker-cap plumbing)"
  subsection listing mount.pdxfs (`mount_elev_require_system`),
  umount.pdxfs (`elevate_request_force_unmount`), and mkfs.pdxfs
  (`mkfs_elev_require_device_write`) with their current stub
  function names and their planned `elevate_client_acquire` /
  `elevate_client_require` call sites.  None is migrated yet; they
  are architecturally committed callers whose fail-closed refusal
  path already routes through this library's error taxonomy.

- **#46 (G12)** — STATUS.md `Followups for paideia-os (not blocking
  M3)` section rewritten to the post-M3 landing state.  Struck items
  that LANDED per CHANGELOG's R90-XREPO.011.M1-006 entry:
  paideia-os#2117 (sched_wait), #2118 (row_set_expire), #2119
  (/system/policy), #2121 (fail-closed policy), #2122 (broker
  daemon dispatch body).  Section header now points at CHANGELOG as
  the authoritative post-M3 landing state so the two documents no
  longer disagree on which kernel-side blockers remain.

- **#47 (G13)** — New distinct sentinel `ELCC_ERR_ZERO_GRANT`
  (0xFFFFEA73, extension band, next after `ELCC_ERR_CYCLE_DETECTED`
  = 0xFFFFEA71 and `ELCC_ERR_BAD_CTX` = 0xFFFFEA72).
  `elevate_client_cap_bind_grant` (`src/elevate_client_cap.pdx`
  L531-570) now returns this code instead of reusing
  `ELCC_ERR_BAD_ROW` on the `granted_caps == 0` gate.  A consumer
  can now distinguish "row_id out of range" (BAD_ROW) from "grant
  mask empty" (ZERO_GRANT); both are client-side program-defect
  gates but have different fixes, so a merged code was actively
  misleading.  Justification updated in-source; witness stage 11 in
  `tests/elevate_client_cap_m3_test.pdx` exercises both codes and
  asserts they are distinct.  Folds cleanly with the LE.M2-hardening
  #50 (G4) derive rollback path: bind_grant's ZERO_GRANT return
  triggers the child-row revoke + shadow scrub.

#### LE.M2-hardening — five correctness fixes (issues #48-#52)

- **#48 G2 — recv_reply rdx clobber (`src/elevate_client_send.pdx`)**
  `elevate_client_recv_reply` pre-fix computed
  `deadline = hpet_now_ns() + rdx`, but rdx is caller-saved and
  hpet_now_ns's internal rdtsc/imul path writes it (the imul high
  half).  The recv loop then spun against a `(now + garbage)`
  deadline — practically forever when the garbage exceeded any
  realistic elapsed clock, effectively neutralising the caller-
  supplied timeout.  Fix: stash timeout_ns into the already-pushed r14
  (callee-save) before hpet_now_ns and consume from r14 in the add.
  No new error code; the observable change is that a broker that
  never replies now surfaces `ELVC_ERR_TIMEOUT` on the caller's
  actual bound rather than hanging.

- **#49 G3 — check_and_revoke shadow-map cleanup
  (`src/elevate_client_cap.pdx`)**
  `elevate_client_cap_check_and_revoke` pre-fix cleared only
  `_elevate_client_cap_expire_map[row_id]` on the revoked branch,
  leaving `_grant_map`, `_scope_map`, `_budget_map`, and
  `_parent_map` populated with the pre-revoke values.  A long-lived
  process that then re-minted into the same row_id (without
  `elevate_client_cap_reset`) inherited the previous grant's shadow
  bookkeeping, and `elevate_client_require` answered against a stale
  granted_caps mask.  Fix: scrub every shadow slot for the row on
  the revoke branch (same map set `elevate_client_cap_reset` walks),
  restoring the "row present <=> every shadow field freshly bound"
  invariant.

- **#50 G4 — derive discards bind_* return codes
  (`src/elevate_client_cap.pdx`)**
  `elevate_client_cap_derive` pre-fix called `bind_expire_abs`,
  `bind_grant`, and `bind_parent` back-to-back and ignored every
  return, so a failure at any of them (post-G13 `ELCC_ERR_ZERO_GRANT`,
  a stale `ELCC_ERR_PARENT_ALREADY_BOUND` when G3 hadn't been
  applied, etc.) left the kernel row minted but half-bound in the
  shadow maps.  Fix: check each bind_* return; on the FIRST non-OK,
  scrub every shadow slot for the just-minted child and issue a
  best-effort `elevate_channel_cap_revoke` before propagating that
  ORIGINAL error code upward.  The refuse-then-propagate shape is
  order-independent with respect to #47 (bind_grant's ZERO_GRANT
  check) — either landing first, the other still folds cleanly.

- **#51 G8 — recv_reply upper-bound gate
  (`src/elevate_client_send.pdx`)**
  `elevate_client_recv_reply` pre-fix compared the substrate's
  returned payload_len only against the PENDING_TAKE_EMPTY sentinel
  and the lower bound of 32 (`< 32 -> BAD_REPLY`).  A corrupted or
  substrate-bug-produced len above the frame max let the subsequent
  `[reply_buf+0]/[+8]/[+16]` reads run against an implausible buffer.
  Fix: add `cmp rax, 8192; ja elcs_rr_bad_reply_len` (frame max
  matches `src/kernel/core/ipc/frame.pdx MAX_FRAME_BYTES`) with a
  new refusal code `ELVC_ERR_BAD_REPLY_LEN = 0xFFFFEA07`, distinct
  from `ELVC_ERR_BAD_REPLY` (semantic mismatch of a validly-shaped
  APR) so an auditor can separate "APR was validly shaped but
  semantically wrong" from "APR frame length was implausible before
  we ever tried".

- **#52 G9 — acquire null-check on reply_buf
  (`src/elevate_client_acquire.pdx`)**
  `elevate_client_acquire` pre-fix dereferenced `[r15+8]` (granted_
  caps) and `[r15+16]` (expire_ns) without a null gate on reply_buf,
  so an accidental null caller argument would #PF inside the library
  rather than surface a diagnostic.  Fix: null gate right after the
  mint_ctx_buf gate, refusing with a new code `ELCA_ERR_BAD_REPLY_BUF
  = 0xFFFFEA51` — distinct from `ELCA_ERR_BAD_BUF` (which covers
  mint_ctx_buf) so the consumer can tell "you forgot the context"
  from "you forgot the reply buffer".

#### Error-band footprint added by this wave

- `0xFFFFEA07 ELVC_ERR_BAD_REPLY_LEN` — LE.M2-hardening #51 (G8).
  First use of the 0x07..0x0B gap between the transport error codes
  and the M1-reserved RECV/SEND_FAIL aliases at 0x0C/0x0D.
- `0xFFFFEA51 ELCA_ERR_BAD_REPLY_BUF` — LE.M2-hardening #52 (G9).
  Extends the `ELCA_*` band by one slot; 0x52..0x5F remain reserved.
- `0xFFFFEA73 ELCC_ERR_ZERO_GRANT` — LE.M1-polish #47 (G13).
  Extension band, distinguishing `bind_grant(row, 0)` from
  `bind_grant(bad_row, mask)`; 0x74..0x7F remain reserved.

#### Dependency deltas

None.  `libpdx-cap` (still PENDING, blocks M2-001) and `libpdx-audit`
(still PENDING, blocks M2-002) statuses unchanged from v1.1.1.

---

### v1.1.1 marker wave (retired, folded into v1.1.0) — 2026-09-02 — LE.M3-001 real-mint-args pass on top of the M6 + LE.M1-M3 wave

_This section documents the wave that landed on `main` under the
unsigned annotated tag `v1.1.1` on 2026-09-02.  Like v1.1.2 above,
this tag was a landing marker and never dual-signed.  The v1.1.0
signed release (top of this file) supersedes it; the prose is
retained verbatim so an auditor can trace individual issue landings
without leaving the file._

v1.1.1 is a PATCH over the v1.1.0-unreleased state on `main`.  It
carries one narrow behavioural fix — `elevate_client_cap_derive` now
accepts a caller-owned `mint_ctx_ptr` and mints under the caller's
real broker cap slot, instead of the v1.1.0 xor-zero placeholders that
made the LE.M3-001 landing non-functional end-to-end (kernel-side
`kind_elevate_channel.pdx` indexes the passed slot straight into the
flat 256-slot cap_table with only a `KIND_IPC_ENDPOINT` check, so any
caller whose broker cap did not accidentally live at slot 0 got
`ELCC_ERR_MINT_FAIL`).  Source-breaking to any consumer that called
the 3-arg derive form — but the v1.1.0 3-arg form was documented but
non-functional, so no working consumer of it can exist.  See the
LE.M3-001 row below and the derive header in
`src/elevate_client_cap.pdx` for the full mint_ctx_ptr layout.

Everything from the v1.1.0-unreleased wave carries forward unchanged.
The v1.1.0 label is retired without a signed tag; v1.1.1 supersedes
it on `main` and the release step (`.plans/mirror-push.md`) will
tag/sign v1.1.1 directly.

Two waves rolled into a single v1.1.x minor bump — none source-breaking,
all additive over the v1.0.0 API (with the v1.1.1 exception noted
above for the `_derive` signature only):

* **M6 (enhancement wave):** issues #11–#17, all LANDED on `main`.
  Credential-shaped surface (`elevate_client_acquire` → `_require`),
  scope + budget binding, per-op audit record, retirement of the
  fail-open `ELVC_STUB`-means-proceed sentinel, and the initial
  explicit-context (`_ex_ctx`) variant.
* **LE.M1-M3 (multilevel-chain foundations):** issues #19–#28 + #37–#38,
  landed selectively (see per-ticket table below).  M3 is the
  substantive core — `elevate_client_cap_derive`, parent-row shadow map,
  depth-bounded delegation.  M1/M2 landed partially with the remainder
  documented as deferred to the follow-up wave.

See `STATUS.md`'s M6 close-out and the LE.M1-M3 table below for the
complete state.  Cutting the v1.1.0 tag + signed manifest is a
separate release step (`.plans/mirror-push.md`), not part of this
wave.

#### LE.M1-M3 landings (2026-09-02)

Follow-up enhancement wave filed under milestones LE.M1-polish,
LE.M2-hardening, LE.M3-multilevel.  Scope was narrowed to the
multilevel-chain foundations that other consumers depend on; M4-M7
(reap, attestation, audit sink, revoke-cascade) explicitly deferred
to a future wave.  Full per-ticket state:

| ID       | #  | State     | Notes                                                                                                                                     |
|----------|----|-----------|-------------------------------------------------------------------------------------------------------------------------------------------|
| M1-001   | 19 | DEFERRED  | Unit-test coverage for send/acquire/journal/retry — 4 new witnesses; carved out to keep this landing tight.                              |
| M1-002   | 20 | DEFERRED  | Explicit-context variants for `_ex_j` / `_ex_r` / `_acquire` — deferred until a concurrent consumer surfaces (see .plans/enhancement-plan.md §4 rationale). |
| M1-003   | 21 | DEFERRED  | Cut v1.1.0 signed release tag — a separate release step per `.plans/mirror-push.md`.                                                     |
| M1-004   | 22 | DEFERRED  | README/STATUS Callers list re-verification — needs external repo (rm, pkg) audit pass; scheduled with the release tag.                   |
| M1-005   | 37 | DEFERRED  | Result-band collision defence witness — carved out to keep the landing tight; the encoder already refuses duplicate `pub let` bindings.  |
| M2-001   | 23 | BLOCKED   | Swap `elevate_client_cap_narrow_stub` to real `libpdx-cap.cap_narrow_rights` — libpdx-cap.M2 has NOT landed; entry still stubbed as documented in `deps.list`. |
| M2-002   | 38 | BLOCKED   | Swap `journal_req/_apr/_op` bodies to libpdx-audit — `libpdx-audit` HEAD carries `!{mem, sysreg} @{cap, sched}` on its trio, which would force a v2.0 cap-manifest ripple on every downstream tool. Filed cross-repo request for a thin `!{mem}` wrapper on the libpdx-audit side; swap unblocks the moment that lands. |
| M2-003   | 24 | BLOCKED   | End-to-end broker witness against paideia-os live daemon — needs the broker dispatch body upstream (paideia-os#2122).                    |
| M2-004   | 25 | DEFERRED  | Fail-closed audit-first invariant regression witness — carved out; the invariant is enforced today at every REQ-journal call site by the audit-first sequence in `elevate_client_request_ex_j`. |
| M3-001   | 26 | **LANDED (v1.1.1 fix)** | `elevate_client_cap_derive(parent_row, child_caps, child_dur_ns, mint_ctx_ptr) -> child_row_id`. `mint_ctx_ptr` (v1.1.1) points at a caller-owned 3-word / 24-byte buffer — `[+0]=parent_ep_slot`, `[+8]=request_id`, `[+16]=requester_pid` — layout-compatible with the FIRST three words of `elevate_client_acquire`'s `mint_ctx_buf` so a consumer holding an acquire ctx may pass its same address here. The mint now actually uses the caller's broker-endpoint cap slot; v1.1.0's xor-zero placeholders made the feature return `ELCC_ERR_MINT_FAIL` end-to-end. Populates the child's shadow deadline (clamped `min(now+dur, parent_expire)`), grant map (subset-checked against parent, else `ELCC_ERR_CHILD_CAPS_ESCALATION 0xFFFFEA3B`), and parent-edge. Refuses on `ELCC_ERR_BAD_CTX 0xFFFFEA72` (null ctx), `ELCC_ERR_PARENT_EXPIRED 0xFFFFEA3C`, `ELCC_ERR_NO_GRANT 0xFFFFEA38`, `ELCC_ERR_DELEGATION_TOO_DEEP 0xFFFFEA3F`. Bumps `ELCC_ST_DERIVES = 5`. |
| M3-002   | 27 | **LANDED** | Parent-row shadow map (`_elevate_client_cap_parent_map`, 16 slots) + `elevate_client_cap_bind_parent`, `_get_parent`, `_get_depth`. `bind_parent` refuses `ELCC_ERR_PARENT_SELF_LOOP 0xFFFFEA3D` (r,r) and `ELCC_ERR_PARENT_ALREADY_BOUND 0xFFFFEA3E` (rebind attempt). `_get_depth` is a bounded walk returning `ELCC_ERR_CYCLE_DETECTED 0xFFFFEA71` (extension band) if the map is corrupted past MAX_DELEGATION_DEPTH hops. |
| M3-003   | 28 | **LANDED** | `ELCC_MAX_DELEGATION_DEPTH = 4` (root + up to 3 derived hops). Enforced in `elevate_client_cap_derive` before mint via `_get_depth(parent) < MAX - 1`. Widening later is backward-compatible; narrowing is not. |

Deferred M4, M6, M7 tickets (#29-#30, #33-#36) are commented on their
respective GitHub issues with a pointer to this v1.1.0 release; they
will be picked up in the follow-up Phase 2 wave when other consumers
surface a need. #31 and #32 (M5) have since landed — see the
"LE.M5-001/002" section under Unreleased above. See:

- #29 LE.M4-001 per-cap-mask duration ceilings on validator
- #30 LE.M4-002 `elevate_client_cap_reap_expired` — idle-time sweep
- #33 LE.M6-001 signed audit sink to `/system/audit/elevate.log`
- #34 LE.M6-002 per-handle `last_audit_seq` + `last_audit_kind`
  attribution surface — LE.M5-001 already introduced the two shadow
  fields this ticket names (`elevate_client_cap.pdx`'s
  `_elevate_client_cap_audit_seq_map` / `_audit_kind_map`); #34's
  remaining scope is a broader attribution/query surface over them.
- #35 LE.M7-001 `elevate_client_cap_revoke_cascade` over child chain
- #36 LE.M7-002 broker-triggered revoke propagation via `drain_broker_exp`

#### Error-band footprint added by this pass

- `0xFFFFEA3B..0xFFFFEA3F` fill out the last five slots of the
  `ElevateClientCap` band with LE.M3 codes (see per-code table in
  `src/elevate_client_cap.pdx` header).
- `0xFFFFEA70..0xFFFFEA7F` opens an EXTENSION band; the v1.1.1
  patch adds `0xFFFFEA72 ELCC_ERR_BAD_CTX` (null `mint_ctx_ptr`)
  alongside `0xFFFFEA71 ELCC_ERR_CYCLE_DETECTED`.  Remainder reserved
  for the eventual M7 revoke-cascade codes.

#### Dependency deltas

- `libpdx-cap` — status unchanged (PENDING, blocking M2-001).
- `libpdx-audit` — status unchanged (PENDING, blocking M2-002).  This
  pass adds a rationale note in `src/elevate_client_journal.pdx`
  header explaining the cap-manifest ripple that keeps the swap
  deferred; a companion issue on libpdx-audit will request a thin
  `!{mem}`-only wrapper.

- **ENH-005 (#12)** — `elevate_client_request` **renamed** to
  `elevate_client_request_norealize` (`elevate_client.pdx`); the old
  name no longer exists (source-breaking, intentional — see the
  file's WHY THE RENAME note).  `ELVC_STUB` renamed to
  `ELVC_NOT_DISPATCHED` (same value, `0xFFFFEA00`).  This retires the
  fail-open/fail-closed coin-flip documented in the enhancement plan
  §2: two real consumers (`rm`, `pkg`) called the same M1 skeleton and
  reached opposite dispositions from its return value.
- **ENH-001 (#11)** — `elevate_client_acquire` (new
  `elevate_client_acquire.pdx`): composes `elevate_client_request_ex_r`
  with a mint + shadow-bind into one call returning a `row_id` HANDLE.
  New `elevate_client_cap.pdx` primitives:
  `elevate_client_cap_bind_expire_abs` (shadow an absolute deadline
  without re-adding `hpet_now_ns`) and `elevate_client_cap_bind_grant`
  / `_get_grant` (shadow the APR's `granted_caps` per row, band
  `ELCC_ERR_NO_GRANT = 0xFFFFEA38`). New error band
  `0xFFFFEA50..0xFFFFEA5F` (`ELCA_*`).
- **ENH-002 (#13)** — `elevate_client_require` (new
  `elevate_client_require.pdx`): per-op re-assert against a handle
  from `elevate_client_acquire`, no broker hop. Checks freshness
  (`elevate_client_cap_check_and_revoke`) then `(needed & granted) ==
  needed` against the shadow grant map. New error band
  `0xFFFFEA60..0xFFFFEA6F` (`ELCA_ERR_EXPIRED`,
  `ELCA_ERR_CAPS_INSUFFICIENT`).
- **ENH-004 (#16)** — `elevate_client_journal_op`
  (`elevate_client_journal.pdx`, `ELVJ_EVT_OP = 3`,
  `ELVJ_ERR_OP_JOURNAL_FAIL = 0xFFFFEA43`) and `elevate_client_require_j`
  (`elevate_client_require.pdx`): one audit record per authorized
  per-op use of an acquired handle, making grant amplification (1
  REQ/APR pair, N mutating uses) legible to an auditor.
- **ENH-003 (#15)** — `elevate_client_require_scoped`
  (`elevate_client_require.pdx`, `ELCA_ERR_SCOPE_MISMATCH =
  0xFFFFEA62`) plus new `elevate_client_cap.pdx` shadow bindings:
  `bind_scope`/`get_scope` (opaque per-handle scope fingerprint) and
  `bind_budget`/`get_budget_remaining`/`consume_budget`
  (`ELCC_ERR_BAD_BUDGET = 0xFFFFEA39`, `ELCC_ERR_BUDGET_EXHAUSTED =
  0xFFFFEA3A`) — a bounded op count per handle, stored as `remaining +
  1` so exhaustion cannot be mistaken for "never bound". Both bindings
  are additive over plain `elevate_client_require`; a handle that never
  binds them behaves exactly as it did before v1.1.0.
- **ENH-006 (#17, scoped)** — `elevate_client_request_ex_ctx`
  (`elevate_client_send.pdx`, `ELVC_ERR_BAD_CTX = 0xFFFFEA06`, `ELVC_CTX_*_OFF`
  layout constants): explicit-context twin of `elevate_client_request_ex`
  reading `target_fp_lo` / fast / human / explicit timeout from a
  caller-owned `ctx_buf` instead of the three process-global mutable
  slots, so concurrent flows in one process do not race each other.
  Deliberately scoped to the core primitive only; `_ex_j` / `_ex_r` /
  `elevate_client_acquire` and the globals themselves are unchanged —
  full singleton retirement is deferred until a concurrent consumer
  needs it.
- **R90-XREPO.011.M1-006 (#18)** — client-side ALLOW / DENY / TIMEOUT
  reconciliation (new `elevate_client_outcome.pdx`, module
  `ElevateClientOutcome`). Reduces the open-ended `ELV*_ERR_*` taxonomy
  the transport / retry layers speak in to three enum variants
  (`ELVC_OUTCOME_ALLOW = 0`, `ELVC_OUTCOME_DENY = 1`,
  `ELVC_OUTCOME_TIMEOUT = 2`, distinct from every status band since all
  `ELV*_ERR_*` are ≥ `0xFFFFEA00`). Applies the org-wide fail-closed
  policy (paideia-os#2121) at the client boundary: only `ELVC_OK`
  surfaces as `ALLOW`, only `ELVC_ERR_TIMEOUT` and `ELVR_ERR_EXHAUSTED`
  surface as `TIMEOUT`, everything else — broker DENY (whichever wire
  shape it takes: `BAD_EXPIRE` / `GRANT_INVALID` / `BAD_REPLY`), packer
  / journal / policy failures, unknown values — folds to `DENY`.
  Landed the last kernel-side blockers unblock this: paideia-os#2117
  (sched_wait), #2118 (`elevate_channel_row_set_expire`), #2119
  (`/system/policy` format + seed), #2121 (fail-closed policy), #2122
  (broker daemon dispatch body). Surface: `elevate_client_classify_
  outcome(status)` (pure reduction, leaf) and `elevate_client_request_
  outcome(...)` (convenience composition over `elevate_client_request_
  ex`). Witness at `tests/elevate_client_outcome_test.pdx` drives all
  three variants across every representative input from every error
  band, plus a `0xDEADBEEF` unknown-value probe for the fail-closed
  default.
- **ENH-007 (#14)** — README/STATUS enforcement-status accuracy pass.
  Retired the README example claiming `ELVC_OK` or `ELVC_STUB` "both
  mean proceed" (the exact bug ENH-005 fixed) in favor of the
  `elevate_client_acquire` + `elevate_client_require` credential-shaped
  pattern. Marked `rm` as needing migration off the renamed entry point
  and `pkg` as needing only the name update. Added a `v1.1.0` section
  to the README's Version block and an M6 close-out table to
  `STATUS.md` stating plainly what changed and what is still deferred
  (broker daemon body, full singleton retirement, pending dep swaps).

---

## 1.0.0 — 2026-08-22 — R49 shared library, first signed release

First 1.0 release.  Establishes the client-side elevate protocol helper
that every R49/R50 tool imports for per-op capability requests.

### Wire + client shape (M1)

- **elevate_request.pdx** (#1) — mirror of the R48.M7 `ElevateChannel`
  wire schema.  ELV_* constants, REQ frame layout offsets,
  `elevate_request_cap_mask_valid`, `elevate_request_duration_valid`,
  `elevate_request_pack_op_word` (mirror of kernel `elv_pack_req`),
  `elevate_request_write_frame` (32-byte REQ into caller buffer).
- **elevate_client.pdx** (#2) — `svc.elevate-broker` binding.
  `elevate_client_lookup_broker` (wraps `svc_lookup`), an eight-slot
  stats table shape-matched to `ElevateBroker._elevate_broker_stats`,
  and the M1 send-and-block skeleton `elevate_client_request`.

### Core flow (M2)

- **elevate_client_policy.pdx** (#3) — client-side mirror of the
  kernel `ElevatePolicy` table (16-row × 48-byte, magic `PDXP`,
  install/check/hit primitives with `ep_check`/`ep_hit_row` match
  semantics).  Drives the fast-path classifier for
  `elevate_client_request_ex`.
- **elevate_client_send.pdx** (#4) — real send + bounded recv:
  configurable human/fast timeouts (defaults 30 s / 500 ms), inline
  IPC frame-header packer, `elevate_client_send_req`,
  `elevate_client_recv_reply` (bounded polling on
  `endpoint_take_pending` via `hpet_now_ns` deadline),
  `elevate_client_check_grant` (subset validation mirroring
  `elv_check_grant`), process-global `target_fp_lo` getter/setter,
  and `elevate_client_request_ex` — the full-flow entry point
  (policy consult → REQ assemble → REQ send → APR recv → grant
  subset check).
- **elevate_client_cap.pdx** (#5) — `Cap<KIND_ELEVATE_CHANNEL = 0x191>`
  wrapper with bounded lifetime.  Thin mint wrapper, client-side
  shadow deadline map (16 slots, one per row_id) to compensate the
  kernel default `expire_ns = 0`, `bind_expire` / `expired` /
  `check_and_revoke` (idempotent, `REVOKE_ALREADY` collapses to
  `STATE_REVOKED`), and `elevate_client_cap_narrow_stub` placeholder
  awaiting libpdx-cap.M2 `cap_narrow_rights`.

### Audit + retry (M3)

- **elevate_client_journal.pdx** (#6) — REQ + APR journal through the
  kernel's `uej_append` (UEJ_KIND_ELEVATE = 5).  `journal_req` /
  `journal_apr` primitives + `elevate_client_request_ex_j` audit-first
  wrapper: fetch actor_fp_lo → journal REQ → run elevate → journal APR
  on success.  REQ-journal failure aborts before the wire hop (D3
  audit-first discipline).  APR-journal failure after grant surfaces
  `ELVJ_ERR_APR_JOURNAL_FAIL` so the caller can revoke the grant.
- **elevate_client_retry.pdx** (#7) — retry-with-backoff over
  `elevate_client_request_ex_j`.  Retriable set is
  `{ELVC_ERR_TIMEOUT, ELVC_ERR_SEND_FAIL, ELVC_ERR_LOOKUP_FAIL}`.
  Bounds [1, 8] attempts (default 3); 100 ms → 400 ms → 1.6 s
  (capped) backoff; every attempt writes its own REQ audit record.
  `elevate_client_request_ex_r` is the full-featured entry point.

### Tests + smoke (M4)

- **tests/elevate_client_policy_test.pdx** (#8) — 15-stage boot
  witness `elevate_client_policy_witness`, fingerprint
  `LIBPDX-ELEVATE M4 POLICY OK`.  Wildcard/specific hits, subset/dur/
  target misses, install refusals (caps==0, reserved bits, dur==0,
  dur>1h), rate-limit exhaustion (row rate=5, sixth hit → RATE_LIMIT
  + RATE_DENIES bump), out-of-range hit(idx=16) → BAD_ARG.
- **tests/elevate_client_cap_test.pdx** (#9) — 12-stage boot witness
  `elevate_client_cap_witness`, fingerprint `LIBPDX-ELEVATE M4 CAP OK`.
  Bind/get happy path, row_id=17 refusals, expired discrimination
  (live / no-deadline / bad-row), past-deadline enforcement with
  direct slot poke (1-ns absolute deadline vs `hpet_now_ns`) →
  kernel `elevate_channel_cap_revoke` invocation and
  AUTO_REVOKES+REVOKE_FAILS sum == 1 invariant.

### Signed release + docs + mirror (M5)

- **caps.decl** — capability manifest declaring floor caps for every
  entry point.  Documentary at library level; the kernel cap-check
  runs against the *consuming process's* cap set at exec time.
- **deps.list** — cross-repo dependencies.  `libpdx-cap >=0.2.0`
  (PENDING, narrow_stub swap site) and `libpdx-audit >=0.3.0`
  (PENDING, journal_req/_apr swap site).  Kernel primitives
  enumerated with paideia-os issue references.
- **doc/libpdx-elevate.pdxdoc** — I7 documentation (per
  design/tooling/plan.md §4.2 I7).  Overview, invariants, per-entry
  API reference, examples, POSIX-difference annotation
  (`sudo`/`setuid` → per-op elevate protocol), cross-references
  into paideia-os `design/user/model.md` §5.
- **manifest.pdxsig** — dual-signed release manifest per D4 (§6 of
  design/tooling/plan.md): author key + Paideia root key.  Signature
  bytes carry the paideia-as v0.33-crypto-kdf stub marker until the
  toolchain crypto tag is reachable; the manifest body (name,
  version, source-tree hash, caps.decl hash, deps.list hash,
  changelog hash) is finalized and hash-stable, so a `paideia-as
  release --sign` re-run against v0.33-crypto produces the same
  message digest and only the ML-DSA-65 signature blocks need to
  populate.
- **.plans/mirror-push.md** — runbook for pushing this release to
  `pkgs.paideia-os/main/libpdx-elevate/1.0.0/` once the mirror
  exists (D4 / §6.3).  Documents the source-side layout, the
  bootstrap ordering (libpdx-elevate ships before pkg's M5 so that
  pkg can consume the elevate helper at its own M5 install-flow
  landing), and the two-key sign-off procedure.

### KIND ordinal footprint

- Consumes `KIND_ELEVATE_CHANNEL = 0x191` (kernel-allocated at
  paideia-os #1626).  Introduces no new kernel KIND at v1.0.

### Error bands (unchanged since M3, restated for auditor convenience)

| Band                    | Purpose                                    |
|-------------------------|--------------------------------------------|
| `0xFFFFEA01..0xFFFFEA05`| ElevateClient transport                    |
| `0xFFFFEA10..0xFFFFEA1F`| ElevateClientPolicy                        |
| `0xFFFFEA20..0xFFFFEA2F`| ElevateClientRetry                         |
| `0xFFFFEA30..0xFFFFEA3F`| ElevateClientCap                           |
| `0xFFFFEA40..0xFFFFEA4F`| ElevateClientJournal                       |

### Known deferred paths (documented in STATUS.md §"Followups")

- Kernel `elevate_channel_row_set_expire` API — would let the shadow
  deadline map in `elevate_client_cap.pdx` collapse back into the
  row's `[+32]` slot.
- Broker daemon body (`ELVB_DISPATCH_STUB` in paideia-os
  `src/kernel/core/ipc/elevate_broker.pdx`) — until it consumes REQ
  frames and produces APR replies, the full loop reliably times out.
  The retry wrapper turns that into a bounded three-attempt sequence.
- R51 scheduler-wait syscall — `elevate_client_retry_delay` will
  collapse to a thin wrapper once available.
- libpdx-cap.M2 `cap_narrow_rights` — retires
  `ELCC_NOTE_NO_NARROW`; v1.1.0 bump.
- libpdx-audit.M2 `audit_begin` / `audit_record_output` /
  `audit_commit` — retires the direct `uej_append` call in
  `elevate_client_journal_req/_apr`; v1.1.0 bump.
