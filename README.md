# ShelfSync

**A visual product-onboarding application that turns supplier facts and photo evidence into reviewed bilingual catalogue entries.**

Built by Pouria Sotoudeh with Python, FastAPI, Pillow, Pydantic and SQLite. It includes a working local catalogue, real photo-colour analysis and configurable vision/Shopify adapters.

## What works

- Accept up to six product photos and labelled supplier notes for one SKU.
- Estimate colour from actual image pixels locally, or select a configured vision LLM.
- Flag conflicting colours, missing facts and uncertain visual evidence before approval.
- Review supplier facts with an explanation; generate and edit English/French copy.
- Create persistent local catalogue products; a new reviewed operation for the same customer/SKU updates the product revision.
- Export the catalogue as JSON and retain proposal/audit history.
- Create or update matching app-owned Shopify draft products and upload images through staged uploads.
- Optionally assign a single-variant SKU and register native French translations.

## Try the main workflow

1. Start the app and keep `demo-acme` in the customer token field.
2. Keep the sample supplier colour black, click **Use blue sample image**, then **Inspect product**.
3. The local analyser reads actual PNG pixels and flags the mismatch. The included image is a synthetic test graphic.
4. Correct the colour to blue, explain the evidence and save the reviewed facts.
5. Edit the French title if desired; save the correction, approve and create the product.
6. View the local catalogue, export JSON, then prepare another reviewed proposal with the same SKU to demonstrate an update.

## Local and live engines

| Function | Local mode | Optional live mode |
|---|---|---|
| Image interpretation | Central-crop colour heuristic over real image bytes | Structured vision LLM response |
| Bilingual copy | Templates using reviewed facts and supplied French fields | LLM generation from reviewed facts |
| Destination | Persistent SQLite catalogue | Shopify draft product synchronization |
| French content | Editable catalogue copy | JSON metafield, plus optional native localization |

Local colour analysis is not object recognition and its pixel fraction is not calibrated model confidence. Lighting and backgrounds can mislead it. Material, dimensions and SKU come from supplier evidence/reviewer confirmation, not guesses from a photo.

## Shopify settings

Configure `SHOPIFY_SHOP` as `your-shop.myshopify.com` and supply `SHOPIFY_ACCESS_TOKEN`, then set `INTEGRATIONS_MODE=live` and restart. Use a development shop and grant product read/write and staged-upload permissions.

Products remain DRAFT. Existing records are updated only when they remain drafts and matching handle/tags identify the same ShelfSync SKU. The app does not change active storefront products, prices or inventory.

French copy is always stored in a JSON metafield. Set `SHOPIFY_REGISTER_FRENCH=true` after enabling French and granting translation scopes to register native product title/description translations. Set `SHOPIFY_SYNC_SKU=true` to assign the supplier SKU to the single default variant. Multi-variant products require a separate merchandising workflow.

Shopify tags include `operation-<proposal-id>`. If an optional step fails after the product is created, inspect that product and the failed step before reconciling the receipt.

## Run locally

Use Python 3.12. Open a terminal in this project's extracted folder:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python run.py
```

On Windows PowerShell use `.venv\Scripts\Activate.ps1` instead of the `source` command.

Open **http://127.0.0.1:8001**. Interactive API documentation is at **http://127.0.0.1:8001/docs**. To use another port: `python run.py --port 8015`.

No API keys are needed for the full local workflow. The app creates its own SQLite database under `data/`; no database download is needed. You can run the two repositories side by side because their default ports and data folders differ.

Default local customer tokens:

| Token | Customer |
|---|---|
| `demo-acme` | Acme |
| `demo-north` | North |

These are development tokens for a localhost application. All customer reads and writes are scoped by the server-resolved customer identity.

## Configure live providers

Copy `.env.example` to `.env`, supply your own test-account settings and restart. `.env` loads automatically and is excluded from Git and Docker build context.

- Set `OPENAI_API_KEY` and `OPENAI_MODEL` to enable live language/vision generation. Choose a model supporting images and strict JSON schemas. Provider API usage is separately billed.
- Keep `INTEGRATIONS_MODE=demo` for local records. Set it to `live` only when the destination test-account credentials are configured. Approval remains required in either mode.
- The readiness indicator reports missing setting names without exposing secret values.

The local workflow is fully runnable without external services. Live adapters are implemented and covered by HTTP contract tests; no user's paid account credentials were available for real vendor-account writes during creation.

## Test the project

```bash
python -m unittest discover -s tests -v
python scripts/check_mcp.py
python -m pip install -r requirements-dev.txt
python -m playwright install chromium
python tests/browser/smoke.py
```

The browser test starts a fresh server and temporary database itself. **54 regression tests, the browser workflow and the real MCP transport check passed during creation.** Runtime dependencies were installed and tested in a fresh Python environment.

The suite also tests the shared foundation used by the companion app. The selected runtime profile exposes only this app's preparation/review routes and interface. Evidence and external-account limits are recorded in [docs/VERIFICATION.md](docs/VERIFICATION.md).

## Learn and demonstrate it

- [Learning guide with code explanations and exercises](docs/LEARNING_GUIDE.md)
- [Short interview demonstration script](docs/DEMO_SCRIPT.md)
- [API reference](docs/API.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)
- [Regression test output](docs/TEST_RESULTS.txt)
- [Browser check output](docs/BROWSER_RESULTS.txt)

## Code map

| File | Responsibility |
|---|---|
| `run.py`, `project.json` | Standalone project selection and launch |
| `portfolio/app.py` | Validated REST API and app profiles |
| `portfolio/core.py` | Customer identity, proposals, approvals, delivery state, audit |
| `portfolio/domain.py` | Persistent documents, statuses, tickets and catalogue |
| `portfolio/support.py` | Current-evidence retrieval and bilingual support drafting |
| `portfolio/shelf.py`, `portfolio/vision.py` | Product review, copy generation and local colour analysis |
| `portfolio/llm.py` | Strict model schema and response handling |
| `portfolio/connectors.py` | Jira and Shopify adapters |
| `portfolio/mcp_server.py` | Three read-only customer-bound MCP tools |
| `portfolio/index.html`, `ui.js`, `style.css` | Browser application |
| `tests/` | Regression and browser tests |

Both portfolio apps share this engine to keep the customer boundary, review rules and delivery recovery consistent. The default project is fixed in this repository's `project.json`; no companion repository is required to run it.

## Delivery behaviour

The application stores a proposal before delivery. Editing clears approval. One atomic claim prevents concurrent sends of the same proposal. Local destinations deduplicate the operation and persist real domain records.

A remote timeout is marked uncertain because the remote write may already have happened. The app blocks a blind retry; inspect the operation marker and reconcile the verified remote ID. This is conservative delivery recovery, not a claim of exactly-once execution across a network.

## Optional container

```bash
docker build -t shelfsync .
docker run --rm -p 127.0.0.1:8001:8000 -v shelfsync-data:/data shelfsync
```

The Dockerfile is supplied but a Docker build was not run in the creation environment. The normal Python launch and automated checks were executed successfully.

## Upload to GitHub

Create a repository, unzip this archive and upload the **contents** of the `ShelfSync` folder. Include `.github/` and `.gitignore` so CI and exclusions are retained. Never upload `.env`, `.venv/` or `data/`.

If using Git locally:

```bash
git init -b main
git add .
git commit -m "Build ShelfSync application"
git remote add origin https://github.com/YOUR-USERShelfSync/REPOSITORY.git
git push -u origin main
```

This is portfolio software built with AI assistance. It is not a representation of a previous client deployment or production business impact. It is designed for local use, not public multi-user hosting.
