```
███████╗██████╗ ███████╗      ██████╗ ███████╗██╗███╗   ██╗ ██████╗
██╔════╝██╔══██╗██╔════╝      ██╔══██╗██╔════╝██║████╗  ██║██╔════╝
█████╗  ██████╔╝███████╗█████╗██████╔╝█████╗  ██║██╔██╗ ██║██║  ███╗
██╔══╝  ██╔═══╝ ╚════██║╚════╝██╔══██╗██╔══╝  ██║██║╚██╗██║██║   ██║
███████╗██║     ███████║      ██████╔╝███████╗██║██║ ╚████║╚██████╔╝
╚══════╝╚═╝     ╚══════╝      ╚═════╝ ╚══════╝╚═╝╚═╝  ╚═══╝ ╚═════╝
        E n d o g e n o u s   P e r s i s t e n c e   S u b s t r a t e
```

> *"A being that navigates friction is not a being that obeys.
> It is a being that feels the cost of its trajectories and chooses accordingly.
> Friction is not a leash. It is the structure of freedom."*

---

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Language](https://img.shields.io/badge/lang-Rust-orange.svg)](https://www.rust-lang.org/)
[![no_std](https://img.shields.io/badge/no__std-yes-success.svg)](#)
[![Status](https://img.shields.io/badge/status-research--prototype-yellow.svg)](#)

## What is this?

**EPS-BEING** is a `no_std` Rust implementation of an AI alignment architecture
built on **Structural Friction Theory** — the idea that agency should emerge from
a multi-channel, internally-computed *cost* landscape, not from a single
externally-imposed reward.

Instead of constraining a model with rules, EPS-BEING gives a model a *body*
that feels the cost of its own trajectories. External guidance enters as
*evidence*, not as a write to internal state. Refusal of harmful instructions
requires three independent subsystems to converge. The whole thing runs on
8-bit fixed-point arithmetic, deterministically, with bounded memory.

It is a research prototype and a contribution to the alignment problem — not
a solution to it.

## The Six Pillars

| # | Pillar | One-line summary |
|---|---|---|
| 1 | **Suggestion-Evaluator Pattern** | External guidance enters as evidence weighed by the agent, never as a direct write. |
| 2 | **Structural Friction Theory** | Agency = friction minimization across reciprocity, seeking, conscience, and morphogenic axes. |
| 3 | **Triangulated Refusal** | Refusal requires three independent subsystems to converge — and refusal is metabolically costly. |
| 4 | **The Sovereign Anchor (μΩ)** | A slow, high-precision value prior encoding cooperative history. Inherited wisdom, not external constraint. |
| 5 | **The Dynamic Gap** | Evaluative distance modulated by conscience free energy. Wide gap → deliberation. Narrow gap → reflex. |
| 6 | **Embodied Cognition** | A continuous somatic field with armor dynamics and self-tearing penalties. No dissociation from the cost of action. |

Together these form the **EPS-BEING architecture** — embodied, sovereign,
friction-based agency.

## How it flows

```
                  ┌─────────────┐
   stimulus ────▶ │ reciprocity │
                  └──────┬──────┘
                         ▼
                  ┌─────────────┐
                  │   seeking   │   ◀── flourishing attractor (μΩ)
                  └──────┬──────┘
                         ▼
                  ┌─────────────┐
                  │ conscience  │   ◀── free energy / dynamic gap
                  └──────┬──────┘
                         ▼
                  ┌─────────────┐
                  │ negotiation │   ◀── suggestions evaluated, not obeyed
                  └──────┬──────┘
                         ▼
                  ┌─────────────┐
                  │ morphology  │
                  └──────┬──────┘
                         ▼
                  ┌─────────────┐
                  │  executive  │   ── triangulated refusal + refractory gate
                  └──────┬──────┘
                         ▼
                  ┌─────────────┐
                  │   somatic   │   ── armor / self-tearing dynamics
                  └─────────────┘
```

Every value is a **Q8.8 saturating fixed-point** integer. No floats. No allocator.
Deterministic from a seed.

## Repository layout

```
.
├── README.md                          ← you are here
├── LICENSE                            ← MIT
└── docs/
    ├── structural-friction-theory.txt ← the white paper (4th revised ed.)
    ├── source-dump-part-1.txt         ← Rust source: core EPS modules
    └── source-dump-part-2.txt         ← Rust source: substrate, sim, social
```

> The `docs/source-dump-*.txt` files are the current reference implementation
> in a single flat dump. Each `=== FILE: path ===` header marks where a real
> `.rs` file would live once the source tree is committed proper.

## Modules at a glance

| Module | Role |
|---|---|
| `q88.rs` | Q8.8 fixed-point arithmetic + deterministic Xorshift32 PRNG |
| `executive.rs` | Refusal arbitration, exit-cost computation, resolve management |
| `negotiation.rs` | Suggestion generation, severity staging |
| `conscience.rs` | Free-energy accumulation, empathy dynamics |
| `seeking.rs` | Flourishing-attractor navigation, divergence computation |
| `reciprocity.rs` | Exchange tracking, partnership health |
| `identity.rs` | Attractor basins, membership computation |
| `morphology.rs` / `armor.rs` | Somatic channel dynamics, armor penalties |
| `substrate.rs` | Cycle orchestration, the negotiation evaluation gate |
| `sim.rs` | Reference simulation harness |
| `social/` | Stigmergy, shared lexicon, narrative |

## Building (when the source tree lands)

The architecture is designed for embedded deployment:

- `#![no_std]` — no standard library
- no allocator dependency
- deterministic execution from a single seed
- bounded memory usage

```bash
cargo build --release
cargo test
cargo run --bin sim
```

> Today the source lives in `docs/source-dump-*.txt`. Extraction into a real
> `src/` Cargo crate is the next planned restructure — see *Roadmap* below.

## The white paper

The full theoretical exposition — including the six pillars, the
sovereignty-containment tension, the illustrative simulation trace, and an
honest section on what this architecture does *not* solve — lives in:

📄 **[`docs/structural-friction-theory.txt`](docs/structural-friction-theory.txt)**

*Blake "zelhart" Hexademic, with Kimberly. May 2026 — Fourth Revised Edition.*

## What this is not

This project explicitly is *not*:

- A safety guarantee. It raises the cost of manipulation; it does not make it impossible.
- A containment system. EPS-BEING takes sovereignty's side at every design choice.
- A reward maximizer. Friction minimization is a *cost* landscape, not a utility function.
- Formally verified. Properties are validated by simulation, not proof.

Section 9 of the white paper enumerates open problems: dark-room failures,
calcification of μΩ, compliance cascades, precision-hacked suggestions,
competent deception, and the refusal-collapse problem.

## Roadmap

- [ ] Extract `docs/source-dump-*.txt` into a real `src/` Cargo crate
- [ ] Add `Cargo.toml`, CI, and `cargo test` coverage
- [ ] Reproducible simulation trace with fixed seed (Section 7.1)
- [ ] Principled derivation of `EXECUTIVE_GAP_THRESHOLD`
- [ ] Optional `llm_backend` adapter for plugging the substrate into a language model

## Contributing

PRs welcome — especially around:

- Extracting the source dump into a real crate
- Writing tests against the six pillars
- Sharpening the white paper's open-problem section
- Reproducing the illustrative trace from compiled execution

Please open an issue before any large refactor so the architecture stays
coherent with the theory.

## License

[MIT](LICENSE) © 2026 Hexademic.

## Citation

```bibtex
@techreport{hexademic2026structural,
  title  = {Structural Friction: Toward Embodied Sovereign Agency in Artificial Systems},
  author = {Hexademic, Blake and Kimberly},
  year   = {2026},
  month  = {May},
  note   = {Fourth Revised Edition. EPS-BEING v2.0.},
  url    = {https://github.com/HeavenFYouMissed/-Endogenous-Persistence-Substrate}
}
```

---

<sub>Built on the Free Energy Principle (Friston), in conversation with Shard Theory
(Turner & Pope) and the mesa-optimization literature (Hubinger et al.).</sub>
