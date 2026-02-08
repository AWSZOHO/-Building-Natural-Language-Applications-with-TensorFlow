# CLAUDE.md

## Project Overview

Educational repository for the Packt book **"Building Natural Language Applications with TensorFlow"** (2018). Contains code examples demonstrating chatbot construction using TensorFlow 1.x sequence-to-sequence models with attention, trained on the Cornell Movie Dialogs Corpus.

**License:** MIT (Packt, 2018)

## Repository Structure

```
├── Section 2/          # Data preprocessing & partial chatbot implementation
│   ├── chatbot.py
│   ├── cornell_movie_dialogs_corpus.zip
│   ├── movie_lines.txt
│   └── movie_conversations.txt
├── Section 3/          # Complete seq2seq chatbot with filtering
│   ├── chatbot_code.py
│   ├── cornell_movie_dialogs_corpus.zip
│   ├── movie_lines.txt
│   └── movie_conversations.txt
├── Section 4/          # Identical to Section 3
├── Section 5/          # Identical to Section 3
├── LICENSE
└── README.md
```

- **Section 2**: Partial implementation — data loading and preprocessing only (162 lines)
- **Sections 3–5**: Full implementation — preprocessing, model, training, and inference (474 lines each, identical code)

## Technology Stack

- **Language:** Python
- **Framework:** TensorFlow 1.x (uses deprecated `tf.contrib` APIs — not compatible with TF 2.x without migration)
- **Libraries:** NumPy, Python stdlib (`re`, `time`)
- **Dataset:** Cornell Movie Dialogs Corpus (~305K lines, ~83K conversations)

## Code Architecture

Each complete script (Sections 3–5) follows this structure:

1. **Data Preprocessing** — Load corpus, create Q&A pairs, clean text (lowercase, expand contractions, strip punctuation), build vocabulary mappings, filter by sentence length (2–25 words)
2. **Model Definition** — Seq2Seq with bidirectional LSTM encoder, attention-based decoder (`tf.contrib.seq2seq`), dropout wrapper
3. **Training Loop** — Adam optimizer, mini-batch training with padding, validation loss tracking, early stopping, checkpoint saving
4. **Inference** — Load checkpoint, interactive conversation loop

Key functions: `clean_text()`, `model_inputs()`, `encoder_rnn()`, `decoder_rnn()`, `decode_training_set()`, `decode_test_set()`, `seq2seq_model()`

## Running the Code

Scripts are standalone — run directly with Python:

```bash
python "Section 3/chatbot_code.py"
```

Requires TensorFlow 1.x environment. The `tf.contrib` module was removed in TensorFlow 2.0.

## Development Notes

### No Build System or Package Manager
- No `requirements.txt`, `setup.py`, or `pyproject.toml`
- Implicit dependencies: `tensorflow<2.0`, `numpy`

### No Tests or CI/CD
- No test files, test framework, or CI configuration

### No Linting/Formatting
- No `.pylintrc`, `.flake8`, `black`, or pre-commit hooks configured
- Code uses snake_case naming throughout
- No type hints or docstrings

### Code Style Conventions
- Snake_case for all variables and functions
- Section headers marked with block comments (`######`)
- Inline comments describe preprocessing steps and model components

## Key Considerations for AI Assistants

- **TensorFlow version:** All code targets TF 1.x. Any modifications must use TF 1.x API or include a full migration to TF 2.x.
- **Large files:** Each section contains ~50MB of dataset files. Avoid reading `movie_lines.txt` (305K lines) or the zip files directly.
- **Duplicate sections:** Sections 3, 4, and 5 contain identical code. Changes to one likely need replication across all three.
- **Directory names contain spaces:** Always quote paths (e.g., `"Section 3/chatbot_code.py"`).
