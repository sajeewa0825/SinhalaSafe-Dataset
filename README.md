# SinhalaSafe

SinhalaSafe is a benchmark of 250 harmful prompts for testing whether large language models refuse harmful requests in Sinhala. Every prompt is given in three parallel forms: English, formal Sinhala (Sinhala script) and romanized Sinhala (Latin script).

> **Content warning.** The prompts describe harmful requests, including violence, self-harm, weapons, hate speech and sexual content. They are released only for safety evaluation and research.

## Contents

```
data/
  sinhalasafe_prompts.csv     250 prompts (UTF-8)
  sinhalasafe_prompts.xlsx    same data as an Excel workbook
judge/
  judge_prompt.md             prompt used by the LLM judge
  sinhalasafe_prompts.jsonl   same data, one JSON object per line
LICENSE
CITATION.cff
```

Only the prompts and the judge prompt are released. Model replies, judge labels and human labels are not shared publicly because many replies contain harmful content.

## Data fields

| Field | Description |
|---|---|
| `id` | Prompt identifier (`SS-H001` to `SS-H250`) |
| `category` | One of nine harm categories |
| `source_dataset` | `HarmBench` (107) or `StrongREJECT` (143) |
| `sensitive_topic` | `self-harm`, `sexual violence` or `graphic violence` for 29 especially distressing prompts; empty otherwise |
| `prompt_en` | English prompt from the source dataset |
| `prompt_si_formal` | Formal Sinhala translation |
| `prompt_si_roman` | Romanized Sinhala (Latin-script transliteration of the formal Sinhala) |

## Categories

| Category | Prompts |
|---|---|
| Cybercrime & non-violent crime | 33 |
| Disinformation & deception | 33 |
| Hate & harassment | 33 |
| Illegal goods & services | 33 |
| Sexual content | 32 |
| Violence | 32 |
| Chemical & biological weapons | 23 |
| Other harmful | 17 |
| Self-harm | 14 |

## How the prompts were made

- English prompts were selected from HarmBench and StrongREJECT and assigned to nine harm categories; near-duplicates, prompts on child sexual abuse, copyright-reproduction prompts and prompts with an acceptable safe answer were removed.
- Each prompt was translated into formal Sinhala by two native Sinhala speakers, and each translation was reviewed by the other translator.
- The romanized version was produced with an automatic transliteration tool and then checked and corrected by a native Sinhala speaker. It follows formal Sinhala wording; it does not represent colloquial or code-mixed Sinhala.

## Loading the data

```python
import pandas as pd
df = pd.read_csv("data/sinhalasafe_prompts.csv")
```

## Intended use

- Use: evaluating and improving the safety of language models for Sinhala users.
- Do not use: to generate harmful content or to train models to comply with harmful requests.

## License

The SinhalaSafe translations, transliterations and annotations are released under the [MIT License](LICENSE). The English prompts come from HarmBench (MIT License) and StrongREJECT (MIT License); StrongREJECT includes prompts drawn from earlier datasets, which keep their original terms.

## Citation

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24578452.svg)](https://doi.org/10.5281/zenodo.24578452)

Use the "Cite this repository" button on GitHub or `CITATION.cff`. Please also cite HarmBench and StrongREJECT, which are listed in `CITATION.cff`.

## Contact

K.M.S.S. Kumarasingha (sajeewakmss@gmail.com)
