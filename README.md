# Flow Cadence Failure Triage

Open-source diagnostic proof of concept for Flow Cadence transaction results. Separates pending/expired/sealed execution states, identifies computation-limit errors, distinguishes payer from authorizer, and reads fee-event observations. No transaction submission, signing, wallet access or automatic retry.

## Run
Node.js 22+: `node test.mjs` (16 deterministic checks executed before publication). Import `triage(tx, result, publicSubjectAddress)` with independently obtained transaction/result objects. The diagnostic relies on validated source data; it is not itself a canonical RPC verifier. Fee events are observations, not a financial guarantee.

## Motivation
A real developer profile transaction encountered Flow error 1110, computation used 11 versus limit 10, despite being sealed; the fee payer differed from the authorizer. A sanitized fixture reproduces these distinctions. The prototype does not publish an applicant-linked transaction hash or claim a fixed portal. Official Flow REST result was previously independently checked.

## Proposed scope
Add read-only Flow REST adapters and paired-ID/network checks, safe redacted support report, documented Cadence/EVM distinctions, tests with controlled devnet transactions and feedback from actual developers. No mainnet spending proposed. MIT license; not an audited tool, production service or claim of adoption.

Official background: https://developers.flow.com/build/cadence/basics/transactions and https://developers.flow.com/build/evm/how-it-works.
