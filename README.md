# Search Engine Spell Correction

A simple **spell-corrector for a search engine**, implemented from scratch in Python and based on the **Levenshtein (edit) distance**.

Given a user query, the program compares each word against a reference dictionary and suggests the closest valid word. If no word is close enough, it reports that the input was not found.

## Features

- **Levenshtein distance** computed with a dynamic-programming matrix (deletion, insertion, substitution).
- **Multi-word queries**: the input is split on whitespace and every word is corrected independently, then re-joined.
- **Maximum distance cap** (`max_distance`): suggestions are returned only when the edit distance is within the threshold; otherwise the input is reported as *not found*, avoiding nonsensical corrections.
- Fully documented with English docstrings and an explanatory Markdown section.

## Project structure

```
Project_Search_Engine_Correction/
├── Search_Engine_Correction.ipynb   # Notebook with the implementation and demo
└── README.md
```

## How it works

| Function | Purpose |
|----------|---------|
| `calculate_levenshtein(word1, word2)` | Returns the edit distance between two words. |
| `suggest_correction(query, dictionary, max_distance=2)` | Returns the closest dictionary word, or `None` if no word is within `max_distance`. |
| `main()` | Runs the demo over a list of example queries (single and multi-word). |

## Usage

Open the notebook and run all cells:

```bash
jupyter notebook Search_Engine_Correction.ipynb
```

### Example output

```
La query 'gatto' è già presente nel dizionario.
La correzione suggerita per 'gattto bagnatoo' è 'gatto bagnato'.
L'input inserito 'dasdsadasdasdas' non è stato trovato.
```

## Requirements

- Python 3.8+
- Jupyter Notebook (only to run the `.ipynb`); the core logic uses the standard library only.

## License

Released for educational purposes.

