# pulserun-client (application layer)

`pulserun-client` is the application layer of PulseRun. It turns the escrow
contract's primitives into requester and runner workflows: creating jobs,
submitting metered proofs, claiming payouts, opening and resolving disputes,
and showing the live state of each job.

Repository: [PulseRun-Labs/pulserun-client](https://github.com/PulseRun-Labs/pulserun-client).

<div class="pr-actions">
  <a class="pr-btn pr-btn-primary" href="https://github.com/PulseRun-Labs/pulserun-client">Open on GitHub</a>
  <a class="pr-btn" href="https://github.com/PulseRun-Labs/pulserun-client/issues">Issues</a>
  <a class="pr-btn" href="deployments/testnet.html">Testnet deployment</a>
</div>

## Responsibilities

The client sits on top of `pulserun-core` and does not custody funds. Its
responsibilities are:

- **Transaction building and signing** — construct Stellar transactions that
  call the escrow entrypoints and collect the signature of the requester,
  runner, or admin named in the call.
- **Requester flow** — create a job with a budget, rate, duration cap, runner,
  and payment token; cancel an unclaimed job after its duration cap; dispute a
  completed job inside the dispute window.
- **Runner flow** — submit a proof with the measured duration, exit code, and
  output hash after the job executes.
- **Settlement flow** — claim the payout after the dispute window closes; as the
  configured admin, resolve a disputed job with a runner award and requester
  refund.
- **Job visibility** — read `get_job`, `get_proof`, `job_count`, `admin`,
  `dispute_window`, and `get_config`, and follow typed contract events to show
  lifecycle changes without polling.
- **Asset handling** — resolve and use the SEP-41 or Stellar Asset Contract
  (SAC) address that the job settles in.

## How it connects to pulserun-core

The client uses `@stellar/stellar-sdk` and invokes the deployed contract by
contract ID and method name. The contract owns every rule about funds and
authorization; the client only prepares the call and presents the result.

| Client action | Escrow entrypoint | Authorized signer |
| --- | --- | --- |
| Create a job and lock the budget | `create_job` | `requester` |
| Submit execution proof | `submit_proof` | `runner` |
| Claim a settled payout | `claim_payout` | none (anyone can call) |
| Open a dispute inside the window | `dispute_job` | `requester` |
| Resolve a disputed job | `resolve_dispute` | `admin` |
| Refund an unclaimed job | `cancel_unclaimed_job` | `requester` |
| Read job, proof, and configuration | view functions | none |

The full signatures, error codes, and event definitions are in the
[smart contract reference](contract-reference.md) and the
[contract architecture](architecture.md). The current testnet contract IDs are
in the [testnet deployment](deployments/testnet.md) page.

### Example call

The client calls `create_job` with typed arguments:

```ts
import {
  Contract,
  Networks,
  TransactionBuilder,
  BASE_FEE,
  nativeToScVal,
  Address,
} from "@stellar/stellar-sdk";

const contract = new Contract(ESCROW_CONTRACT_ID);

const op = contract.call(
  "create_job",
  new Address(requester).toScVal(),
  new Address(runner).toScVal(),
  new Address(tokenId).toScVal(),
  nativeToScVal(1000n, { type: "i128" }),
  nativeToScVal(10n, { type: "i128" }),
  nativeToScVal(100, { type: "u64" }),
);

const tx = new TransactionBuilder(account, {
  fee: BASE_FEE,
  networkPassphrase: Networks.TESTNET,
})
  .addOperation(op)
  .setTimeout(30)
  .build();
```

Read functions use the same contract client and simulate without signing.
The [developer guide](developer-guide.md#calling-the-contract-from-typescript)
covers this integration in more detail.

## Job lifecycle from the client

1. The requester creates a job. The client surfaces the new `job_id` and the
   `Queued` status; the full budget is now in escrow.
2. The runner runs the job, computes the metered duration and output hash, and
   submits the proof. The client shows `Completed` and the remaining dispute
   window.
3. After the window, the client can claim the payout, paying the runner the
   metered amount and refunding the remainder to the requester.
4. Inside the window, the requester can open a dispute. The client shows the
   frozen state until the admin resolves it.
5. If no proof arrives before `max_duration_secs`, the requester can cancel the
   job and recover the full budget.

The state machine and worked settlement numbers are in
[protocol mechanics](protocol-mechanics.md).

## Getting started

Setup steps, environment variables, and run commands are maintained in the
client repository:

- [pulserun-client README](https://github.com/PulseRun-Labs/pulserun-client#readme)
- [pulserun-client issues](https://github.com/PulseRun-Labs/pulserun-client/issues)

For the contract side, see the [developer guide](developer-guide.md) and the
[testnet deployment](deployments/testnet.md). For role-specific walkthroughs,
see [for requesters](user-guides/requester.md) and
[for runners](user-guides/runner.md).
