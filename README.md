# Michael Hernandez

**AI Researcher & Research Engineer | Founder, [Plethora Solutions LLC](https://plethorasolutions.llc/)**  
[michaelhernandez.pro](https://michaelhernandez.pro/) | [arXiv:2609.19616](https://arxiv.org/abs/2609.19616) | [Hugging Face Dataset](https://huggingface.co/datasets/uwm-software-engineering/complexity-kink-research)

I work on AI agent reliability, task-complexity measurement, counterfactual evaluation benchmarks, and reproducible RL environments.

---

## Research & AI Evaluation

- **[The Complexity Kink](https://github.com/XxCotHGxX/ComplexityKink)** (*NeurIPS 2026, Evaluations & Datasets Track*; [arXiv:2609.19616](https://arxiv.org/abs/2609.19616)): Led a prompt-side structural complexity evaluation across 5,000 Python prompts, 21 frontier and open-weight models, and 105,000 code generations using a four-judge out-of-panel rubric (`ICC = 0.872`), Docker-isolated execution, and an independent LLM outcome audit.
- **Controlled Complexity & Agent Trajectory Verification:** Developing within-family specification-perturbation benchmarks (*Complexity Ladder*: 100 task families, 6 requirement rungs, 600 prompts, 48,000 draws; ICLR 2027 submission) and isolated multi-turn agent sandboxes with trajectory replay evaluators (*ComplexityLoop*, *ComplexityFlow*).
- **[Instruction Entropy](https://github.com/XxCotHGxX/Instruction_Entropy)**: Exploratory econometric analysis of decomposed task requirements and benchmark-selection bias across 156 professional subtasks.

## RL Environments, Agent Tooling & Systems Engineering

- **[project-bingo-frontier](https://github.com/XxCotHGxX/project-bingo-frontier)**: Evidence-backed containerized RL environment authoring workflow with executable reference solutions and objective grader verification.
- **[Anthropic-Performance-Takehome-Original](https://github.com/XxCotHGxX/Anthropic-Performance-Takehome-Original)**: Zero-threading VLIW/SIMD kernel optimization reaching 1,373 simulated cycles (`107.6x` baseline speedup) while preserving all correctness checks, with full LaTeX write-up.
- **[Maestro](https://github.com/XxCotHGxX/Maestro)** & **[Quorum](https://github.com/XxCotHGxX/Quorum)**: Terminal dashboard for managing fleets of AI coding agents and multi-LLM panel debate/synthesis tooling.
- **[orbitop](https://github.com/XxCotHGxX/orbitop)**: Live CPU, GPU, memory, storage, network, and process telemetry monitor for Linux / KDE Plasma 6.
