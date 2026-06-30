<div align="center">

# 🧬 Byte-Pair Encoding Tokenizer
### *A fast, exact, byte-preserving BPE trainer & tokenizer — built from scratch in pure Python.*

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Stdlib Only](https://img.shields.io/badge/Dependencies-Zero-2ea44f?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Stable-blue?style=for-the-badge)

[![Email](https://img.shields.io/badge/Email-preetkaur23%40iitk.ac.in-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:preetkaur23@iitk.ac.in)

</div>

<br>

> Most BPE write-ups stop at "merge the most frequent pair." This one goes further: every byte of the original text — spaces, newlines, Unicode, the works — survives the round trip from raw text → tokens → raw text again, byte for byte.

This repository implements a **production-minded Byte-Pair Encoding (BPE)** trainer and tokenizer from first principles, with no external dependencies — just clean, optimized, pure-Python data structures.

<br>

## ✨ Why this implementation is different

<table>
<tr>
<td width="40">🔒</td>
<td><b>Exact byte preservation</b> — whitespace, newlines, and Unicode are encoded byte-by-byte and reproduced exactly on detokenization. No lossy normalization, ever.</td>
</tr>
<tr>
<td>⚡</td>
<td><b>Priority-queue merge selection</b> — a single heap tracks every adjacent candidate pair; after each merge, only the local neighbors are re-evaluated instead of rescanning the whole corpus.</td>
</tr>
<tr>
<td>🔗</td>
<td><b>Linked-list word representation</b> — each unique word is stored as a <code>WordSymbolList</code> (array of nodes with <code>prev</code>/<code>next</code> pointers + an <code>alive</code> flag), so merges stay local and cheap.</td>
</tr>
<tr>
<td>♻️</td>
<td><b>In-place merging</b> — the left node absorbs the right node, which is marked dead instead of reallocated, keeping memory churn low.</td>
</tr>
<tr>
<td>🎯</td>
<td><b>Deterministic, reproducible merges</b> — lexicographic tie-breaking on token-id composition means the same corpus always trains to the same merge list.</td>
</tr>
<tr>
<td>🔢</td>
<td><b>Integer-centric core</b> — hot loops operate on integer token ids with memoized string/byte conversions, minimizing Python-level overhead.</td>
</tr>
</table>

<br>

## 🚀 Quick Start

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>

python bpe_tokenizer.py \
    --train sample_text.txt \
    --input sample_text.txt \
    --vocab_size 5000 \
    --progress
```

No `pip install` required — the entire trainer runs on the Python standard library (`argparse`, `collections`, `heapq`, `time`, `gc`, `sys`, `re`, `typing`).

<br>

## 🛠️ CLI Reference

| Flag | Required | Description |
|---|---|---|
| `--train` | ✅ | Path to the training corpus (UTF-8 text file) |
| `--input` | ✅ | Path to the file you want to tokenize |
| `--vocab_size` | ✅ | Target vocabulary size (includes 4 reserved + 256 byte + 2 boundary tokens) |
| `--score_method` | ❌ | `freq` (default, word-frequency scoring) or `length` (heuristic scoring by merged-symbol length) |
| `--progress` | ❌ | Print periodic training progress (rate, ETA, last merge) to stderr |
| `--workers` | ❌ | Reserved for future parallelism (not currently used for heavy parallel work) |

**Outputs**, written next to the script:

```
<rollno>_assignment2_bpe_vocab<vocab_size>.txt   →  final vocabulary, one token per line
<rollno>_assignment2_bpe_tokens.txt              →  tokenized output for --input
<rollno>_assignment2_bpe_detokenized.txt         →  reconstructed text (should byte-match the input)
```

<br>

## 🧠 How It Works

```
1. Read the training corpus and compute word frequencies.
2. Build a WordSymbolList per unique word: [BOS] + UTF-8 bytes + [EOS].
3. Push every adjacent symbol pair into a max-priority heap (scored by freq or length).
4. Loop:
      pop the best-scoring pair → validate it's still live → merge in place
      record the merge in merge_order
      re-insert only the new local neighbor pairs created by the merge
   until vocab_size is reached or the heap is empty.
5. To tokenize new text: split into word / whitespace segments via regex,
   apply learned merge rules to each word, and append whitespace as raw bytes.
6. To detokenize: walk each token id back through merge_order recursively
   to recover its original UTF-8 bytes, then concatenate and decode.
```

This design means tokenization is **O(merges applied)** per word rather than re-scanning the whole vocabulary, and detokenization is always exact because whitespace was never merged into the BPE vocabulary in the first place.

<br>

## 🧬 Token ID Layout

| Range | Meaning |
|---|---|
| `0 – 3` | Reserved tokens: `<pad>`, `<unk>`, `<s>`, `</s>` |
| `4 – 259` | Raw byte values (`0x00`–`0xFF`) |
| `260` | `▁` — beginning-of-word marker (BOS) |
| `261` | `</w>` — end-of-word marker (EOS) |
| `262+` | Learned merges, in training order |

<br>

## ⚖️ Scoring Modes

- **`freq` (default)** — candidate pairs are scored by the frequency of the word they belong to, favoring merges that compress the most common patterns first (the classic BPE objective).
- **`length`** — a heuristic that scores pairs by the combined size of the merged symbol, useful for experimenting with longer-subword-first merge strategies.

<br>

## 📈 Performance Notes

After the optimizations above (priority heap + linked-list locality + in-place merging), the trainer handles a **~25 MB corpus in under a minute** on typical development hardware. Actual runtime will vary with CPU, memory, and OS — if you benchmark on your own machine, consider adding a `benchmarks/` folder with your specs and reproduction commands.

<br>

## 📂 Repository Structure

```
.
├── bpe_tokenizer.py     # Trainer + tokenizer + CLI (single-file implementation)
├── sample_text.txt      # Example multilingual corpus for a quick test run
├── requirements.txt     # No external dependencies — stdlib only
├── LICENSE
└── README.md
```

<br>

## 🧪 Try It Yourself

```python
from bpe_tokenizer import load_training_data, train_bpe_tokenizer, tokenize, detokenize

text = load_training_data("sample_text.txt")
vocab, tokenizer = train_bpe_tokenizer(text, vocab_size=2000, score_method="freq")

ids = tokenize("नमस्ते दुनिया", tokenizer)
restored = detokenize(ids, tokenizer)

assert restored == "नमस्ते दुनिया"   # exact, byte-for-byte round trip ✅
```

<br>

---

<div align="center">

**Preet Kaur**
📧 [preetkaur23@iitk.ac.in](mailto:preetkaur23@iitk.ac.in)

*Built byte by byte, merge by merge.*

</div>
