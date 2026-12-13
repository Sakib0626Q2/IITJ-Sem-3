
# DBMS Assignment — toyDB (PF & AM Layers)

## Overview

This submission covers the three assignment tasks on top of the **toyDB** architecture (Paged File / PF layer and Access Method / AM $B^{+}$ tree layer)[cite: 2, 3]:

1. **Page Buffering (PF Layer):** Configurable buffer pool size, per-file LRU and MRU replacement policies, dirty-page tracking, and read/write access + logical/physical I/O statistics across read/write query mixtures, plotted in `task1_lru_mixtures.png` and `task1_mru_mixtures.png`[cite: 3, 18].
2. **Slotted-Page Structure:** Variable-length student record storage supporting insertion, deletion, and sequential scanning, compared against static (fixed-length) record management across multiple maximum record lengths[cite: 3, 19].
3. **Index Construction (AM Layer):** Comparison of single-operation index construction, incremental one-by-one insertion, and bottom-up bulk-loading for pre-sorted `roll-no` keys in terms of build time, page accesses, and sample query performance[cite: 3, 20].

## Files

- `Assignment IDB MD Sakib B24BS2200.ipynb`: Notebook containing the implementations, tables, and test runs for Tasks 1–3[cite: 3, 18, 19, 20].
- `task1_lru_mixtures.png` & `task1_mru_mixtures.png`: Read/write mixture graphs generated for Task 1[cite: 3, 18].
- `toydb/` & `data/`: Original toyDB source hierarchy (`pflayer`, `amlayer`, `pf.ps`, `am.ps`) and assignment datasets[cite: 2, 8, 9, 10, 18].

## How to Run

1. Open `Assignment IDB MD Sakib B24BS2200.ipynb` in VS Code or Jupyter Notebook[cite: 18, 20].
2. Select a Python 3 environment with `pandas` and `matplotlib` installed[cite: 18, 19].
3. Run all cells top-to-bottom (`Run All`) to reproduce the statistics, comparison tables, and graphs[cite: 3, 18, 19, 20].
