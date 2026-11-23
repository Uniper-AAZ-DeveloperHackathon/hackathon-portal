# Chapter 3 — Hands-On

Follow these steps to set up your environment and start the challenge.

---

## Step 1 — Open SAP Business Application Studio

Click the button below to open BAS. If you haven't set up BAS yet, see the [Setup page](../setup.md) first.

[Open SAP Business Application Studio :material-open-in-new:](https://your-bas-url-here){ .md-button .md-button--primary target="_blank" }

!!! note
    Replace the URL above with the BAS URL shared in the Teams announcement before publishing this page.

---

## Step 2 — Create your personal hackathon repo

Open a **Terminal** in BAS and run this script. It automatically detects your GitHub username and creates a private repo from the hackathon template.

```bash
# Creates your personal hackathon repo — run once
MY_USERNAME=$(gh api user --jq .login)

gh repo create Uniper-AAZ-DeveloperHackathon/hackathon-participant-$MY_USERNAME \
  --template Uniper-AAZ-DeveloperHackathon/hackathon-participant \
  --private

gh api repos/Uniper-AAZ-DeveloperHackathon/hackathon-participant-$MY_USERNAME/collaborators/$MY_USERNAME \
  -X PUT -f permission=push

git clone https://github.com/Uniper-AAZ-DeveloperHackathon/hackathon-participant-$MY_USERNAME
cd hackathon-participant-$MY_USERNAME
```

!!! tip "GitHub CLI not authenticated?"
    Run `gh auth login` first and follow the prompts. See the [Setup page](../setup.md) for details.

---

## Step 3 — Connect to AI Core

Log in to Cloud Foundry (once per session) and verify the AI Core binding is visible:

```bash
cf login -a https://api.cf.eu12-001.hana.ondemand.com
# Enter credentials from the Teams announcement

cd chapter3/ai-assistant-cap
npm install
npm run setup-hybrid   # should list ai-core-extended under [hybrid]
```

---

## Step 4 — Run the app

Start the CAP app connected to SAP AI Core and open the chat UI:

```bash
npm run hybrid
```

Open your browser at: [http://localhost:4004/ai-assistant/webapp/index.html](http://localhost:4004/ai-assistant/webapp/index.html)

You should see the chat interface with a placeholder response — that means the app is running and ready for you to implement the AI integration.

---

## Step 5 — Implement the challenge

Open the two files you need to edit:

- **`srv/ai-service.js`** — Tasks 1 & 6 (direct LLM call + conversation history)
- **`srv/orchestration_config.js`** — Tasks 2–5 (model config, system prompt, JSON output, filtering)

Read the full task description in [`chapter3/CHALLENGE.md`](https://github.com/Uniper-AAZ-DeveloperHackathon/hackathon-participant/blob/main/chapter3/CHALLENGE.md).

---

## Step 6 — Self-check

Run the local tests at any time to verify your implementation:

```bash
npm test
```

This covers **C1, C2, C4, and C6**. C5 (content filtering) is graded server-side when you push — it cannot run reliably in a local test environment.

---

## Step 7 — Submit

When you're happy with your implementation:

```bash
git add .
git commit -m "submission: week 1"
git push
```

Pushing triggers the automated grader. You'll receive a pass/fail scorecard by email within a few minutes.

!!! tip "You can push multiple times"
    Each push re-runs the grader. The last push before the deadline counts.
