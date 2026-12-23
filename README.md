# Knowledge-graph RAG for cancer research

Ask a question about lung or colorectal cancer research and get an answer with its sources.

Built by Sampreeth Kabadi at Indiana University (course L-675, Fall 2026).
**This page is a summary.** The code and data stay private to the university.

## The problem

No one can read every new cancer paper. Search finds words, but the same gene can go by five names, and a list of papers is not an answer.

## How it works

```mermaid
flowchart LR
  A["PubMed and PMC<br/>179K records, 2021 to 2026"] --> B["Tag<br/>BiomedBERT NER"]
  B --> C["Link<br/>MeSH and NCI Thesaurus"]
  C --> D["Connect<br/>relation classifier"]
  D --> E[("Knowledge graph")]
  A --> F[("Keyword index")]
  Q["Question"] --> R["Retrieve<br/>graph, BM25, MedCPT reranker"]
  E --> R
  F --> R
  R --> S["Answer<br/>LLM, with citations"]
  S --> V["Verify<br/>checks every citation"]
```

1. **Collect.** Papers come from PubMed and PMC, processed on IU's Big Red 200 supercomputer. Retracted papers are flagged and never used in an answer.
2. **Tag.** A model finds six things in the text: diseases, genes, chemicals, variants, procedures and anatomy.
3. **Link.** Each mention is matched to one concept in an ontology, so two names for one gene count as one thing.
4. **Connect.** A second model reads a sentence and decides how two concepts relate, using 12 relation types such as *treats* and *targets*.
5. **Answer.** The system picks evidence, writes an answer from that evidence only, and checks the citations.

## My part

I designed and built the system end to end: architecture, data collection, tagging, linking, relationships, retrieval and evaluation. I also wrote the shared data schema for the class project.

## Results

**Scale**

| | |
|---|---|
| Paper records | 179,037 (95,877 lung, 83,160 colorectal; a paper about both counts in each) |
| Paragraphs | 9.15 million |
| Mentions tagged | 53.4 million, of which about two-thirds link to a concept |

**Finding entities.** Strict F1 on public test sets that neither model was trained on:

| Test set | Mine | GLiNER-BioMed |
|---|---|---|
| BC5CDR (chemicals, diseases) | **0.776** | 0.692 |
| NCBI Disease | **0.714** | 0.667 |
| BioRED | **0.666** | 0.625 |
| tmVar3 (variants) | **0.470** | 0.457 |
| AnatEM (anatomy) | **0.365** | 0.350 |

On my own test set the two models tied. These are zero-shot scores, so don't compare them with models trained on each test set.

**Finding relationships.** Micro F1 on the same test split:

| Method | F1 |
|---|---|
| Keyword rules | 0.298 |
| My BiomedBERT classifier | **0.606** |

## What didn't work yet

- **Retrieval is the weak spot.** On 24 questions with a known source paper, the best setup had that paper in its top eight results 29% of the time.
- **The graph did not beat keyword search.** Adding graph concepts to the query made results worse. A reranker brought them back to about the same level.
- **The test sets are small, and LLMs made the labels.** One question is worth about 4 points. A person checked only 10 graded answers.

Fixing retrieval is what I'm researching next.

## Tools

Python, spaCy, BiomedBERT, MeSH, NCI Thesaurus, UMLS, BM25, MedCPT, Claude, Slurm

## Contact

Sampreeth Kabadi: [portfolio](https://sampreethkabadi.github.io), [LinkedIn](https://www.linkedin.com/in/sampreethkabadi/), samkabadi10@gmail.com

*A research project. Not medical advice.*
