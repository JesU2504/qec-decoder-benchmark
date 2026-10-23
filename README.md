> **Status: project proposal — no implementation is committed in this repository.**
> The components, features, benchmarks, and visualizations below describe a
> proposed design. They are not completed work or measured results.

# qec-decoder-benchmark

Why This Project Exists
Riverlane is the most specialized company on your list: their entire business is building real-time quantum error correction decoders. They invented the QuOps metric — the quantum equivalent of FLOPS — and their own research shows that 82% of quantum practitioners cannot implement QEC due to lack of accessible tools and training. This project directly addresses that gap, framing itself as an educational companion to Riverlane's open-source Deltakit. For Riverlane's graduate engineering roles, prior QEC knowledge is not required — but arriving with a working decoder toolkit signals exceptional preparation.

What You Are Building
An open-source QEC decoder benchmarking toolkit that implements the surface code with multiple decoders and measures their performance using Riverlane's QuOps framework. The toolkit is explicitly framed as a companion to Deltakit and uses their QuOps definition as the primary performance metric — making it the kind of project a Riverlane recruiter would recognize and respect immediately.

Repository Structure
README.md
Overview with QuOps framing, canonical threshold plots, comparison tables
codes/
Surface code implementation: stabilizers, syndrome extraction, logical operators
decoders/
Three decoders: MWPM (PyMatching), Union-Find (custom), Neural MLP (PyTorch)
noise_models/
Depolarizing, bit-flip, and phase-flip noise models with configurable error rates
benchmarks/
Full benchmark suite: threshold finding, latency stress test, QuOps computation
quops/
QuOps calculator module using Riverlane's published definition
tests/
Unit tests for code, decoders, and benchmarking pipeline
notebooks/
Step-by-step Jupyter tutorials for each concept
results/
Pre-generated canonical plots for README display

Core Components

1. Surface Code Implementation
A clean, well-documented implementation of the surface code that can be used as a learning resource as well as a benchmarking substrate.
	•	Configurable code distance: d = 3, 5, 7 (the standard benchmark distances)
	•	Stabilizer measurements: X and Z stabilizers with syndrome extraction
	•	Logical operators: X̄ and Z̄ logical qubit operations
	•	Noise injection: applies configurable noise model before syndrome measurement
	•	Outputs syndrome pattern as input to decoders

2. Three Decoders
Decoders Implemented
	•	MWPM via PyMatching — the industry standard decoder; fast, near-optimal, used in every serious QEC experiment
	•	Union-Find — your own implementation; faster than MWPM but slightly less accurate; important for low-latency applications
	•	Neural MLP decoder — small PyTorch network trained on syndrome patterns; demonstrates ML-for-QEC and provides a comparison baseline

3. QuOps Calculator
Implements Riverlane's QuOps metric — the number of reliable quantum operations a device can perform before errors accumulate past a useful threshold. This is the most distinctive component of the project, and using their own metric's definition in your project is a deliberate signal to their team.
	•	Takes: physical error rate, code distance, decoder performance as inputs
	•	Outputs: QuOps capacity at each noise level
	•	Plots: QuOps vs physical error rate for each decoder, with KiloQuOp and MegaQuOp threshold lines
	•	References Riverlane's published roadmap milestones directly in the plot annotations

4. Latency Stress Test
This is the most distinctive component from an engineering perspective. Riverlane's core challenge is not just accuracy but speed: real-time decoders must process syndromes faster than the next round of errors accumulate. This module stress tests decoder latency under increasing syndrome measurement frequency.
	•	Measures decoding time per syndrome for each decoder at multiple code distances
	•	Plots: decoding latency vs code distance (the key ASIC design constraint)
	•	Identifies the maximum syndrome measurement rate each decoder can sustain
	•	README section explicitly frames this as a 'software model for real-time decoder ASIC requirements'

Key Plots and Outputs
Threshold plot
Logical error rate vs physical error rate for each decoder — the canonical QEC result
QuOps capacity plot
QuOps vs physical error rate with Riverlane's milestone thresholds annotated
Decoder comparison
Table: accuracy vs latency vs complexity for all three decoders
Latency scaling
Decoding time vs code distance for each decoder
Neural decoder learning curve
Training accuracy vs epoch for the MLP decoder

What Skills This Demonstrates to Riverlane
Why Riverlane Will Notice This
	•	Uses their QuOps metric — their own intellectual contribution — as the primary benchmark framework
	•	Explicitly references their open-source Deltakit in the README
	•	Latency stress test shows systems-level engineering thinking, not just physics
	•	Neural decoder shows ML fluency (Riverlane is exploring ML-based decoding)
	•	Clean software engineering: modular, tested, documented — matching their graduate scheme expectations

