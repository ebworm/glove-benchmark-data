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

### Rebuild from the original float32 file

If you already have `glove_vectors.bin`, download the [small offline split kit](https://github.com/ebworm/glove-benchmark-data/releases/download/glove-wikigiga-300d-bench-v1/glove-offline-split-v1.zip). It includes the source row IDs and the precomputed query ground truth. With Python 3 and NumPy installed, run the following in the directory containing the two downloads.

```sh
unzip -q glove-offline-split-v1.zip -d glove-kit
python3 glove-kit/rebuild_glove.py glove_vectors.bin data
```

The script checks the original binary and the reconstructed files against pinned SHA-256 hashes. The expected original file is 1,549,376,400 bytes. [Original binary](https://huggingface.co/jsanzolac/glove_2024_wikigiga_300d/resolve/af361fab07516bda8f90f319a1afbb87c4835806/glove_vectors.bin?download=true) · [HF Mirror](https://hf-mirror.com/jsanzolac/glove_2024_wikigiga_300d/resolve/af361fab07516bda8f90f319a1afbb87c4835806/glove_vectors.bin?download=true)

The pre-trained vectors were released by the Stanford GloVe project under the Public Domain Dedication and License v1.0. The split was taken from the `glove_vectors.bin` float32 conversion at revision `af361fab07516bda8f90f319a1afbb87c4835806`. [Stanford GloVe](https://github.com/stanfordnlp/GloVe) · [Binary conversion](https://huggingface.co/jsanzolac/glove_2024_wikigiga_300d/tree/af361fab07516bda8f90f319a1afbb87c4835806) · [PDDL v1.0](https://opendatacommons.org/licenses/pddl/1-0/)
