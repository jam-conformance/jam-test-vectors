## [0.8.1] - Unreleased

### Changed

* Safrole: the keys of an offender in the pending validator set are replaced
  by the null key, in `gamma_k` and in the epoch mark. Its Ed25519 part is
  `0x02` followed by zeros, which is not a curve point.
  (GP [#543](https://github.com/gavofyork/graypaper/pull/543))
* New `compile` host call at index 9. The host calls from `machine` to
  `provide` move up by one index.
  (GP [#530](https://github.com/gavofyork/graypaper/pull/530))
* Preimage lengths are bounded by `N_P` (below 2^32-2) instead of `N_L`.
  The preimage host calls and `new` return `HUH` outside this bound.
  (GP [#542](https://github.com/gavofyork/graypaper/pull/542))
* Bandersnatch VRF specification draft 35 (`ark-vrf` 0.6.0) instead of
  draft 29. The Bandersnatch keys of the trivial validators change, and so
  do the ring commitments, the padding point, the ticket signatures and the
  ticket ids. All STF vectors with Bandersnatch keys change, and so do the
  epoch mark keys of the codec `header_0` and `block` vectors.
  (GP [#550](https://github.com/gavofyork/graypaper/pull/550))
* Each field of `ValidatorActivityRecord` (`vals-curr-stats`,
  `vals-last-stats`) is encoded as a variable-length natural instead of
  4 fixed octets. `pre-images-size` is `U64`. All statistics vectors change.
  (GP [#564](https://github.com/gavofyork/graypaper/pull/564))
* `AvailAssurance` does not contain the `anchor`. The signature binds the
  assurance to the parent hash. The assurances `ErrorCode` does not contain
  `bad-attestation-parent`: an assurance signed for another parent gives
  `bad-signature`. The other codes move down by one, so they start from 0.
  (GP [#562](https://github.com/gavofyork/graypaper/pull/562))
* `PreimagesExtrinsic` holds at most 256 items (`max-preimages-count`), with
  at most 2^25 octets of preimage data in total. New preimages `ErrorCode`
  `preimages-too-big` (2) for the data limit. New preimages vector
  `preimages_max_count-1` with 256 items. No vector exceeds the data limit.
  (GP [#567](https://github.com/gavofyork/graypaper/pull/567))
* Gas limits for 4.7 GHz reference hardware: `G_A` = 47,000,000,
  `G_I` = 235,000,000, `G_R` = 23,500,000,000 and `G_T` = 16,450,000,000.
  The tiny values do not change.
  (GP [#587](https://github.com/gavofyork/graypaper/pull/587))
* Junior services: `ServiceInfo` carries `supervisor` and
  `supervisor-creation-slot` after `code-hash`, and `supervisor-balance`
  after `balance`. All accumulate and reports vectors change. New `supervisor`
  host call at index 29. A service which is ejected and created again in one
  invocation keeps the new account (`recreate_ejected_service*`).
  (GP [#539](https://github.com/gavofyork/graypaper/pull/539))
* The `bless` host call keeps the current value of a field which is 2^64-1,
  and of an assigner entry which is 2^32-1. A service which is not the
  manager may change only the roles that it holds, or the call returns `HUH`.
  (GP [#558](https://github.com/gavofyork/graypaper/pull/558))

## [0.8.0] - 10-09-2026

### Changed

* Validator sequences (`ValidatorsData`, `ValidatorsStatistics`, epoch mark
  `validators`) and verdict `votes` are bounded sequences instead of fixed-size
  sequences. `WorkPackageSpec` records the number of erasure shards
  (`erasure-shards`).
  (GP [#514](https://github.com/gavofyork/graypaper/pull/514),
  [#527](https://github.com/gavofyork/graypaper/pull/527))
* `RefineContext` carries `anchor-slot` and `lookup-anchor-state-root`.
  Recent blocks history items and the history STF input carry the block `slot`.
  (GP [#526](https://github.com/gavofyork/graypaper/pull/526))
* Availability assignments hold the full `ReportGuarantee` and the
  `registered-slot` instead of the bare work report and a timeout.
  (GP [#494](https://github.com/gavofyork/graypaper/pull/494))
* Service accumulation statistics carry `accumulate-transfer-count`.
  New accumulate vector `transfer_for_live_service`.
  (GP [#502](https://github.com/gavofyork/graypaper/pull/502))
* Disputes: removed the two-culprits minimum for `bad` verdicts. The
  `not-enough-culprits` error is gone and the error codes are renumbered
  (see `stf/disputes/disputes.asn`).
  (GP [#525](https://github.com/gavofyork/graypaper/pull/525))
* New PVM gas cost model, `sbrk` instruction removed, `grow_heap` host call
  added, host calls priced per the GP gas table. Accumulate vectors and block
  import traces are regenerated with the new costs (see `traces/README.md`).
  (GP [#508](https://github.com/gavofyork/graypaper/pull/508),
  [#517](https://github.com/gavofyork/graypaper/pull/517))
* Extrinsic hash: preimages contribute as `(requester, hash)` pairs rather
  than full `(requester, blob)` entries.
  (GP [#524](https://github.com/gavofyork/graypaper/pull/524))
* Block import traces: all suites regenerated for 0.8.0.
* Assurances vectors: the state carries `post-validators` (κ') after
  `curr-validators` (κ), so that the clearing of pending reports on a
  validator set size change can be exercised. New vector
  `val_set_size_change_clears_pending_reports`.
  (GP [#514](https://github.com/gavofyork/graypaper/pull/514))
* New vectors for the 0.8.0 rules: disputes
  `progress_with_bad_verdict_without_culprits` (GP
  [#525](https://github.com/gavofyork/graypaper/pull/525)),
  `progress_with_bad_votes_count` (new error code `bad-votes-count`) and, full only,
  `progress_with_verdicts_from_resized_previous_set`; accumulate
  `designate_with_invalid_count` and `preimage_len_bound` (GP
  [#520](https://github.com/gavofyork/graypaper/pull/520)); full only,
  reports `report_with_shrunken_val_set` and safrole
  `enact-epoch-change-with-set-resize`.
  (GP [#514](https://github.com/gavofyork/graypaper/pull/514))
* New accumulate vectors for host calls without one: `always_accumulate`,
  `assign_from_non_assigner`, `upgrade_service`, `lookup_foreign_preimage`,
  `provide_preimage` and `create_service`.
  (GP [#500](https://github.com/gavofyork/graypaper/pull/500),
  [#517](https://github.com/gavofyork/graypaper/pull/517))

### Fixes

* Trie vectors: node type discriminators moved to the most significant bits
  of the head byte, key bits consumed most significant bit first.
* `ServiceActivityRecord.extrinsic-size` is a `U64`. The GP types it in `N`,
  and the sum over the reports of one service can exceed `U32`. The field is
  compact encoded, so no vector changes.
* `TicketAttempt` is encoded as one octet, as the GP and the schema say. The
  `.bin` files used the compact form, which differs for attempts of 128 or
  more. Only `stf/safrole/full/enact-epoch-change-with-set-resize-{2,3,4}.bin`
  change, the JSON files do not change.
  ([#114](https://github.com/davxy/jam-test-vectors/issues/114))
* New accumulate vectors for ejected services. The statistics count the work
  digests and the transfers of a service ejected in the same round:
  `work_for_service_ejected_in_same_round`,
  `transfer_for_service_ejected_in_same_round`,
  `transfer_for_ejected_service_that_accumulates` and
  `transfer_to_service_ejected_by_sender`. The registrar creates an ejected id
  again: `recreate_ejected_service`, `recreate_ejected_service_that_accumulates`,
  `recreate_ejected_service_by_higher_registrar` and
  `recreate_service_ejected_in_earlier_round`. The `recreate_ejected_service`
  vectors follow the GP 0.8.0 merge rule `(d ∪ n) \ m`, so the prior account
  stays. GP [#539](https://github.com/gavofyork/graypaper/pull/539) replaces
  this rule after 0.8.0.
* `ServiceActivityRecord.provided-count` is a `U32` and `provided-size` is a
  `U64`. The GP types them in `N`. The fields are compact encoded, so no
  vector changes.
* New reports vector `work_report_gas_overflow`: the accumulate gas of two
  digests adds up past the 64-bit maximum. The sum is above `G_A`, so the
  error is `work_report_gas_too_high`.
* New reports vector `lookup_anchor_not_recent`: the lookup anchor is one slot
  older than `L`.

### Deviations

* `grow_heap` out-of-gas handling follows GP
  [#533](https://github.com/gavofyork/graypaper/pull/533): when the remaining
  gas cannot cover the call cost the gas counter is drained to zero and the
  call exits out-of-gas.
* `grow_heap` address-space limit rounds the stack reservation up to the
  64 KiB zone size, as per GP
  [#538](https://github.com/gavofyork/graypaper/pull/538).
* The `bless` host call does not refuse a non-manager caller (GP
  [#519](https://github.com/gavofyork/graypaper/pull/519)). The accumulate
  vectors `bless_from_non_manager` follow this deviation: the designator hands
  its role over via `bless`, where GP 0.8.0 answers `HUH` and keeps the
  designator. The upcoming GP
  [#558](https://github.com/gavofyork/graypaper/pull/558) allows non-manager
  privilege holders to hand over their role via `bless`; both changes will
  be applied together.
* The PVM gas cost model counts the destination register of `cmov_iz`,
  `cmov_nz`, `cmov_iz_imm` and `cmov_nz_imm` as a source register, as per GP
  [#559](https://github.com/gavofyork/graypaper/pull/559). The accumulate
  vectors and the `fuzzy` and `fuzzy_light` block import traces follow this
  rule.
* Program blobs are limited to 2^25 octets of code and 2^24 jump table
  entries, as per GP [#559](https://github.com/gavofyork/graypaper/pull/559).
* A work report is invalid if a sum of the refine loads of its digests is
  above its work-package limit, if its bundle length is above `W_B`, if its
  authorizer gas used is above `G_I`, or if its segment count is not the sum of
  the digest export counts, as per GP
  [#563](https://github.com/gavofyork/graypaper/pull/563). New reports errors
  `refine_load_too_high` (28), `bad_exports_count` (29), `bundle_too_big` (30)
  and `auth_gas_too_high` (31).

## [0.7.2] - 01-12-2025

### Changed

* Accumulation statistics include the services accumulated for free or due
  to transfers. Listed as a deviation in 0.7.1, now the specified behavior.
  (GP [#484](https://github.com/gavofyork/graypaper/pull/484))
* Simplify `fetch` host call case 8: fetch only the authorizer config blob.
  (GP [#486](https://github.com/gavofyork/graypaper/pull/486))
* PVM invocations: correct gas charge for `transfer` host call failures.
  (GP [#488](https://github.com/gavofyork/graypaper/pull/488))
* Fix max size of concatenated variable-size blobs, extrinsics and imported
  segments of a work package.
  (GP [#493](https://github.com/gavofyork/graypaper/pull/493))
* Accumulate vectors: the `log` host call is charged 10 gas
  ([JIP-1](https://github.com/polkadot-fellows/JIPs/blob/main/JIP-1.md)).
* Accumulate and reports STF vectors regenerated for protocol version 0.7.2.
* ASN.1: `Account` renamed to `ServiceAccount`. The preimage maps are now
  `preimage-blobs` (`PreimagesBlobMapEntry`) and `preimage-requests`
  (`PreimagesRequestsMapEntry`, keyed by hash and length, value bounded to
  three timeslots). Applies to the accumulate and preimages STF vectors.
* Reports: new error code `missing-work-results` (25) and new vector
  `report_with_no_results`. ASN.1 validation skips this vector because its
  empty results sequence violates the schema bounds.
* Block import traces regenerated.

## [0.7.1] - 08-10-2025

### Changed

* Remove `on_transfer` from service statistics
  (GP [#457](https://github.com/gavofyork/graypaper/pull/457))
* Serialization: Include version byte prefix for accounts
  (GP [#472](https://github.com/gavofyork/graypaper/pull/472))
* Registrar service privilege
  (GP [#473](https://github.com/gavofyork/graypaper/pull/473))
* Add preimage provision status to the `Account`s structure of
  accumulate `StfState` (see ASN.1 syntax).

### Deviations

* Accumulation statistics for services accumulation are updated
  according to version 0.7.2. In 0.7.2, service stats need to be
  updated when any service accumulation logic has been executed.
  (https://graypaper.fluffylabs.dev/#/ab2cdbd/18e60318e603?v=0.7.2)

## [0.7.0] - 26-08-2025

### Changed

* Serialization: Move all variable-length items to end of encoding
  (GP [#418](https://github.com/gavofyork/graypaper/pull/418))
* Rearrange the items in `CoreActivityRecord` and `ServiceActivityRecord`,
  refer to the ASN.1 schema and GP (no explicit GP PR).

## [0.6.7] - 07-08-2025

### Changed

* Rearrange the inner PVM page admin
  (GP [#402](https://github.com/gavofyork/graypaper/pull/402))
* PVM pages can change access without clearing
  (GP [#404](https://github.com/gavofyork/graypaper/pull/404))
* Renumber host-calls [#715](https://github.com/paritytech/polkajam/pull/715)
  (GP [#408](https://github.com/gavofyork/graypaper/pull/408))
* `info` host call uses fixed length types
  (GP [#410](https://github.com/gavofyork/graypaper/pull/410))
* Accounts storage deposit offset and additional metadata
  (GP [#397](https://github.com/gavofyork/graypaper/pull/397)
   and [#400](https://github.com/gavofyork/graypaper/pull/400))
* Core assignment privileges is a sequence, one item per core
  (GP [#393](https://github.com/gavofyork/graypaper/pull/393))
* Most recent accumulation outputs are stored in state; Recent blocks history now stores
  the MMR roots only, the full MMR structure relative to the last accumulation is kept
  separately (GP [#405](https://github.com/gavofyork/graypaper/pull/405))
* New bundle size limit (GP [#407](https://github.com/gavofyork/graypaper/pull/407))

## [0.6.6] - 25-06-2025

### Changed

- Codebase reorganization
- Binary to JSON conversion scripts and utilities
* Extended the `fetch` host call with new variants.
* Updated numeric identifiers used in `fetch`.
* Updated numeric identifiers for PVM errors.
* PVM wrangled operands changed.
* Removed the traces `000...000.bin/json` step, as it was not a valid trace step
  and was intended to be handled specially for genesis. Since it shared the same
  format as regular trace steps, it could be ambiguous or misleading.
* Introduced an explicit `genesis.bin` file containing the genesis state and header.
* The *authorizer trace* field has been moved to the end of the accumulation
  operand encoding (C.29)

### Deviations

* `fetch` host call for protocol parameters ($\omega_{10}=0$) has been implemented
  according to this (currently) unreleased change: https://github.com/gavofyork/graypaper/pull/414
  For the `fetch` hostcall id we're still using 18 as per GP 0.6.6. The picked
  change only concerns the value returned for w_10=0

### Extra

* Codebase reorganization
* Binary to JSON conversion scripts and utilities
* CI: ASN.1 verification

## [0.6.5] - 02-06-2025

- First Release
