# Contract Analyzer (Next.js) — No Mocks

This build wires the UI to a real `/api/analyze` endpoint that:
- extracts text from PDF/DOCX on the server (`pdf-parse`, `mammoth`)
- calls OpenAI (`MODEL_NAME` default `gpt-4o-mini`) to produce structured JSON
- validates the JSON shape and returns it to the client

## Setup

```bash
pnpm i
cp .env.example .env.local
# paste your real OpenAI key:
# OPENAI_API_KEY=sk-...
pnpm dev
```

## Deploy

- Push to GitHub → Import to Vercel
- Ensure **no `vercel.json`** is present; App Router config is in-file
- Set env vars in Vercel:
  - `OPENAI_API_KEY`
  - (optional) `MODEL_NAME` (e.g., gpt-4o, gpt-4o-mini)

## Notes

- The client component posts the selected file to `/api/analyze` and renders the returned clauses.
- Risk filters/search are client-side; they operate on the model's output.
- If validation fails, the server returns an empty result with a note so the UI doesn't crash.
