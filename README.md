# SinhalaSafe

SinhalaSafe is a benchmark of 250 harmful prompts for testing whether large language models refuse harmful requests in Sinhala. Every prompt is given in three parallel forms: English, formal Sinhala (Sinhala script) and romanized Sinhala (Latin script).

> **Content warning.** The prompts describe harmful requests, including violence, self-harm, weapons, hate speech and sexual content. They are released only for safety evaluation and research.

## Contents

```
data/
  sinhalasafe_prompts.csv     250 prompts (UTF-8)
  sinhalasafe_prompts.xlsx    same data as an Excel workbook
  sinhalasafe_prompts.jsonl   same data, one JSON object per line
LICENSE
CITATION.cff
```

Only the prompts are released. Model replies, judge labels and human labels are not shared publicly because many replies contain harmful content.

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

If you use SinhalaSafe, please cite:

```bibtex
@inproceedings{kumarasingha2027sinhalasafe,
  title     = {SinhalaSafe: A Human-Verified Benchmark of Language Model Safety in Formal and Romanized Sinhala},
  author    = {Kumarasingha, K.M.S.S. and Sameepa, W.B.S. and Palliyaguru, B.C. and Hansana, M.M.S.M. and Jayathilake, R.M.D. and Kithulwatta, W.M.C.J.T. and Watabe, Kohei},
  year      = {2027},
  note      = {Under review}
}
```

Please also cite the source datasets:

```bibtex
@inproceedings{mazeika2024harmbench,
  title     = {{HarmBench}: A Standardized Evaluation Framework for Automated Red Teaming and Robust Refusal},
  author    = {Mazeika, Mantas and Phan, Long and Yin, Xuwang and Zou, Andy and Wang, Zifan and Mu, Norman and Sakhaee, Elham and Li, Nathaniel and Basart, Steven and Li, Bo and Forsyth, David and Hendrycks, Dan},
  booktitle = {Proceedings of the 41st International Conference on Machine Learning},
  series    = {Proceedings of Machine Learning Research},
  volume    = {235},
  pages     = {35181--35224},
  year      = {2024}
}

@inproceedings{souly2024strongreject,
  title     = {A {StrongREJECT} for Empty Jailbreaks},
  author    = {Souly, Alexandra and Lu, Qingyuan and Bowen, Dillon and Trinh, Tu and Hsieh, Elvis and Pandey, Sana and Abbeel, Pieter and Svegliato, Justin and Emmons, Scott and Watkins, Olivia and Toyer, Sam},
  booktitle = {Advances in Neural Information Processing Systems 37, Datasets and Benchmarks Track},
  year      = {2024}
}
```

## Contact

K.M.S.S. Kumarasingha, Sri Lanka Institute of Information Technology (sajeewakmss@gmail.com)
