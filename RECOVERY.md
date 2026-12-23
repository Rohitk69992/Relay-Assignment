# Relay-Assignment recovery

Relay ingests research papers and exposes paper-scoped retrieval, ranking and streaming answers through FastAPI and a CLI.

## Source record for 2026-12-23

[Relay-Assignment](https://github.com/Rohitk69992/Relay-Assignment) on `main` at `21cb68a90a6f10f37e747565a1e1e318398da150` is the inspected source before this guide. Source date 2026-11-10T21:35:28+05:30. A commit identifies source, not a last known passing build.

The audit used the remote tree. A corresponding working Git checkout was not verified. Private runtime settings and local-only progress remain unknown.

## Fresh Windows checkout

Install Git for Windows and PowerShell. Authenticate with an authorized account using Git Credential Manager. Install Python with the Windows launcher. Use 3.11 as a reconstruction baseline unless the project manifest specifies otherwise. Start in a new parent directory. Review storage and network requirements before fetching a full clone. Stop after any failed command.

```powershell
$source = "21cb68a90a6f10f37e747565a1e1e318398da150"
git clone --branch main https://github.com/Rohitk69992/Relay-Assignment.git Relay-Assignment
if ($LASTEXITCODE) { throw "Clone failed" }
Set-Location Relay-Assignment
git switch -c recovery-$($source.Substring(0,8)) $source
if ($LASTEXITCODE -or (git rev-parse HEAD) -ne $source) { throw "Source check failed" }
git status --short
```

## Dependencies and private inputs

GitHub language inventory includes Python, HTML. Inspect `pyproject.toml` for versions and build requirements. Do not commit recovered settings or data. Use a separate encrypted store for irreplaceable inputs. No external backup ID or validated restore was established.

Selected version constraints include `pydantic>=2.10.0`, `fastapi>=0.115.0`, `uvicorn>=0.34.0`, `numpy>=2.0.0`, `pytest>=8.3.0`.

Configuration names found in settings or examples include `DATA_DIR`, `DEFAULT_CHUNK_OVERLAP`, `DEFAULT_CHUNK_SIZE`, `DEFAULT_RERANK_ENABLED`, `DEFAULT_TOP_K`, `GROQ_API_KEY`, `GROQ_BASE_URL`, `GROQ_MODEL`, `INPUT_PRICE_PER_MILLION_USD`, `LOG_LEVEL`, `MAX_CONCURRENT_REQUESTS`, `MAX_QUEUE_SIZE`, `MAX_RETRIES`, `OUTPUT_PRICE_PER_MILLION_USD`, `PAPERS_DIR`, `PROJECT_ROOT`, `PROVIDER_MODE`, `QUEUE_TIMEOUT_SECONDS`, `RATE_LIMIT_RPD`, `RATE_LIMIT_RPM`, `RATE_LIMIT_TPD`, `RATE_LIMIT_TPM`, `REQUEST_TIMEOUT_SECONDS`, `RETRY_BASE_DELAY_SECONDS`, `RETRY_JITTER`, `RETRY_MAX_DELAY_SECONDS`, `SERVER_HOST`, `SERVER_PORT`, `STANDIN_FAILURE_RATE`, `STANDIN_LOAD_SLOWDOWN_FACTOR`, `STANDIN_P50_LATENCY_MS`, `STANDIN_P95_LATENCY_MS`, `STANDIN_RANDOM_SEED`, `STANDIN_TOKENS_PER_SECOND`. Check defaults and required fields for your selected services.

Use Python 3.11+. Read .env.example and src/relay/config.py. Restore provider settings privately. Preserve the exact PDFs, generated indexes, benchmark CSVs and experimental outputs. Confirm document hashes before running python scripts/ingest_papers.py on a new index. Keep live Groq probes disabled until network and billing approval.

## Rebuild the environment

Work in a new checkout. Review package scripts before installation. Use the same PowerShell session for the checks below.

```powershell
py -3.11 -m venv .recovery-venv
. .\.recovery-venv\Scripts\Activate.ps1
python -m pip install -e ".[dev]"
```

## Checks and startup

Run checks first.

```powershell
python -m pytest -q
```

Continue with the following commands after resolving the prerequisites above.

```powershell
python -m uvicorn src.relay.server.app:app --host 127.0.0.1 --port 8000
```

## Next development task

Check /health and /api/papers, then run python scripts/interactive_cli.py with a single paper. Compare tests/test_no_leakage.py and retrieval results before running live probes.

## Verification and troubleshooting

PARTIALLY VERIFIED. The default branch, source object, tracked paths and available implementation were inspected. The audit used a filtered clone. Large blobs were excluded from content verification. Runtime behavior and the last fully working state are unverified. All other installation, service, data recovery and test steps are DOCUMENTED BUT NOT EXECUTED. If a file is missing, compare git ls-tree -r --name-only HEAD with the expected path and check the private manifest. On version conflicts, compare the active runtime and dependency pins before changing any lockfile. Preserve the failing copy and diagnostic output privately.
