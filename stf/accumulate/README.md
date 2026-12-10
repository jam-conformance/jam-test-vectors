# Accumulate STF Test Vectors

## Schema

Both the binary and json formats adhere to the overarching JAM protocol ASN.1
[schema](../jam-types-asn/jam-types.asn), as well as the specific vectors
[schema](./accumulate.asn) defined for these test cases.

## Test Service Code

Test vectors invoke the `accumulate` method of the polkajam
[test-service](https://github.com/paritytech/polkajam/tree/main/services/test-service).

The PVM binary, which refers to the compiled version of the `test-service`, is
generated using the [`jam-pvm-build`](https://crates.io/crates/jam-pvm-build)
tool.

Due to differences in dependencies and compiler versions, the resulting binary
artifact frequently varies, even when generated from identical source code. As
a result, you can just rely on the code blob embedded in the test vectors, which
is available within the `accounts` map.

## Statistics

A subset of service activity statistics ($π_S$) updated by the STF subsystem used
to process these test vectors.

In particular the `accumulate-count` (a.0), `accumulate-transfer-count` (a.1)
and `accumulate-gas-used` (a.2). These mirror the `⟨N(s), T(s), G(s)⟩` accumulation
statistics tuple, where `T(s)` counts the deferred transfers delivered to service
`s` during accumulation.

## Gas Costs

Instruction gas costs follow the GP 0.8.0 gas cost model
(GP [#508](https://github.com/gavofyork/graypaper/pull/508)), as implemented by the
PolkaVM `Full` cost model with the `L2Hit` cache model.

Host-call gas costs follow the GP 0.8.0 host-call gas table
(GP [#517](https://github.com/gavofyork/graypaper/pull/517)), including the
`grow_heap` host call introduced by GP #508.

The `log` host call ([JIP-1](https://github.com/polkadot-fellows/JIPs/blob/main/JIP-1.md))
is not defined by the GP and is charged as an unknown host call: **1000** gas.

## Tiny Vectors

All the vectors are successful transitions, except where marked 🔴. A host call which is rejected (e.g. with
`HUH` or `WHO`) does not fail the STF: the outcome is recorded by the service in its
storage, together with the gas it consumed.

- [no_available_reports-1](./tiny/no_available_reports-1.json) 🟢
  - No reports.
- [process_one_immediate_report-1](./tiny/process_one_immediate_report-1.json) 🟢
  - Report with no dependencies.
- [enqueue_and_unlock_simple-1](./tiny/enqueue_and_unlock_simple-1.json) 🟢
  - Report with unsatisfied dependency added to the ready-queue.
- [enqueue_and_unlock_simple-2](./tiny/enqueue_and_unlock_simple-2.json) 🟢
  - Report with no dependencies that resolves previous dependency.
- [enqueue_and_unlock_with_sr_lookup-1](./tiny/enqueue_and_unlock_with_sr_lookup-1.json) 🟢
  - Report with unsatisfied segment tree root dependency added to the ready-queue.
- [enqueue_and_unlock_with_sr_lookup-2](./tiny/enqueue_and_unlock_with_sr_lookup-2.json) 🟢
  - Report with no dependencies that resolves previous dependency.
- [enqueue_and_unlock_chain-1](./tiny/enqueue_and_unlock_chain-1.json) 🟢
  - Two reports with unsatisfied dependencies added to the ready-queue.
- [enqueue_and_unlock_chain-2](./tiny/enqueue_and_unlock_chain-2.json) 🟢
  - Two additional reports with unsatisfied dependencies added to the ready-queue.
- [enqueue_and_unlock_chain-3](./tiny/enqueue_and_unlock_chain-3.json) 🟢
  - Two additional reports. One with unsatisfied dependencies, thus added to the ready-queue.
  - One report is accumulated and resolves two previously enqueued reports.
- [enqueue_and_unlock_chain-4](./tiny/enqueue_and_unlock_chain-4.json) 🟢
  - Report that resolves all remaining queued dependencies.
- [enqueue_and_unlock_chain_wraps-1](./tiny/enqueue_and_unlock_chain_wraps-1.json) 🟢
  - Two reports with unsatisfied dependencies added to the ready-queue.
- [enqueue_and_unlock_chain_wraps-2](./tiny/enqueue_and_unlock_chain_wraps-2.json) 🟢
  - Two additional reports, one with no dependencies and thus immediately accumulated.
  - The other is pushed to the ready-queue which fills up and wraps around
    (ready-queue is a ring buffer).
- [enqueue_and_unlock_chain_wraps-3](./tiny/enqueue_and_unlock_chain_wraps-3.json) 🟢
  - Two additional reports with unsatisfied dependencies pushed to the ready-queue.
- [enqueue_and_unlock_chain_wraps-4](./tiny/enqueue_and_unlock_chain_wraps-4.json) 🟢
  - Two additional reports, one with no dependencies and thus immediately accumulated.
  - Three old entries in the ready-queue are removed.
- [enqueue_and_unlock_chain_wraps-5](./tiny/enqueue_and_unlock_chain_wraps-5.json) 🟢
  - Report with no dependencies resolves all previous enqueued reports.
- [enqueue_self_referential-1](./tiny/enqueue_self_referential-1.json) 🟢
  - Report with direct dependency on itself.
  - This makes the report stale, but pushed to the ready-queue anyway.
- [enqueue_self_referential-2](./tiny/enqueue_self_referential-2.json) 🟢
  - Two reports with indirect circular dependency.
  - This makes the reports stale, but pushed to the ready-queue anyway.
- [enqueue_self_referential-3](./tiny/enqueue_self_referential-3.json) 🟢
  - Two reports. First depends on second, which depends on unseen report.
- [enqueue_self_referential-4](./tiny/enqueue_self_referential-4.json) 🟢
  - New report creates a cycle with the previously queued reports.
  - This makes the reports stale, but pushed to the ready-queue anyway.
- [accumulate_ready_queued_reports-1](./tiny/accumulate_ready_queued_reports-1.json) 🟢
  - There are some reports in the ready-queue ready to be accumulated.
  - Even though we don't supply any new available work report these are processed.
  - This condition may result because of gas exhausition during previous block execution.
- [queues_are_shifted-1](./tiny/queues_are_shifted-1.json) 🟢
  - Check that ready-queue and accumulated-reports queues are shifted.
  - A new available report is supplied.
- [queues_are_shifted-2](./tiny/queues_are_shifted-2.json) 🟢
  - Check that ready-queue and accumulated-reports queues are shifted.
  - No new report is supplied.
- [ready_queue_editing-1](./tiny/ready_queue_editing-1.json) 🟢
  - Two reports with unsatisfied dependencies added to the ready-queue.
- [ready_queue_editing-2](./tiny/ready_queue_editing-2.json) 🟢
  - Two reports, one with unsatisfied dependency added to the ready-queue.
  - One accumulated. Ready queue items dependencies are edited.
- [ready_queue_editing-3](./tiny/ready_queue_editing-3.json) 🟢
  - One report unlocks reports in the ready-queue.
- [transfer_for_ejected_service-1](./tiny/transfer_for_ejected_service-1.json) 🟢
	- A transfer is made to a service that gets ejected in the same round.
- [transfer_for_live_service-1](./tiny/transfer_for_live_service-1.json) 🟢
	- A transfer is made to a live service.
	- The deferred transfer is delivered to its accumulate in the following round.
- [service_reads_transfers_before_work_digests-1](./tiny/service_reads_transfers_before_work_digests-1.json) 🟢
  - A transfer and a work digest for one service arrive in the same round. The service
    accumulates the transfer first, so the work digest reads the value that the transfer stored.
- [work_for_ejected_service-1](./tiny/work_for_ejected_service-1.json) 🟢
  - A work report X with with unsatisfied dependency Y is queued.
- [work_for_ejected_service-2](./tiny/work_for_ejected_service-2.json) 🟢
  - A work report Z ejects the service account targeted by work report X
- [work_for_ejected_service-3](./tiny/work_for_ejected_service-3.json) 🟢
  - Work report Y is executed and unlocks work report X.
  - Work report X is not actually executed because account can't be loaded.
- [work_for_service_ejected_in_same_round_low_ejector-1](./tiny/work_for_service_ejected_in_same_round_low_ejector-1.json) 🟢
  - A service ejects a zombie service which has a work digest in the same round. The
    ejector id is lower than the zombie id. The statistics of the zombie count the digest.
- [work_for_service_ejected_in_same_round_high_ejector-1](./tiny/work_for_service_ejected_in_same_round_high_ejector-1.json) 🟢
  - Same as above, with an ejector id higher than the zombie id.
- [transfer_for_service_ejected_in_same_round_low_ejector-1](./tiny/transfer_for_service_ejected_in_same_round_low_ejector-1.json) 🟢
  - A service ejects a zombie service in the round in which a transfer to the zombie
    arrives. The transfer waits for the next round, because the ejector supervises the
    zombie (GP #539 `T`), and then the zombie no longer exists. The ejector id is lower
    than the zombie id. The statistics of the zombie count the transfer.
- [transfer_for_service_ejected_in_same_round_high_ejector-1](./tiny/transfer_for_service_ejected_in_same_round_high_ejector-1.json) 🟢
  - Same as above, with an ejector id higher than the zombie id.
- [transfer_for_ejected_service_that_accumulates_low_ejector-1](./tiny/transfer_for_ejected_service_that_accumulates_low_ejector-1.json) 🟢
  - A service sends a transfer to a zombie service which accumulates and is ejected in the
    same round. The transfer arrives in the next round, when the zombie no longer exists,
    and its amount is burned. The ejector id is lower than the zombie id. The statistics of
    the zombie count the work digest and the transfer.
- [transfer_for_ejected_service_that_accumulates_high_ejector-1](./tiny/transfer_for_ejected_service_that_accumulates_high_ejector-1.json) 🟢
  - Same as above, with an ejector id higher than the zombie id.
- [transfer_to_service_ejected_by_sender_transfer_first-1](./tiny/transfer_to_service_ejected_by_sender_transfer_first-1.json) 🟢
  - One invocation calls `transfer` to a zombie service and then `eject` on it. Both
    succeed. The amount is burned in the next round.
- [transfer_to_service_ejected_by_sender_eject_first-1](./tiny/transfer_to_service_ejected_by_sender_eject_first-1.json) 🟢
  - One invocation calls `eject` on a zombie service and then `transfer` to it. The
    `transfer` returns `WHO`. Nothing is burned.
- [eject_of_live_service_keeps_its_code_request-1](./tiny/eject_of_live_service_keeps_its_code_request-1.json) 🟢
  - The supervisor calls `eject` on a live service, which still holds its code request.
    Rejected: the service and its code request do not change.
- [recreate_ejected_service-1](./tiny/recreate_ejected_service-1.json) 🟢
  - The registrar ejects a zombie service which it supervises, and creates its id again with
    `new`, in one invocation. Both host calls succeed. The new account reaches the state with
    the endowment: the zombie takes its account from the post-state of its supervisor
    (GP #539 `M(s)`).
- [recreate_ejected_service_that_accumulates-1](./tiny/recreate_ejected_service_that_accumulates-1.json) 🟢
  - Same as `recreate_ejected_service-1`, but a transfer to the zombie is pending. It waits
    while the registrar, the supervisor of the zombie, accumulates (GP #539 `T`). In the
    next round it goes to the new account, which then has the transfer and the endowment.
- [recreate_ejected_service_by_higher_registrar-1](./tiny/recreate_ejected_service_by_higher_registrar-1.json) 🟢
  - Same as `recreate_ejected_service_that_accumulates-1`, but the registrar id is higher
    than the zombie id. The new account has the transfer and the endowment.
- [recreate_service_ejected_in_earlier_round-1](./tiny/recreate_service_ejected_in_earlier_round-1.json) 🟢
  - The registrar ejects a zombie service which has a work digest in the same round. In a
    later round of the same block the registrar creates the id again. The endowment
    transfer fails. The new account gets the slot of the block as its last accumulation
    slot.
- [supervisor_modification_discards_junior_results-1](./tiny/supervisor_modification_discards_junior_results-1.json) 🟢
  - A supervisor and its junior both modify the junior in the same round (GP #539 `N`). The
    storage writes and the yield of the junior are discarded, and its gas is still counted.
    The change of the supervisor (`supervisor` host call on the junior) holds.
- [supervisor_modification_discards_junior_results_control-1](./tiny/supervisor_modification_discards_junior_results_control-1.json) 🟢
  - Same as above, but the supervisor modifies only its own account. Nothing is discarded.
- [deferred_transfer_to_junior_is_delivered-1](./tiny/deferred_transfer_to_junior_is_delivered-1.json) 🟢
  - A service transfers to itself and to its junior in one block. The transfer to the junior
    waits for a round in which the supervisor does not accumulate (GP #539 `T`), and then it
    arrives.
- [discarded_junior_keeps_provisions-1](./tiny/discarded_junior_keeps_provisions-1.json) 🟢
  - A junior provides a preimage in the round in which its supervisor modifies it. The results
    of the junior are discarded, but the preimage reaches the service which requested it
    (GP #539 `N` keeps the provisions).
- [discarded_junior_creates_no_service-1](./tiny/discarded_junior_creates_no_service-1.json) 🟢
  - A junior, which is the registrar, creates service 5 with an endowment in the round in which
    its supervisor modifies it. The new account and the endowment transfer are discarded with
    the other results of the junior (GP #539 `N`).
- [discarded_manager_privileges_revert-1](./tiny/discarded_manager_privileges_revert-1.json) 🟢
  - The manager is a junior. In the round in which its supervisor modifies it, the manager
    changes the assigner, the designator and the registrar, and the designator gives its role to
    another service. The changes of the manager are discarded, and the change of the designator
    applies (GP #539 `N` and `R`).
- [designate_with_invalid_count-1](./tiny/designate_with_invalid_count-1.json) 🟢
  - `designate` host call with one key less than the minimum validators set size.
- [designate_with_invalid_count-2](./tiny/designate_with_invalid_count-2.json) 🟢
  - `designate` host call with the minimum validators set size.
- [preimage_len_bound-1](./tiny/preimage_len_bound-1.json) 🟢
  - `solicit` host call with a preimage length of 2^32-2. Rejected.
- [preimage_len_bound-2](./tiny/preimage_len_bound-2.json) 🟢
  - `solicit` host call with a preimage length of 2^32-3. Accepted.
- [preimage_len_bound-3](./tiny/preimage_len_bound-3.json) 🟢
  - `forget` host call for the unprovided preimage of length 2^32-3. Dropped.
- [always_accumulate-1](./tiny/always_accumulate-1.json) 🟢
  - Service in the always-accumulate set, no reports. Accumulates zero items within its free gas.
- [always_accumulate-2](./tiny/always_accumulate-2.json) 🟢
  - Same service with one report. The item and the free gas are accumulated together.
- [assign_from_non_assigner-1](./tiny/assign_from_non_assigner-1.json) 🟢
  - `assign` host call from a service which is not the assigner of the core. Rejected.
- [assign_from_non_assigner-2](./tiny/assign_from_non_assigner-2.json) 🟢
  - `assign` host call for a core index out of range. Rejected.
- [assign_from_non_assigner-3](./tiny/assign_from_non_assigner-3.json) 🟢
  - `assign` host call from the assigner, which hands the core over to another service.
- [bless_from_non_manager-1](./tiny/bless_from_non_manager-1.json) 🟢
  - `bless` host call from the designator, which is not the manager. It hands the designate
    role over to another service and also adds an always-accumulate entry, which only the
    manager may change. Rejected with `HUH`: the privileges do not change.
- [bless_from_non_manager-2](./tiny/bless_from_non_manager-2.json) 🟢
  - The designator hands the designate role over to another service, and passes the
    current values of the other fields. Accepted.
- [bless_from_non_manager-3](./tiny/bless_from_non_manager-3.json) 🟢
  - The manager and the designator both change the designator in the same round.
    The manager choice wins.
- [upgrade_service-1](./tiny/upgrade_service-1.json) 🟢
  - `upgrade` host call. Code hash and minimum gas requirements are replaced.
- [lookup_foreign_preimage-1](./tiny/lookup_foreign_preimage-1.json) 🟢
  - `lookup` host call for an unknown preimage. Nothing is returned.
- [lookup_foreign_preimage-2](./tiny/lookup_foreign_preimage-2.json) 🟢
  - `lookup` host call for a preimage held by another service.
- [provide_preimage-1](./tiny/provide_preimage-1.json) 🟢
  - `provide` host call for a service which did not request the preimage. Rejected.
- [provide_preimage-2](./tiny/provide_preimage-2.json) 🟢
  - `provide` host call for a requested preimage. The preimage becomes available.
- [create_service-1](./tiny/create_service-1.json) 🟢
  - `new` host call from the registrar with a requested id. The endowment is delivered as a
    deferred transfer to the new service, whose code is not available.
- [duplicate_new_service_index-1](./tiny/duplicate_new_service_index-1.json) 🔴
  - Two services in the same round each call `new` and get the same new service index.
  - The block is invalid (GP 0.8.1, note after 12.22).
- [same_code_different_services-1](./tiny/same_code_different_services-1.json) 🟢
  - Two reports for two services which share the same code hash.
  - The second service doesn't hold the code preimage. Its item is consumed without
    running the code and with no gas used.
- [same_round_storage_isolation-1](./tiny/same_round_storage_isolation-1.json) 🟢
  - Two services accumulated in the same round. The first writes a storage key, the
    second reads that key with a foreign `read` host call.
  - The read doesn't observe the write made in the same round.
- [same_round_storage_isolation-2](./tiny/same_round_storage_isolation-2.json) 🟢
  - Same foreign `read` in the next block. The committed value is observed.

## Full Vectors

Currently, the same test cases as tiny vectors but at a larger scale.
