# CE-Net Global Supercomputer (`cell:ce.supercomputer@1.0.0`)

Pure Blood `0.0.26` Planetary Compute Distributed Scheduler & Byzantine Quorum Verifier for `ce://supercomputer`.

- **Planetary Job Sharding:** Splits compute jobs into deterministic `K` shards across heterogeneous global contributors (Mac M-series, Linux x86/ARM, NVIDIA GPUs, WASM micro-nodes) ranked by capability tier, latency, reputation, and `ce://compute-market` pricing.
- **Byzantine Quorum Verification:** Runs `2-of-3` (or `M-of-N`) redundant BLAKE3 digest verification shards; malicious public contributors submitting fake results are caught, rejected, and slashed (`QuorumMismatch` / `ContributorSlashed`).
- **Checked Integer Micro-USD / KES Settlement:** Exact checked `u64` integer math with zero float drift and strict `Pay` hardware passkey lock (`PasskeyRequired` -> `ce://approve`).
- **Fail-Closed Security:** Rejects unauthenticated grants, over-budget shards, 10-family secret leaks, and internal loopback URI leaks.
