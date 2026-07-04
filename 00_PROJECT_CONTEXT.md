# Project Context

Competition:
BioHub – Cell Tracking During Development

Goal:
Develop a research-grade, modular Kaggle solution targeting a top leaderboard ranking.

Current Project Structure

Notebook 1
✓ Data Preparation

Notebook 2
✓ Training

Notebook 3
Validation

Notebook 4
Inference & Submission

Programming Language
Python

Framework
PyTorch

Project Style

• Modular package (biohub_ct)
• Production-quality code
• Type hints
• Config-driven
• Memory efficient
• GPU optimized
• Kaggle compatible

Current Modules

biohub_ct/
    __init__.py
    config.py
    io_zarr.py
    io_geff.py
    utils.py
    manifest.py
    splits.py
    normalize.py
    labels_cache.py
    viz.py

Generated Artifacts

manifest.parquet
train_split.csv
val_split.csv
normalization_stats.json
label_cache/
plots/

Rules

Never rewrite completed modules.

Only extend the existing architecture.

Preserve package names.

Preserve configuration system.

Preserve artifact locations.

Maintain compatibility with Notebook 1 outputs.