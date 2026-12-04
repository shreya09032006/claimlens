# Claim Lens

**Check any forward before you share it.**

Claim Lens fact-checks forwarded messages, links, screenshots, voice notes and PDFs in **English, Hindi, Marathi and Malayalam**. It answers with a verdict, a plain-language explanation and sources. It also scans for scams and phishing, on the web, on WhatsApp and inside Gmail.

![Claim Lens home page](docs/screenshots/home.png)

## Contents

- [The problem](#the-problem)
- [Features](#features)
- [Screenshots](#screenshots)
- [Tech stack](#tech-stack)
- [How it works](#how-it-works)
- [AI and machine learning](#ai-and-machine-learning)
- [Getting started](#getting-started)
- [WhatsApp bot](#whatsapp-bot)
- [Gmail extension](#gmail-extension)
- [API](#api)
- [Project structure](#project-structure)
- [Known limits](#known-limits)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Credits](#credits)

## The problem

Forwarded messages mix health rumours, expired deadlines, fake schemes and scams. Checking them by hand takes time, often in a language that fact-checks are not written in. Claim Lens lets people send the message as it is and get an answer in their own language.

## Features

| Feature | What you get |
|---|---|
| **Multi-format checking** | Text, link, screenshot, voice note, voice recording or PDF |
| **Five verdicts** | Verified, False, Outdated, Partly supported, Cannot be confirmed |
| **Evidence** | Quotes, source names, dates and links |
| **Four languages** | English, Hindi, Marathi, Malayalam, with auto-detection |
| **Voice replies** | Listen to the explanation |
| **Share card** | An image of the verdict to post back in a group |
| **Scam scan** | Rule-based red flags (OTP requests, fake urgency, fees, short links) plus a URL model |
| **Deep link check** | WHOIS, DNS and optional VirusTotal lookups |
| **Email phishing check** | SPF, DKIM, DMARC, lookalike domains and misleading links |
| **Gmail extension** | A risk badge on open emails, plus right-click text and link checks |
| **WhatsApp bot** | Check forwards in chat, with language, voice and guardian commands |
| **Shared ledger** | Repeat claims are answered from saved results for 7 days |
| **Human review** | "Ask a human" queues claims that could not be confirmed |

## Screenshots

### Web checker

| English | Hindi |
|---|---|
| ![False verdict in English](docs/screenshots/checker-english.png) | ![False verdict in Hindi](docs/screenshots/checker-hindi.png) |

### Languages and scam scan

| Languages | Instant scam scan |
|---|---|
| ![Language picker](docs/screenshots/languages.png) | ![Low scam risk result](docs/screenshots/scam-scan.png) |

### Ledger

![Ledger with verdict counts and most re-checked claims](docs/screenshots/ledger.png)

### WhatsApp

<img src="docs/screenshots/whatsapp.png" alt="WhatsApp bot verifying a WHO link" width="700">

### Gmail extension

| Low risk | Medium risk |
|---|---|
| ![Low risk badge](docs/screenshots/gmail-low-risk.png) | ![Medium risk badge](docs/screenshots/gmail-medium-risk.png) |

These two screenshots show an earlier badge style. The current extension code labels emails **Safe, Marketing, Suspicious, Phishing** or **Not sure**.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Python, FastAPI, Uvicorn, Pydantic, httpx |
| Frontend | HTML, CSS and vanilla JavaScript served by FastAPI; installable web app manifest |
| LLMs | Google Gemini and Groq-hosted models, with automatic fallback |
| Speech | Whisper (`whisper-large-v3-turbo` on Groq) for speech to text, gTTS for text to speech |
| Search and evidence | Google Fact Check Tools API, Tavily |
| Machine learning | scikit-learn, pandas, NumPy, SciPy, joblib |
| Content extraction | Gemini vision, Tesseract (optional fallback), PyMuPDF, trafilatura |
| Images | Pillow (share cards), ImageHash (repeat screenshots) |
| Security checks | dkimpy, dnspython, python-whois, tldextract, VirusTotal (optional) |
| Messaging | Meta WhatsApp Cloud API, Twilio (WhatsApp webhook and voice) |
| Extension | Chrome Manifest V3 |
| Storage | Local JSON files and an on-disk LLM cache |

## How it works

```mermaid
flowchart LR
    A[Text, link, image,<br>audio or PDF] --> B[Convert to text]
    B --> L{Seen before?}
    L -- Yes --> R[Saved result]
    L -- No --> C[Extract up to 3 claims]
    C --> D[Rewrite as search queries]
    D --> E[Fact Check API<br>and Tavily]
    E --> F[LLM judge]
    F --> G[Verdict, explanation<br>and sources]
```

The ledger lookup applies to the web checker and WhatsApp. It matches identical or very similar wording.

## AI and machine learning

### 1. LLM fact-checking pipeline

| Step | File | What happens |
|---|---|---|
| Claim extraction | `core/claims.py` | Finds up to 3 check-worthy claims and the language, including Romanised Hindi or Marathi |
| Retrieval | `core/retrieval.py` | Rewrites each claim into search queries. Tavily is limited to the domains in `data/allowlist.txt`; the Fact Check API returns published reviews |
| Judging | `core/judge.py` | Labels the claim from the retrieved evidence only, using today's date to spot outdated claims |
| Guardrails | `core/judge.py` | A verdict with no cited evidence becomes "Cannot be confirmed" |
| Reliability | `core/llm.py` | Model fallback chain, cool-down after errors, cached answers in `.cache/` |

### 2. URL phishing model

- **Model:** Random Forest (150 trees) trained on the PhiUSIIL phishing URL dataset
- **Input:** 32 features taken from the address alone, such as length, subdomains, suspicious words and brand lookalikes
- **Deep check:** blends the model score with VirusTotal, domain age (WHOIS) and DNS
- **Code:** `urlcheck/`

### 3. Email models

| Model | Method | Reported score | How to read it |
|---|---|---|---|
| Two-class (safe / phishing) | TF-IDF (5000 words) + Logistic Regression | 96.9% accuracy, 98.0% recall on 3,727 test emails | Measured on a split of the public dataset it was trained on |
| Three-class (safe / marketing / phishing) | TF-IDF (1-2 grams) + 27 structural features + Logistic Regression | 95.8% on 24 emails | A smoke test only. Training data includes synthetic emails |

The Gmail badge uses the three-class model and combines it with rules (`core/risk.py`): a serious finding such as a misleading link outweighs the model. The `/email` page checks the original email with rules and signature verification.

## Getting started

### Prerequisites

- Python 3.9 or newer
- API keys for Gemini, Groq, Tavily and Google Fact Check Tools
- Optional: Tesseract for offline image reading (`brew install tesseract tesseract-lang`)

### Install and run

```bash
git clone https://github.com/shreya09032006/claimlens.git
cd claimlens
python3 -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
pip install pytesseract           # optional, for the Tesseract fallback
cp .env.example .env              # then fill in your keys
uvicorn app.main:app --reload --port 8000
```

Open <http://localhost:8000>. Run commands from the project root, because file paths are relative.

### Environment variables

| Variable | Needed for |
|---|---|
| `GEMINI_API_KEY` | LLM, image reading ([get a key](https://aistudio.google.com/apikey)) |
| `GROQ_API_KEY` | Fallback LLM, voice transcription ([get a key](https://console.groq.com/keys)) |
| `TAVILY_API_KEY` | Evidence search ([tavily.com](https://tavily.com)) |
| `FACTCHECK_API_KEY` | Google Fact Check Tools API |
| `GEMINI_MODELS`, `GROQ_MODELS`, `LLM_PRIMARY` | Model choice and order |
| `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN` | Must be set for the server to start; placeholders work if you do not use Twilio |
| `META_ACCESS_TOKEN`, `META_PHONE_NUMBER_ID`, `META_VERIFY_TOKEN` | WhatsApp bot |
| `VIRUSTOTAL_API_KEY` | Optional, deep link check |
| `PUBLIC_URL` | Twilio webhooks and voice |

Never commit `.env` or show keys in screenshots.

### Retrain the models (optional)

Trained models are included. The datasets are not in the repository; download them into `ml/data/` first.

```bash
# Two-class email model (needs ml/data/Phishing_Email.csv)
python3 -W ignore -m ml.train_phishing_email

# Three-class email model
python3 -W ignore -m ml.train_email3

# URL model (needs the PhiUSIIL CSV)
cd urlcheck && python3 train_model.py --csv ../ml/data/PhiUSIIL_Phishing_URL_Dataset.csv
```

To improve the three-class model, add your own labelled `.eml` or `.txt` files under `ml/data/modern/{safe,marketing,phishing}/`.

### Test

```bash
python3 -W ignore -m eval.run_demo    # five sample claims, uses your API quota
```

## WhatsApp bot

1. Start the server and expose it with `ngrok http 8000`.
2. In your Meta app, set the webhook to `https://YOUR-URL/webhook` with the value of `META_VERIFY_TOKEN`, and subscribe to `messages`.
3. With a Meta test number, add each user as a test recipient.
4. Temporary Meta tokens expire after about a day. Update `.env` and restart.

| Command | Effect |
|---|---|
| `hindi`, `marathi`, `malayalam`, `english` | Fix the reply language |
| `auto` | Detect the language again |
| `voice off` / `voice on` | Turn audio replies off or on |
| `guardian on` / `guardian off` | Get alerts when a known false or outdated claim keeps circulating |

## Gmail extension

1. Put your server address in `extension/background.js` (`SITE`) and `extension/manifest.json` (`host_permissions`).
2. Open `chrome://extensions`, turn on **Developer mode**, click **Load unpacked** and choose `extension/`.
3. Reload Gmail and open an email.

The extension sends the open email's sender, subject, visible text and links to your server.

## API

| Method and path | Purpose |
|---|---|
| `POST /api/check` | Fact-check text or a link |
| `POST /api/check-file` | Fact-check an image, audio file or PDF |
| `POST /api/card` | Create a share card |
| `POST /tts` | Text to speech |
| `POST /api/scan` | Scam red-flag scan |
| `POST /api/url-check` | URL model score |
| `POST /api/url-enrich` | URL score with VirusTotal, WHOIS and DNS |
| `POST /api/email` | Full email check (`.eml` or raw source) |
| `POST /api/email-lite` | Email verdict for the Gmail badge |
| `GET /api/stats` | Ledger statistics |
| `GET`, `POST /webhook` | Meta WhatsApp webhook |

Interactive documentation is at `/docs` while the server runs.

```bash
curl -X POST http://localhost:8000/api/check \
  -H "Content-Type: application/json" \
  -d '{"text": "Drinking hot water every 15 minutes cures COVID-19", "lang": "hi"}'
```

## Project structure

```
claimlens/
├── app/          FastAPI server, web pages, WhatsApp and voice routes
├── core/         Fact-check pipeline, ledger, share card, email rules
├── urlcheck/     URL phishing model and enrichment
├── ml/           Email models and training scripts
├── extension/    Chrome / Gmail extension
├── data/         Source allowlist, sample claims, fonts
├── eval/         Demo and debug scripts
└── docs/         Screenshots
```

## Known limits

- Verdicts and translations are AI-generated and can be wrong. Open the sources before relying on them.
- A low scam risk does not prove that a message is true or safe.
- In the current code, `/api/scan` fails on text that contains no link.
- Instagram and other social links often cannot be read. Upload a screenshot instead.
- DKIM verification needs the original raw email.
- JSON file storage suits a demo, not heavy concurrent use.
- Messages are sent to third-party AI and search services, so do not submit private information.
- The phone line (`app/voice.py`) is not live.

## Roadmap

- Embeddings and pgvector for the ledger
- Volunteer corrections
- Claim family tree
- On-device models
- Chrome Web Store release
- Deployment over HTTPS for the Android share target

## Contributing

1. Create a branch: `git checkout -b feature/name`
2. Open a pull request instead of pushing to `main`.
3. If you change prompts in `core/claims.py` or `core/judge.py`, rerun `eval.run_demo`.

## Credits

- Two-class email model and Streamlit demo: [Phishing-email-detection](https://github.com/Lalitkumar21/Phishing-email-detection) by Lalitkumar21
- Email dataset: [zefang-liu/phishing-email-dataset](https://huggingface.co/datasets/zefang-liu/phishing-email-dataset)
- URL model: adapted from PhishGuard, trained on the PhiUSIIL Phishing URL Dataset

See [CREDITS.md](CREDITS.md) for details. Claim Lens is a student project.
