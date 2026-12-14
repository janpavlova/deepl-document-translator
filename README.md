# DeepL Document Translator

A small Python script that translates a whole document (e.g. `.docx`, `.pptx`, `.pdf`) to British English using the [DeepL API](https://developers.deepl.com/docs) and saves the result next to it, keeping the original formatting.

## Setup

```bash
pip install -r requirements.txt
cp .env.example .env   # then fill in your values
```

| Variable | Description |
|---|---|
| `API_KEY` | Your DeepL API authentication key |
| `INPUT_PATH` | Path to the document to translate |
| `OUTPUT_PATH` | Where to save the translated document |

## Usage

```bash
python restapi.py
```

The target language is set to `EN-GB` in `restapi.py`. Any [DeepL target language code](https://developers.deepl.com/docs/resources/supported-languages) works. If translation fails after upload, the script prints the document ID and key so that the job can be retrieved later.
