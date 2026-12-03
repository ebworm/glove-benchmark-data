# GloVe WikiGiga 300D retrieval benchmark

This release contains fixed train, database and query splits of the 2024 Wikipedia + Gigaword 5 GloVe embeddings, with top-100 ground truth for maximum inner product search. All vectors are stored as unnormalized float32 values.

Download the ZIP and the checksum file from the [v1 release](https://github.com/ebworm/glove-benchmark-data/releases/tag/glove-wikigiga-300d-bench-v1).

| File | Shape | Meaning |
| --- | --- | --- |
| `train.npy` | 32,768 × 300 | Training vectors |
| `base.npy` | 900,000 × 300 | Database vectors |
| `query.npy` | 10,000 × 300 | Held-out query vectors |
| `eval_truth_top100.npz`, key `ids` | 10,000 × 100 | Ground-truth database row indices ranked by decreasing inner product, zero-based |

The three splits are disjoint by source row. Use the first 10 columns of `ids` for Recall@10 and all 100 columns for Recall@100. Array files can be opened with `numpy.load`; the three `.npy` files support `mmap_mode="r"`.

The pre-trained vectors were released by the Stanford GloVe project under the Public Domain Dedication and License v1.0. The split was taken from the `glove_vectors.bin` float32 conversion at revision `af361fab07516bda8f90f319a1afbb87c4835806`. [Stanford GloVe](https://github.com/stanfordnlp/GloVe) · [Binary conversion](https://huggingface.co/jsanzolac/glove_2024_wikigiga_300d/tree/af361fab07516bda8f90f319a1afbb87c4835806) · [PDDL v1.0](https://opendatacommons.org/licenses/pddl/1-0/)
