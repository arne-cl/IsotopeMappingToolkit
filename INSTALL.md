# Installation & Setup Guide

## Prerequisites

### Python Virtual Environment

A Python venv is already set up at `venv/`. Activate it:

```bash
source venv/bin/activate
```

Or run scripts directly with the venv's Python:

```bash
./venv/bin/python3 script.py
```

### Required Python Packages

The venv already contains most dependencies. The following were missing and had to be installed:

```bash
./venv/bin/pip install beautifulsoup4 lxml    # SBML/XML parsing
./venv/bin/pip install pyvis                  # (optional) HTML visualization in step 4
./venv/bin/pip install ruff                   # (optional) code formatting
```

**Pre-installed in the venv:** rdkit, rxnmapper, networkx, torch, transformers, numpy

## MetaNetX Database

The `metanetx/` directory contains the MetaNetX v4.4 TSV files needed for reaction-to-SMILES conversion:

- `chem_prop.tsv` — compound properties (names, SMILES)
- `chem_depr.tsv` — deprecated compound mappings
- `reac_prop.tsv` — reaction properties (equations, EC numbers)
- `reac_xref.tsv` — cross-references (BiGG reaction IDs → MetaNetX IDs)
- `reac_depr.tsv` — deprecated reaction mappings
- `chem_xref.tsv` — cross-references (needed by `01_xml_to_smiles_via_bigg_reactions.py`)

### Hurdle: Missing `chem_xref.tsv`

This file was **not included** in the original extraction from `metanetx_4.4.tar.gz`. It needs to be downloaded separately:

```bash
curl -sL "https://www.metanetx.org/cgi-bin/mnxget/mnxref/chem_xref.tsv" \
  -o metanetx/chem_xref.tsv
```

> **Note:** The downloaded `chem_xref.tsv` may reference compounds not present in the older `chem_prop.tsv` (version mismatch). This causes `KeyError` when using `01_xml_to_smiles_via_bigg_reactions.py`. The main pipeline (`01_bigg_to_smiles_reactions.py`) does not use this file and is not affected.

## SBML Dataset: iML1515

The iML1515 *E. coli* metabolic model is located at:

```
/home/arne/repos/atnlib/data/BiGG/iML1515.xml.gz
```

It must be decompressed (a decompressed copy `iML1515.xml` already exists alongside it):

```bash
gunzip -k /home/arne/repos/atnlib/data/BiGG/iML1515.xml.gz
```

The file is SBML Level 3, Version 1 with FBCv2. It contains **2,712 reactions** and ~1,600 metabolites.

## Pipeline Execution

The full pipeline converts an SBML model to an Atomic Transition Network (ATN).

### Step 1: Convert SBML Reactions to SMILES

Two alternative scripts are available:

#### Option A: Via BiGG Cross-References (Recommended)

```bash
./venv/bin/python3 01_bigg_to_smiles_reactions.py \
  /home/arne/repos/atnlib/data/BiGG/iML1515.xml \
  output/iML1515_smiles.txt
```

- Matches reactions by BiGG ID in `reac_xref.tsv`
- Uses MetaNetX compound DB for SMILES
- **Result:** ~2,396 of 2,712 reactions converted (316 missing from MetaNetX)

#### Option B: Via XML Annotations

```bash
./venv/bin/python3 01_xml_to_smiles_via_bigg_reactions.py \
  /home/arne/repos/atnlib/data/BiGG/iML1515.xml \
  output/iML1515_smiles_via_xml.txt
```

- Uses inline `rdf:resource` annotations in the SBML to map compounds
- Requires `chem_xref.tsv`

> **Hurdle:** Some annotations (e.g., `envipath`) have >2 URL path components, causing a `ValueError`. Fixed by changing `len(resource_split) > 1` to `== 2` at line 97, which skips unrecognized annotation formats.

> **Hurdle:** May fail with `KeyError` for compounds in `chem_xref.tsv` that don't exist in the local `chem_prop.tsv` due to version mismatch.

### Step 2: Atom Mapping with RXNMapper

```bash
./venv/bin/python3 02_atommap_smiles_reactions.py \
  output/iML1515_smiles.txt \
  output/iML1515_mapped.txt
```

**Hurdle: 512-token limit.** RXNMapper uses an ALBERT model with `max_position_embeddings=512`. Reactions exceeding this token count raise `ValueError`. The script was modified to catch both `RuntimeError` and `ValueError` and skip those reactions. Of 2,396 input reactions, ~60 were skipped.

**Hurdle: RXNMapper reloaded per reaction.** The original script created a new `RXNMapper()` instance inside the loop for every reaction, loading the model from disk each time. Fixed by moving the instantiation outside the loop.

**Result:** ~2,336 reactions successfully mapped.

### Step 3: Generate Undirected ATN

```bash
./venv/bin/python3 03_generate_ATN.py \
  output/iML1515_mapped.txt \
  output/iML1515_atn.gml
```

Generates an undirected ATN as GML (~10 MB for iML1515). Also produces `output/iML1515_atn.gml.ckey` with compound ID mappings. The pyvis drawing code is commented out in this script.

**Hurdle:** Compartment-change reactions (same educts and products) are skipped to avoid self-loops in the ATN.

### Step 4: Generate Directed ATN (with Visualization)

```bash
./venv/bin/python3 04_generate_ATN_directed.py \
  output/iML1515_mapped.txt \
  output/iML1515_atn_directed.gml \
  output/Molecule_Graphs
```

Generates a directed ATN GML file and produces two kinds of pyvis HTML visualizations:

1. **`Molecule_Graphs/full_ATN.html`** — the complete Atomic Transition Network: every atom in every compound is a node, edges are colored by type (red = reaction, green = symmetry, black = chemical bond, blue = hydrogen transitions). Reaction edges show direction arrows.

2. **`Molecule_Graphs/<compound>.html`** (~978 files) — one per unique compound, showing its molecular graph with symmetry edges (green) between automorphic atoms.

**Hurdle:** Compound names containing `/` (e.g., `PE(0:0/14:0)`) caused `FileNotFoundError` when used as filenames. Fixed by sanitizing names: `name.replace('/', '_').replace(':', '_').replace(' ', '_')`.

## Output Summary (iML1515)

| File | Size | Description |
|------|------|-------------|
| `output/iML1515_smiles.txt` | ~2.5 MB | SMILES reactions from step 1 |
| `output/iML1515_mapped.txt` | ~6.5 MB | RXNMapper-mapped SMILES (step 2) |
| `output/iML1515_atn.gml` | ~10 MB | Undirected ATN (step 3) |
| `output/iML1515_atn.gml.ckey` | ~220 KB | Compound ID key |
| `output/iML1515_atn_directed.gml` | ~9 MB | Directed ATN (step 4) |
| `output/Molecule_Graphs/` | — | ~978 HTML molecule visualizations |

## Known Issues & Limitations

1. **RXNMapper 512-token limit:** Long reactions (typically membrane transport with large CoA/lipid molecules) are silently skipped.
2. **MetaNetX DB version:** The local files are v4.4 (from silo tarball) which may not cover all BiGG compounds.
3. **Memory/performance:** Step 2 (RXNMapper) and step 4 (directed ATN with pyvis) are compute-intensive. RXNMapper uses GPU if available.
