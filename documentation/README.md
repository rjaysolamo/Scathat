# Scathat Documentation

Scathat is an AI-assisted smart-contract security project intended to help users identify suspicious contracts before interacting with them. The repository is a monorepo containing the web application, browser extension, backend services, model components, data assets, smart contracts, and a Rust-based BaseScan scraper.

## Repository map

| Path | Purpose |
| --- | --- |
| `scathat-frontend/scathat` | Next.js web application |
| `scathat-extension/scat` | Browser extension and webpack build |
| `scathat-extension/backend` | Extension backend package scaffold |
| `scathat-backend/scat` | Python API/backend and tests |
| `scathat-ai-model` | Model components, aggregation, datasets, and training-related code |
| `scathat-data-base` | Database and vector-store utilities |
| `scathat-smart-contract` | Hardhat smart-contract project |
| `rust-scraping` | Rust BaseScan scraper |

The repository currently contains several independently managed applications. Install dependencies and run commands from the relevant project directory, not from the repository root.

## Prerequisites

- Git
- Node.js 20 (Node.js 18 or newer is declared by the extension package)
- npm
- Python 3.11 for the backend test workflow
- Rust stable toolchain with Cargo

Some model and data components may require additional services or credentials. Keep credentials in local environment files or GitHub Actions secrets; never commit real API keys, private keys, seed phrases, or production database credentials.

## Local development

### Web application

```sh
cd scathat-frontend/scathat
npm ci
npm run dev
```

Quality checks:

```sh
npm run lint
npm run typecheck
npm run build
```

### Browser extension

```sh
cd scathat-extension/scat
npm install
npm run build
```

The package's current `test` script is a placeholder that exits with an error. The CI workflow therefore runs the actual webpack build rather than treating that placeholder as a test suite.

### Python backend

```sh
cd scathat-backend/scat
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pytest -q --ignore=tests/integration
```

The current integration-test collection includes a reference to an AgentKit service that is not present in this checkout. CI runs the available non-integration tests until that integration suite and its service dependencies are restored.

On Windows, activate the environment with `.venv\\Scripts\\activate`.

### Smart contracts

```sh
cd scathat-smart-contract
npm ci
npx hardhat compile
npx hardhat test
```

Deployment and verification require the appropriate network configuration and secrets. Do not run deployment commands in CI.

### Rust scraper

```sh
cd rust-scraping
cargo fmt --all
cargo check --locked
cargo test --locked
```

## Configuration and secrets

Use each component's example configuration where available. Before running a service, inspect its README and configuration loader to identify required variables. Store local values in an ignored `.env` file and provide only non-secret placeholders in `.env.example`.

Never expose the following in source control or build logs:

- RPC provider or service API tokens
- Database passwords and connection strings
- Wallet private keys, seed phrases, or signing credentials
- Production secrets and user data

## Continuous integration

The GitHub Actions workflow in `.github/workflows/ci.yml` runs on pull requests targeting `main` and pushes to `main`. It validates the independently buildable projects:

- Frontend: dependency installation, ESLint, TypeScript type-check, and production build
- Browser extension: dependency installation and webpack build
- Python backend: dependency installation and non-integration pytest suite (the current integration suite references a missing AgentKit service)
- Smart contracts: dependency installation, Hardhat compile, and tests
- Rust scraper: apply rustfmt, locked dependency check, and tests

CI is validation only. It does not deploy applications, publish packages, or deploy contracts. Deployment should be introduced as a separate workflow with explicit environment protection and scoped secrets.

## Pull request expectations

1. Keep changes scoped to the component being modified.
2. Run the component's checks locally before opening a pull request.
3. Add or update tests when behavior changes.
4. Update the relevant documentation when commands, configuration, or architecture change.
5. Never include generated build output, local virtual environments, credentials, or private datasets unless explicitly required.

## Known limitations

- The extension package currently has no real test suite; its npm test command is a placeholder.
- The extension backend package is currently a scaffold with no build or test scripts.
- This CI workflow does not claim that every model-training or data-ingestion pipeline is covered. Those components can be added as dedicated jobs once their runtime requirements and deterministic test commands are established.
- Successful CI checks do not establish that a deployed service is available or that a smart contract is safe to deploy.
