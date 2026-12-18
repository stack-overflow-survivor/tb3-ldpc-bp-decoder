# LDPC Belief Propagation Decoder Task

Specification and check records for a belief propagation decoder benchmark task.

**Status:** Task specification | **Stack:** Markdown, NumPy oracle described in notes | **Run:** No decoder code in this repo

[What It Does](#what-it-does) · [Verification](#verification) · [Recorded Checks](#recorded-checks) · [Project Structure](#project-structure)

This repo holds the specification and check records for a benchmark task, not the decoder itself. The task asks an agent to decode a binary message sent with a 504 by 252 regular LDPC code over a noisy channel, then save the recovered 504 bit codeword.

The agent receives the parity check matrix and the log likelihood ratios from the received signal. It must implement sum product belief propagation rather than call a ready made LDPC library.

## What It Does

* **Task definition**: States the code size, channel setting, inputs, and required output file.
* **Decoder requirement**: Calls for sum product belief propagation with the correct check node update and sign convention.
* **Failure analysis**: Lists the formula, overflow, message exclusion, and sign errors that break decoding.
* **Check records**: Stores the static check results for the task package.
* **Trial plan**: Records how oracle, no op, agent, and cheat trials should be run and judged.

## Verification

Two checks decide success. The decoded word must satisfy every parity row, and it must match the transmitted codeword exactly. The parity check alone would accept a different valid codeword, so the exact match closes that gap.

The notes record that hard decisions from the sign of the log likelihood ratios leave about 42 bit errors on this instance. A correct decoder is expected to recover the transmitted word with no bit errors.

## Recorded Checks

The static check file lists 17 checks, each marked PASS. The README notes record an oracle run with reward 1.000 and convergence in 5 iterations, plus a no op run with reward 0.000 because no output file was produced.

Agent and cheat trial tables in the original README still hold placeholder outcomes. Those trials should be treated as planned rather than completed until real rewards and failure modes replace the placeholders.

## Project Structure

```text
README.md                          Task specification and trial notes
results/checks/static_checks.md    Static check results, 17 checks
```

## Limits And Next Steps

* **No task package here**: The parity matrix, received signal, verifier, and oracle code live in the benchmark fork rather than this repo.
* **Placeholder trials**: Agent and cheat outcomes are not yet recorded with real results.
* **Next step**: Fill the trial tables from actual runs and link the exact task folder revision used for each run.

Built by Aravind Kumar. More systems at github.com/stack-overflow-survivor

Part of a public AI engineering portfolio covering serving, agents, retrieval, and evaluation.
