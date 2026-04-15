# Exercise: Token Explorer

## Exercise Description

This exercise aims to explore the concept of **tokenization** in language models (LLMs), using OpenAI's `tiktoken` library to analyze how an input text is converted into tokens, complemented by a real call to a local LLM.

---

## What Was Practiced

### 1. Tokenization with `tiktoken`
- Used the `tiktoken` library to encode arbitrary text entered by the user.
- Retrieved the list of token IDs representing that text using the `gpt-4o` encoding.
- Printed the total token count.

### 2. Token Visualization with HTML
- Each token was rendered as a differently colored block inside a Jupyter Notebook using `IPython.display.HTML`.
- Rotating colors were applied to visually identify the separation between tokens.

### 3. Integration with a Local LLM via OpenAI SDK
- Configured the `OpenAI` client pointing to a local **Ollama** instance (`http://localhost:11434/v1`).
- The model used was `llama3.2`.
- Attempted to send the user's text along with a system prompt to the model, asking it to respond with how many tokens that input would use.

### 4. Bug Encountered (Learning Moment)
During the API call, the following error occurred:

```
TypeError: Completions.create() got an unexpected keyword argument 'system'
```

**Cause:** the `system` parameter was passed as a direct argument to `create()` instead of being included inside the `messages` array with `role: "system"`. The correct form is:

```python
response = api.chat.completions.create(
    model=MODEL,
    messages=[
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": input_user}
    ]
)
```

---

## Technologies Used

| Library    | Purpose                                         |
|------------|-------------------------------------------------|
| `tiktoken` | Tokenize text using GPT-4o encoding             |
| `openai`   | Client for calling the LLM (Ollama compatible)  |
| `IPython`  | Render colored HTML inside Jupyter              |
| `ollama`   | Local LLM backend running `llama3.2`            |

---

## Environment Setup

- Python >= 3.12
- Dependencies declared in `pyproject.toml`:
  - `pandas`, `numpy`, `openai`, `tiktoken`
- The `.venv` folder is excluded via `.gitignore`

---

## Project Structure

```
exercise_token_explorer/
├── project.ipynb     # Main notebook with the exercise
├── main.py           # Minimal entrypoint (initial scaffolding)
├── pyproject.toml    # Project configuration and dependencies
├── uv.lock           # Dependency lock file (uv)
├── .gitignore        # Excludes .venv
└── README.md         # This file
```

---

## Key Concepts Learned

- **Token**: the basic unit of text that an LLM processes. A word can be one or more tokens depending on the model's vocabulary.
- **Encoding**: the process of mapping text to numeric IDs that the model understands.
- **tiktoken**: OpenAI's official library for tokenizing text in the exact same way the model does before processing it.
- **Chat API message format**: the `system` role is passed inside the `messages` array, not as a separate argument.
