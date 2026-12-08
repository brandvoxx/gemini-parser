# Gemini Data Extractor

A Streamlit app that parses raw Gemini network responses. Paste the response data and it pulls out the queries, text snippets, entities and links, so you can study how Gemini answers a search.

## What it extracts

- **Queries**: the original search query and the suggested queries, grouped into categories such as questions and news
- **Text snippets**: the main response content and news summaries, with character and word counts
- **Entities**: people, organizations, locations, dates and money, with confidence scores
- **Links**: URLs with titles and the source they come from

An Export tab lets you download the results.

Entity extraction uses spaCy (`en_core_web_sm`) and a BERT model through Transformers when they are installed. Pattern matching always runs as the fallback.

## Run it

```bash
pip install -r requirements.txt
python -m spacy download en_core_web_sm
streamlit run streamlit_gemini_parser.py
```

## How to use it

1. Open Gemini in your browser with the developer tools on the Network tab.
2. Run a search and copy the raw response body of the Gemini request.
3. Paste it into the app and review the Query, Text Snippets, Entities and Links tabs.

## License

MIT. See [LICENSE](LICENSE).
