### Agent infrastructure & verification

I work on the verification half of agent engineering — the part that decides whether an agent's output can be accepted, not whether it can be produced.

Most of the field is investing in generation: context, tool scheduling, retry, self-repair. Far less is going into acceptance. As models get stronger the bottleneck moves from "can it do the work" to "can anyone confirm the work was done."

**Latest** — *The Instrument Moves: Unrecorded Serving Changes in Agent Benchmarks*, accepted to the NeurIPS 2026 workshop *Who Verifies the Agents?*. Ten repetitions of one pinned benchmark configuration; the serving endpoint changed mid-run with nothing recording it. Preprint and code early October.

**What I'm working on**

- A shared record format for what produced a benchmark number — endpoint, image digest, verifier version, repetitions, tokens per step
- Meta-evaluation of automated verifiers — measuring the judge, not just the judged
- Noise-floor measurements across public agent benchmarks, computed from their own published runs

**Background** — Senior SWE at TikTok. Previously trust & safety infrastructure at scale; published research on automated content integrity, 380+ citations. First inventor on 3 patent applications. TrustCon 2025 speaker.

Reach me: uni.yijy@gmail.com
