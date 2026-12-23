AMR-prediction-ML-pipeline-reproduction

An independent reproduction of "A systematic analysis of machine learning pipelines for robust antimicrobial resistance prediction", including clean pipeline implementations, study notes, and weekly engineering logs.

Reproduction

• Status: Phase 1 — Literature Review, Fixing Knowledge Gaps, and Pipeline Setup
• Author: Ali Almansoor
• ORCID: https://orcid.org/0009-0000-4666-2286
• Citation: See CITATION.cff
• License: MIT License

Original Paper

• Title: "A systematic analysis of machine learning pipelines for robust antimicrobial resistance prediction"
• Authors: Alex Aselstyne, Enamundram Naga Karthik, Meriem El Azami, Romain Pogorelcnik, Quentin Fournier, and Sarath Chandar
• Year: 2026
• DOI: https://doi.org/10.64898/2026.06.28.734076

Core Problem & Paper Objective

Bacteria can rapidly acquire resistance by swapping DNA (horizontal gene transfer) and accumulating mutations across their whole genome sequence, making traditional methods slower and less precise when selecting the right antibiotic for a specific bacterial species. While machine learning can predict antimicrobial resistance (AMR) directly from genomic data, bacterial evolutionary relatedness (phylogeny) often causes standard train/test splits to overestimate model performance.
This paper systematically compares feature representations, machine learning models, and validation splitting strategies to identify which pipelines generalize robustly across bacterial populations.

Reproduction Scope & Learning Objectives

• Target Scope: (Fill in once you choose which datasets, species/antibiotics, and figures/tables from the paper you will replicate first.)
• Technical Learning Goals:
	• Build proficiency in advanced Python and SciPy (including sparse matrices for high-dimensional genomic features).
	• Practice reproducible bioinformatics data handling and leakage-free ML validation.
	• Develop a structured physical-to-digital scientific research workflow.

Repository Architecture & Workflow

Show Code
Download diagram SVG
Workflow: Daily scratchpad notes, math/biology sketches, and bugs are recorded by hand in a physical notebook during the week and synthesized every 7 days into structured Markdown summaries inside logs/, with major codebase snapshots published as GitHub Releases (v0.1.0 → v0.5.0 → v1.0.0).

Environment & Data Setup

(To be updated during Phase 1 setup)
bash
# Clone the repository
git clone https://github.com/AliAlmansoor4SpaceConnect/AMR-prediction-ML-pipeline-reproduction.git
cd AMR-prediction-ML-pipeline-reproduction

# Create virtual environment and install dependencies
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
pip install -r requirements.txt
Use code with caution.

Target vs. Reproduced Results


Experiment / Pipeline	Split Strategy	Paper Reported Metric	Reproduced Result	Status
Pipeline 1 (e.g., Baseline)
	Random Split	TBD from paper	Pending	Planned
Pipeline 2 (e.g., Phylogeny-Aware)
	Cluster / Group Split	TBD from paper	Pending	Planned

Target vs. Reproduced ResultsExport to Sheets

Key Findings & Discrepancies

• Confirmed Findings: To be added after Milestone v0.5.0.
• Discrepancies & Technical Notes: To be added as experiments progress.
