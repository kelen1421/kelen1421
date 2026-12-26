<p align="right"><a href="README.md"><strong>中文版 / Chinese version →</strong></a></p>

![Kelen — from questions to verifiable systems](assets/research-engineering.svg)

# Kelen · Research & Engineering

Independent researcher and developer. I build and evaluate methods at the intersection of mathematical computation, visual engineering, and AI systems.

[Personal website](https://kelen1421.github.io/kelen-/)

## Mathematics & optimization

### Combinatorial optimization and integer programming

From selecting items under a knapsack capacity constraint to balancing workloads across two groups, combinatorial optimization explores feasible choices in a discrete search space. My research focuses on number partitioning and its connection to subset sum, with an emphasis on decision algorithms, infeasibility proofs and independent certificate verification.

My research shows how mathematical representation changes the complexity of infeasibility proofs: for an explicit family of number-partitioning instances in the specified enumerative proof models, rational affine sign extensions separate superpolynomial from polynomial proof size. The computational work builds an affine-projection solver with independently replayable exclusion certificates; it decided 238 of 240 frozen instances, including 174 independently replayed NO certificates.

![Frozen benchmark: 238 of 240 decisions, 64 YES, 174 NO, 2 OPEN](assets/partition-evidence.svg)

[Reproducibility release](https://github.com/kelen1421/q3-partition-reproducibility/releases/tag/v1.0.0)

<details>
<summary><strong>Research preprints</strong></summary>

- [Gap inequalities beyond the rounded PSD relaxation](https://doi.org/10.5281/zenodo.25549985)
- [Rational sign extensions and enumerative branching for number partitioning](https://doi.org/10.5281/zenodo.25550682)
- [A Projection Solver for Equal-Sum Partition: Decision times, paired controls and independent replay](https://doi.org/10.5281/zenodo.25550692)

</details>

## Visual computing & creation

### CT reconstruction and volume visualization

Reconstruct spatially aligned 3D anatomy from CT and organ masks using surface meshes and GPU volume rendering. Rotate, explore individual organs, and inspect arbitrary oblique slices. Independently reproduced on two public cases; local candidate, not yet published.

![CT reconstruction: real slices, sampled particle visualization, and actual 3D meshes of public case s0011](assets/ct-cover.png)

<details>
<summary>Application screenshot</summary>

![Organ Space 2.1 interface](assets/ct-reconstruction.png)

</details>

*Dataset: [TotalSegmentator v2.0.1 (CC BY 4.0)](https://zenodo.org/records/10047263).*

### Web interaction examples

32 interactive loading, scroll, hover and drag examples. Explore spring feedback, inertia and boundary rebounds, adjust parameters, and turn a selected visual behavior into reusable implementation instructions.

![Web interaction effects: four motion families, adjustable parameters, and implementation brief](assets/web-interaction-cover.svg)

[Examples and source](https://github.com/kelen1421/web-interaction-effects)

### Video comparison and layered recreation

A video editing and review workflow that aligns reference and recreated clips by segment, with native-speed and phase-synchronized comparison, segment navigation, and timecoded feedback. Composition, captions, transitions and motion remain independently editable layers.

[Project](https://github.com/kelen1421/replicate-video-edit)

## AI & agent systems

### Local agent architecture

A research stack for continuity and autonomous computer use, connecting perception, memory, planning, execution and verification. Perception updates the current environment; provenance-aware memory retrieves relevant context; local multimodal models plan actions; scoped execution receipts inform the next step. The components are developed and tested across separate local prototypes and desktop tools.

![Local agent research architecture, connecting memory and perception to model planning, execution, verification and feedback](assets/agent-systems-cover.svg)

<details>
<summary><strong>Technical modules and representative validation</strong></summary>

- **Long-term memory and retrieval:** SQLite full-text indexing, layered memory, priority and time decay, source and message-revision references. 95 automated memory and context checks passed.
- **Local model collaboration and task orchestration:** quantized language and visual models on Mac, tool invocation, retained plans, cross-window state and historically scoped receipts.
- **Dynamic vision and continuous actions:** in isolated calibration, recognized target updates took about 40 ms and preplanned click/readback steps averaged 74 ms.
- **Execution and observability:** real input, observed outcomes, stopping on failure and recording receipts. A native Swift floating panel surfaces local task status.

The independent research modules are still in development. [macOS AI Workbench · public source v1.10.2](https://github.com/kelen1421/task-processing-progress-tool/tree/1c3fbc31e13281f06b9d9bcc39a3eb9be849844c)

</details>

### Native macOS build and safe upgrade toolchain

A verifiable build and upgrade workflow for self-developed macOS apps, covering stable app identity, installation transactions and rollback. The public project includes isolated validation and reusable development tools; production replacement requires independent safety gates.

[Source and architecture](https://github.com/kelen1421/mac-native-upgrade)
