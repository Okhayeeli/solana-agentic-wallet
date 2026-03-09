# Agentic Wallet Prototype (Solana Devnet)

This project is a prototype **AI agent wallet** for Solana devnet. It can create and manage wallet keys, sign transactions autonomously, hold SOL/SPL tokens, and interact with on-chain protocols (System Program, SPL Token Program, SPL Memo Program).

It now also includes a **no-credential, production-shaped architecture option**:

- simulated managed signer modes (`simulated-kms`, `simulated-hsm`, `simulated-mpc`) using local keys
- separate local policy server (`AGENT_POLICY_MODE=http`)
- daily hot-wallet budget + per-tx spend caps
- circuit breaker + alert/telemetry logs

## Features

- Programmatic wallet creation (`scripts/wallet-create.mjs`)
- Automatic transaction signing (`src/agentic-wallet.mjs`)
- Pluggable signer modes (no cloud credentials required for local simulation)
- SOL balance management with devnet airdrop fallback
- SPL token lifecycle:
  - create mint
  - create associated token accounts (ATAs)
  - mint tokens
  - transfer tokens
- Protocol interaction:
  - SOL transfers (System Program)
  - SPL Token instructions (Token Program)
  - memo heartbeat writes (SPL Memo Program)
- Raydium devnet CPMM swap transaction (`agent:raydium`)
- Multi-agent Raydium devnet sweep (`multi-agent:raydium`)
- Deliberate policy-denial demo (`safety:deny-demo`)
- Autonomous execution loop (`scripts/agent-run.mjs`)
- Multi-agent orchestration with isolated wallets/state/proofs (`multi-agent:run`)
- Decision-trace timeline (`.agent/decisions.jsonl`)
- Proof artifact export with tx receipts (`proofs/*.json`)
- Submission evidence bundle export (`evidence:export`)
- Local monitoring dashboard (`npm run dashboard`)
- Safety controls:
  - embedded or remote HTTP policy authorization
  - allowed-program policy
  - max SOL per transaction
  - daily SOL budget for hot wallet
  - optional recipient allowlist
  - simulation before broadcast
  - circuit breaker on repeated denials/failures
  - telemetry + alerts JSONL logs
  - optional at-rest wallet encryption via passphrase

## Repo Layout

- `src/agentic-wallet.mjs`: wallet engine + signing + protocol interactions
- `src/policy-engine.mjs`: outbound transaction guardrails
- `src/policy-core.mjs`: policy evaluator + persistent breaker/budget state
- `src/policy-server.mjs`: local HTTP policy service (separate from agent runtime)
- `src/signers/provider.mjs`: signer mode abstraction (local/simulated managed signing)
- `src/telemetry.mjs`: JSONL event + alert logging
- `src/decision-trace.mjs`: decision trace JSONL logging
- `src/proof-store.mjs`: proof artifact writer + receipt snapshots
- `src/dashboard-server.mjs`: lightweight monitoring UI server
- `src/agent-cycle.mjs`: one autonomous decision/action cycle
- `src/raydium-devnet.mjs`: Raydium devnet swap executor + tx proof collection
- `src/wallet-store.mjs`: wallet generation/loading + optional encryption
- `src/state-store.mjs`: persistent agent state
- `scripts/agent-demo.mjs`: one-shot full demo run
- `scripts/agent-run.mjs`: multi-cycle autonomous run
- `scripts/multi-agent-run.mjs`: execute multiple isolated agents independently
- `scripts/multi-agent-raydium.mjs`: execute Raydium devnet swaps for isolated agents
- `scripts/agent-raydium-devnet-swap.mjs`: execute Raydium devnet protocol transaction and emit proof
- `scripts/export-submission-evidence.mjs`: build a judge-friendly proof manifest
- `scripts/policy-server.mjs`: local policy service for `AGENT_POLICY_MODE=http`
- `scripts/dashboard.mjs`: local web dashboard for progress/health/proofs
- `scripts/wallet-create.mjs`: create wallet file
- `scripts/wallet-show.mjs`: inspect balances
- `docs/DEEP_DIVE.md`: architecture and security deep dive

## Requirements

- Node.js 20+
- A Solana devnet RPC endpoint (default: public devnet endpoint)

## Step-by-Step

1. Install dependencies:

```bash
cd solana-agentic-wallet
npm install
```

2. Create your local config:

```bash
cp .env.example .env
```

3. Create the main wallet:

```bash
npm run wallet:create
```

4. View the wallet address and current balances:

```bash
npm run wallet:show
```

5. Fund the printed wallet address with devnet SOL.

This main wallet is the treasury wallet used by default. It can also bootstrap child agent wallets during multi-agent runs.

6. Run the one-shot autonomous demo:

```bash
npm run agent:demo
```

7. Run a real Raydium devnet interaction:

```bash
npm run agent:raydium
```

8. Run multiple isolated agents:

```bash
npm run multi-agent:run agent-1 agent-2
```

This creates isolated workspaces under `.agents/<agent-id>/` so each agent gets its own:
- wallet
- counterparty wallet
- state
- policy state
- telemetry
- decisions
- proofs

`multi-agent:run` bootstraps unfunded child wallets from the main treasury wallet before the agent cycle starts.

9. Run Raydium interactions for those isolated agents:

```bash
AGENT_DAILY_SOL_BUDGET=1 npm run multi-agent:raydium agent-1 agent-2
```

10. Open the interaction dashboard:

```bash
npm run dashboard
```

11. Export the evidence bundle:

```bash
npm run evidence:export
```

This writes:
- `proofs/submission-evidence.json`
- `proofs/submission-evidence.md`

12. Optional runs:

- Multi-cycle autonomous loop:

```bash
npm run agent:run
```

- Deliberate safety denial:

```bash
npm run safety:deny-demo
```

- Full showcase:

```bash
npm run showcase
```

- Dry-run showcase:

```bash
bash scripts/showcase.sh --dry-run
```

### Optional: Separate Policy Server

If you want to run the policy engine as a separate local service:

Terminal 1:

```bash
npm run policy:server
```

Terminal 2:

```bash
AGENT_POLICY_MODE=http AGENT_SIGNER_MODE=simulated-kms npm run agent:demo
```

You can also use `simulated-hsm` or `simulated-mpc`.

## Reviewer Reproduction

If a reviewer wants to generate fresh wallets and rerun the full flow instead of relying only on the included proofs:

1. Create a fresh reviewer-owned main wallet:

```bash
cp .env.example .env
AGENT_WALLET_PATH=.wallets/judge-main.json npm run wallet:create
AGENT_WALLET_PATH=.wallets/judge-main.json npm run wallet:show
```

Then fund the printed address with devnet SOL.

2. Run isolated reviewer-owned agents:

```bash
AGENT_WALLET_PATH=.wallets/judge-main.json AGENT_DAILY_SOL_BUDGET=1 npm run multi-agent:run judge-1 judge-2
AGENT_WALLET_PATH=.wallets/judge-main.json AGENT_DAILY_SOL_BUDGET=1 npm run multi-agent:raydium judge-1 judge-2
```

`judge-1` and `judge-2` are created automatically if they do not exist. Only the reviewer-owned main wallet needs manual devnet funding.

3. Open a reviewer-owned dashboard:

```bash
AGENT_WALLET_PATH=.wallets/judge-main.json AGENT_DASHBOARD_PORT=8915 npm run dashboard
```

4. Export fresh reviewer-owned evidence:

```bash
AGENT_WALLET_PATH=.wallets/judge-main.json npm run evidence:export
```

Then open:
- `proofs/submission-evidence.md`
- the new Solana devnet explorer links produced by that run

## Devnet Notes

- Default RPC is `https://api.devnet.solana.com`.
- The agent auto-requests devnet airdrops if balance is below `AGENT_MIN_SOL`.
- Save transaction signatures from the demo output and inspect on explorer:
  - `https://explorer.solana.com/tx/<SIGNATURE>?cluster=devnet`
- Every run writes proof artifacts into `proofs/` including:
  - signatures
  - explorer links
  - RPC confirmation/fee/error fields
- `safety:deny-demo` writes an off-chain proof showing policy refusal before broadcast
- `agent:raydium` prints:
  - Raydium pool id
  - Raydium pool program id
  - transaction signature
  - explorer URL
  - touched program ids from parsed transaction
- `multi-agent:raydium` emits per-agent Raydium proofs under `.agents/<agent-id>/proofs/` and an aggregate proof under `proofs/`
- `evidence:export` indexes root + per-agent proofs into one manifest for judges

## Environment Variables

See `.env.example`.

Important variables:

- `SOLANA_RPC_URL`: devnet RPC
- `AGENT_WALLET_PATH`: wallet key file path
- `AGENT_WALLET_PASSPHRASE`: optional encryption key for wallet file
- `AGENT_MAX_SOL_PER_TX`: spend cap per transaction
- `AGENT_DAILY_SOL_BUDGET`: daily hot-wallet spend cap
- `AGENT_ALLOWED_RECIPIENTS`: comma-separated recipient allowlist
- `AGENT_POLICY_MODE`: `embedded` or `http`
- `AGENT_SIGNER_MODE`: `local-file`, `simulated-kms`, `simulated-hsm`, `simulated-mpc`
- `AGENT_ID`: logical agent id for policy/proof attribution
- `AGENT_MULTI_AGENT_IDS`: comma-separated ids used by `multi-agent:run`
- `AGENT_MULTI_AGENT_COUNT`: default number of agents if ids are not provided
- `AGENT_DECISION_TRACE_PATH`: JSONL path for action/decision/reason trace
- `AGENT_PROOFS_DIR`: folder for generated proof JSON files
- `AGENT_DASHBOARD_HOST`: local dashboard bind host
- `AGENT_DASHBOARD_PORT`: local dashboard bind port
- `RAYDIUM_DEVNET_CPMM_POOL_ID`: optional Raydium devnet CPMM pool id (auto-discovered if empty)
- `RAYDIUM_INPUT_MINT`: input mint for swap (must match one pool side)
- `RAYDIUM_INPUT_AMOUNT_UI`: input amount in UI units
- `RAYDIUM_SLIPPAGE`: slippage ratio in `(0,1)` (for example `0.01` = 1%)

## Requirement Mapping

- Create wallet programmatically: `src/wallet-store.mjs`, `npm run wallet:create`
- Sign transactions automatically: `src/agentic-wallet.mjs` (`sendInstructions`)
- Production-shaped local architecture (no credentials): `src/policy-server.mjs`, `src/signers/provider.mjs`, `src/policy-core.mjs`
- Hold SOL/SPL tokens: `scripts/wallet-show.mjs`, `src/agent-cycle.mjs`
- Interact with test dApp/protocol:
  - System Program transfer
  - SPL Token Program mint/transfer
  - SPL Memo Program transaction
  - Raydium devnet CPMM swap transaction with signature and explorer proof
- Scalability:
  - `npm run multi-agent:run` creates independent agent workspaces under `.agents/<agent-id>/`
  - each agent gets its own wallet, counterparty, state, policy state, telemetry, decisions, and proofs
  - unfunded child agents are seeded from the treasury wallet before execution
  - `npm run multi-agent:raydium` gives each agent its own real protocol interaction proof
- Safety proof:
  - `npm run safety:deny-demo` demonstrates a blocked unsafe transfer and exports a proof file
- Evidence bundle:
  - `npm run evidence:export` creates a root-level summary of proof files, tx ids, explorer links, and protocol interactions
- Deep dive: `docs/DEEP_DIVE.md`
- Open-source code + setup docs: this repo + this README
- SKILLS.md for agents: `../SKILLS.md`
- Devnet prototype: `npm run agent:demo` and `npm run agent:run`
