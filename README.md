# CAR: Cascade-Augmented Retrieval for Low-Resource Machine Translation

A retrieval-augmented translation system for severely under-resourced languages, demonstrated on English–Lakota
translation.

## Demo

**Live Demo:** [https://wordspring.org/translator](https://wordspring.org/translator)

**Demo Video:**
[![CAR Demo Video](interface.png)](https://drive.google.com/file/d/1DUJrdaJu9r67qycBn8IIRP3_5vFsHfP7/view?usp=drive_link)

## Overview

CAR (Cascade-Augmented Retrieval) improves machine translation for low-resource languages by augmenting large language
model generation with structured retrieval from heterogeneous reference corpora. The system addresses the challenge of
translating languages like Lakota, which have rich morphology, flexible word order, and limited parallel data.

### Key Features

- **No training required** – Uses retrieval-augmented prompting instead of fine-tuning
- **Multi-channel retrieval** – Combines semantic embeddings with lexical matching
- **Transparent** – Users can inspect retrieved evidence informing translations
- **Fast** – End-to-end translation in under 0.4 seconds

## System Architecture

CAR processes translations through a four-stage cascade:

1. **Normalization** – Unifies orthographic variants (diacritics, digraphs, ASCII approximations)
2. **Multi-Channel Retrieval** – Retrieves candidates via LaBSE embeddings (FAISS) and lexical matching
3. **Reranking** – Scores candidates by semantic, lexical, structural, and synonym-based criteria
4. **Structural Prompting** – Formats evidence with language-specific cues for LLM generation

![System Architecture](architecture.png)

## Results

Evaluated on a held-out test set of ~620 Lakota–English pairs:

| System           | BLEU     | chrF     | BERTScore |
|------------------|----------|----------|-----------|
| **EN→LKT**       |          |          |           |
| Direct Prompting | 4.6      | 27.1     | 0.84      |
| Retrieval-Only   | 6.1      | 29.0     | 0.93      |
| CAR (Full)       | **9.3**  | **32.5** | **0.94**  |
| **LKT→EN**       |          |          |           |
| Direct Prompting | 11.2     | 41.3     | 0.88      |
| Retrieval-Only   | 12.7     | 43.0     | 0.92      |
| CAR (Full)       | **15.0** | **46.1** | **0.93**  |

## Citation

If you use this work, please cite:

```bibtex
@inproceedings{jia2026car,
  title={CAR: A Cascade-Augmented Retrieval System for Low-Resource Machine Translation},
  author={Jia, Leqi},
  booktitle={Proceedings of the 2026 Conference of the European Chapter of the Association for Computational Linguistics: System Demonstrations},
  year={2026}
}
```

## Acknowledgements

We thank the Lakota speakers and community members who provided guidance, corrections, and valuable discussion
throughout the development of this work. Their insights into usage, morphosyntax, and variation were essential in
shaping the design of the retrieval memory and the interpretation of system outputs. We also acknowledge the publicly
accessible dictionaries, educational materials, and linguistic descriptions that made this project possible.

We also acknowledge the Wordspring Initiative, a nonprofit effort aimed at developing accessible language technologies
for Indigenous communities, within which an early prototype of this system was deployed for community feedback.

## License

This project is available for non-commercial research and educational use.
