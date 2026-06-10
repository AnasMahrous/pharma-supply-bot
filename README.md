# PharmaSupplyBot

Automation bot for importing items from Excel into [Tawreed](https://seller.tawreed.io) and creating pharmacy orders, with a Streamlit UI and CLI.

---

## User Flow

```
1. Setup ───> 2. Config ───> 3. Auth ───> 4. Order ───> 5. Review
```

### 1. Setup
Install dependencies, copy config files.

### 2. Configuration
Edit `config.yaml` to define your pharmacy profiles, Excel column mapping, matching thresholds, and runtime options.

### 3. Auth (login once per pharmacy)
Authenticate on Tawreed via the **Auth** tab (Streamlit) or `run.py auth --profile <name>`.  
This saves a browser session to `state/<profile>.json`. Subsequent runs reuse it — no need to log in again.

### 4. Order
Upload an Excel file of shortage/order items and run the order:

- Load Excel → filter prevented items → match products → add to cart
- Works via **Tawreed API** (fast) with **Playwright browser** fallback
- Optional **AI matching** (LLM-powered) to auto-accept/reject candidates
- Supports parallel profiles and parallel item workers
- Can run in **match-only** mode (no cart interaction) for safe review

### 5. Review results
Browse generated artifacts in the **Results** tab:

- `order_item_summary_*.csv` – per-item outcome
- `order_ai_trace_*.csv` – AI decision trace
- `manual_review_*.csv` – items needing human review
- Timing metrics, error screenshots, and run logs

---

## Quick Start

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python3 -m playwright install chromium
cp config.example.yaml config.yaml
```

## Streamlit UI

Start the web interface:

```bash
python3 -m streamlit run streamlit_app.py
```

Then open `http://localhost:8501` in your browser.

The UI has 7 tabs:

| Tab | Purpose |
|-----|---------|
| **Overview** | Dashboard of profiles, recent runs, Excel files |
| **Auth** | Login to Tawreed, manage session files |
| **Order** | Run orders from Excel with full options (AI, workers, match-only) |
| **Product Matching** | Standalone offline product matching |
| **Prevented items** | Manage the prevented-drugs list |
| **Remove cart items** | Remove items from Tawreed cart |
| **Results** | Browse run artifacts, manual review, AI traces, timing |

## CLI Usage

```bash
# Login once per pharmacy profile
python3 run.py auth --profile wardany

# Run an order
python3 run.py order --excel "data/input/order_items/shortage.xlsx" --profile wardany

# Run with AI matching
python3 run.py order --excel "data/input/order_items/shortage.xlsx" --profile wardany --ai

# Match-only (dry run, no cart interaction)
python3 run.py order --excel "data/input/order_items/shortage.xlsx" --profile wardany --match-only

# Export Tawreed product catalog
python3 run.py export-products --profile wardany

# Standalone product matching offline
python3 run.py match-products --profile wardany --excel "data/input/order_items/shortage.xlsx"

# Remove items from cart
python3 run.py remove-cart --excel "data/input/remove_items/remove.xlsx" --profile wardany
```

### Key CLI Flags

| Flag | Description |
|------|-------------|
| `--profile <name>` | Target pharmacy profile |
| `--all-profiles` | Run for all configured profiles |
| `--limit N` | Process only N items |
| `--resume` | Skip already-processed items |
| `--match-only` | Match products without adding to cart |
| `--fast-search` | Use first acceptable match (faster) |
| `--item-workers N` | Parallel item processing per profile |
| `--ai` | Enable AI matching |
| `--provider <name>` | AI provider (openrouter, groq, gemini, etc.) |
| `--debug-browser` | Show browser during automation |
| `--execution-mode <auto\|api\|browser>` | API vs browser automation |

---

## Config (`config.yaml`)

```yaml
profiles:
  wardany:
    display_name: "صيدلية الورداني"

excel:
  code_col: "كود"
  name_col: "إسم الصنف"
  qty_col: "كمية النقص"

matching:
  exact_match_accept: true
  high_overlap_threshold: 0.85

runtime:
  headless: true
  submit_order: false
  item_workers: 1
```

## AI Matching

AI-powered product matching uses an LLM to verify or reject fuzzy-matched candidates:

- **Auto-accept** – high-confidence items go through automatically
- **Manual review** – medium-confidence items flagged for human review
- **Reject** – low-confidence items skipped

Configured via `--ai`, `--ai-accept-confidence`, `--ai-review-threshold`, and `--provider`/`--model` flags, or the corresponding `.env` variables.

## Required Providers

### Without AI (basic matching)
- No API keys needed – works with fuzzy matching only

### With AI matching
Set provider API keys in `.env`:
- `OPENROUTER_API_KEY` (recommended)
- `GROQ_API_KEY_1` through `_6`
- `GOOGLE_API_KEY` (Gemini)
- `GITHUB_API_KEY` (GitHub Models)
- `MISTRAL_API_KEY`, `CEREBRAS_API_KEY`, `CLOUDFLARE_API_TOKEN`

## Project Structure

```
PharmaSupplyBot/
├── run.py                    # CLI entry point
├── streamlit_app.py          # Streamlit UI entry point
├── config.yaml               # Active configuration
├── config.example.yaml       # Config reference
├── .env                      # Provider API keys
├── requirements.txt
├── src/
│   ├── cli/                  # CLI command handlers
│   ├── core/                 # Config, matching, AI, models
│   │   ├── config/
│   │   ├── drug_matching/
│   │   └── utils/
│   ├── tawreed/              # Tawreed site automation (51 modules)
│   └── ui/                   # Streamlit UI pages
├── data/
│   └── input/
│       ├── order_items/      # Excel shortage files
│       ├── prevented_items/  # Blocked drugs
│       └── remove_items/     # Items to remove from cart
├── state/                    # Saved browser sessions
├── artifacts/                # Run outputs (summaries, traces, logs)
├── tests/
└── tools/
```
