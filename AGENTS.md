# AGENTS.md — documenso-render

Render blueprint for the firm's **live e-signature service** (Documenso at `sign.contractlawmiami.com`). Any change to `Dockerfile` or `render.yaml` changes that live service. This repo is **public**.

- **No deploy, and no change to `render.yaml` or the `Dockerfile`, without the owner's explicit yes.** `autoDeploy: false` stays false, so merging to `main` deploys nothing; a deploy happens only when the owner starts one in Render.
- **Secrets never go in this repo.** Secret env vars stay `sync: false` with no value; never write a key, password or `.env` value anywhere, including PR text and logs.
- No signed documents, client names or other client data in commits, issues or examples.
- There are no build, lint or test commands. Done means: re-read the diff, check the YAML parses, and report exactly what you checked.
- Never skip or weaken a check to get a pass. After 3 failed fix attempts, stop and report.
- A separate reviewer (a different agent; a different model or provider where possible) reviews every change. Never review or approve your own work.
- The `isanchez18/PBLF-agent-wiki` repo is never cloned, copied or vendored anywhere.
- The owner is not technical: plain-language summaries of what changed and what it means, never terminal steps for him.
