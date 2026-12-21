# mount.pdxfs — CHANGELOG

## 2.0.1

- Comments only: `KIND_VOLUME_SNAPSHOT` is the kernel's 0x1B3 (0x1A1 is `KIND_BLOCK_CACHE`); the open gap is that no syscall mounts a snapshot. No code change.

## 2.0.0 (paideia-os per-task-cspace step 6)

- CS_PRIVATE: `cap:volume:N` is index N of this image's cspace, where the shell kept the handle it named (paideia-os sys-mount-abi.md §2.6). The `0x00B0` alias, `MOUNT_ROOT_VOLUME_ROW` and the sidecar's own root-volume entry are gone.
- UNLOCK attaches the volume only when the index holds a `KIND_VOLUME` (cspace_op INFO); otherwise keyd answers `UNBOUND`.

## 1.9.0 (paideia-os per-task-cspace step 5)

- `_init_caps` names keyd, the broker and root pivot by `KSVC_REF` (paideia-os ksvc.pdx), and row 29 (`MOUNT_ROOT_VOLUME_ROW`) is its own copy of the root volume; `cap:volume:0x00B0` resolves to it, since slot 176 is kernel-held. Needs libpdx-elevate 5.0.0.
- Stays CS_VIEW until the shell passes handles at exec (paideia-os per-task-cspace.md §Kernel-held caps).

## 1.8.0 (paideia-os per-task-cspace step 4)

- keyd's send cap (row 18) carries badge UNLOCK and the broker's (row 25) badge 29; rows 19 and 26 are fresh reply endpoints (EP_FRESH), so no other process shares them. Needs libpdx-volume 1.7.0 and libpdx-elevate 4.0.0 (IPC v2: reply handle and volume travel with the request).
- Stays CS_VIEW: `cap:volume:N` names a row, which a private cspace has no name for until paideia-os step 5.

## 1.7.2

- `_start`'s `--snapshot=` path keeps its result code in r14 across `mount_pipe_emit_result`, which clobbers r9, so the exit status follows the code it emitted.
- `PDX_TOOL_VERSION` matches the release.

## 1.7.1

- `_start` asks the broker before the volume and device resolve, so a system-tier mount without a grant reports `NO_ELEVATE` again rather than `DEV_RESOLVER_FAILED`; `mount_elevate` reuses a grant it already holds.

## 1.7.0 (paideia-os#2797)

- A system-tier or cross-user mount asks svc.elevate-broker for `ELVU_KIND_MOUNT_ROOT` (`Elevate::mount_elevate`, libpdx-elevate 3.1's `elevate_user_request`) on `_init_caps` slots 25/26 (reply endpoint 29); `mint_wire_invoke` re-checks the grant before `vol_kind_mint_elevate`, passes it the broker send cap's slot, and releases the grant on every exit. Anything but a grant is `MR_RESULT_NO_ELEVATE`, as before.
- Retired: `MintWire::mount_mw_elevate_slot`, `mint_wire_elevate_slot_for_tier`, and the `mount_elev_require_system` stub (now `mount_elevate`).
- L1: `test_elevate_system` over a stand-in client; `test_pivot` expects five sidecar entries.

## 1.6.0 (paideia-os#2579)

- `--pivot`: after a successful mount, the volume becomes `/` through paideia-os sysno 153, `root_pivot` (`design/pdxfs/encrypted-root-designation.md`). New result codes `PIVOTED` (29, with `mount_id`) and `PIVOT_REFUSED` (30, exit 3; the volume stays mounted and stderr names the errno).
- `_init_caps` seeds slot 24, `KIND_ROOT_PIVOT` (0x1E9) with `R_ROOT_PIVOT`, which the kernel finds by owner.
- The kernel pivots only to the root the boot chose, so any other volume is `PIVOT_REFUSED` with errno 13.

## 1.5.1 (paideia-os#2579)

- A `--passphrase-fd` mount that fails after keyd sealed drops the volume's K_blk rows (paideia-os sysno 152, `dek_scrub`) before it reports, so it leaks no `KIND_DEK` row.

## 1.5.0 (paideia-os#2579)

- Without `--key-header`, `--passphrase-fd` reads the key slot from the volume (paideia-os sysno 151, `vol_header`); a refusal is `KEY_HEADER_FAILED` (26).

## 1.4.0 (paideia-os#2579)

- `sys_mount`'s dev_path is `cap:volume:0x<HHHH>`, the narrowed KIND_VOLUME slot (paideia-os `design/pdxfs/sys-mount-abi.md` §2.8). The `/dev/pdxvol<H>` form, which carried a device slot's low nibble, is gone, and so is the `VOL_OP_QUERY_DEVICE_SLOT` call before the mount.
- A slot that does not fit four hex digits is `DEV_RESOLVER_FAILED` (23), before any syscall.
- A successful mount is bound at the mount point by the kernel, so files under it are served from the volume.

## 1.3.0 (paideia-os#2579)

- `--passphrase-fd` unlocks through keyd (paideia-os `design/pdxfs/keyd-protocol.md`): the passphrase and the volume's key slot go to keyd, which seals K_blk against the volume cap, and the mount goes on to `sys_mount`. No KDF or key byte enters this image.
- `--key-header <path>`: the PDXB v2 superblock that holds the key slot, until PFS-11 lets the kernel read it from the volume.
- The passphrase is the fd's first line without its newline, read to a newline or EOF (libpdx-volume `lpv_keyd_read_passphrase`), so `cat file |` and a typed line agree.
- A failed read or unlock writes `mount.pdxfs: --passphrase-fd: ...: stage=<read|send|recv|status> rc=0x<hex>` to stderr. The record still shows only the result code, because its schema has no reason field.
- New result codes `KEY_HEADER_FAILED` (26) and `KEYD_FAILED` (27); a key slot that does not open is `WRONG_PASSPHRASE` (19). `KDF_UNAVAILABLE` (24) is retired.
- `_init_caps` seeds slot 18 (send on keyd's endpoint 25) and slot 19 (reply endpoint 26). The volume cap needs `R_VOL_READ` for the seal.
- Needs libpdx-volume 1.6.0 (`lpv_keyd_call`).
- `sys_mount` gets `backend_id` in r9: the kernel's entry shuffle overwrites r8, so every real mount was refused `EINVAL_BACKEND`.
- New result code `VOLUME_LOCKED` (28): `sys_mount` refused an encrypted volume keyd has not unlocked (paideia-os `PDXB_VOLUME_LOCKED`).

## 1.2.0 (paideia-os#2579)

- `--passphrase-fd`: the passphrase is read, wiped, and the mount stops before `sys_mount` with `KDF_UNAVAILABLE` (24), or `PASSPHRASE_READ_FAILED` (25), exit 3. KEK derivation belongs to the volume-key service (paideia-os `design/pdxfs/kek-derivation-home.md`).
- `passphrase_wire.pdx` keeps only read and wipe; `passphrase_wire_unlock` and its KEK/DEK scratch are gone, so Argon2id stays out of the image.
- `QW_SB_FLAG_HAS_QUOTA` is 0x08, after libpdx-volume 1.3.0 moved the bit off the kernel's clean-unmount bit.
- Tests are L1 (`tools/host-test.sh --gated mount.pdxfs`). Removed `test_happy_mnt` and `test_elevate_timeout` (they issued sys_mount, or asserted a broker that is never seeded); added `test_passphrase_fd`.

- A system-tier mount with no elevate cap reports `NO_ELEVATE` even when the device slot cannot be resolved (the cap check is the more basic refusal).

## 1.1.8 (paideia-os#2740)

- `src/tool_ident.pdx`: `PDX_TOOL_NAME`/`PDX_TOOL_VERSION`, which libpdx-argv's version backend needs to link.

## 1.1.7 — 2026-10-11 (PFS-13 / paideia-os#2731: `sys_dek_seal` seal-hop closes GAP #P2)

**Patch bump — closes the plaintext-DEK-in-.bss gap on the
`--passphrase-fd` path.**  PFS-12 (Wave 96) landed the kernel-side
`KIND_DEK` substrate; PFS-13 (Wave PFS-W10) adds the supervisor
`sys_dek_seal` syscall (SC+ ID 136).  This bump rewires
`passphrase_wire_unlock` to hand the 32-byte unwrapped DEK to the new
syscall, record the returned `row_id` in a dedicated `.bss` slot, and
scrub every plaintext scratch before returning.

### Added

- **`PW_ERR_SEAL_FAILED = 0x0F10`** — new return code for
  `passphrase_wire_unlock`.  Band `0x0F10..0x0F1F` is reserved for
  `sys_dek_seal` failure classes; only one surface code is defined
  at this landing (the kernel's three distinct failure classes
  collapse into one mount.pdxfs error class so main.pdx has a
  single `MR_RESULT_SEAL_FAILED` row to route).
- **`mount_pw_dek_page_scratch : [u8; 4096] @align(4096)`** (NEW
  `.bss` scratch) — 4KiB-aligned staging page the DEK is copied into
  immediately before the `sys_dek_seal` syscall.  Both this page and
  the 32-byte `mount_pw_dek_scratch` are wiped on every return path
  from `passphrase_wire_unlock`.
- **`passphrase_wire_dek_row_id : u64 = 0xFF`** (NEW `.bss` slot)
  — records the returned `KIND_DEK` `row_id` on the OK path; stays
  at `PW_DEK_ROW_NONE = 0xFF` across every failure path.  Consumed
  by main.pdx at mount-table publish time (future landing) and by
  the umount path (`DEK_OP_SCRUB` cap-invoke on the KIND_VOLUME cap
  resolves back to this same row via `dek_lookup_body`).
- **`PW_SC_DEK_SEAL = 136`** — SC+ sysno constant for the new
  supervisor syscall.
- **Constants `PW_SDS_STATUS_MASK = 3` / `PW_SDS_STATUS_BITS = 2`**
  for decoding the packed return `(row_id << 2) | status`.

### Changed

- **`src/passphrase_wire.pdx::passphrase_wire_unlock`** signature
  extended from 3 args to 4 args: a new `volume_cap_slot` argument
  (the caller's cap-table slot holding the live KIND_VOLUME cap).
  Flow becomes KDF-derive → DEK-unwrap → copy DEK to 4KiB-aligned
  staging page → `sys_dek_seal` → store `row_id` → wipe scratches.
  The 3-callee-save-push prologue (rbx=sb_ptr, r12=volume_cap_slot,
  r13 for alignment) leaves `rsp%16==0` at every nested call.  Every
  return path (OK / WRONG_PASS / CRYPTO_FAIL / SEAL_FAILED /
  KDF_FAIL) runs the appropriate scrubs before `ret`.
- **GAP #P2 CLOSED.**  The former _"this module leaves the
  unwrapped DEK in a private .bss buffer"_ posture is retired; no
  plaintext DEK bytes survive in the mount.pdxfs address space
  past the `sys_dek_seal` syscall boundary.

### Known gaps / future work

- Main.pdx still does not call `passphrase_wire_unlock` on the
  encrypted-mount path (per the existing main.pdx comment about
  Phase-5 wiring); the user-side function is complete but the
  caller-side route from `main.pdx::mount_main_m6_*` remains a
  separate landing, blocked on the mount-table publish composition
  wave.
- `MR_RESULT_SEAL_FAILED` row needs to be added to `mount_record.pdx`
  when the main.pdx wiring lands (new row immediately above the
  existing `MR_RESULT_WRONG_PASSPHRASE`).

### Design

- Full ABI pinned at
  `paideia-os:design/pdxfs/sys-dek-seal-abi.md` (NEW).

### Upstream

- Depends on paideia-os `sys_dek_seal_body.pdx` (SC+ ID 136), part
  of paideia-os#2731 (PFS-13).

## 1.1.6 — 2026-10-11 (PFS-11 / paideia-os#2578: real `VOL_OP_QUERY_DEVICE_SLOT` wire-through + closes `dev_cap=0` for `/system` mounts)

**Patch bump — correctness fix on a path only reachable once
cap-seeding lands.**  PFS-10 left two documented stop-gaps rooted in
the same missing user-space resolver (`KIND_VOLUME` cap → backing
device slot); PFS-11 closes both via a single new helper over the
already-landed kernel-side `VOL_OP_QUERY_DEVICE_SLOT` (op 0 in
`cap_handler_volume`, R52.M5-001).

### Added

- **`src/volume_device_slot.pdx`** (NEW, ~210 LOC) —
  `VolumeDeviceSlot::volume_device_slot_query(narrowed_volume_slot)`
  issues `cap_invoke(slot, op_arg = 0)` via SC+ ID 4 and returns the
  resolved device slot or one of four `VDS_ERR_*` sentinels
  (`VOL_DECODE_BAD` / `INVOKE_RESULT_INVALID_HANDLE` /
  `INVOKE_DENIED` / `INVOKE_UNSUPPORTED`).  Pure leaf — no push/pop,
  no branch; the kernel's return value IS the function's return.
  Return bound: `VDS_SLOT_MAX = 0x10000` separates every live answer
  (16-bit header field) from every sentinel (above `0xFFFFFFFF...FC`).
- **`src/mount_record.pdx`** — new `MR_RESULT_DEV_RESOLVER_FAILED =
  23` + literal `"DEV_RESOLVER_FAILED\0"` + dispatch arm.  Distinct
  from `MR_RESULT_NO_ELEVATE` (16), `MR_RESULT_NARROW_FAILED` (7),
  `MR_RESULT_MINT_FAILED` (22) — this new code specifically names
  the `cap_invoke(VOL_OP_QUERY_DEVICE_SLOT)` refusal (emit happens
  BEFORE `sys_mount`, so no kernel errno pairs with it).

### Changed

- **`src/mount_op.pdx`** — `mount_op_invoke` real-mount arm now runs
  `volume_device_slot_query` as Step 0 (BEFORE
  `mount_op_build_dev_path`); the resolved device slot drives the
  `/dev/pdxvol<H>` hex digit.  The PFS-10 `narrowed_volume_slot & 0xF`
  stop-gap is RETIRED; `mount_op_build_dev_path`'s own residual
  `& 0xF` is now defence-in-depth over an already-16-bit-bounded
  input, not a semantic narrowing.  New return code
  `MOUNT_OP_ERR_RESOLVER = 2` surfaces a resolver refusal distinctly
  from a kernel-side `sys_mount` refusal.
- **`src/main.pdx`** — `/system`-tier (`MPC_SYSTEM_PATH` /
  `MPC_CROSS_USER`) arm now:
    1. Runs `volume_cap_resolve` first (previously skipped —
       `volume_cap_ptr` was passed through unresolved and the
       `vol_kind_mint_elevate` call received `rdi = 0` for the
       `KIND_BLKDEV` dev_cap arg).
    2. Runs `volume_device_slot_query` on the resolved slot to get
       the real backing dev_cap.
    3. Feeds that dev_cap into `mint_wire_invoke` (replaces the
       v1.1.1 `xor rdi, rdi` stop-gap).
  On resolver refusal before mint, the new
  `mount_main_resolver_failed` arm emits
  `MR_RESULT_DEV_RESOLVER_FAILED`.  `r14` is reused to carry
  `mpc_class` across the three nested calls — it has been dead since
  Phase 2's `ParsedArgv`-struct loads completed, and both the M6
  snap-mount branch (which also reuses it as a struct-base pointer)
  and this new /system arm are mutually unreachable from each other
  within one invocation.
- **`src/main.pdx`** — `mount_op_invoke`'s new `MOUNT_OP_ERR_RESOLVER
  = 2` return is dispatched BEFORE the raw-errno classify path
  (otherwise `mount_record_classify_mount_errno(0)` would mis-label
  the refusal as `KERNEL_ERROR`).
- **`caps.decl`** — `KIND_VOLUME` rights-mask corrected from `0x003`
  (= `R_VOL_READ | R_VOL_WRITE`, which contradicted the line's own
  "READ + INVOKE" comment) to `0x008` (`R_VOL_INVOKE` alone, matching
  what `cap_handler_volume` actually gates `QUERY_*` ops on and what
  `sys_volume_mint` grants in its `0x408` production mint rights
  band).  Pre-existing hex-vs-comment typo flagged by PFS-11's
  grep; a reconciling loader would have refused this decl with
  `-EACCES` previously (`parent 0x408 AND decl 0x003 = 0x000`, which
  is narrower than the decl).

### Behaviour notes

- Dry-run path (`--dry-run`) is unchanged — the dry-run gate still
  short-circuits before any resolver call.
- User-tier (`/home/**`, `/mnt/**`, `/tmp/**`) now issues one extra
  `cap_invoke` per mount (the resolver call).  Kernel-side cost is
  one op dispatch through `cap_handler_volume` + one
  `volume_row_device_slot` row read — well under 100 cycles.
- `/system`-tier still refuses with `MR_RESULT_NO_ELEVATE` end-to-end
  until the `_init_caps`-style `KIND_ELEVATE_CHANNEL` seed lands,
  because `mint_wire_invoke`'s refuse-gate still fires on a zero
  `mount_mw_elevate_slot`.  The PFS-11 change ensures that the day
  the seed lands, the mint path receives a real `dev_cap` and
  `vol_kind_mint_elevate` runs correctly — no further mount.pdxfs
  change needed for the elevate path.
- `src/elevate.pdx::mount_elev_require_system` is UNCHANGED — the
  M4-002 test driver still references it, and the "fail-closed on
  no broker cap" posture it documents remains correct.  Its
  production call site stays removed (M6-002 removed it).

### Rationale

- **Path choice (Path B over Path A, `kind_volume` extension over a
  `kind_blkdev` resolver).**  The direction we need — "I hold a
  volume cap; what's its backing block device?" — is naturally
  expressed on the volume cap (the volume knows its device_slot via
  header bits [39:24]; a device would need an inverse index to
  answer the same question).  `VOL_OP_QUERY_DEVICE_SLOT` was already
  landed as op 0 in `kind_volume.pdx` — no kernel-side extension
  needed.
- **Why a new result code (`23`) rather than overloading
  `NARROW_FAILED` (`7`).**  `NARROW_FAILED` carries a well-defined
  meaning: `vol_kind_narrow` refused the user's requested
  `ops_mask`.  A `VOL_OP_QUERY_DEVICE_SLOT` refusal has a different
  root cause (`R_VOL_INVOKE` missing on the already-narrowed cap,
  or the volume row dead) and should carry a distinct name so
  operators and audit consumers can tell the two refusal classes
  apart.

### Known gaps carried forward

- Kernel-side `sys_mount` currently decodes `/dev/pdxvol<H>`'s hex
  digit as a volume registry `row_id`, not as a `device_slot` (see
  `sys_mount.pdx` step (c)/(e) and `design/pdxfs/sys-mount-abi.md
  §2.8`).  At today's `_volume_table` size (16 rows) `row_id` and
  `device_slot` collapse numerically in practice.  A future wave
  should either rename the kernel-side variable to `device_slot`
  and route through `volume_registry_lookup_by_device` or expose a
  parallel `VOL_OP_QUERY_ROW_ID` op.  Out of PFS-11 scope.
- `_init_caps`-style seeding of `KIND_ELEVATE_CHANNEL` for standalone
  CLI tools remains the only step between v1.1.6 and a real
  working `/system` mount end-to-end.  mount.pdxfs itself needs no
  further change — the mint call now carries a real `dev_cap`.

### Encoder-pitfall discipline

- Module basename `volume_device_slot` matches the file name
  byte-for-byte (`src/volume_device_slot.pdx` ↔ `module
  VolumeDeviceSlot`), per the recent regression check in the
  pdx-encoder-pitfalls memory.
- No `add reg, [mem]` anywhere.  No `test` mnemonic (every zero-
  check is `cmp reg, 0`).  No multiline `pub let foo = "..."`.
- Reserved-label discipline: new labels prefixed `mount_vds_` (none
  needed — straight-line block), `mount_op_resolver_error`,
  `mount_main_resolver_failed`.  None collide with any existing
  symbol in `src/` or `tests/`.

## 1.1.5 — 2026-10-11 (PFS-10 / paideia-os#2577: adopt frozen path-based `sys_mount` ABI + real `PMT_OP_APPEND_ROW` end-to-end)

**Patch bump — correctness fix on an edge nothing could reach before.**
The pre-existing "KERNEL GAP #1/#2/#3" bullets in `src/mount_op.pdx`
(dispatch-unwired, two incompatible target ABIs, `PMT_OP_APPEND_ROW`
unwired) are now CLOSED. `mount_op_invoke` switches from the retracted
cap-slot shape to the frozen path-based `sys_mount` ABI (sysno 75) per
`design/pdxfs/sys-mount-abi.md §2.3` in the paideia-os monorepo, and the
post-success `PMT_OP_APPEND_ROW` cap-invoke now hits a real kernel
handler arm (requires `R_PMT_WRITE`; stub body returns 0).

### Changed

- **`src/mount_op.pdx`** — `mount_op_invoke` body rewritten to the
  frozen path-based register layout:
  - `rax = 75` (sysno `SYS_MOUNT`)
  - `rdi = dev_path_va` (12-byte `.bss` scratch
    `mount_op_dev_path_scratch`, spliced from the fixed 11-byte
    `/dev/pdxvol` prefix plus a single-hex-digit nibble from
    `narrowed_volume_slot & 0xF`)
  - `rsi = dev_path_len = 12`
  - `rdx = mount_point_va` (NUL-terminated argv string, kernel-side
    shim bounces into a 256-byte scratch)
  - `r10 = mount_point_len` (via new `mount_op_strlen_bounded`, capped
    at `MOUNT_OP_MP_LEN_MAX = 256`)
  - `r8  = backend_id = 5` (`MOUNT_OP_BACKEND_PDXFS_BLOCK`)
  Return discriminator: `cmp rax, 8` (= `MOUNT_MAX`); `jae
  mount_op_kernel_error`.
- **`src/mount_op.pdx`** — new helpers `mount_op_build_dev_path`
  (splices the 11-byte prefix + hex nibble into the 12-byte scratch)
  and `mount_op_strlen_bounded` (bounded `strlen` for
  `mount_point_len`, capped at 256). Both pure leaves; no new runtime
  allocations.
- **`src/mount_op.pdx`** — module header retracts GAP #1/#2/#3 bullets
  and documents the frozen ABI shape + the stop-gap `& 0xF` nibble
  mapping (PFS-11 will replace it with the real
  `VOL_OP_QUERY_DEVICE_SLOT` wire-through).

### Behaviour notes

- `mount_op_append_row` is UNCHANGED on the user side; its result is
  still discarded (best-effort audit edge, mirroring every
  `audit_emit` call site). What CHANGED is the kernel: before PFS-10
  the cap-invoke returned `INVOKE_UNSUPPORTED` for every op_arg;
  after PFS-10 the kernel's `cap_handler_pdxfs_mount_table` has a
  wired `pmt_hn_append` arm (requires `R_PMT_WRITE`; returns 0).
  Without a tool-side `KIND_PDXFS_MOUNT_TABLE` cap seed (still
  PFS-02 work) the kernel refuses with `INVOKE_*` and the discard
  posture is unchanged.
- Dry-run path (`--dry-run`) is byte-for-byte unchanged — the dry-run
  gate still short-circuits before step 1 (build dev-path) so a
  dry-run invocation issues no `sys_mount` syscall at all.
- `MR_RESULT_UNIMPL_BACKEND` (code 11) is now unreachable in practice:
  the kernel's `SYS_MOUNT_UNIMPL_PDXFS_BLOCK` (0xFFFFED63) is
  explicitly marked RESERVED after R107.M1 landed the real backend=5
  body (per `design/pdxfs/sys-mount-abi.md §2.7`). The result-code
  label is retained for wire-format compatibility.

### Known PFS gaps outside PFS-10's scope

- **PFS-02 cap-seeding** — no production `_init_caps` hook seeds
  `mount.pdxfs` with a `KIND_PDXFS_MOUNT_TABLE` slot carrying
  `R_PMT_WRITE`. `MOUNT_OP_PMT_CAP_SLOT_PLACEHOLDER = 3` is a
  documented placeholder; the discard posture on the cap-invoke's
  return makes this harmless at this landing.
- **PFS-11 `VOL_OP_QUERY_DEVICE_SLOT`** — the `& 0xF` low-nibble
  stop-gap in `mount_op_build_dev_path` is replaced by a real
  `cap_invoke` resolving the volume cap to its device slot without
  modulo-16 narrowing. Collisions on the low nibble today surface
  cleanly as `SYS_MOUNT_ENODEV` (`0xFFFFED66`).

### Encoder-pitfall discipline

- No `add reg, [mem]` anywhere (every add operates on registers or
  an immediate). No `test` mnemonic. No `imul` / `mul` — hex-digit
  formatting uses `cmp rax, 10; jl … ; add rax, 0x57 | 0x30`,
  avoiding any multiply. No multiline `pub let ="..."`.
  Labels prefixed `mount_op_` / `mount_op_bdp_` / `mount_op_sl_`
  (none collide with reserved `loop` / `if` / `let`).

Closes `paideia-os#2577` (PFS-10). Depends on the paideia-os kernel at
Wave 94: `src/kernel/core/cap/kind_pdxfs_mount_table.pdx`'s
`PMT_OP_APPEND_ROW` dispatch arm.

## 1.1.4 — 2026-10-11 (PFS-07 / paideia-os#2574: adapt snapshot_wire_list to libpdx-volume v1.1.7's 3-arg snap_chain_walk)

**Patch bump — observable behaviour UNCHANGED (`--snapshot-list`
still exits 3 with `MR_RESULT_SNAPSHOT_NOT_IMPL`). The pre-existing
"KERNEL GAP #B" blocker (the libpdx-volume-side `snap_chain_walk`
stub) has been PARTIALLY resolved by libpdx-volume v1.1.7's real
walker body landing. The remaining blocker is now the kernel-side
`KIND_BLOCK_CACHE` cap kind + `BC_OP_READ` handler, which this
patch works around by providing a user-space `lpv_bc_read` stub
so the link line resolves.**

### Added

- **`src/bc_read_stub.pdx`** (new file) —
  `BcReadStub::lpv_bc_read(lba, out_ptr) -> u64` user-space stub
  satisfying libpdx-volume v1.1.7's walker-side unresolved extern.
  Returns `BC_READ_ERR_NO_SHIM = 0xFFFFFFFFFFFFFFFD` for every
  call (distinct from the two sign-stub sentinels at `0xFF..FE`
  and `0xFF..FF`). The walker maps the non-zero return to
  `LPV_SNAP_ERR_READ` (0x0B01); `snapshot_wire_list` maps that to
  `SW_ERR_KERNEL_NOT_IMPL` (1); `main.pdx` emits
  `MR_RESULT_SNAPSHOT_NOT_IMPL` regardless, so the exit-code shape
  is preserved. Mirrors the established `user-sign-stub.pdx`
  user-space-stub-for-Rust-runtime-extern pattern
  (paideia-os#1976). Removed + replaced by a real
  `pdxb_bc_read.pdx` cap-invoke shim when the kernel-side
  `KIND_BLOCK_CACHE` lands.
- **`src/snapshot_wire.pdx`** — `SnapshotWire::snapshot_wire_list_cb`
  (new 5-arg callback matching libpdx-volume v1.1.7's walker
  contract: `cb(snap_lba, generation, data_root_lba, parent_lba,
  cb_ctx) -> u64`). Pure leaf; packs each in-chain block header
  into a 32-byte entry at `out_ptr + written * 32` ({+0 snap_lba,
  +8 generation, +16 data_root_lba, +24 parent_lba}) with
  bounds-checked abort at `written == out_cap` via
  `SW_LS_CB_ABORT_OUT_FULL = 0x0C01` (outside the walker's
  reserved 0x0B00..0x0B0F band so the caller can discriminate
  walker errors from cb aborts).
- **`src/snapshot_wire.pdx`** — four `.bss` collector-state slots
  (`mount_sw_ls_out_ptr`, `_out_cap`, `_out_count_ptr`,
  `_written`) consulted by `snapshot_wire_list_cb` each step.
  Single-writer non-reentrant per mount.pdxfs's short-lived
  single-threaded tool shape (two concurrent `--snapshot-list`
  passes are structurally impossible from a single `_start`).

### Changed

- **`src/snapshot_wire.pdx`** —
  `SnapshotWire::snapshot_wire_list` adapted to the new walker
  shape. Public 5-arg signature `(volume_cap_slot,
  snap_head_lba, out_ptr, out_cap, out_count_ptr) -> u64` is
  PRESERVED verbatim so `src/main.pdx`'s existing call site at
  `mount_main_m6_snap_list` compiles byte-for-byte unchanged.
  Internally the body now (1) stages the three collector-context
  args into `.bss`, (2) zeroes `mount_sw_ls_written`, (3) calls
  `snap_chain_walk(snap_head_lba, &snapshot_wire_list_cb, 0)`
  (cb_ctx is 0 because every piece of state the cb needs lives
  in `.bss`), (4) discriminates walker return via `rax <= 128 ->
  count`, `rax > 128 -> error`, writing `*out_count_ptr` on
  success if the pointer is non-NULL and returning `SW_OK` or
  `SW_ERR_KERNEL_NOT_IMPL` accordingly. Four callee-save pushes
  (rbx/r12/r13/r14) atop paideia-as's auto `push rbp` keep
  `rsp % 16 == 0` at the inner `call snap_chain_walk`.
- **`src/snapshot_wire.pdx`** — module header updated:
  "KERNEL GAP #B" marked PARTIALLY RESOLVED (walker body landed
  at libpdx-volume v1.1.7; block-cache shim is the new blocker,
  tracked in `src/bc_read_stub.pdx`). Upstream pin bumped from
  libpdx-volume v1.1.0 to v1.1.7.

### Encoder-pitfall discipline

- Byte-offset multiply uses `shl r10, 5` (not 2-op `imul r,imm`,
  which the encoder refuses). Same idiom as
  `libpdx-elevate/elevate_client_policy.pdx` lines 218/287/395.
- Walk-return discrimination stages 128 via `mov r10, 128; cmp
  rax, r10` (imm8 128 would sign-extend to -128; same guard
  shape as the walker's own cap gate).
- No `test` (every zero-check is `cmp reg, 0`); no `add
  reg,[mem]`; no multiline `pub let =`; no 2-op `imul`. Labels
  prefixed `mount_sw_ls_` / `mount_sw_lscb_` (avoids reserved
  `loop` / `if` / `let`).

---

## 1.1.3 — 2026-09-02 (ENH-030: libpdx-argv adoption — replaces handwritten scanner)

**Patch bump — no observable behaviour change for well-formed input;
every exit code + stderr diagnostic preserved.** Replaces the
handwritten long-flag scanner in `src/argv.pdx` with a thin wire-in
over paideia-satellites/libpdx-argv v1.1.0 (ENH-030 rename tag). Every
public symbol callers depend on — the `argv_parse` entry point, the
`PA_OFF_*` / `PA_FLAG_*` / `PA_STRUCT_BYTES` constants, and every
`ARGV_ERR_*` return code — keeps its numeric value and its byte
offset unchanged, so `src/main.pdx`'s direct-offset loads at
`[r14 + 0]` / `[r14 + 8]` / `[r14 + 16]` / `[r14 + 24]` and
`tests/test_happy_mnt.pdx`'s `thm_parsed: [u8; 24]` buffer with
reads at +8/+16 continue to work byte-for-byte.

### Added

- **libpdx-argv wire-in** — `argv_parse` now registers the 8
  mount.pdxfs long flags with `flag_spec_register()` (each bound to a
  `FID_*` in the 100..107 range and a `FKIND_BOOL` / `FKIND_INT` value
  kind), drives `parse_argv(argv+8, argc-1)`, then walks
  `flag_ids[0..flag_count)` once to populate the caller's 48-byte
  ParsedArgv struct. `--snapshot=<slot>` still ORs both
  PA_FLAG_SNAPSHOT_SET (0x40) AND PA_FLAG_RO (0x1) into flags as
  0x41 — the "snap mount is RO" invariant preserved verbatim.
- **passphrase_fd = -1 sentinel** — the shim's zero-init pass writes
  the i64 unset-sentinel 0xFFFFFFFFFFFFFFFF into PA_OFF_PASSPHRASE_FD
  (+32) via `mov r10, 0xFFFFFFFFFFFFFFFF; mov [rbx+32], r10`,
  preserving the pre-shim distinction between "explicitly set to
  fd 0" and "left unset" for downstream unlock-hop dispatch.
- **Flag-name literals** — new NUL-terminated `[u8; N]` names in
  .rodata (`mount_argv_name_ro`, `_noexec`, `_verbose`, `_dry_run`,
  `_all`, `_snapshot_list`, `_snapshot`, `_passphrase_fd`).

### Removed

- **Handwritten scanner** — `argv_streq`, `argv_prefix_match`,
  `argv_parse_u64_dec`, and every `argv_lit_*` literal deleted.

### Behaviour notes

- **Relax-gates preserved**: `--all` overrides both positional
  checks; `--snapshot=<slot>` skips the volume-cap check;
  `--snapshot-list` skips the mount-point check. Return codes
  (ARGV_OK / ARGV_ERR_MISSING_VOLUME_CAP=1 / ARGV_ERR_MISSING_MOUNT_
  POINT=2) fire on identical inputs as the pre-shim body.
- **`--snapshot=<slot>` implies RO** — the shim OR's 0x41
  (PA_FLAG_SNAPSHOT_SET | PA_FLAG_RO) into flags on a match,
  matching pre-shim v1.1.2's `or rax, 0x41` idiom.
- **Malformed `--snapshot=abc` / `--passphrase-fd=abc`**: shim
  leaves the default in place (0 for snapshot_slot, -1 for
  passphrase_fd) and does NOT latch the presence bit. Pre-shim
  latched with a zero value; observationally equivalent for callers
  that consult only the value slot.

### Build

- **`bash tools/build.sh --extra-obj-dir ../libpdx-argv/build-out
  ...`** — the standing invocation must now include libpdx-argv's
  build-out alongside libpdx-volume's.

Closes #25 (satellite adoption of libpdx-argv). Depends on
libpdx-argv v1.1.0 (ENH-030 rename).

## 1.1.2 — 2026-09-02 (Phase C: `--extra-archive` + `--gc-sections` for satellite-runtime link)

**Patch bump — additive `tools/build.sh` flag; every existing invocation
still works unchanged.** Wires the two Phase A/B archives from
paideia-os#2226's satellite-runtime-shim landing (paideia-as v0.29.1
`libpaideia_satellite_runtime.a` + libpdx-audit v1.1.1
`libpdx-audit-satellite.a`) through this repo's own final `ld` link so
`bash tools/build.sh --extra-archive .../libpaideia_satellite_runtime.a
--extra-archive .../libpdx-audit-satellite.a` now resolves the
satellite-runtime symbol references (crypto FFI thunks +
`mldsa65_sign_runtime_entry` + `audit_begin` / `audit_commit`
satellite bodies + panic/allocator/eh_personality shim) end-to-end.

### Added

- **`--extra-archive PATH` (repeatable)** on `tools/build.sh`, symmetric
  to the existing `--extra-obj-dir DIR` flag: each PATH is a static
  archive (`.a`) appended to the final `ld` link line AFTER the
  --extra-obj-dir loose objects. Archives are pulled in AS-NEEDED
  (unlike loose objects, which link unconditionally), so the archive
  contents only pay their way for symbols the ELF actually references.
  Bounds-checks the value slot; a bare `--extra-archive` with no
  following PATH exits 2 with `--extra-archive requires an argument`
  (same discipline as `--extra-obj-dir`). A PATH that names a missing
  file surfaces later as an `ld` open-failure at link time (not an
  early parse error) — the flag validates only that the slot was
  supplied, mirroring how `--extra-obj-dir` never validates its DIR.

### Changed

- **`ld` link line** — added `--gc-sections` to the `ld -nostdlib
  --warn-common --fatal-warnings` invocation. Essential when linking
  the Phase A staticlib: Rust archives emit per-function sections
  (`.text.<sym>`), and `--gc-sections` walks from `_start` (KEEPed by
  `link.ld` at `.text._start`) and prunes every satellite-runtime
  symbol nothing in this repo transitively references. Without it, the
  archive dumps unused compiler-builtins/std padding into the ELF and
  leaves dangling refs from Rust's own internal call graph. This
  repo's own `src/*.pdx` objects emit into one big `.text` section per
  module, so `--gc-sections` is a no-op for them (the section stays
  live as soon as `_start` is reached).

### Invocation (unchanged for callers not wiring in Phase A/B archives)

```
# Old — still works, still emits build-out/mount.pdxfs.elf against
# just this repo's own objects (dangling refs on satellite-runtime
# symbols surface at ld, not here):
bash tools/build.sh --extra-obj-dir ../libpdx-volume/build-out

# New — resolves every satellite-runtime ref, end-to-end link OK:
bash tools/build.sh \
  --extra-obj-dir ../libpdx-volume/build-out \
  --extra-archive $HOME/Development/PaideiaOS/tools/paideia-as/target/release/libpaideia_satellite_runtime.a \
  --extra-archive $HOME/tmp/libpdx-audit/build-out/libpdx-audit-satellite.a
```

References: paideia-os#2226, paideia-as#1348, libpdx-audit#19, design
doc `design/infrastructure/satellite-runtime-shim.md` §4.1 + §5 Step 5.

## 1.1.1 — 2026-09-02 (M6-002 wire-through fix — issue #22 completion)

**Patch bump — completes the M6-002 (#22) landing.** The 1.1.0 landing
of `src/mint_wire.pdx` shipped `mint_wire_invoke` as fully wired inside
the module but ORPHANED at the call-site level: `src/main.pdx` never
invoked it, and the system-tier path still called the M3-era
`mount_elev_require_system` stub (fixed exit 4, `MR_RESULT_
ELEVATION_STUB`) instead. STATUS.md and this CHANGELOG's own 1.1.0
entry both claimed "system-tier mounts without a provisioned
`KIND_ELEVATE_CHANNEL` cap refuse `MW_ERR_NO_ELEVATE` (→
`MR_RESULT_NO_ELEVATE = 16`) BEFORE the library call" — a claim no
code path actually made true. 1.1.1 makes it true.

### Landed

- **M6-002 (#22 wire-through)** — `src/main.pdx`'s Phase 3 SYSTEM_PATH
  / CROSS_USER branch now calls `mint_wire_invoke(dev_cap=0,
  mpc_class, &mount_narrowed_slot)` instead of `mount_elev_require_
  system`. Dispatch on the MW return:
  - `MW_OK` (0) → jump to `mount_main_mount_op` with the minted
    narrowed slot already in `mount_narrowed_slot` (bypasses
    `volume_cap_resolve` — the raw `<volume-cap>` URI is unused on
    the elevated path; the minted slot IS the cap `sys_mount`
    consumes). Unreachable today.
  - `MW_ERR_NO_ELEVATE` (1) → `mount_main_m22_no_elevate`: emits
    `MR_RESULT_NO_ELEVATE = 16`, exit 3. **The one reachable
    system-tier outcome at this landing** (the refuse-gate fires on
    every call: no `KIND_ELEVATE_CHANNEL` cap is provisioned).
  - `MW_ERR_LIBPDX_VK` (2) or unrecognised → `mount_main_m22_mint_
    failed`: emits **new** `MR_RESULT_MINT_FAILED = 22`, exit 3.
    Wired but unreachable until the refuse-gate stops firing (i.e.
    once cap-seeding lands and the mint hop itself starts running).
- **New `MR_RESULT_MINT_FAILED` code (22)** — added to
  `src/mount_record.pdx` (constant, `MINT_FAILED` label literal,
  cmp/je case in `mount_record_emit_result`). Distinct from
  `MR_RESULT_NO_ELEVATE` (16, pre-library refusal) and
  `MR_RESULT_NARROW_FAILED` (7, legacy user-tier
  `volume_cap_resolve` failure).

### Removed from the production path

- `Elevate::mount_elev_require_system` no longer has any call site in
  `src/main.pdx`. The function itself remains defined in
  `src/elevate.pdx` (still-returning `MOUNT_ELEV_DENY`) because its
  M4-002 test driver `tests/test_elevate_system.pdx` still asserts the
  DENY posture. `MR_RESULT_ELEVATION_STUB` (4) constant + label are
  retained in `src/mount_record.pdx` for wire-format compatibility
  with any 1.0.x/1.1.0 record consumer, but no code path in v1.1.1
  emits code 4 any more.

### Known gap flagged for main

- **No `KIND_BLOCK_DEVICE` resolver.** `mint_wire_invoke` takes a
  `dev_cap` as its first argument (the backing block device from
  which a fresh `KIND_VOLUME` cap is minted); no upstream helper
  exists in this repo (or in `libpdx-volume`) that maps a
  `<volume-cap>` URI string to the corresponding
  `KIND_BLOCK_DEVICE` cap slot. `src/main.pdx` passes `rdi = 0` at
  the call site — safe TODAY because `mint_wire_invoke`'s
  refuse-gate consumes every reachable system-tier call before
  `vol_kind_mint_elevate` ever dereferences dev_cap, but the gap
  becomes load-bearing the day cap-seeding installs a real
  `KIND_ELEVATE_CHANNEL` slot. **Flagged for a follow-up landing
  paired with the cap-seeding hook that closes the elevate-cap
  provisioning gap.**

## 1.1.0 — 2026-09-02 (M6, libpdx-volume v1.1.0 API adoption — issues #21..#24)

**Minor bump — additive API adoption, no wire-format break.** Adopts
the full libpdx-volume v1.1.0 API surface (LV.M1..M6 landings, issues
`paideia-os/libpdx-volume#18`..`#31`) plus three new argv surfaces and
six new `MR_RESULT_*` codes. The pre-existing dry-run and legacy
non-`--dry-run` paths are byte-for-byte unchanged; every M6 addition
is either a new argv flag, a new emitter code, or a new wire-through
helper module. No existing consumer of this tool needs to change.

### Landed

- **M6-001 (#21)** — libpdx-volume v1.1 API cleanup adoption
  (`src/lpv_errors_wire.pdx`, new). Wraps `lpv_strerror` in a
  bounded-buffer fd-2 diagnostic helper; the six new `pdxb_sb_get_*`
  accessors and the banded `LPV_E_*` namespace are consumed directly
  by the M6 wire modules below (no per-consumer shim). Parents:
  `libpdx-volume` #18/#19/#20.
- **M6-002 (#22)** — LV.M2-003 elevate-cap wire-through for
  `vol_kind_mint_elevate` (`src/mint_wire.pdx`, new). Provides
  `mint_wire_invoke(dev_cap, mpc_class, out_slot)` composing the
  elevate-tier selection with the new 3-arg mint form; refuses cleanly
  with `MW_ERR_NO_ELEVATE` on a system-tier mount without a provisioned
  `KIND_ELEVATE_CHANNEL` cap (today's posture — parent `libpdx-volume`
  #23 landed the API, not the broker-endpoint cap seeding).
  **Post-landing note (1.1.1):** the module itself is fully wired but
  had no call site in `src/main.pdx` at 1.1.0 — the system-tier path
  still called the M3-era `mount_elev_require_system` stub instead, so
  the "refuses with `MW_ERR_NO_ELEVATE` → `MR_RESULT_NO_ELEVATE`"
  claim above only became true at 1.1.1. See 1.1.1 entry above.
- **M6-003 (#23)** — LV.M3 snapshots: `--snapshot=<slot>` read-only
  mount surface + `--snapshot-list` enumeration (`src/snapshot_wire.
  pdx` new, argv extended, `main.pdx` M6 dispatch). `--snapshot=`
  narrows to `R_VSNAP_READ` via `vol_snapshot_narrow` and issues a
  snap-mount kernel op (KERNEL GAP #A: no snap-mount syscall exists
  yet, so every legal call refuses `SNAPSHOT_NOT_IMPL`).
  `--snapshot-list` is a passthrough to `snap_chain_walk` (KERNEL GAP
  #B in libpdx-volume: the walker is itself a stub returning
  `LPV_SNAP_ERR_NOT_IMPL` for every input). The FROZEN gate
  (`snapshot_wire_check_frozen`) is wired but unreachable until GAP #B
  closes. Parents: `libpdx-volume` #25/#26.
- **M6-004 (#24, part A)** — LV.M5 `--passphrase-fd=<n>` argv surface
  + KEK-derive + DEK-unwrap composition (`src/passphrase_wire.pdx`,
  new). `passphrase_wire_read` / `passphrase_wire_unlock` /
  `passphrase_wire_wipe` are real bodies over the v1.1 crypto helpers
  (`pdxb_kek_derive`, `pdxb_dek_unwrap`); the mount-time hook that
  calls them lives at Phase 5 (mount_op) and is deferred until (a) the
  kernel-side `KIND_DEK` cap kind lands (GAP #P2) and (b)
  `dispatch_mount` is wired for real (already-flagged gap since M2).
  The argv flag is fully parsed and the value is stashed in
  `ParsedArgv.passphrase_fd` (offset +32). Parents: `libpdx-volume`
  #29/#30.
- **M6-005 (#24, part B)** — LV.M4 quota enforcement wrapper
  (`src/quota_wire.pdx`, new). `quota_wire_install` is a documented
  stub returning `QW_OK` (no-op) or `QW_ERR_NOT_IMPL` per superblock
  `PDXB_FLAG_HAS_QUOTA` bit (GAP #Q1: no `KIND_PDXFS_QUOTA` cap kind
  kernel-side). `quota_wire_check_or_refuse` is a REAL body over
  `pdxb_quota_check` with the tool's `EDQUOT`-style refusal contract;
  call sites appear once `mount.pdxfs` (or a companion FS-write
  daemon) grows a real write path (GAP #Q2). Parent: `libpdx-volume`
  #28.
- **M6-006 (#24, part C)** — LV.M6 dep-graph refusal (`--all` argv
  surface, `src/dep_graph_wire.pdx`, new). `dep_graph_wire_sort` +
  `dep_graph_wire_parse_block` wrap `mount_table_sort_by_deps` +
  `mount_deps_parse`. Today's posture: any non-empty `--all`
  invocation reaches `LPV_ORDER_ERR_NOT_IMPL` (0x0A04), mapped to
  `MR_RESULT_DEP_ORDER_NOT_IMPL` (21, new). Refusal is BEFORE any
  real mount happens, matching the ticket's "any missing
  mount-requires dep refuses the whole --all invocation" contract.
  Parent: `libpdx-volume` #31.

### Argv surface additions

- `--all` — batch mount every volume in a caller-visible manifest
  (source shape agreed with the future `mountall.pdxfs` tool). Today
  refuses `DEP_ORDER_NOT_IMPL`.
- `--snapshot=<slot>` — mount a `KIND_VOLUME_SNAPSHOT` cap read-only
  at `<mount-point>`; PA_FLAG_RO is stamped implicitly. Today refuses
  `SNAPSHOT_NOT_IMPL`.
- `--snapshot-list` — enumerate the snap chain anchored at a
  `<volume-cap>`'s superblock; today refuses `SNAPSHOT_NOT_IMPL`.
- `--passphrase-fd=<n>` — read a passphrase from fd `<n>` at mount
  time (used by the future encrypted-volume mount hop). Parsed and
  stashed today; consumed at Phase 5 once the surrounding gaps close.

### New MR_RESULT_* codes (16..21)

Six additions to the `PdxFsMountRecord@0.1` `result_code` vocabulary,
each with its own literal in `src/mount_record.pdx`'s emitter:

- `NO_ELEVATE` (16) — system-tier mount without a provisioned
  `KIND_ELEVATE_CHANNEL` cap (surfaces via `mint_wire_invoke` and, in
  future, via any elevate-gated wire helper).
- `SNAPSHOT_NOT_IMPL` (17) — snap-mount syscall / snap_chain_walk
  stub (`--snapshot=` and `--snapshot-list`).
- `SNAPSHOT_NOT_FROZEN` (18) — FROZEN gate refusal (wired but
  unreachable at this landing).
- `WRONG_PASSPHRASE` (19) — AEAD tag mismatch on DEK unwrap
  (`LPV_CRYPTO_ERR_TAG_MISMATCH`, wired via `passphrase_wire_unlock`;
  no call site until the mount-op hop closes).
- `EDQUOT` (20) — quota-hard-exceeded or grace-expired refusal from
  `quota_wire_check_or_refuse` (call site awaits a real write path).
- `DEP_ORDER_NOT_IMPL` (21) — `--all` refusal from
  `dep_graph_wire_sort`.

### Known deferred substrate (delta from 1.0.x)

- **KERNEL GAP #A (snap-mount syscall)**: no syscall analogous to
  `sys_mount` that accepts a `KIND_VOLUME_SNAPSHOT` slot and stamps
  the resulting mount-table row with `snap_id + read-only`. Every
  `--snapshot=` call refuses `SNAPSHOT_NOT_IMPL` until this lands.
- **KERNEL GAP #B (snap_chain_walk)**: `libpdx-volume` v1.1.0's
  walker is itself a stub. Every `--snapshot-list` call refuses
  `SNAPSHOT_NOT_IMPL` until this lands upstream.
- **GAP #P1 (`pdxb_sb_get_dek_nonce` accessor)**: no getter for the
  wrapped-DEK's AEAD nonce at v1.1.0. `src/passphrase_wire.pdx`
  reads it via direct offset arithmetic on the caller-supplied
  superblock buffer (`PW_D_OFF_DEK_NONCE = 256`). **Flagged for
  libpdx-volume v1.1.x follow-up.**
- **GAP #P2 (`KIND_DEK` cap kind)**: no kernel-side cap kind for a
  32-byte unwrapped DEK. Every unlocked DEK stays in .bss scratch
  today; the "install as cap" step at the bottom of
  `passphrase_wire_unlock` is a future landing.
- **GAP #Q1 (`KIND_PDXFS_QUOTA` cap kind)**: no kernel-side cap kind
  to seed the FS layer's per-mount quota-table cache. Every mount
  with `PDXB_FLAG_HAS_QUOTA` set silently proceeds without quota
  enforcement at this landing.
- **GAP #Q2 (`mount.pdxfs` write path)**: no in-tool write path yet.
  `quota_wire_check_or_refuse` is a real body with no production call
  sites; a future landing wires it into whichever component grows the
  first write op.
- **`libpdx-elevate` broker-endpoint cap**: unchanged since M3-001.
  Every system-tier mount observes `NO_ELEVATE` (16) at v1.1.1 (was
  `ELEVATION_STUB` (4) at 1.1.0 due to the #22 orphan-wiring gap
  fixed in 1.1.1).

## 1.0.1 — 2026-09-01 (paideia-os#1976/#1977 satellite-embedding wiring)

**Build tooling only, no source/wire-format change.** `tools/build.sh`
now links `build-out/*.o` into `build-out/mount.pdxfs.elf` (+ `.bin` via
`objcopy` where available) using a new root-level `link.ld`, matching
paideia-os's own `src/user/true.ld` layout (`.bss` kept contiguous with
`.data` per paideia-os#1595) and its `tools/build-user.sh` `ld`
invocation convention (`--warn-common --fatal-warnings`). Adds a
repeatable `--extra-obj-dir DIR` flag so a caller (e.g. paideia-os's own
`/bin`-seeding build) can fold in out-of-tree `.o` dependencies; a
missing or empty `DIR` contributes nothing and is not an error.
Compile-time test scaffolding (`build-out/tests-*.o`) is excluded from
the link. This is the linking half of wiring mount.pdxfs into
paideia-os's boot-time `/bin` seeding pipeline (paideia-os#1976/#1977).

## 1.0.0 — 2026-08-31 (R53 wave close, M5-001)

**First release.** Manifest scaffolded for a future dual-signed
(Ed25519 + ML-DSA-65) release per
`design/02-development-environment.md` §1140 (paideia-os); the actual
dual-sign + mirror-push run is deferred (see "Known deferred substrate"
below). Ships `.pdxdoc` for `doc mount.pdxfs` and a release manifest
source form targeting `https://pkgs.paideia-os/main/mount.pdxfs/1.0.0/`
per `release/RELEASE-1.0.0.md`.

### Landed

- **M1-001** scaffold + `caps.decl` (`KIND_USER` + `KIND_VOLUME` +
  `KIND_PDXFS_MOUNT_TABLE` + `KIND_ELEVATE_CHANNEL`, all real,
  already-landed kernel ordinals — the one real gap found was the
  `KIND_VOLUME` op catalog's missing `VOL_OP_MOUNT` ordinal, not a
  missing kind).
- **M1-002** argv surface (`--ro`, `--noexec`, `--verbose`, `--dry-run`,
  `<volume-cap>`, `<mount-point>`) — a minimal inline parser, matching
  `mkfs.pdxfs`'s own fallback shape (`libpdx-argv` still does not exist
  anywhere in the org).
- **M1-003** first runnable: `mount.pdxfs --dry-run <volume-cap>
  <mount-point>` prints a four-field `PdxFsMountRecord@0.1` line
  (`volume`, `mount_point`, `flags`, `result_code: DRY_RUN`).
- **M2-001** real volume-cap resolution + narrow
  (`VolumeCap::volume_cap_parse_slot` / `volume_cap_resolve`, composing
  with `libpdx-volume.vol_kind_narrow`).
- **M2-002** real `sys_mount` invocation + mount-table row append via
  `KIND_PDXFS_MOUNT_TABLE` — landed as a documented STUB: `sys_mount`
  (sysno 75) is dispatch-unwired, and even once wired its real ABI does
  not accept a `KIND_VOLUME` cap slot per the aspirational dispatch-
  table contract this repo's own call shape targets.
- **M2-003** user-subtree mount path (no elevate; `/home/`, `/mnt/`,
  `/tmp/`) — a real three-bucket classifier, narrower than §4.2's own
  five-class table (no founder/cross-user distinction; no `KIND_USER`
  identity lookup existed yet).
- **M3-001** the real §4.2 four-class mount-point table (`Elevate::
  mount_point_class`) plus a `libpdx-elevate` call site (`mount_elev_
  require_system`) — fail-closed STUB, mirroring `mkfs.pdxfs`'s own
  M3-005 (#12) landing over the identical library: no broker-endpoint
  cap is provisioned, so every `/system/**`/`/boot/**`/`/dev/**` mount
  point gets `result_code: ELEVATION_STUB` and a non-zero exit.
- **M3-002** real `libpdx-audit` INTENT/RESULT record pair sharing one
  `audit_id` per invocation (`src/audit_wire.pdx`).
- **M3-003** semantic-pipe `PdxFsMountRecord@0.1` schema bind — landed
  as a documented DEFERRAL (`src/pipe_wire.pdx`): `Registry::bind_by_
  name` is confirmed inert (`paideia-os#2000`), so every record stays
  the line-based `sys_write` rendering, now preceded by one deferral
  header line.
- **M3-004** failure-taxonomy encoding: eleven new `MR_RESULT_*` codes
  covering four policy refusals and the seven real kernel-errno
  sentinels `sys_mount.pdx` can return (six `SYS_MOUNT_*` constants plus
  raw `-ENOSYS`), via a new `MountRecord::mount_record_classify_mount_
  errno` classifier.
- **M4-001** happy-path smoke driver
  (`tests/test_happy_mnt.pdx`) — real (non-dry-run) `/mnt/user` mount
  against a well-formed volume cap.
- **M4-002** elevate-required smoke driver
  (`tests/test_elevate_system.pdx`) — `/system/foo`, asserting the
  fail-closed `ELEVATION_STUB` outcome.
- **M4-003** failure-matrix smoke driver
  (`tests/test_failure_matrix.pdx`) — four cases, four distinct
  `MR_RESULT_*` codes.
- **M4-004** elevate-timeout path — a documented STUB
  (`tests/test_elevate_timeout.pdx`): no code path in this repo ever
  dispatches a real elevate request, so there is no timeout to test yet.
- **M5-001** dual-signed release scaffold + `.pdxdoc` + mirror-push
  runbook. Ships `doc/mount.pdxfs.pdxdoc` source form, `release/
  manifest.pdxsig.txt` release-manifest source (every hash and
  signature slot a documented placeholder), and `release/
  RELEASE-1.0.0.md` operator runbook + release note.
- **M5-002** mirror push — documented in `release/RELEASE-1.0.0.md`'s
  own Distribution section; not actually run (mirror endpoint does not
  exist as of this landing).

### Known deferred substrate

- **`sys_mount` (sysno 75) dispatch-unwired.** `dispatch_mount`
  (`src/kernel/core/syscall/dispatch.pdx` L1975, paideia-os) is still an
  unconditional `-ENOSYS` stub. Every non-dry-run invocation of this
  tool observes `result_code: ENOSYS` today.
- **Two incompatible target ABIs for sysno 75.** The dispatch table's
  own forward-declaration comment documents a cap-slot-based contract;
  `sys_mount_body`'s real, already-landed signature takes a raw
  device-path string instead. Confirm with osarch which ABI sysno 75
  should grow into before wiring `dispatch_mount` for real.
- **`KIND_PDXFS_MOUNT_TABLE`'s `PMT_OP_APPEND_ROW` unwired**, and no
  `_init_caps`-style convention exists for seeding a standalone CLI tool
  (as opposed to a long-running IPC server) with a cap slot for this
  kind.
- **No `KIND_ELEVATE_CHANNEL` broker-endpoint cap provisioned.**
  `Elevate::mount_elev_require_system` stays a fail-closed stub until
  one exists — see M3-001 above and `src/elevate.pdx`'s own module
  header.
- **No `KIND_USER` identity lookup.** `Elevate::mount_point_class`
  cannot distinguish an invoker's own `/home/**` subtree from another
  user's; `MPC_CROSS_USER` is a defined but currently unreachable
  ordinal.
- **`libpdx-semantic-pipe` not linked.** Blocked on `paideia-os#2000`
  (`svc.schema-registry` standing up); every record stays the
  line-based fallback rendering.
- **Dual-sign + mirror-push run.** Repo-side scaffolding at M5-001 is
  complete. The signed build + HTTP-PUT to
  `pkgs.paideia-os/main/mount.pdxfs/1.0.0/` requires: (a) the
  paideia-as toolchain reachable in CI, (b) the `pkgs.paideia-os` mirror
  endpoint standing (does not exist as of this landing), and (c) a live
  release-line ML-DSA-65 seed key (hardware-backed custody, never
  repo-resident). Until all three go green, `release/manifest.pdxsig.txt`
  ships with the placeholder value `SIGNATURE_PLACEHOLDER_PENDING_LIVE_
  SIGN` in every signature slot.
- **`cap_check_kind` / `KIND_VOLUME.VOL_OP_MOUNT`.** No independent
  kind-check primitive exists anywhere in the kernel tree, and the
  landed `KIND_VOLUME` op catalog has no dedicated mount-rights ordinal
  — `VolumeCap`'s own module header carries the full write-up,
  unchanged since M2.

### Semver policy

- **Major** — wire-format grow past the documented `PdxFsMountRecord@0.1`
  field shape, error-code renumber, or any API-surface removal.
- **Minor** — additive API surface (e.g. a real `sys_mount` dispatch, a
  real `elevate_client_acquire` body, a real `libpdx-semantic-pipe`
  bind).
- **Patch** — correctness fixes, constant tuning, the deferred dual-sign
  + mirror-push run itself (no repo-side code change).
