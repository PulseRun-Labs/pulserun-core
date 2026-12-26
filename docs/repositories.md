# Repositories overview

PulseRun is split into two repositories. Together they form one protocol:
on-chain custody and settlement in `pulserun-core`, and the application layer
people use to create and run jobs in `pulserun-client`.

<div class="pr-cards">
  <a class="pr-card" href="https://github.com/PulseRun-Labs/pulserun-core">
    <span class="pr-card-tag">Contracts · Rust / Soroban</span>
    <h3>pulserun-core</h3>
    <p>The PulseEscrow contract: custody, metered settlement, dispute window, refunds, typed events, and the testnet deployment.</p>
    <span class="pr-card-link">Open on GitHub →</span>
  </a>
  <a class="pr-card" href="https://github.com/PulseRun-Labs/pulserun-client">
    <span class="pr-card-tag">Application · TypeScript</span>
    <h3>pulserun-client</h3>
    <p>The requester and runner application that builds and signs transactions, invokes escrow entrypoints, and reads job state and events.</p>
    <span class="pr-card-link">Open on GitHub →</span>
  </a>
</div>

## Which repository owns what

| Concern | Repository | Where it is documented |
| --- | --- | --- |
| Escrow custody and settlement | `pulserun-core` | [Contract architecture](architecture.md), [Smart contract reference](contract-reference.md) |
| Settlement math and job lifecycle | `pulserun-core` | [Protocol mechanics](protocol-mechanics.md) |
| Deployment and WASM artifact | `pulserun-core` | [Testnet deployment](deployments/testnet.md), [Developer guide](developer-guide.md) |
| Transaction building and signing | `pulserun-client` | [Application layer](pulserun-client.md) |
| Requester and runner workflows | `pulserun-client` | [Application layer](pulserun-client.md), [For requesters](user-guides/requester.md), [For runners](user-guides/runner.md) |
| Trust boundaries and security | `pulserun-core` | [Threat model](threat-model.md) |

## How the two repositories connect

`pulserun-core` is the source of truth for funds and protocol rules. It holds
the locked budget, enforces authorization with `Address::require_auth`, caps
payout at `max_budget`, and opens the dispute window after `submit_proof`.

`pulserun-client` never holds funds. It calls the deployed contract through the
[Stellar SDK](https://github.com/stellar/stellar-sdk) and the contract ID from the
[current testnet deployment](deployments/testnet.md). Each call names the
requester, runner, or admin address that signs the transaction, so the contract
can verify the same party it checks against stored state.

A job moves through both layers like this:

1. The requester uses `pulserun-client` to call `create_job` and lock the budget
   in the escrow contract.
2. The runner executes the job and uses `pulserun-client` to call
   `submit_proof` with the metered duration and output commitment.
3. After the dispute window, the client calls `claim_payout`, or the requester
   calls `dispute_job` inside the window.
4. The client reads `get_job`, `get_proof`, and the typed contract events to show
   the current job status to the requester and runner.

The interface between the two repositories is the contract ABI: the entrypoints
in the [smart contract reference](contract-reference.md) and the event structs
documented in the [contract architecture](architecture.md#events).

## Repository links

- `pulserun-core` — [source](https://github.com/PulseRun-Labs/pulserun-core),
  [issues](https://github.com/PulseRun-Labs/pulserun-core/issues),
  [README](https://github.com/PulseRun-Labs/pulserun-core#readme).
- `pulserun-client` — [source](https://github.com/PulseRun-Labs/pulserun-client),
  [issues](https://github.com/PulseRun-Labs/pulserun-client/issues),
  [README](https://github.com/PulseRun-Labs/pulserun-client#readme).
