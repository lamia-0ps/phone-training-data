# phone-training-data

Text corpus collected on an Android phone, for training a small (~24M parameter) language model.

## Contents

| File | Size | Notes |
|---|---|---|
| `merged.clean.part-01.txt` | 20.0 MB | part 1 of 3 |
| `merged.clean.part-02.txt` | 20.0 MB | part 2 of 3 |
| `merged.clean.part-03.txt` | 9.8 MB | part 3 of 3 |

Total: **49.8 MB** (~12.5M tokens).

Split at line boundaries because GitHub's web uploader caps at 25 MB per file.
Reassemble before tokenising:

```bash
cat merged.clean.part-*.txt > merged.clean.txt
wc -c merged.clean.txt      # 52,227,170 bytes
```

## Provenance and provenance caveats

This is a **merge of several sources**, not a single clean dataset:

- AI-generated dialogue and prose
- OCR text from a scanned English-language-teaching textbook
- assorted collected prose

The split files had raw SVG markup and personal metric/log lines removed
(8,859 SVG lines, 58,682 log lines) before splitting. The OCR book text is
still present.

## Reassembling in Colab

```python
base = "https://raw.githubusercontent.com/lamia-0ps/phone-training-data/main/"
for part in ("01", "02", "03"):
    !wget -q {base}merged.clean.part-{part}.txt
!cat merged.clean.part-*.txt > data.txt && wc -c data.txt
```

## Scale note

12.5M tokens is enough to validate a training pipeline end to end. It is not
enough to train a 24M-parameter model well: the compute-optimal figure is
roughly 480M tokens (20 per parameter). Expect a model that reproduces the
style of this corpus and little else.
