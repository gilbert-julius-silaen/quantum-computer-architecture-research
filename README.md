# Graph-Based Lower Bounds and Heuristic Evaluation for Quantum Qubit Routing

A mathematical and computational study of graph-based models, permutation state spaces, exact search, lower bounds, and heuristic evaluation for quantum qubit routing.

## 1. Project Overview

Quantum qubit routing is a fundamental problem in quantum computer architecture. Physical quantum processors have limited connectivity, meaning that interactions between certain pairs of logical qubits may require additional SWAP operations to satisfy hardware connectivity constraints.

This project investigates a simplified mathematical formulation of quantum qubit routing using graph theory, permutation groups, state-space search, and combinatorial optimization.

The study develops an exact computational framework for small routing instances and uses it to investigate graph-based lower bounds and the behavior of heuristic routing algorithms.

Rather than modeling a complete quantum circuit compiler, this project focuses on the mathematical structure of the routing problem: configurations, legal transitions, shortest paths, lower bounds, and heuristic candidate evaluation.

## 2. Research Question

### Main Research Question

How informative are graph-based lower bounds for evaluating the optimality gap of heuristic quantum qubit-routing algorithms on small instances?

The investigation is organized around the following supporting questions:

1. How can quantum qubit routing be represented as a graph-based permutation state-space problem?
2. How effectively can graph-based distance measures provide lower bounds on the minimum number of SWAP operations?
3. How do greedy and bounded-lookahead heuristics perform compared with exact BFS solutions?
4. How does bounded-distance evaluation behave as its search depth increases?
5. How do these observations vary across different small hardware topologies?

## 3. Mathematical Model

### 3.1 Hardware Graph

The hardware connectivity is represented as an undirected graph:

$$
G=(V,E)
$$

where:

- $V$ represents physical qubit locations.
- $E$ represents pairs of locations connected by an allowed SWAP operation.

A SWAP operation is permitted only between adjacent vertices.

### 3.2 Qubit Configurations and Permutations

A configuration represents the placement of logical qubits across physical locations.

For $n$ logical qubits, configurations can be represented using permutations in the symmetric group:

$$
\pi \in S_n
$$

where $$S_n$$ contains all possible permutations of $n$ elements.

The configuration state space therefore contains $n!$ possible arrangements.

### 3.3 SWAP Transitions and Routing Objective

A legal SWAP exchanges the logical qubits occupying two adjacent physical locations.

Each legal SWAP corresponds to a transition between two configuration states.

The routing objective is to find a sequence of legal SWAP operations that transforms an initial configuration $(s)$ into a target configuration $(t)$, while minimizing the number of operations:

$$
C^*(s,t)=
\min_{\mathcal{P}\in\Omega(s,t)}
|\mathcal{P}|
$$

where:

- $s$ is the initial configuration.
- $t$ is the target configuration.
- $\Omega(s,t)$ is the set of all valid sequences of legal SWAP operations that transform $s$ into $t$.
- $|\mathcal{P}|$ is the number of SWAP operations in a sequence $\mathcal{P}$.

Each SWAP operation has unit cost in the current model.

## 4. Methodology

The project combines mathematical analysis with computational experiments.

### 4.1 Permutation Theory

Permutation theory provides the mathematical foundation for representing qubit configurations and SWAP operations.

The implementation examines permutation composition, inverses, transpositions, and the relationship between adjacent transpositions and routing operations.

### 4.2 Graph Theory

Hardware connectivity is represented using undirected graphs and adjacency structures.

The graph-theoretic analysis includes:

- Vertex degrees and graph connectivity.
- Shortest-path distances.
- Graph diameter.
- Structural properties of path and cycle topologies.
- Graph isomorphism.

### 4.3 State-Space Graph Construction

The routing problem is transformed into a shortest-path problem over configuration states.

In this representation:

- Each vertex represents a complete qubit configuration.
- Each edge represents one legal SWAP transition.

The state-space graph makes it possible to apply exact shortest-path algorithms to small routing instances.

### 4.4 Exact Breadth-First Search

Breadth-First Search (BFS) is used as an exact solver for the unweighted routing problem.

Since every SWAP operation has unit cost, BFS finds a minimum-length sequence of legal SWAP operations.

The implementation also reconstructs routing sequences and validates their transitions.

These exact solutions serve as reference values for evaluating heuristic algorithms.

### 4.5 Graph-Based Lower Bounds

Two graph-based lower bounds are investigated.

Maximum-distance lower bound:

$$
L_{\max}=
\max_q d_G(p(q),t(q))
$$

Sum-of-distances lower bound:

$$
L_{\mathrm{sum}}=
\left\lceil
\frac{\sum_q d_G(p(q),t(q))}{2}
\right\rceil
$$

Here, $p(q)$ and $t(q)$ denote the initial and target physical positions of logical qubit $(q)$, respectively, and $d_G$ denotes the shortest-path distance in the hardware graph.

The maximum-distance bound considers the largest individual displacement, while the sum-of-distances bound accounts for the total displacement of all logical qubits.

The sum-of-distances expression is motivated by the fact that one SWAP can move at most two logical qubits by one graph edge each. Therefore, the total token-distance can decrease by at most two in a single operation.

The effectiveness of both bounds is evaluated by comparing them with exact BFS routing costs.

### 4.6 Heuristic Routing Algorithms

Several heuristic approaches are implemented and evaluated:

- Strict Greedy Routing: selects SWAP operations that strictly decrease total token distance.
- Plateau-Aware Greedy Routing: permits non-increasing distance transitions while avoiding previously visited states.
- Bounded Lookahead: evaluates candidate SWAP operations using a limited search horizon before executing the next move.

Heuristic routing costs are compared with exact BFS solutions to examine success rates and optimality gaps.

### 4.7 Bounded-Distance Evaluation

The study also investigates a bounded-distance evaluation function:

$$
B_k(s,t)=
\min_{s'\in N_{\leq k}(s)}
D(s',t)
$$

where:

- $N_{\leq k}(s)$ denotes states reachable from state $s$ within at most $k$ SWAP operations.
- $D$ is the total token-distance function.
- $k$ is the bounded search depth.

This function evaluates the best total token-distance achievable within a bounded search depth. It is not an exact estimate of the remaining minimum SWAP cost.

The analysis examines:

- Candidate selection precision.
- Optimal first-move coverage.
- Recall of optimal candidate moves.
- Score saturation.
- Candidate-cost heterogeneity.
- Differences across hardware topologies.

## 5. Experimental Setup

The experiments investigate small path and cycle hardware topologies:

| Topology | Vertices | Edges |
|:---------|---------:|------:|
| P4       | 4        | 3     |
| C4       | 4        | 4     |
| P5       | 5        | 4     |
| C5       | 5        | 5     |
| P6       | 6        | 5     |
| C6       | 6        | 6     |

Exact BFS is used for the small routing instances, while bounded-distance evaluation is tested across multiple search depths.

For several topology-level experiments, the initial configuration is fixed and non-identity target permutations are evaluated.

The results should therefore be interpreted within the evaluated instances and experimental setup, rather than as universal performance guarantees.

## 6. Results and Findings

### 6.1 Exact Routing and Greedy Evaluation

The exact BFS solver provides reference routing costs for evaluating heuristic performance.

On P4:

- Strict greedy routing solved 14 of 24 target configurations.
- Plateau-aware greedy routing solved all 24 targets.
- Plateau-aware greedy routing produced 23 optimal solutions out of 24.

These results demonstrate that allowing non-increasing distance transitions can help overcome certain plateaus in the search landscape.

### 6.2 Bounded Lookahead

The two-step lookahead heuristic achieved the following results:

| Topology | Successful Instances | Optimal Instances |
|:---------|---------------------:|------------------:|
| P4       | 24/24                | 24/24             |
| P5       | 120/120              | 118/120           |
| C5       | 120/120              | 120/120           |

These results demonstrate that bounded lookahead can improve routing decisions in the evaluated instances.

However, deeper lookahead does not necessarily produce better performance. The experiments show that search depth alone is not sufficient to guarantee improved heuristic behavior.

### 6.3 Lower-Bound Evaluation

The sum-of-distances lower bound generally provides tighter estimates than the maximum-distance lower bound in the evaluated instances.

However, the tightness of a lower bound depends on the topology and routing configuration.

The results do not establish that either bound is always tight or equally informative across arbitrary hardware graphs.

### 6.4 Score Saturation

An important observation from bounded-distance evaluation is score saturation.

As the search depth increases, multiple candidate SWAP operations may receive identical minimum distance scores, even when their exact remaining routing costs differ.

This reduces the ability of the evaluation function to distinguish between optimal and suboptimal candidate moves.

The effect is observed across the evaluated path and cycle topologies, although its magnitude varies with topology and search depth.

### 6.5 Cross-Topology Candidate Evaluation

Across P5, C5, P6, and C6 experiments, the bounded-distance evaluation retained at least one optimal first-move candidate in all evaluated cases.

Nevertheless, retaining an optimal candidate does not imply that all selected candidates are optimal.

Precision and recall provide complementary information about candidate selection quality:

- Coverage measures whether an optimal candidate remains available.
- Precision measures how many selected candidates are optimal.
- Recall measures how many optimal candidates are retained.

The observed relationships between these metrics and candidate-cost heterogeneity are interpreted descriptively because some metrics share underlying exact-cost measurements.


## 7. Repository Structure

The repository is organized into five progressively structured research notebooks.

```text
quantum-computer-architecture-research/
│
├── notebooks/
│   ├── 01_Permutations_and_Symmetric_Group.ipynb
│   ├── 02_Graph_Theory.ipynb
│   ├── 03_State_Space_Graph.ipynb
│   ├── 04_Exact_BFS_Solver.ipynb
│   └── 05_Graph_Based_Lower_Bounds.ipynb
│
├── results/
│   ├── README.md
│   ├── saturation_P5.csv
│   ├── saturation_P6.csv
│   ├── saturation_C6.csv
│   ├── comparison_P6_C6.csv
│   └── precision_P6_C6.csv
│
├── docs/
│   ├── README.md
│   ├── 01_Research_Methodology.pdf
│   ├── 02_Experimental_Analysis.pdf
│   ├── 03_Research_Limitations.pdf
│   └── 04_Technical_Documentation.pdf
│
├── LICENSE
├── README.md
└── requirements.txt
```

The notebooks are organized progressively:

| Notebook | Main Topic |
|:---------|:-----------|
| 01 | Permutations and Symmetric Group |
| 02 | Graph Theory |
| 03 | State-Space Graph |
| 04 | Exact BFS Solver |
| 05 | Graph-Based Lower Bounds and Heuristic Evaluation |

## 8. Research Documentation

Detailed documentation for this project is available in the `docs/` directory.

- [Research Methodology](docs/01_Research_Methodology.pdf)
- [Experimental Analysis](docs/02_Experimental_Analysis.pdf)
- [Research Limitations](docs/03_Research_Limitations.pdf)
- [Technical Documentation](docs/04_Technical_Documentation.pdf)

## 9. Reproducibility

The computational experiments were executed in Google Colab using Python 3.13.18.

The tested dependency versions are specified in "requirements.txt":

- NetworkX 3.7
- Pandas 2.2.3
- Matplotlib 3.10.0
- SciPy 1.16.3

All five research notebooks were executed from beginning to end in the tested Google Colab environment without runtime errors.

Repeated execution of the experimental notebook produced results consistent with the previously obtained outputs.

This documents the tested computational environment and execution results. Reproducibility across other Python environments and operating systems has not yet been independently established.

## 10. Limitations

This project investigates a simplified token-swapping formulation rather than a complete quantum circuit routing framework.

The current model does not incorporate:

- Quantum circuit gate dependencies.
- Parallel SWAP scheduling and circuit depth.
- Hardware noise and gate fidelity.
- Nonuniform SWAP operation costs.
- Hardware-specific error constraints.
- More complex hardware topologies beyond the evaluated path and cycle graphs.

The exact BFS solver is restricted to small instances because the configuration state space grows factorially with the number of logical qubits.

Additionally, several experiments use fixed initial configurations rather than exhaustively evaluating all initial-target configuration pairs.

Some evaluation metrics are mathematically related because they are derived from the same exact remaining-cost measurements. Consequently, observed correlations between these metrics should be interpreted descriptively rather than as independent evidence of causal relationships.

## 11. Future Research Directions

Potential extensions include:

1. Investigating stronger graph-theoretic lower bounds.
2. Studying alternative heuristic evaluation functions.
3. Extending experiments to grid, heavy-hex, and other hardware connectivity graphs.
4. Exploring larger routing instances using A* or other informed search algorithms.
5. Examining the relationship between topology structure and heuristic evaluation quality.
6. Extending the simplified token-swapping model toward circuit-aware routing constraints.

## 12. Technologies and Tools

- Python
- Jupyter Notebook
- Google Colab
- NetworkX
- Pandas
- Matplotlib
- SciPy
- Graph Theory
- Permutation Groups
- Breadth-First Search
- Combinatorial Optimization

## 13. Project Status

Status: Core Mathematical and Computational Study Completed

The project has developed its mathematical foundations, exact BFS solver, graph-based lower bounds, heuristic routing algorithms, and bounded-distance evaluation experiments.

The current results provide a computational investigation of small quantum qubit-routing instances. Further theoretical analysis and experiments on more complex topologies are needed before extending the conclusions to realistic quantum hardware architectures.

---

This repository documents an independent mathematical and computational investigation of graph-based approaches to quantum qubit routing.
