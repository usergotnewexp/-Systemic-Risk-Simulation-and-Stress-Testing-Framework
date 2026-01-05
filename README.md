# 🇪🇺 European Banking Systemic Risk & Contagion Model

![Status](https://img.shields.io/badge/Status-Research-blue) ![Language](https://img.shields.io/badge/Language-Python-yellow) ![Data](https://img.shields.io/badge/Data-EBA%202011%20Stress%20Test-green)

## 📖 Overview

This project is a computational **Agent-Based Model (ABM)** designed to simulate financial contagion within the European banking network. By leveraging real-world data from the **2011 EBA EU-wide Stress Test**, this framework models how sovereign debt shocks (e.g., a default in Greece or Italy) propagate through bank balance sheets, affecting Tier-1 Capital Ratios and spreading systemic risk across borders.

The core objective is to answer **"What if?"** scenarios:
> *If Country X defaults on its debt, which banks fail first, and how does the crisis spread to banks that hold no direct debt from Country X?*

## 🚀 Key Features

* **Agent-Based Simulation:** Banks are modeled as individual agents with distinct portfolios, capital buffers, and risk appetites defined in `Classes.py`.
* **Network Topology Analysis:** Uses **PMFG (Planar Maximally Filtered Graph)** algorithms in `Functions.py` to filter noise and visualize the strongest structural correlations between financial institutions.
* **Dynamic Shock Propagation:**
    * **Sovereign Shocks:** Inject stress into specific sovereign bonds.
    * **Feedback Loops:** Updates Risk-Weighted Assets (RWA) and Capital Ratios iteratively.
    * **Contagion:** Models the "fire sale" effect where distress in one bank devalues assets held by others.
* **Impact Functions:** Includes Linear (`P_lin`) and Quadratic (`P_quad`) models to simulate different market reaction intensities.

## 📂 Project Structure

### 🧠 Core Logic
| File | Description |
| :--- | :--- |
| **`Main.ipynb`** | The simulation engine. It initializes the "world," applies shocks (e.g., `shock('GR')`), and runs the time-step loop to measure contagion effects. |
| **`Classes.py`** | Defines the object-oriented structure: **`Bank`** (portfolios, health metrics) and **`Asset`** (Sovereign/Private debt, risk weights). |
| **`Functions.py`** | Contains the **PMFG** algorithm and graph theory utilities to map the network structure. |
| **`Generalized.ipynb`** | Explores generalized impact functions and prepares the correlation matrices for network filtering. |

### 📊 Data Sources (2010-2011)
The model is powered by granular exposure matrices:
* **`BankCodes.csv`**: Mapping of bank IDs (e.g., `DE017`) to entity names (`Deutsche Bank`).
* **`EU_SOV_Debt_Bank_Net_2011...`**: Matrix detailing exactly how much sovereign debt each bank holds for every European country.
* **`Credit risk exposures...`**: Breakdown of bank portfolios by sector (Corporate, Retail, Real Estate).
* **`Tier-1 CRs 2010...`**: Initial health state (Capital Ratios) of all banks before the simulation begins.

## ⚙️ Logic & Methodology

The simulation follows a discrete time-step logic:

1.  **Initialization ($T=0$):** Banks are loaded with real portfolio data. Initial Capital Ratios are calculated.
2.  **The Shock ($T=1$):** A specific asset class (e.g., Greek Sovereign Debt) undergoes a shock. Its risk weight is multiplied by a shock factor.
3.  **Propagation ($T=2...n$):**
    * **Step A:** Banks holding the shocked asset see their RWA rise and Capital Ratio fall.
    * **Step B (Contagion):** If a bank's health drops below a threshold, the market perceives it as risky. This increases the risk weight of *other* assets that bank holds heavily.
    * **Step C:** The distress spreads to other banks holding those secondary assets, creating a feedback loop.

## 🛠️ Installation & Requirements

To run this simulation, you need a Python environment with the following libraries:

```bash
pip install pandas numpy matplotlib networkx planarity
