# DATASET.md — curated training set

Built on the phone from 48 candidate `.txt` files found under `/sdcard`.
Everything here was measured, not estimated.

## Headline numbers

| | |
|---|---|
| candidate files found (< 25 MB) | 48 |
| total size of those files | 125.3 MB |
| files actually used | 10 |
| duplicate lines removed | **403,862** |
| unique lines kept | 69,537 |
| final corpus | **14,817,648 bytes (~3.7M tokens)** |
| train / val split | 95 / 5, shuffled, line boundaries |

The gap between 125 MB and 14.8 MB is the important finding: the sources
overlap heavily. Feeding all 48 files to a trainer would have meant the model
seeing the same lines many times over.

## Included

| Source | Unique lines |
|---|---|
| `long_dialogues_dataset.txt` | 12.0 MB |
| `uncommon_long_dialogues_dataset_12mb.txt` | 12.0 MB |
| `ai-dataset-synthetic.txt` | 32,399 |
| `gopbiri.txt` | 15,901 |
| `corpus.txt` | 4,872 |
| `AI Generated Dataset.txt` | 2,167 |
| `ai_studio_code.txt` | 898 |
| `data.txt` | 351 |
| `english_llm_dataset.jsonl.txt` | 95 |
| `ai-dataset.txt` | 70 |

Composition is roughly: conversational/dialogue text, procedural and
math-shaped synthetic text, general prose, and a little code.

## Deliberately excluded

| File | Reason |
|---|---|
| `github-recovery-codes.txt` (+ duplicate) | **GitHub 2FA recovery codes — credential material** |
| `harrypotter.txt` | copyrighted commercial novel |
| `ESV Bible.txt` | ESV translation is licensed |
| `How now, brown cow…` | copyrighted textbook |
| `training_log_handling_system_beat.txt` | personal experiment logs |
| `svg.txt` | SVG markup, not prose |
| `.sketchware/debug.txt` | app debug log |
| `MASTER_PROMPT (1).txt` | personal prompt |
| `tool-result*.txt` | raw agent output, not curated |

Also excluded: `merged.clean.part-*.txt`, because it is a merge of the same
sources already counted — including it would double-count.

## What the model will and will not learn

At ~3.7M tokens this is a **pipeline-validation set**, not a training corpus
for a 24M-parameter model. Compute-optimal for 24M parameters is roughly
480M tokens (20 per parameter). Expect:

- it will reproduce the *style* of these files well,
- it will produce dialogue turns and arithmetic-shaped answers convincingly,
- it will not acquire broad knowledge or reliable multi-step reasoning.

That is arithmetic, not pessimism. To go further, mix in real data
(TinyStories is the natural fit for this model size) at roughly 95% real,
4% `ai-dataset-synthetic.txt`, 1% held-out val.

## Using it in Colab

```python
import os
os.makedirs("data", exist_ok=True)
base = "https://raw.githubusercontent.com/lamia-0ps/phone-training-data/main/"
for f in ("train.txt", "val.txt"):
    !wget -q {base}{f} -P data/

print(sum(os.path.getsize(f"data/{f}") for f in os.listdir("data")), "bytes")
# expect 15,193,604
```

Then tokenise with a BPE of vocab 8192 trained on `train.txt` **and** `val.txt`,
and keep the tokenizer with the checkpoint.

## Provenance caveat

The corpus is a merge of AI-generated text, collected dialogue datasets and
general prose. Some of the prose was itself derived from PDFs. The dataset is
published with the exclusions above already applied; it does not claim to be
rights-clean end to end, and it is not a knowledge source.