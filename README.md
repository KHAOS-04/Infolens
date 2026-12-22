# Infolens

**A Natural Language Processing and Information Retrieval System for Accessible Credibility Assessment of Digital Content**

Infolens is a Google Chrome extension that helps people judge how credible the text and images they see online are, without leaving the page. Select something, right-click, and Infolens returns a plain-language explanation, supporting sources, and three credibility indicators: **content type**, **content tone**, and **information status**.

It does not declare content "true" or "false." It shows the evidence it found and lets the user decide.

> Infolens is a research prototype developed as an undergraduate thesis at the College of Computing and Informatics, Iloilo Science and Technology University (BS Computer Science).

---

## Why Infolens

Misinformation spreads quickly, and the Philippines is especially exposed: high social media use, heavy reliance on social media for news, and uneven digital literacy. Existing tools tend to fall short for everyday users:

- They require manual searching and prior knowledge of where to verify.
- They focus on text and overlook misleading images and infographics.
- They are built mainly for English and handle Filipino or Taglish poorly.
- Their outputs are technical or numeric and hard for non-experts to read.

Infolens is built to close these gaps in one tool: text and image support, English, Filipino, and Taglish, no disruption to normal browsing, and results in plain language.

## Features

- **Right-click analysis.** Analyze user-selected content via right-click context menu (an **Analyze Information** entry is added to the menu).
- **Text and images.** Selected images go through OCR first, then the same analysis pipeline as text.
- **English, Filipino, and Taglish.** Multilingual semantic matching and Filipino OCR data.
- **Evidence retrieval.** Relevant sources are retrieved from the public web and ranked by source authority.
- **Plain-language results.** A popup overlay shows an analysis paragraph, supporting sources with URLs, and three categorical credibility indicators. No numeric scores are shown to the user.
- **Honest about limits.** When evidence is thin or too recent to confirm, Infolens says so instead of forcing a verdict.
- **Privacy-minded.** User-selected content and results are not stored beyond a single analysis session.

## How It Works

Infolens has three parts:

1. **Chrome Extension (Manifest V3).** Handles the context menu, captures the selected content, and renders results.
2. **FastAPI back-end (Python).** Runs the NLP and information retrieval pipeline and computes the weighted credibility score.
3. **Popup overlay.** Displays results inside the active tab.

The pipeline follows four major processes from the Level 1 data flow diagram:

| Process | What it does |
|---|---|
| 1.0 Acquire and Extract Content | Receives the selection. Text passes through directly. Images go through OCR. If no text can be read, the user is notified and the pipeline stops. |
| 2.0 Analyze Content | Detects language (English, Filipino, Taglish), translates Filipino and Taglish to English for sentiment scoring only, extracts named entities and keywords, and computes a sentiment score. Produces a Content Profile. |
| 3.0 Retrieve and Evaluate Evidence | Builds a search query from entities and keywords, retrieves candidate sources, and assigns each an authority score using a domain tier list. Produces a Scored Source List. |
| 4.0 Generate Credibility Assessment | Combines the Content Profile and Scored Source List into the composite score, assigns the three credibility indicators, and writes the plain-language explanation. |

### Credibility indicators

**Content type** is rule-based, using entities and keywords from spaCy. When several types match, the first one in this priority order wins:

1. Health Claim
2. Political or Government
3. Announcement
4. Promotional or Viral Content
5. Opinion or Editorial
6. General Factual Claim (default)

**Content tone** comes from the VADER compound score (Filipino and Taglish are translated to English first):

| Content tone | VADER compound score |
|---|---|
| Neutral | -0.05 to +0.05 |
| Informational | +0.05 to +0.30 |
| Misleading | -0.30 to -0.05 |
| Exaggerated | above +0.30 or below -0.30 |
| Promotional | above +0.30 with promotional keywords present |

**Information status** is based on a weighted composite score:

```
Composite Score = (0.40 x Source Authority) + (0.30 x Semantic Similarity) + (0.30 x Sentiment Tone)
```

All three components are normalized to 0.0 to 1.0 before weighting.

- **Source Authority (40%)** is the tier score of each retrieved domain (table below).
- **Semantic Similarity (30%)** is the average cosine similarity between the selected content and the retrieved evidence, using `paraphrase-multilingual-MiniLM-L12-v2` (384-dimensional embeddings, works natively in English and Filipino).
- **Sentiment Tone (30%)** is a fixed score assigned per content tone label.

| Tier | Category | Score | Examples |
|---|---|---|---|
| 1 | Government and health authorities | 1.0 | doh.gov.ph, who.int, psa.gov.ph, cdc.gov, all *.gov.ph |
| 2 | Academic and international news | 0.8 | reuters.com, bbc.com, apnews.com, *.edu, *.edu.ph |
| 3 | Major Philippine news | 0.7 | inquirer.net, gmanetwork.com, abs-cbn.com, rappler.com, philstar.com, mb.com.ph |
| 4 | General reference | 0.5 | wikipedia.org and sites with identifiable editorial standards |
| 5 | Unknown or unverified | 0.3 | Anything not listed above, including blogs and social media pages |

| Information status | Condition |
|---|---|
| Supported | Composite score 0.70 to 1.00 |
| Partially Supported | Composite score 0.50 to 0.69 |
| Limited Evidence | Composite score 0.30 to 0.49 |
| Recent or Not Yet Widely Confirmed | Composite score below 0.30, or fewer than three search results returned |
| Not Supported | A rule-based refutation cue check on retrieved snippets from Tier 1 to Tier 3 sources finds contradicting evidence. This sets the status regardless of the composite score. |

## Tech Stack

| Component | Technology |
|---|---|
| Browser extension | Chrome Extension, Manifest V3 |
| Back-end | Python, FastAPI |
| Named entity recognition and keywords | spaCy |
| Sentiment analysis | VADER (vaderSentiment) |
| Semantic similarity | sentence-transformers, `paraphrase-multilingual-MiniLM-L12-v2` |
| OCR | Tesseract v5 (pytesseract) with English and Filipino language data |
| Language detection | langdetect |
| Translation (sentiment step only) | deep-translator |
| Evidence retrieval | Tavily Search API |

No GPU is required. All NLP inference, including embeddings, runs on CPU.

## Getting Started

### Requirements

- Google Chrome 120 or later
- Python 3.11 or later
- Node.js 18 LTS or later (extension build tooling)
- Tesseract OCR 5.3 or later with the `eng` and `fil` language data packs
- A Tavily API key
- 8 GB RAM minimum (16 GB recommended for model loading) and about 10 GB of free disk space
- Windows 10 or later, or Ubuntu 20.04 LTS or later

### 1. Clone the repository

```bash
git clone <repository-url>
cd infolens
```

### 2. Set up the back-end

```bash
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux and macOS: source .venv/bin/activate
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

### 3. Add your API key

The Tavily API key stays on the back-end and is never placed in the extension code. Copy the example file and fill in your own key:

```bash
cp .env.example .env
```

```
TAVILY_API_KEY=your_key_here
```

`.env` is listed in `.gitignore`. Never commit it, and never paste your key into source files, issues, or screenshots.

### 4. Run the back-end

```bash
uvicorn main:app --reload
```

The extension talks to the back-end over `localhost` by default. The first run downloads the sentence transformer model (about 120 MB), so an internet connection is needed.

### 5. Load the extension in Chrome

1. Open `chrome://extensions`.
2. Turn on **Developer mode**.
3. Click **Load unpacked** and select the extension folder.

### 6. Try it

1. Open any web page.
2. Highlight some text, or right-click an image.
3. Choose **Analyze Information**.
4. Wait for the "Verifying content" message, then read the results in the popup overlay.

## Limitations

- Works only with publicly accessible web sources. Private, restricted, and paywalled content is out of scope.
- Accuracy depends on what the search API can retrieve, which may be incomplete for hyperlocal or time-sensitive content. The information status indicator says so when this happens.
- Infolens supports informed judgment and does not give absolute verdicts on truthfulness.
- Filipino and Taglish sentiment relies on machine translation, which can affect accuracy for informal or idiomatic text.
- Usability findings are limited by sample size and single-institution scope.
- OCR quality varies with image resolution and mixed-language text. If no readable text is found, the user is notified.
- Built and evaluated as a research prototype, not a production service.

## Evaluation

Infolens was designed to be evaluated on two separate aspects.

**Accuracy of the credibility indicators**
- A 40-item test set: 20 English, 10 Filipino, and 10 Taglish items across health, political or government, announcement, opinion or editorial, and promotional content.
- Five IT experts label every item independently using a structured rubric. A label needs agreement from at least 3 of 5 raters to become ground truth.
- Precision, recall, and F1-score are computed per category for content type, content tone, and information status, plus an overall weighted F1-score per indicator.

**Acceptability and usability**
- 30 student respondents from Iloilo Science and Technology University, selected for daily social media use.
- Each respondent analyzes three items (one English text, one image, one Filipino or Taglish text), then completes the 16-item Post-Study System Usability Questionnaire (PSSUQ), covering System Usefulness, Information Quality, and Interface Quality.

Data processing is done in Microsoft Excel.

## Development Approach

Infolens was built using Agile with the Scrum framework across six two-week sprints:

1. Extension shell and FastAPI scaffold with a working end-to-end connection
2. NLP pipeline: entity recognition, keyword extraction, sentiment scoring, and Filipino translation routing
3. Information retrieval and source authority scoring
4. Weighted credibility scoring and the popup overlay (first full text analysis)
5. OCR-based image analysis and multilingual refinement
6. Accuracy and usability evaluation, documentation, and finalization

Scrum suited the project because classification thresholds, scoring weights, language handling, and OCR behavior all had to be tuned through testing rather than fixed upfront.

## Authors

BS Computer Science thesis team, College of Computing and Informatics, Iloilo Science and Technology University, La Paz, Iloilo City:

- Kia I. Soguilon, Thesis Leader
- Adrianne S. Velado
- John Lloyd A. Segundine
- Kurt Chester S. Jalandoni
- Reynaldo Jose J. Suello III

## Acknowledgments

Infolens builds on open-source tools including spaCy, VADER, sentence-transformers, Tesseract, FastAPI, and the Chrome extension platform, and draws on earlier credibility tools such as BRENDA and Pino as part of the research background.
