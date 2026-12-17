**Sci-OG: An AI Methodology for Generating Ontologies from Computer Science Corpora**  
by *Alessia Pisu, Livio Pompianu, Francesco Osborne, Diego Reforgiato Recupero, Daniele Riboni, Angelo Salatino*

## Abstract
Research topic ontologies are fundamental tools for organizing and navigating the scientific landscape, but their construction and maintenance rely heavily on expert curation, a process that is time-consuming, costly and difficult to scale. While Large Language Models (LLMs) have revolutionized text processing, they cannot fully replace domain experts, whose judgment remains essential for ensuring conceptual coherence and structural consistency. Rather than replacing expert curation, what is needed is a methodology that can support and accelerate it.

To address this, we present **Sci-OG**, a semi-automated three-stage methodology designed to assist experts in constructing and updating research topic ontologies from large scientific corpora. The approach comprises:
1. Topic Discovery, extracting potential topics from research papers;
2. Relationship Classification, determining semantic relationships between topic pairs; and
3. Ontology Construction, refining and organizing topics into a structured ontology.

In a manually evaluated sample, nearly three quarters of the topics it discovers and experts validate are not yet part of the Computer Science Ontology (CSO). We also construct a gold-standard dataset of 21,649 manually validated semantic triples. Our hybrid classifier reaches F1 = 0.960, outperforming fine-tuned SciBERT (0.954) and zero-shot, few-shot and fine-tuned LLM baselines; its advantage is consistent under nested cross-validation, with about a quarter fewer missed and spurious relations.
A cybersecurity case study demonstrates the practical utility of Sci-OG and its integration into CSO, showing how the methodology focuses expert effort on validation and refinement rather than exhaustive manual construction. We release the benchmark, evaluation data, and trained models.


## About
**Sci-OG** (Scientific Ontology Generator) is a modular AI pipeline for the semi-automatic generation of ontologies of research topics from large-scale corpora of scientific literature.

It was developed to address the limitations of manual curation in existing taxonomies, offering a scalable and updateable solution based on modern NLP techniques.
![Sci-OG Pipeline Overview](images/Sci-OG_overview.png)

The pipeline follows a three-stage architecture:

1. **Topic Discovery**  
   - Extracts candidate research topics using a fine-tuned BERT-based Named Entity Recognition (NER) model.
   - Operates on paper titles and abstracts to ensure scalability and generalizability.
   - Produces a list of topic mentions with occurrence and co-occurrence statistics.

2. **Relationship Classification**  
   - Classifies pairs of topics into semantic relations: `supertopic`, `subtopic`, `same-as`, or `other`.
   - Uses a hybrid method that combines:
     - A fine-tuned encoder-based model (SciBERT)
     - Statistical features from literature metadata (e.g., co-occurrence, subsumption score)
   - Trained and evaluated on a dedicated benchmark (CSO-21K).

3. **Ontology Construction**  
   - Aggregates classified relations into a structured, hierarchical ontology.
   - Resolves inconsistencies (e.g. loop detection, symmetry violations).
   - Optionally integrates expert feedback for final refinement.

## Repository structure
```
├── CSO_21K_benchmark.csv                        # 21,649 topic pairs, listed by split: training (15,154), test (4,329), validation (2,166)
├── evaluation/
│   ├── CSO_21K_features.csv                     # corpus features and SciBERT probabilities for each pair of the benchmark
│   ├── evaluation_experiments_f1.csv            # accuracy and F1 on the test set
│   └── evaluation_experiments_prec_recall.csv   # precision and recall on the test set
└── images/
```


The models are available at the following link: [10.5281/zenodo.16980137](https://doi.org/10.5281/zenodo.16980137)
