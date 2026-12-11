# Job Match

Paste a CV and a job description. See which requirements the CV covers and which it does not. Nothing is uploaded.

**Live demo:** https://hafiz-aqib-akhtar.netlify.app/ai/job-match/

![Cover](cover.png)

![Screenshot](screenshot.png)

**Model:** Xenova/all-MiniLM-L6-v2 (sentence embeddings)

A personal project built with AI-assisted development. Everything runs in the browser: no server and no API key.
The first visit downloads the model from Hugging Face, then the browser caches it. Pretrained models are used as they are; none were trained for this project.

## Run locally

```bash
python -m http.server 8000   # then open http://localhost:8000
```

