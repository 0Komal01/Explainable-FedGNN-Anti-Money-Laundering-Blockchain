# Explainable-FedGNN-Anti-Money-Laundering-Blockchain
Explainable Federated Graph Neural Network Framework for Blockchain-Auditable Anti-Money Laundering Detection in Financial Transaction Systems

# Explainable Federated Graph Neural Network for AML Detection

> **An explainable, Byzantine-robust, and blockchain-auditable Federated Graph Neural Network framework for multi-institutional Anti-Money Laundering (AML) detection.**

## 📌 Overview

Money laundering typologies such as **layering, structuring, and round-tripping** are, by design, patterns that cross institutional boundaries. However, no single bank can observe transactions occurring across other institutions, while regulators generally cannot centralize raw multi-bank transaction data.

This creates a structural mismatch:

> **The transaction graph that needs to be monitored spans institutions, while the data available to any individual model is confined to a single institution's records.**

This project addresses that mismatch through a unified framework that trains a **Federated Graph Neural Network (FedGNN)** across separately owned bank transaction graphs, ensuring that **raw transaction data never leaves the participating institution**.

The framework integrates four capabilities:

* 🔐 **Federated Learning** — collaborative model training without sharing raw transaction data.
* 🛡️ **Byzantine-Robust Aggregation** — protection against compromised or unreliable participating clients.
* ⛓️ **Blockchain-Based Auditability** — a tamper-evident record of federated training rounds.
* 🔎 **Independently Validated Explainability** — human-readable explanations for flagged transactions, cross-validated across multiple XAI methods.

---

## ⭐ Why This Is Novel

A systematic review of **25 closely related studies** found that no existing system combines all four capabilities — **federated learning, Byzantine-robust aggregation, blockchain auditability, and independently validated explainability** — in a single empirically tested framework.

### Comparison with Closest Prior Work

| Prior Work         | Federated GNN | Byzantine Defense | Blockchain Audit | Explainability |
| ------------------ | :-----------: | :---------------: | :--------------: | :------------: |
| **FedGraph-VASP**  |       ✅       |         ❌         |         ❌        |        ❌       |
| **Olaniyi et al.** |       ✅*      |         ❌         |         ❌        |   ✅ SHAP/LIME  |
| **Atmoko et al.**  |       ❌       |         ❌         |         ✅        |     ✅ SHAP     |
| **This Work**      |       ✅       |         ✅         |         ✅        |   ✅ 4 Methods  |

* Federated simulation performed on a single-machine setting.

### Beyond Feature Integration

The novelty is not simply the addition of independent components. Two further aspects make the framework experimentally distinct.

#### 1. Genuine Multi-Institutional Data

A large proportion of AML research relies on the **Elliptic Bitcoin dataset**, which does not contain native multi-bank identifiers. Consequently, researchers often simulate federated clients by partitioning data from a single underlying distribution.

This project instead uses **AMLworld**, a synthetic multi-agent AML dataset containing:

* Genuine bank identifiers
* Transaction-level / edge-level ground-truth labels
* Multi-bank transaction relationships

Therefore, federation is defined using **bank identity**, rather than an arbitrary partition of a single institution's ledger.

#### 2. Joint Evaluation of All Four Capabilities

The four components are evaluated together rather than being presented as independent add-ons:

* Six aggregation strategies are compared under simulated Byzantine attacks.
* Federation scale is explicitly evaluated through a client-count ablation.
* Blockchain integrity is stress-tested through deliberate tamper injection.
* Explainability is evaluated using multiple independent attribution techniques.
* Agreement between explanation methods is quantitatively measured.

---

# 🔬 Key Results

The framework produced the following experimental findings:

* **100% tamper detection** across deliberate blockchain tampering trials using both on-chain round verification and independent SHAP / Integrated Gradients analysis.
* The **top-ranked explanatory feature matched across independent XAI methods in 100% of cases on HI-Small and Combined configurations**, and **80% on LI-Small**.
* Under simulated Byzantine attacks, **FedAvg consistently degraded**, while **Krum and Trimmed Mean maintained F1 scores of approximately 0.57–0.60 on HI-Small**.
* **SpectralSig did not consistently outperform undefended aggregation**, demonstrating that a defense mechanism cannot be assumed to be robust without empirical validation.
* At smaller federation scales, **FedAvg exhibited substantially higher F1 variance** than the robust aggregation alternatives.

> **Note:** Experimental results depend on the dataset configuration, attack setting, federation scale, random seed, and experimental setup.

---

# 🏗️ Framework Components

## 1. Federated GNN Training

A **GraphSAGE-based Graph Neural Network** performs edge-level transaction classification across federated clients.

Each participating client corresponds to a **real bank identity** rather than an arbitrary partition.

### Configurations

* HI-Small
* LI-Small
* Combined HI + LI
* Federation-scale ablation

The raw transaction data remains local to each participating client.

---

## 2. Byzantine-Robust Aggregation

Six federated aggregation strategies are evaluated:

1. **FedAvg**
2. **FedProx**
3. **FLTrust**
4. **SpectralSig**
5. **Krum**
6. **Trimmed Mean**

The aggregation methods are benchmarked under simulated adversarial conditions across the different AMLworld configurations.

### Federation-Scale Ablation

The framework additionally isolates the impact of federation size by evaluating:

**5 → 10 → 15 → 20 clients**

with client count treated as the primary experimental variable.

---

## 3. Blockchain Audit Trail

The framework implements a **dual-layer audit mechanism**.

### Local SHA-256 Hash Chain

Each federated training round records information including:

* Round number
* Aggregation algorithm
* F1 score
* Participating client IDs
* Previous hash
* Current hash

This creates a sequential, tamper-evident audit trail.

### Optional Blockchain Layer

The local audit records can additionally be mirrored to a **Solidity smart contract** deployed through **Ganache**.

### Tamper Testing

Blockchain integrity is not assumed. The system performs deliberate **tamper-injection experiments** to verify whether modifications to previously recorded training information can be detected.

---

## 4. Four-Method Explainability Suite

The framework uses four complementary explainability techniques:

| Method                    | Purpose                                                  |
| ------------------------- | -------------------------------------------------------- |
| **GNNExplainer**          | Identifies important graph structures/features           |
| **SHAP**                  | Estimates feature contribution to predictions            |
| **Integrated Gradients**  | Attributes prediction changes to input features          |
| **Counterfactual Search** | Identifies changes that could alter the model prediction |

Rather than relying on a single explanation method, the framework measures **cross-method agreement** to determine whether independently generated explanations identify consistent influential features.

---

# 📊 Dataset

## AMLworld

The project uses **AMLworld (Altman et al.)**, a synthetic multi-agent-simulated Anti-Money Laundering transaction dataset.

The dataset provides:

* 🏦 Multi-bank transaction activity
* 🔗 Transaction relationships suitable for graph construction
* 🆔 Bank identifiers
* 🎯 Transaction-level ground-truth labels
* 🌐 Cross-institutional transaction structures

### Dataset Configurations

| Configuration        | Description           |
| -------------------- | --------------------- |
| **HI-Small**         | High-intensity subset |
| **LI-Small**         | Low-intensity subset  |
| **Combined HI + LI** | Merged configuration  |

> **Dataset Notice:** AMLworld is subject to its original authors' licensing and usage terms. The license of this repository applies only to the code contained within this repository.

---

# 🧠 Methodology

The complete pipeline follows four stages:

```text
                 ┌───────────────────────────┐
                 │       AMLworld Data       │
                 │  Multi-Bank Transactions  │
                 └─────────────┬─────────────┘
                               │
                               ▼
                 ┌───────────────────────────┐
                 │  Dataset Preprocessing    │
                 │   Graph Construction     │
                 └─────────────┬─────────────┘
                               │
                               ▼
        ┌──────────────────────────────────────────┐
        │       Federated GraphSAGE Training       │
        │                                          │
        │ Bank 1 ─┐                                │
        │ Bank 2 ─┤                                │
        │ Bank 3 ─┼──► Federated Aggregation       │
        │ Bank N ─┘                                │
        └────────────────────┬─────────────────────┘
                             │
                             ▼
                 ┌───────────────────────────┐
                 │ Byzantine Attack &        │
                 │ Defense Evaluation        │
                 │                           │
                 │ FedAvg / FedProx /        │
                 │ FLTrust / SpectralSig /   │
                 │ Krum / Trimmed Mean       │
                 └─────────────┬─────────────┘
                               │
                               ▼
                 ┌───────────────────────────┐
                 │   Blockchain Audit Layer  │
                 │ SHA-256 + Optional        │
                 │ Solidity Smart Contract   │
                 └─────────────┬─────────────┘
                               │
                               ▼
                 ┌───────────────────────────┐
                 │      XAI Validation       │
                 │                           │
                 │ GNNExplainer              │
                 │ SHAP                      │
                 │ Integrated Gradients      │
                 │ Counterfactuals            │
                 └─────────────┬─────────────┘
                               │
                               ▼
                 ┌───────────────────────────┐
                 │ Explainable AML Detection │
                 │ + Auditable Results       │
                 └───────────────────────────┘
```

---

# 📁 Repository Structure

```text
Implementations/
│
├── HI_Small/
│   ├── 01_HI_Small_Preprocessing_and_Federated_GNN/
│   ├── 02_FedGNN_AML_HI_Small_Attack_Defense/
│   ├── 03_FedGNN_AML_HI_Small_Blockchain_Audit/
│   └── 04_FedGNN_AML_HI_Small_XAI_Full_Suite/
│
├── LI_Small/
│   ├── 01_LI_Small_Preprocessing_and_Federated_GNN/
│   ├── 02_FedGNN_AML_LI_Small_Attack_Defense_v2/
│   ├── 03_FedGNN_AML_LI_Small_Blockchain_Audit/
│   └── 04_FedGNN_AML_LI_Small_XAI_Full_Suite/
│
├── FedGNN_AML_Combined_HI_LI_Attack_Defense/
├── FedGNN_AML_Combined_HI_LI_Blockchain_Audit/
├── FedGNN_AML_Combined_HI_LI_XAI_Full_Suite/
│
└── FedGNN_AML_Federation_Scale_Ablation/
```

Each dataset configuration follows the same four-stage pipeline:

```text
01 → Preprocessing + Federated GNN
02 → Byzantine Attack + Defense Comparison
03 → Blockchain Audit
04 → Full XAI Suite
```

The **Combined_HI_LI** directories repeat the experiments on the merged configuration, while **Federation_Scale_Ablation** isolates the effect of federation size.

---

# 🛠️ Tech Stack

### Machine Learning

* Python
* PyTorch
* PyTorch Geometric
* GraphSAGE

### Explainable AI

* Captum
* SHAP
* GNNExplainer
* Integrated Gradients
* Counterfactual Analysis

### Blockchain

* SHA-256
* Python Hash Chain
* Solidity
* Ganache

### Environment

* Kaggle Notebooks
* NVIDIA T4 GPU

---

# 🚀 Getting Started

## 1. Clone the Repository

```bash
git clone https://github.com/0Komal01/explainable-fedgnn-aml-blockchain.git
cd explainable-fedgnn-aml-blockchain
```

## 2. Install Dependencies

```bash
pip install -r requirements.txt
```

## 3. Run the Experiments

Navigate to the required dataset directory and execute the notebooks in numerical order:

```text
01 → 02 → 03 → 04
```

For example:

```text
HI_Small/
    01_HI_Small_Preprocessing_and_Federated_GNN/
    02_FedGNN_AML_HI_Small_Attack_Defense/
    03_FedGNN_AML_HI_Small_Blockchain_Audit/
    04_FedGNN_AML_HI_Small_XAI_Full_Suite/
```

This reproduces the complete pipeline from preprocessing through federated training, Byzantine robustness evaluation, blockchain auditing, and explainability analysis.

---

# 🔐 Privacy and Security Model

The framework is designed around the principle that **raw transaction records remain within the participating institution**.

```text
Bank A ── Local Transaction Graph ──► Local Training ──┐
                                                       │
Bank B ── Local Transaction Graph ──► Local Training ──┼──► Secure
                                                       │    Federated
Bank C ── Local Transaction Graph ──► Local Training ──┘    Aggregation
                                                              │
                                                              ▼
                                                     Global GNN Model
```

Only model-related information required for federated aggregation is exchanged; the underlying transaction graphs remain local.

> Federated learning reduces the need to centralize raw data, but it should not be interpreted as providing absolute privacy against every possible model or communication attack.

---

# 📈 Experimental Evaluation

The framework evaluates four major dimensions:

| Dimension                 | Evaluation                               |
| ------------------------- | ---------------------------------------- |
| **Detection Performance** | Edge-level AML classification            |
| **Byzantine Robustness**  | Comparison of six aggregation strategies |
| **Blockchain Integrity**  | Deliberate tamper-injection testing      |
| **Explainability**        | Four-method attribution agreement        |
| **Federation Scale**      | 5, 10, 15, and 20 clients                |

---

# 🔎 Research Contributions

The project contributes a unified framework with the following capabilities:

1. **Federated Graph Learning for AML**
   Enables collaborative transaction-graph learning across institutions without centralizing raw transaction data.

2. **Byzantine-Robust Federated Aggregation**
   Systematically compares six aggregation strategies under adversarial conditions.

3. **Blockchain-Auditable Training**
   Provides a cryptographically linked record of federated training rounds with optional smart-contract-based verification.

4. **Multi-Method Explainability**
   Combines GNNExplainer, SHAP, Integrated Gradients, and counterfactual analysis.

5. **Cross-Validated Explanations**
   Quantifies agreement between independent XAI methods instead of treating one explanation technique as ground truth.

6. **Federation-Scale Analysis**
   Explicitly studies the effect of client count on federated AML performance and variance.


---

# 📄 License

This repository is released under the **MIT License**.

> **Important:** The AMLworld dataset is governed by its own license and terms from the original dataset authors. The MIT License applies only to the code contained in this repository.

---

## ⭐ Acknowledgements

This research builds upon the AMLworld dataset and existing research in:

* Federated Learning
* Graph Neural Networks
* Anti-Money Laundering
* Byzantine-Robust Machine Learning
* Blockchain-Based Auditing
* Explainable Artificial Intelligence

---

## 📌 Project Summary

> **A multi-institutional AML detection framework that combines Federated Graph Neural Networks, Byzantine-robust aggregation, blockchain-based auditability, and independently validated explainability — while keeping institutional transaction data local.**
