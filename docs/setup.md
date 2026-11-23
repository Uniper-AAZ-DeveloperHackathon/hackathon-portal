# Setup

Before starting any chapter, complete the one-time setup below.

---

## Prerequisites

| Tool | Version | Install |
|---|---|---|
| Node.js | v22 or later | [nodejs.org](https://nodejs.org) |
| Cloud Foundry CLI | latest | [cf CLI docs](https://docs.cloudfoundry.org/cf-cli/install-go-cli.html) |
| GitHub CLI (`gh`) | latest | [cli.github.com](https://cli.github.com) |
| Git | any | [git-scm.com](https://git-scm.com) |

!!! tip "BAS already has everything"
    If you work in SAP Business Application Studio, all these tools are pre-installed. You can skip straight to [Log in to Cloud Foundry](#log-in-to-cloud-foundry).

---

## Log in to Cloud Foundry

You need an active CF session to connect to SAP AI Core. Run this once per terminal session:

```bash
cf login -a https://api.cf.eu12-001.hana.ondemand.com
```

Use the credentials shared in the Teams announcement.

---

## Log in to GitHub CLI

The repo creation script (on the Hands-On page) uses `gh`. Authenticate once:

```bash
gh auth login
```

Follow the prompts and choose GitHub.com with HTTPS.

---

## Set your git email

Ensure your commit email matches your Uniper work address — this is how the grader identifies you:

```bash
git config --global user.email firstname.lastname@uniper.energy
```
