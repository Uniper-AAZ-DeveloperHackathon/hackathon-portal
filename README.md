# hackathon-portal

MkDocs Material site for hackathon participants — presentations, hands-on guides, and repo setup.

## Local development

### 1. Create a virtual environment

```bash
cd hackathon-portal
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the dev server

```bash
mkdocs serve
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000) in your browser. The server reloads automatically when you save any file under `docs/`.

### 4. Build (optional)

```bash
mkdocs build
```

Output lands in `site/` — this is what gets deployed to GitHub Pages.

## Deployment

Pushing to `main` triggers the GitHub Actions workflow at `.github/workflows/deploy.yml`, which builds the site and pushes it to the `gh-pages` branch. GitHub Pages serves from that branch automatically.

## Content to update before publishing

| File | What to fill in |
|---|---|
| `docs/chapter3/hands-on.md` | Replace `your-bas-url-here` with the actual BAS URL |
| `docs/chapter3/presentation.md` | Upload the PDF to `docs/assets/` and uncomment the `<iframe>` block |
