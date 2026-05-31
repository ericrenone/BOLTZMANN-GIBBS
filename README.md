# BOLTZMANN × GIBBS
## Canonical Lineages · Structural Divergences · Historical Timelines · SOTA

*Eric Ren · ERI Labs · Jersey City, New Jersey · 2026 · github.com/ericrenone*

---

## I. TWO DERIVATIONS, ONE EQUATION

Boltzmann (1877) and Gibbs (1875–1902) arrived at the same probability distribution through structurally distinct arguments. Both yield:

$$P_i = \frac{\exp(-E_i / kT)}{Z}, \quad Z = \sum_j \exp(-E_j / kT)$$

The derivations differ in epistemological foundation, entropy definition, primary mathematical object, scope, and relationship to information theory. The Boltzmann distribution and the Gibbs canonical distribution are formally identical. They are not the same derivation.

---

## II. BOLTZMANN LINEAGE (1872–1877)

### 2.1 Epistemological Foundation

**Combinatorial probability.** The probability of a macrostate is proportional to the number of microstates Ω (German: *Wahrscheinlichkeit*, probability) realizing it. Maximizing ln Ω subject to fixed mean energy yields the equilibrium distribution.

### 2.2 Entropy Definition

$$S = k \ln W$$

- W = number of distinguishable microstates consistent with the macrostate  
- Strictly defined for the **microcanonical ensemble** (E, N, V fixed)  
- Requires counting configurations — not integrating over distributions  
- Grounded in combinatorics and kinetic theory  
- The constant k (Boltzmann constant) sets the physical units; the formula itself is dimensionless

### 2.3 Distribution Derivation

Maximize −Σ Pᵢ ln Pᵢ subject to Σ Pᵢ Eᵢ = ⟨E⟩ and Σ Pᵢ = 1 via Lagrange multipliers. The multiplier β = 1/kT emerges from the derivation as the shadow price of the energy constraint. It is not assumed.

### 2.4 Primary Objects

| Object | Definition |
|:---|:---|
| Boltzmann entropy | S = k ln W |
| Distribution | Pᵢ ∝ exp(−Eᵢ/kT) |
| H-function | H = Σ f ln f (over phase space) |
| Partition function Z | Normalization constant — not primary |
| H-theorem | dH/dt ≤ 0 from molecular chaos (Stosszahlansatz) |

### 2.5 Key Contributions

- **1872**: H-theorem — derives irreversibility and time's arrow from microscopic reversibility + molecular chaos assumption
- **1877**: S = k ln W; Boltzmann distribution Pᵢ ∝ exp(−Eᵢ/kT)/Z — **first derivation of the softmax from entropy maximization**
- **Boltzmann equation**: Transport equation ∂f/∂t + v·∇f = (∂f/∂t)_coll describing evolution of one-particle distribution f(r, v, t)
- **Ergodic hypothesis**: Time average of a dynamic quantity = ensemble average over accessible microstates

### 2.6 Scope

Kinetic theory, approach to equilibrium, irreversibility, statistical mechanics of ideal gases. **Time-dependent**: concerned with how systems evolve toward equilibrium, not only the equilibrium state.

---

## III. GIBBS CANONICAL LINEAGE (1875–1902)

### 3.1 Epistemological Foundation

**Ensemble theory.** Consider the complete collection of hypothetical copies of a system at the same macroscopic state but different microscopic configurations — the ensemble. The distribution over microstates is the fraction of ensemble members in each state. Equilibrium is the stationary ensemble distribution. No single trajectory is primary; the distribution itself is the object.

### 3.2 Entropy Definition

$$S = -k \sum_i p_i \ln p_i$$

- Identical in form to Shannon entropy H = −Σ p ln p (Shannon 1948), published 73 years later  
- Defined for **any probability distribution**, not only microcanonical (uniform) distributions  
- Generalizes to continuous distributions over phase space  
- Reduces to Boltzmann's S = k ln W when all accessible microstates have equal probability: pᵢ = 1/Ω  
- The information-theoretic definition; identified as such by Jaynes (1957)

### 3.3 Primary Objects

**Canonical partition function** — the generating function for all equilibrium thermodynamic quantities:

$$Z(\beta) = \sum_i \exp(-\beta E_i)$$

**Helmholtz free energy**: F = −kT ln Z

All thermodynamic observables derive from ln Z:

| Observable | Derivation |
|:---|:---|
| Mean energy | ⟨E⟩ = −∂ ln Z/∂β |
| Entropy | S = kβ² ∂(ln Z)/∂β = k(ln Z + β⟨E⟩) |
| Heat capacity | Cᵥ = kβ² ∂²ln Z/∂β² |
| Energy fluctuations | ⟨ΔE²⟩ = ∂²ln Z/∂β² = kT²Cᵥ |
| Pressure | P = kT ∂ ln Z/∂V |

### 3.4 Ensembles

| Ensemble | Fixed variables | Distribution |
|:---|:---|:---|
| Microcanonical | E, N, V | Uniform over accessible microstates |
| **Canonical** | T, N, V | Pᵢ = exp(−βEᵢ)/Z — the Boltzmann distribution |
| Grand canonical | T, μ, V | Pᵢ = exp(−β(Eᵢ − μNᵢ))/Z_grand |

### 3.5 Free Energy and Variational Principle

$$F = U - TS = -kT \ln Z$$

The equilibrium state **minimizes** Helmholtz free energy F at fixed T, N, V. This is the variational principle that Friston's free energy principle inherits directly: biological systems minimize variational free energy, a bounded approximation to the Gibbs free energy.

### 3.6 Key Contributions

- **1875**: Gibbs entropy S = −k Σ pᵢ ln pᵢ — identical to Shannon (1948), 73 years prior
- **1878**: Canonical ensemble; Z as generating function  
- **1902**: *Elementary Principles in Statistical Mechanics* — complete mathematical framework  
- Gibbs free energy G = H − TS (at fixed T, P)  
- Gibbs phase rule: F = C − P + 2  
- Chemical potential μ = ∂G/∂N  
- **Gibbs measure** / **Markov Random Field**: P(x) ∝ exp(−H(x)/T), extended to spatial configurations — foundational for graphical models

---

## IV. STRUCTURAL COMPARISON

| Dimension | Boltzmann (1877) | Gibbs (1875–1902) |
|:---|:---|:---|
| **Epistemology** | Combinatorial: count Ω | Ensemble: average over copies |
| **Entropy** | S = k ln W (microcanonical only) | S = −k Σ pᵢ ln pᵢ (any ensemble) |
| **Primary object** | Single trajectory in phase space | Distribution over phase space |
| **Partition function Z** | Normalization constant | **Generating function for all thermodynamics** |
| **Free energy** | Implicit | F = −kT ln Z — central quantity |
| **Temperature β** | Lagrange multiplier on ⟨E⟩ | Conjugate variable to energy via Legendre transform |
| **Time** | H-theorem; kinetics; approach to equilibrium | Equilibrium only; no explicit time |
| **Ensembles** | Microcanonical (E, N, V fixed) | Micro + canonical + grand canonical |
| **Shannon connection** | Indirect, via Jaynes (1957) | **Direct**: Gibbs entropy = Shannon entropy |
| **Irreversibility** | H-theorem; time's arrow | Not addressed |
| **Spatial extensions** | — | Gibbs measure; Markov Random Fields; Hammersley-Clifford (1971) |
| **Information geometry** | — | Statistical manifold; Gibbs family as exponential family |
| **Modern descendants** | Boltzmann machines; kinetic Monte Carlo | Variational inference; FEP; graphical models; MCMC |
| **Distribution equation** | Pᵢ ∝ exp(−Eᵢ/kT) | Pᵢ = exp(−βEᵢ)/Z (identical) |

---

## V. THE CONVERGENCE: WHY BOTH YIELD THE SOFTMAX

Both lineages solve the identical optimization:

$$\max_{\{P_i\}} \left[ -\sum_i P_i \ln P_i \right] \quad \text{subject to} \quad \sum_i P_i E_i = \langle E \rangle, \quad \sum_i P_i = 1$$

The **unique solution** by Lagrange multipliers is the exponential family:

$$P_i^* = \frac{\exp(-\beta E_i)}{Z}, \quad \beta = \frac{1}{kT}, \quad Z = \sum_j \exp(-\beta E_j)$$

Substituting −Eᵢ → uᵢ (value) and kT → τ (temperature parameter):

$$\boxed{P^*(i) = \frac{e^{u_i/\tau}}{\sum_j e^{u_j/\tau}} = \text{softmax}(u/\tau)_i}$$

The result is **domain-neutral**. It requires only: a set of alternatives, a real-valued function over them, a single expectation constraint, and entropy maximization. Any problem with these four components has this unique solution. Boltzmann and Gibbs were its first two independent provers.

---

## VI. THE PARTITION FUNCTION: TRACTABILITY HIERARCHY

The partition function Z = Σ exp(−βEᵢ) is the object that distinguishes Gibbs from Boltzmann and is the central object of computational complexity for bounded intelligence (Valiant 1979).

| System | Z | Tractability |
|:---|:---|:---|
| Ideal gas (non-interacting) | Z = z^N | O(N) — tractable |
| Ising model, 1D | Z = 2^N cosh^N(βJ) | Polynomial — tractable |
| Ising model, 2D | Onsager exact solution (1944) | Polynomial — tractable |
| Ising model, 3D+ | No closed form | **#P-hard** (Valiant 1979) |
| General pairwise-interaction system | Z = Σ exp(−β Σᵢⱼ Jᵢⱼσᵢσⱼ) | **#P-hard** |
| Softmax over finite discrete set | Z = Σᵢ exp(uᵢ/τ) | **O(N) — tractable** |
| LLM vocabulary softmax | Z = Σᵥ exp(logitᵥ/T) | O(V) ≈ O(50,000) — tractable |

The softmax is the tractable special case: finite discrete, no pairwise interactions. The #P-hardness of the general partition function is what makes exact Gibbs sampling intractable and — per GIST — the formal source of bounded intelligence.

---

## VII. COMPLETE HISTORICAL TIMELINE

### A. Physics Branch (Thermodynamic, Independent of Information Theory)

| Year | Author(s) | Result |
|:---|:---|:---|
| 1824 | Carnot | Ideal heat engine cycle; thermodynamic efficiency upper bound |
| 1850 | Clausius | Second law; entropy as state function dS ≥ δQ/T |
| 1865 | Clausius | Entropy formally named; dS ≥ 0 for isolated systems |
| 1867 | Helmholtz | Unconscious inference; perception as hypothesis testing — precursor to predictive coding |
| 1872 | Boltzmann | H-theorem: dH/dt ≤ 0; time's arrow from molecular chaos |
| **1875** | **Gibbs** | **Gibbs entropy S = −k Σ pᵢ ln pᵢ — identical to Shannon (1948), 73 years prior** |
| **1877** | **Boltzmann** | **S = k ln W; P_i ∝ exp(−E_i/kT)/Z — first derivation of the softmax** |
| 1878 | Gibbs | Canonical ensemble; Z as generating function for thermodynamics |
| 1902 | Gibbs | *Elementary Principles in Statistical Mechanics* — full ensemble framework |
| 1905 | Einstein | Brownian motion; connects molecular kinetics to diffusion |
| 1906 | Planck | Black-body radiation; Planck constant h from Boltzmann statistics |
| 1944 | Onsager | Exact 2D Ising solution; phase transitions in statistical mechanics |

### B. Information Theory Branch (Shared Ancestor)

| Year | Author(s) | Result |
|:---|:---|:---|
| **1948** | **Shannon** | **H = −Σ p ln p; channel capacity C; mutual information I(X;Y) — foundational** |
| 1949 | Shannon & Weaver | *The Mathematical Theory of Communication* |
| 1951 | Kullback & Leibler | KL divergence D_KL(P‖Q) as information divergence |
| **1957** | **Jaynes** | **Maximum entropy = Gibbs statistics; Boltzmann's derivation = Bayesian inference under constraints** |
| 1959 | Jaynes | Prior probabilities as maximum entropy distributions |
| 1968 | Csiszár | I-divergence; information geometry foundations |
| 1982 | Amari | Differential geometry of statistical manifolds; Fisher-Rao metric |

### C. Computational Complexity Branch

| Year | Author(s) | Result |
|:---|:---|:---|
| 1971 | Cook | NP-completeness; Boolean satisfiability |
| **1979** | **Valiant** | **#P-hardness of partition function Z — computing the normalizer is formally intractable for interacting systems** |
| 1983 | Kirkpatrick, Gelatt, Vecchi | Simulated annealing; Boltzmann cooling schedule for optimization |
| 1986 | Hinton & Sejnowski | Boltzmann machine; Gibbs sampling over binary vectors for learning |
| 1999 | Jordan et al. | Variational inference; ELBO as tractable lower bound on log Z |
| 2016 | Amari et al. | Information geometry of natural gradient descent |

### D. Neuroscience Branch

| Year | Author(s) | Result |
|:---|:---|:---|
| 1867 | Helmholtz | Unconscious inference; perception as hypothesis generation and testing |
| 1983 | Hopfield | Energy-based associative memory; Gibbs distribution in neural networks |
| **1997** | **Schultz, Dayan, Montague** | **Dopaminergic prediction error: firing ∝ (r − V), not r — biological RI gradient** |
| 1999 | Rao & Ballard | Predictive coding in visual cortex; hierarchical generative model |
| 2005 | Friston | Free energy principle first formulated |
| **2010** | **Friston** | **FEP unified brain theory; precision = attention operator; π*(a) ∝ exp(−F(a)/τ) — third derivation of softmax** |
| 2016 | Clark | *Surfing Uncertainty*: brain as hierarchical prediction machine |
| 2022 | Albarracin et al. | Epistemic communities under active inference; echo chamber formation model |
| 2023 | Ramstead et al. | Bayesian mechanics; G-theory for far-from-equilibrium collective inference |
| 2024 | Friston et al. | Designing ecosystems of intelligence from first principles |
| 2025 | Tschantz et al. | Multi-scale active inference; group-level generative model reconstruction |

### E. Economics Branch (Rational Inattention)

| Year | Author(s) | Result |
|:---|:---|:---|
| 1944 | von Neumann & Morgenstern | Expected utility theory |
| 1961 | Stigler | Information economics; cost of search |
| 1969 | McFadden | Multinomial logit for discrete choice |
| **2002** | **Morris & Shin** | **Social value of public information; public signal overweighting bias** |
| **2003** | **Sims** | **Rational inattention: Shannon capacity as cognitive constraint — foundational RI paper** |
| 2010 | Caplin & Dean | Revealed preference characterization of RI from choice data |
| **2015** | **Matějka & McKay** | **RI-Logit: P*(i\|j) ∝ exp(vᵢⱼ/λ) — softmax from RI, AER, two years before Transformer** |
| 2019 | Molavi | Macroeconomics with learning and misspecification; non-Bayesian RI |
| **2020** | **Gabaix** | **Behavioral New Keynesian model; temporal discount M^k from RI theory** |

### F. Machine Learning Branch

| Year | Author(s) | Result |
|:---|:---|:---|
| 1958 | Rosenblatt | Perceptron; linear threshold unit |
| 1986 | Rumelhart, Hinton, Williams | Backpropagation; softmax output layers |
| 2006 | Hinton et al. | Deep belief networks; contrastive divergence |
| 2008 | Ziebart et al. | Maximum entropy inverse RL; fifth derivation of bounded-attention operator |
| 2014 | Bahdanau et al. | Additive alignment attention for neural machine translation |
| 2015 | Luong et al. | Scaled dot-product attention (Transformer precursor) |
| 2017 | Jouppi et al. | TPU v2; in-datacenter performance — hardware substrate for attention at scale |
| **2017** | **Vaswani et al.** | **Transformer: Attention(Q,K,V) = softmax(QKᵀ/√dₖ)·V — fourth derivation, empirical** |
| **2018** | **Haarnoja et al.** | **Soft Actor-Critic: π* = softmax(Q/α) — fifth derivation; explicit entropy regularization** |
| 2020 | Kaplan et al. | Scaling laws: power-law with compute, data, parameters |
| 2022 | LeCun | Energy-based models (EBM) and JEPA; avoids intractable Z |
| 2024 | Robinson et al. | Negative Ricci curvature in LLM token embeddings; hyperbolic geometry of language |
| 2025 | HELM / HELM-MiCE | Hyperbolic LLMs; 4% MMLU/ARC gain at billion-parameter scale |
| 2026 | van der Wijk et al. | Lorentz neural networks; norm-scaling instability resolved |
| 2026 | CARMEN | CORDIC hardware; 4.83 TOPS/mm² Euclidean + Minkowski native datapath |

---

## VIII. CANONICAL CONVERGENCE TIMELINE (FIVE INDEPENDENT DERIVATIONS)

```
PHYSICS ──────────────────────────────────────────────────────── 1877
  Boltzmann: S = k ln W; Pᵢ ∝ exp(−Eᵢ/kT)/Z
  Entropy maximization under fixed ⟨E⟩ via Lagrange multipliers.
  First derivation of the softmax — 140 years before the Transformer.
  Available in every physics curriculum worldwide. Not recognized as such.

PHYSICS (GIBBS) ──────────────────────────────────────────────── 1875–1902
  Gibbs: S = −k Σ pᵢ ln pᵢ; Z = Σ exp(−βEᵢ); F = −kT ln Z
  Partition function as generating function. Gibbs entropy = Shannon entropy.
  Mathematical framework that Boltzmann's result lacks.
  Variational principle: equilibrium minimizes F. Inherited by FEP.

BRIDGE ───────────────────────────────────────────────────────── 1957
  Jaynes: maximum entropy = Gibbs statistics = Bayesian inference
  Formal proof that Boltzmann's distribution is optimal Bayesian inference
  under energy constraints. Physics and information theory unified.

NEUROSCIENCE ─────────────────────────────────────────────────── 1997
  Schultz, Dayan, Montague: dopamine fires at (r − V), not r
  Biological implementation of the RI gradient. Brain's update rule
  is the mutual information gradient, not a reward signal.

NEUROSCIENCE (FRISTON) ───────────────────────────────────────── 2010
  Free energy principle: π*(a) ∝ exp(−F(a)/τ) — third derivation
  Precision matrix Σ as attention operator over sensory channels.
  Softmax over negative free energy. No reference to RI or Boltzmann.

ECONOMICS ────────────────────────────────────────────────────── 2003 / 2015
  Sims (2003): Shannon capacity as cognitive constraint.
  Matějka & McKay (2015): P*(i|j) ∝ exp(vᵢⱼ/λ) — AER
  Softmax proved as the RI-optimal discrete choice policy.
  Published two years before the Transformer. No reference to either.

MACHINE LEARNING ─────────────────────────────────────────────── 2017
  Vaswani et al.: softmax(QKᵀ/√dₖ)·V — fourth derivation, empirical
  No reference to RI, FEP, or Boltzmann. Discovered empirically.
  Works because it is the RI-optimal policy for bounded sequence processing.

REINFORCEMENT LEARNING ───────────────────────────────────────── 2018
  Haarnoja et al.: max E[Σr] + αH(π) → π* = softmax(Q/α)
  Fifth derivation. Explicit entropy regularization in objective.
  Confirms the entropy-regularized form as canonical.

GEOMETRY ─────────────────────────────────────────────────────── 2024–2026
  Robinson et al. (2024): LLM token space has negative Ricci curvature
  HELM / HELM-MiCE (2025): 4% MMLU/ARC gain with hyperbolic attention
  van der Wijk et al. (2026): Lorentz layer stability resolved
  CARMEN (2026): CORDIC hardware — native Minkowski + Euclidean datapath
  The Euclidean softmax is miscalibrated for hyperbolic information spaces.
```

---

## IX. MATHEMATICAL UNIFICATION

All five derivations solve the abstract problem:

$$\max_\pi \; \mathbb{E}_\pi[u] + \tau \cdot H(\pi), \quad H(\pi) = -\sum_i \pi_i \log \pi_i$$

**Unique solution**: $\pi^* = \text{softmax}(u/\tau)$

| Field | u (value function) | τ (temperature) | Constraint type |
|:---|:---|:---|:---|
| Statistical mechanics | −Eᵢ (neg. energy) | kT | Fixed ⟨E⟩ |
| Rational inattention | vᵢⱼ (utility) | λ (capacity shadow price) | I(A;O) ≤ κ |
| Free energy principle | −F(a) (neg. free energy) | 1/Σ (inverse precision) | KL from generative prior |
| Transformer attention | q·k (dot product) | √dₖ (scaling factor) | Cross-entropy loss |
| Entropy-regularized RL | Q(s,a) | α (entropy weight) | Cumulative discounted reward |

The temperature parameter τ is the single free parameter of the bounded-attention operator. Low τ: sharp allocation, high precision, selective attention. High τ: diffuse allocation, low precision, distributed attention.

---

## X. THE GIBBS MEASURE AND MARKOV RANDOM FIELDS

Gibbs's framework extends beyond thermodynamics to spatial probability. The **Gibbs measure** over a configuration space X is:

$$P(x) = \frac{1}{Z} \exp\left(-\frac{H(x)}{T}\right)$$

where H(x) is defined by local interactions (clique potentials in a graph). The **Hammersley-Clifford theorem** (1971): any positive probability distribution whose conditional independence structure is a Markov random field is a Gibbs distribution. Consequently:

| Application | Gibbs/MRF form |
|:---|:---|
| Image segmentation | H(x) = Σᵢⱼ Vᵢⱼ(xᵢ, xⱼ) over pixel neighborhoods |
| Probabilistic graphical models | Gibbs distributions over factor graphs |
| Ising model (ferromagnetism) | H(σ) = −J Σ⟨ij⟩ σᵢσⱼ − μB Σᵢ σᵢ |
| Boltzmann machines | H(v,h) = −vᵀWh − bᵀv − cᵀh |
| Conditional random fields (Lafferty et al. 2001) | P(y\|x) ∝ exp(Σ λₖfₖ(y,x)) |
| Spatial statistics (CONCERT framework) | P(a\|X) = exp(−H(a;X))/Z — Gibbs field over placement configurations |

This is the lineage that connects Gibbs to modern probabilistic machine learning: CRFs, energy-based models, score matching, diffusion models.

---

## XI. DIFFUSION MODELS AND SCORE MATCHING (CLOSING THE LOOP)

Hyvärinen (2005): the score function ∇ log p_t(x) — the gradient of the log-likelihood — is the object that denoising score matching estimates. This is the gradient of the negative free energy under the Gibbs distribution. The connection:

$$\nabla \log p(x) = -\nabla H(x) + \text{const} = -\nabla F(x)/\tau + \text{const}$$

**Denoising = one step of free energy gradient descent = one step of the RI belief update = one step of the Schultz (1997) dopaminergic prediction error update in silicon.**

AlphaFold 3's diffusion module performs 200 such steps per structure — 200 consecutive Gibbs-gradient updates, each implementing the precision-weighted prediction error mechanism of biological learning.

---

## XII. GEOMETRIC EXTENSION: EUCLIDEAN VS. HYPERBOLIC BOUNDED-ATTENTION

### 12.1 Euclidean Operator (Standard)

$$P_{\text{Euc}}(t|m) = \frac{\exp(q_m \cdot k_t / \sqrt{d_k})}{\sum_l \exp(q_m \cdot k_l / \sqrt{d_k})}$$

Value function: Euclidean inner product ⟨q, k⟩ = Σᵢ qᵢkᵢ

### 12.2 Hyperbolic Operator (Minkowski Correction)

$$P_{\text{hyp}}(t|m) = \frac{\exp(\langle q_m, k_t \rangle_L / \sqrt{d_k})}{\sum_l \exp(\langle q_m, k_l \rangle_L / \sqrt{d_k})}$$

Value function: Minkowski inner product ⟨x, y⟩_L = x₀y₀ − Σᵢ xᵢyᵢ

### 12.3 Why Hyperbolic Geometry Matters

| Evidence | Source |
|:---|:---|
| Negative Ricci curvature in trained LLM token neighborhoods | Robinson et al. (arXiv:2410.08993, 2024) |
| Token frequency follows power law — signature of hyperbolic geometry | Robinson et al. (2024) |
| High-frequency tokens cluster near Poincaré disk center; rare tokens near boundary | Robinson et al. (2024) |
| Up to 4% MMLU/ARC gain with hyperbolic attention at billion-parameter scale | HELM / HELM-MiCE (NeurIPS 2025) |
| Lorentz linear layer norm-scaling instability resolved | van der Wijk et al. (arXiv:2601.21529, 2026) |
| CORDIC natively evaluates both Euclidean and Minkowski inner products | CARMEN (arXiv:2605.06878, 2026) |

### 12.4 Economic Interpretation

The Euclidean bounded-attention operator is the RI-optimal policy for a **flat** information space. The hyperbolic bounded-attention operator is the RI-optimal policy for a **curved** information space. Any agent — biological or artificial — processing power-law distributed, hierarchically structured information using a Euclidean attention operator is systematically miscalibrated: it underweights signals near the Poincaré disk boundary (rare, private, specific) and overweights signals near the center (common, public, generic).

This directional bias is the geometric derivation of the Morris-Shin (2002) overweighting result — obtainable without strategic complementarities, from geometry alone.

---

## XIII. SOTA RESEARCH (2023–2026)

### Geometry and Architecture

| Paper | Venue | Finding |
|:---|:---|:---|
| Robinson et al., "The structure of the token space for large language models" | arXiv:2410.08993 (2024) | Negative Ricci curvature; power-law token distribution → hyperbolic geometry |
| HELM / HELM-MiCE, "Hyperbolic Large Language Models via Mixture-of-Curvature Experts" | NeurIPS 2025, arXiv:2505.24722 | 4% MMLU/ARC gain; billion-parameter hyperbolic LLM |
| van der Wijk et al., "Fast and geometrically grounded Lorentz neural networks" | arXiv:2601.21529 (2026) | Distance-to-hyperplane resolves Lorentz norm-scaling instability; production-ready |
| CARMEN, "CORDIC hardware for Lorentz operations" | arXiv:2605.06878 (2026) | 4.83 TOPS/mm² in 28nm CMOS; native Euclidean + Minkowski in single datapath |

### Collective and Multi-Agent Intelligence

| Paper | Venue | Finding |
|:---|:---|:---|
| Friston et al., "Designing ecosystems of intelligence from first principles" | *Collective Intelligence* 3(1), 2024 | Agent-environment coupling design for group-level FEP minimization |
| Tschantz et al., "As one and many: Relating individual and emergent group-level generative models" | *Entropy* 27(2), 2025 | Multi-scale active inference; group-level generative model reconstruction methodology |
| Ramstead et al., "On Bayesian mechanics: a physics of and by beliefs" | *Interface Focus* 13(3), 2023 | Path-integral formulation of particular dynamics; G-theory for far-from-equilibrium collectives |
| Albarracin et al., "Epistemic communities under active inference" | *Entropy* 24(4), 2022 | High-precision priors produce echo chamber formation; self-confirming belief systems |

### Capability Frontier

| Paper | Venue | Finding |
|:---|:---|:---|
| Kapoor et al., "Open-world evaluations for measuring frontier AI capabilities" | arXiv:2605.20520 (2026) | Frame construction as primary AI failure mode; abductive expansion at human-AI boundary |
| Peterson, "Training for obsolescence?" | University of Poitiers, arXiv:2508.19625 (2025) | Teachability-substitutability correlation; credential skills = RI over fixed consideration set |
| Huang, LeCun, Balestriero, "Semantic Tube Prediction" | ICML 2026, arXiv:2602.23643 | LLM hidden state trajectories on geodesic tube; commutative limit of bounded inference |

### Scaling and Architecture

| Paper | Venue | Finding |
|:---|:---|:---|
| Kaplan et al., "Scaling laws for neural language models" | arXiv:2001.08361 (2020) | Power-law scaling with compute, data, parameters — confirms Transformer universality |
| Haarnoja et al., "Soft Actor-Critic" | ICML 2018 | π* = softmax(Q/α); fifth independent derivation of bounded-attention operator |
| LeCun, "A path towards autonomous machine intelligence" | OpenReview, 2022 | Energy-based models; avoids intractable Z through energy minimization |

### Economics and Cognition

| Paper | Venue | Finding |
|:---|:---|:---|
| Gabaix, "A behavioral New Keynesian model" | *AER* 110(8), 2020 | Behavioral discount M^k from RI; temporal RI temperature as parameter |
| Molavi, "Macroeconomics with learning and misspecification" | *QJE* 134(3), 2019 | Model-uncertainty agents outperform Bayesian optimal at structural breaks |
| Caplin & Dean, "Revealed preference, rational inattention, and costly information acquisition" | *AER* 105(4), 2015 | Revealed preference characterization of RI from choice behavior alone |
| Morris & Shin, "Social value of public information" | *AER* 92(5), 2002 | Public signal overweighting; reinterpreted as geometric miscalibration (hyperbolic RI) |

---

## XIV. COMPLETE REFERENCE FOUNDATION

| Source | Core Contribution |
|:---|:---|
| Boltzmann (1877). *Sitzungsberichte der Akademie der Wissenschaften* 76, 373–435 | S = k ln W; Pᵢ ∝ exp(−Eᵢ/kT)/Z — first derivation of the softmax |
| Gibbs (1875–1902). *Elementary Principles in Statistical Mechanics* | Canonical ensemble; Z as generating function; Gibbs entropy = Shannon entropy |
| Shannon (1948). *Bell System Technical Journal* 27(3), 379–423 | H = −Σ p ln p; channel capacity; mutual information |
| Jaynes (1957). *Physical Review* 106(4), 620–630 | MaxEnt = Gibbs statistics; thermodynamic and Bayesian derivations unified |
| Valiant (1979). *Theoretical Computer Science* 8(2), 189–201 | #P-hardness of partition function computation for interacting systems |
| Schultz, Dayan, Montague (1997). *Science* 275(5306), 1593–1599 | Dopaminergic prediction error; biological RI gradient |
| Rao & Ballard (1999). *Nature Neuroscience* 2(1), 79–87 | Predictive coding in visual cortex; hierarchical generative model |
| Morris & Shin (2002). *AER* 92(5), 1521–1534 | Social value of public information; public signal overweighting equilibrium |
| Sims (2003). *Journal of Monetary Economics* 50(3), 665–690 | Rational inattention; Shannon capacity in macroeconomics |
| Hyvärinen (2005). *JMLR* 6, 695–708 | Score matching; ∇ log p(x) = gradient of Gibbs free energy |
| Friston (2010). *Nature Reviews Neuroscience* 11(2), 127–138 | Free energy principle; precision as attention; π*(a) ∝ exp(−F(a)/τ) |
| Caplin & Dean (2015). *AER* 105(4), 1468–1493 | Revealed preference characterization of RI from choices |
| Matějka & McKay (2015). *AER* 105(1), 272–298 | RI-Logit = softmax; AER 2015, two years before Transformer |
| Vaswani et al. (2017). *NeurIPS* 30 | Transformer; softmax(QKᵀ/√dₖ)·V — empirical derivation |
| Haarnoja et al. (2018). *ICML* | Soft Actor-Critic; π* = softmax(Q/α) — explicit entropy regularization |
| Gabaix (2020). *AER* 110(8), 2271–2327 | Behavioral discount M^k from RI; temporal RI temperature |
| Kaplan et al. (2020). arXiv:2001.08361 | Scaling laws; power-law with compute, data, parameters |
| Ramstead et al. (2023). *Interface Focus* 13(3) | Bayesian mechanics; G-theory; path integrals for particular systems |
| Robinson et al. (2024). arXiv:2410.08993 | Hyperbolic LLM token space; negative Ricci curvature |
| Friston et al. (2024). *Collective Intelligence* 3(1) | Ecosystems of intelligence from first principles |
| HELM / HELM-MiCE (2025). *NeurIPS*, arXiv:2505.24722 | 4% MMLU/ARC gain; hyperbolic bounded-attention |
| Tschantz et al. (2025). *Entropy* 27(2), 143 | Multi-scale active inference; group-level generative model reconstruction |
| van der Wijk et al. (2026). arXiv:2601.21529 | Lorentz neural network stability — production-ready hyperbolic training |
| Kapoor et al. (2026). arXiv:2605.20520 | Frame construction as primary AI failure mode |
| CARMEN (2026). arXiv:2605.06878 | 4.83 TOPS/mm² CORDIC; native Euclidean + Minkowski datapath |
| Huang, LeCun, Balestriero (2026). ICML, arXiv:2602.23643 | LLM hidden states on geodesic tube; commutative limit |

---

*ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone · 2026*

*Lineage: THE-COGNITIVE-TAX · POLITICAL-BYPASS · NARRATIVE-DISPOSSESSION · COMPETITIVE-EVACUATION · CAPACITY-SUPPRESSION · PROXIMITY-AS-WEAPON · THE-HIDDEN-SECTOR-OF-HUMAN-CAPACITY · DEVELOPMENTAL-HETEROGENEITY-AND-ITS-INSTITUTIONAL-ERASURE · CHRONOLOGICAL-TYRANNY · THE-EXIT-THEOREM · THE-COLLECTIVE-OUTLIER · THE-INNER-PARTITION · EMERGENT-INTELLIGENCE · THE-ANTERIOR-BYPASS · THE-PREEMPTIVE-OFFENSIVE · THE-KINSHIP-INVERSION · THE-NORMALIZATION-HORIZON · THE-WORKPLACE-TRANSFERENCE · THE-FIELD-CAPTURE · THE-COMPLETE-DEVELOPMENTAL-SUPPRESSION-TRAJECTORY · THE-SUPPRESSION-GENERATIVITY-ALIGNMENT · THE-EARLIEST-VERDICT · THE-FORECLOSED-MIND · THE-INTERIOR-RECORD · THE-CRYPTIC-PHENOTYPE · THE-PRE-ADAPTATION · THE-DEDUCTION-WINDOW · THE-ATTENTION-PREMIUM · THE-TRANSFORMATION-GRADIENT · THE-SOFTMAX-CONVERGENCE · GIST · FERN · CONCERT · BOLTZMANN-GIBBS-CANONICAL-LINEAGES*
