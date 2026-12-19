# Parametric vibrational excitation - EMSL facility fit question

Prepared for: Dr. Brian OCallahan (PNNL / EMSL nano-FTIR user facility)

Specific question: Could this be in scope for an EMSL open call (e.g. Exploratory Research) for an unaffiliated proposer, or is it clearly out of mission?

## Read in this order
1. PPB_CONCEPT_NOTE.md - one-page summary
2. ppb_fig1_tongue.png - the signature to measure
3. ppb_fig2_traces.png - controls vs heating
4. parametric_pair_bonding_demo.py - runnable demo

## Headline results
- Isotope tongue: pump amplifies H (+0.0275 w0) while D stays stable (-0.0025 w0); band shifts as 1/sqrt(mu).
- Pair conversion: growth 0.0422 (theory 0.045), correlation 0.992, E2/E1 = 1.254 vs Manley-Rowe 1.250.
- Quantum from vacuum: entanglement entropy approx. 0.87 nats on-tongue vs 0.18 off-tongue; squeezing to 0.45 (vacuum = 1.0); n2/n1 = 1.002.

## Run
    pip install numpy scipy matplotlib
    python parametric_pair_bonding_demo.py
    python parametric_pair_bonding_quantum.py

## Full project
Master repository (proposal, validation plan, contacts, outreach drafts): https://github.com/danielosinor123-gif/parametric-pair-bonding

## Honest framing
Gravity does not act in molecules at chemical scales. What transfers from arXiv:2612.28316 is the dynamical architecture: driven pump, mass-dependent band, pair creation, vanishing back-reaction. Parametric vibrational excitation and polariton chemistry are prior art; this is their integration as a bonding mechanism. See the prior-art audit in the master repo proposal.

Seed: Lin, arXiv:2612.28316 (2026). Witness toolbox: Dorlis, Mavromatos & Sarkar, arXiv:2612.28593 (2026).
