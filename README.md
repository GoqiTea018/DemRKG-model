# DemRKG-model: baseline experiments

This branch (`baseline`) holds the baseline experiments for *ReKAT: Relationally Refined Knowledge-Augmented Transformer for Neurodegenerative Disease Diagnosis*. The models combine imaging, patient clinical records, and knowledge-graph information for four cohorts: ADNI, AIBL, NACC, and PPMI.

ReKAT, the DemRKGL and PrimeKGL pipelines, and the shared experiment runner are on the [`clinicalKG`](https://github.com/GoqiTea018/DemRKG-model/tree/clinicalKG) branch, the default branch of this repository. This `baseline` branch holds the models that ReKAT is compared against.

## 1. Overview

The branch has two- and three-modality diagnostic models (MM-Transformer, AlignMamba, CAMera) and knowledge-guided Transformer and Perceiver variants. One set of variants concatenates TransE embeddings. The others use one of three knowledge graphs:

- CustomKG, a privately built knowledge graph;
- DemRKG, the refined dementia-related subgraph, named `DemRKG` throughout the code and file names;
- PrimeKG, the public medical knowledge graph.

## 2. Repository layout

| Directory | Cohort |
| --- | --- |
| [ADNI/](ADNI/) | Alzheimer's Disease Neuroimaging Initiative |
| [AIBL/](AIBL/) | Australian Imaging, Biomarkers and Lifestyle |
| [NACC/](NACC/) | National Alzheimer's Coordinating Center |
| [PPMI/](PPMI/) | Parkinson's Progression Markers Initiative |

[SOTA/](SOTA/) contains the AlignMamba and CAMera reference implementations.

Each cohort directory has the same structure.

### Notebooks

Notebook names follow `<COHORT>_<N>modal_<VARIANT>.ipynb`. For ADNI:

| Notebook | Model |
| --- | --- |
| [ADNI_2modal.ipynb](ADNI/ADNI_2modal.ipynb) | Two modalities (EHR + MRI), MM-Transformer |
| [ADNI_3modal.ipynb](ADNI/ADNI_3modal.ipynb) | Three modalities (EHR + MRI + BM), MM-Transformer |
| [ADNI_3modal_TransE_KG.ipynb](ADNI/ADNI_3modal_TransE_KG.ipynb) | Three modalities with concatenated TransE knowledge embeddings |
| [ADNI_3modal_AlignMamba.ipynb](ADNI/ADNI_3modal_AlignMamba.ipynb) | AlignMamba |
| [ADNI_3modal_CAMera.ipynb](ADNI/ADNI_3modal_CAMera.ipynb) | CAMera |
| [ADNI_3modal_CustomKG.ipynb](ADNI/ADNI_3modal_CustomKG.ipynb) | Knowledge-guided model with CustomKG |
| [ADNI_3modal_DemRKG.ipynb](ADNI/ADNI_3modal_DemRKG.ipynb) | Knowledge-guided model with DemRKG |
| [ADNI_3modal_PrimeKG.ipynb](ADNI/ADNI_3modal_PrimeKG.ipynb) | Knowledge-guided model with PrimeKG |
| [ADNI_3modal_Perceiver+DemRKG.ipynb](ADNI/ADNI_3modal_Perceiver+DemRKG.ipynb) | Perceiver-based knowledge fusion with DemRKG |

AIBL, NACC, and PPMI provide the same variants as `<COHORT>_2modal.ipynb` and `<COHORT>_3modal_<VARIANT>.ipynb`. Older iterations are kept with a `-old` suffix in ADNI.

### Other files

| Content | Location |
| --- | --- |
| Clinical tables | ADNI: `ADNI.csv`, `AD.csv`, `mci.csv`, `normal.csv`. AIBL: `AIBL.csv`, `AD.csv`, `MCI.csv`, `NC.csv`. NACC: `NACC_ad.csv`, `NACC_mci.csv`, `NACC_normal.csv`. PPMI: `control.csv`, `PD1.csv`, `prodromal.csv`, `swedd.csv`. |
| Imaging data | NIfTI volumes in the cohort's MRI folders |
| `model1.py` | Image encoder, clinical feature encoder, multimodal fusion modules, and knowledge-guided layers for each cohort |
| Knowledge graphs | `<COHORT>/CustomKG/`, `<COHORT>/DemRKG/`, `<COHORT>/PrimeKG/` |

## 3. Knowledge graphs

| Directory | Contents |
| --- | --- |
| `CustomKG/` | `build-<COHORT>-CustomKG.ipynb` |
| `DemRKG/` | DemRKG construction: `Step1-Search-<COHORT>-DiseaseNames.ipynb`, `Step2-Search-<COHORT>-SeedNodes.ipynb`, `Step3-Build-<COHORT>-DemRKG.ipynb` |
| `PrimeKG/` | `Step3-Build-<COHORT>-PrimeKG.ipynb` |

Only notebooks and Python sources are versioned. Clinical tables, graph indices and triples, embeddings, and visualization outputs stay local. The `DemRKG/` directory was previously named `DementiaHKG/`, and its files were named `<COHORT>-DementiaHKG-*`. Stored notebook outputs that were produced before the renaming still show the earlier names.

[ADNI/ADNI-train-CustomKG.py](ADNI/ADNI-train-CustomKG.py) trains the ADNI CustomKG embeddings. The notebooks that merge and move cohort files and the scripts that draw the graph visualizations are kept locally and are not versioned.

## 4. Running the baselines

1. Select a cohort directory.
2. Place the clinical CSV files and MRI folders in it.
3. Open the cohort notebook for the model you need and run the cells in order.
4. To rebuild a knowledge graph or its embeddings, run the notebooks in the corresponding graph directory.

Some notebooks contain hard-coded local paths. Adjust them to your data location before running.

## 5. Environment

Python 3.8 or later, with PyTorch, nibabel, pandas, numpy, scikit-learn, and tqdm. Graph pretraining additionally requires the knowledge-graph embedding dependencies listed in [`clinicalKG/requirements.txt`](https://github.com/GoqiTea018/DemRKG-model/blob/clinicalKG/clinicalKG/requirements.txt).
