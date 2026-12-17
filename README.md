# Query Answering over Linked Data

Project carried out for the **Foundations of Knowledge Graphs** course - **M1 Data, Knowledge & Hybrid Artificial Intelligence (DKAI)**, Université Paris-Saclay (Prof. Yue Ma), by **Naïm Courbois** and **Jeremy Rakotonirina**.

---

## Objective

This project evaluates how **Semantic Web** technologies (Linked Data, SPARQL, OWL 2 DL) answer complex questions accurately, traceably, and verifiably, addressing the limitations of standalone LLMs (hallucinated identifiers, lack of formal proof). It also demonstrates how combining a knowledge graph with a bounded LLM produces an auditable hybrid answer.

---

## What Was Done

1. **Multi-Criteria Querying (Wikidata vs. DBpedia)**
   * Exact identification of **Sébastien Flute** (`wd:Q1311057`) across two open endpoints for the question: *"Who is the French archer who has won an Olympic event and received the Honor Legion?"*
   * **Wikidata:** Corrected wrong `Q`/`P` identifiers proposed by LLMs, switched from `wdt:P279*` (subclass) to `wdt:P361*` (*part of*), and traversed statement qualifiers (`p:P1344` / `ps:P1344` / `pq:P166`) to retrieve the 1992 Olympic gold medal.
   * **DBpedia:** Worked around empty infoboxes (`dbo:award`, `dbp:medals`) using Dublin Core categories (`dct:subject`), handled British spelling (`Honour`), and resolved Virtuoso timeouts via URI anchoring (`dbc:French_male_archers`).

2. **Space Exploration, *Causality Gap* & Hybrid Audit**
   * Queried Wikidata for celestial bodies visited by space probes and their associated atmospheric/chemical substances (**Mars**, **Titan**, **Ganymede**).
   * Highlighted three empirical limitations of open graphs:
     * noise introduced by `wdt:P376` (e.g., *Kapton*);
     * taxonomic and orbital biases (exclusion of *Huygens* typed as *lander*, *Curiosity* typed as *rover*, and no probe directly linked to *Ganymede* due to Jupiter flybys);
     * the **causality gap**: the graph independently links *Probe → Body* and *Body → Substances*, without proving which probe or instrument detected which gas.
   * Extracted a **35-triple** justification subgraph via `SPARQL CONSTRUCT`, froze it locally in **Apache Jena Fuseki** (`/space-lod/`), and used it as a closed evidence base for an LLM audit strictly separating verified facts (`[KG-Verified Facts]`) from external context not proven by the graph.

3. **OWL 2 DL Ontology (`space.owl`)**
   * Modeled `CelestialBody`, `SpaceProbe` (`Rover`, `Lander`, `Orbiter`), `Instrument`, `Detection` (reified n-ary relation), and `ChemicalElement` in **Protégé**, with disjointness axioms.
   * Used the **HermiT** reasoner and **4 OWL 2 property chains** to automatically infer the links missing from Wikidata (`performed`, `analysed`, `detectedElement`, `containsElement`) and distinguish *stated* from *inferred* facts.

---

## Repository Contents

| File | Description |
| :--- | :--- |
| `Project_KG_Report.pdf` | Full written report (methodology, Wikidata/DBpedia SPARQL queries, diagnostics, `CONSTRUCT`, LLM audit, and evaluation). |
| `presentation_KG.pdf` | Oral presentation slides summarizing the approach and key results. |
| `space.owl` | OWL 2 DL ontology in RDF/XML format, ready to open in **Protégé**. |

---

## How to Explore the Project

1. Open `space.owl` in **Protégé**.
2. Start the reasoner (**Reasoner → HermiT → Start reasoner**) and check **Show Inferences**.
3. Run **DL Queries** (with *Instances* checked), for example:
   * `AnalysedCelestialBody`
   * `ChemicalAnalysisProbe`
   * `SpaceProbe and (detectedElement value Argon)`
