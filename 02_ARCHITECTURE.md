Current Architecture

Notebook 1

✔ Modular package

biohub_ct

Modules

config.py
io_zarr.py
io_geff.py
manifest.py
splits.py
normalize.py
labels_cache.py
viz.py
utils.py

Current Pipeline

Competition Data

↓

Manifest Builder

↓

Dataset Validation

↓

EDA

↓

Embryo-disjoint Split

↓

Normalization Statistics

↓

Ground Truth Cache

↓

Artifacts

↓

Notebook 2

Design Decisions

✔ Lazy loading

✔ Memory efficient

✔ Reusable package

✔ Config driven

✔ Artifact based workflow

✔ Notebook independence