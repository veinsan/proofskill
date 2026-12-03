# ProofSkill

A credential issuance and verification service that helps nonformal training organizers issue certificates that recruiters can check for authenticity, issuer, and status in seconds, then read as a skill-fit summary for a position.

## Problem Solved

Certificates from campus units, student associations, laboratories, career centers, and communities are usually PDFs made from a template and shared by email or chat. These organizers have no shared verification channel: a verifier who doubts a certificate has to contact the admin, revocations and corrections spread informally, and comparing the listed skills with a job's requirements is manual work.

ProofSkill records a hash commitment of each credential, its issuer, and its status on a blockchain registry. A verifier opens a link the holder shared and sees whether the credential is intact, issued by an authorized organizer, and still active, without contacting anyone. The verifier can then ask for an AI skill-fit summary, labeled `REKOMENDASI`, for the position they are filling. ([PRD](docs/PRD.md))

## Key Features

- **Issuer admins** issue credentials with skills from a catalog, revoke them with a reason, and read an audit log.
- **Holders** see their own credentials and create share links with a chosen scope and expiry, as a URL or QR code.
- **Verifiers** check a credential and get one result: `VALID`, `REVOKED`, `TAMPERED`, or `ISSUER_UNAUTHORIZED`, with the integrity, issuer, and status checks behind it.
- **AI skill fit:** verifiers paste a position description and see which requirements the verified skills cover and why. The summary is a recommendation with no total score, and verification keeps working when the AI is down.
- **Privacy by design:** only the commitment, issuer, status, and time go on-chain. No names, NIK, or documents are stored there, and the AI never receives holder identity. Candidates cannot be searched or browsed.
- **Role-based access** for `issuer_admin`, `holder`, `verifier`, and `platform_admin`, with one-press demo sign-in on the deployed site.

## Screenshot or Demo

Live demo: **https://proofskill-two.vercel.app** (synthetic data, Base Sepolia testnet). API docs: https://proofskill-api.vercel.app/api/v1/docs.

![Landing page](docs/evidence/ui/landing.jpg)

![Verifier result with the REKOMENDASI skill-fit summary](docs/evidence/ui/verifier-skill-fit.jpg)

More portal screenshots, including the revoked, tampered, and unauthorized-issuer results, are in [docs/evidence/ui](docs/evidence/ui/README.md). The deployed architecture is in [docs/figures/arsitektur-deployed.png](docs/figures/arsitektur-deployed.png).

## Tech Stack and Rationale

| Part | Technology | Role and rationale |
| --- | --- | --- |
| Web app | Next.js 16, React 19, TypeScript (strict) | Landing page, sign-in, and the issuer, holder, and verifier portals in `web/`. It proxies `/api/v1` to the API, so the API needs no CORS. three.js renders the 3D certificate, Lenis smooths scrolling, qrcode draws share-link QR codes. |
| API | FastAPI on Python 3.13, Pydantic | REST API under `/api/v1` in `api/`, one module per SoaML service (IAS, CIS, CSS, AAS, VRS, RGS, SCS, AMS). Pydantic models mirror the report's message types. |
| Off-chain data | PostgreSQL 17 (Supabase in production) | Credential data, share links, and the audit log. Supabase hosts the deployed database with Row Level Security on every table. |
| Accounts | Supabase Auth, JWT (ES256) | Password sign-in and role claims in `app_metadata`, which only the service-role key can write; the API verifies tokens against the project's JWKS. |
| Registry | Solidity 0.8.28, Hardhat 3, Base Sepolia testnet | `ProofSkillRegistry` holds commitments, issuers, and status. Hardhat runs a local chain for development; the deployment uses a testnet only, never a mainnet. Contract: [`0xFB11…D136`](https://sepolia.basescan.org/address/0xFB11769EBD22fe1Ac40391227e6526ccf077D136). |
| AI matching | Gemini API (`gemini-embedding-001`, `gemini-3.1-flash-lite` judge) | Embeddings shortlist skill-requirement pairs, and a language-model judge decides each requirement and writes the reason, because similarity alone misses negations and related-but-different technologies. The judge was chosen on a locked gold set ([evaluation](docs/evidence/matching-eval/README.md)). |
| Hosting | Vercel (`sin1`) | Hosts both the web app and the API as a Python function on the Hobby plan, which needs no card. |
| Tooling | pnpm 12.18.0, uv 0.13.7 | Package managers for the Node and Python parts, with lockfiles. |

The API calls the chain and Gemini through plain httpx, and signs testnet transactions with coincurve, instead of web3.py, eth-account, or an SDK, because Windows Application Control on the development machine blocks some unsigned native wheels.

> **To confirm:** the reasons the team picked Next.js, FastAPI, and Hardhat over alternatives are recorded in the team report (Tabel 10.3), not in this repository.

## Installation and Setup

### Prerequisites

- Windows with PowerShell (the database script is a `.ps1` file)
- Node.js 26 and pnpm 12.18.0
- Python 3.13 and uv 0.13.7
- PostgreSQL 17 installed at `C:\Program Files\PostgreSQL\17` (or set `PG_BIN` to its `bin` folder)
- A Supabase project for accounts (Supabase Auth holds every account, locally too)
- Optional: a Gemini API key from Google AI Studio for AI matching

### Configure

From the repository root, copy the example environment file and fill in `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SEED_PASSWORD` (12+ characters), and optionally `GEMINI_API_KEY`. The other defaults already match the local setup. Never commit `.env`.

```powershell
Copy-Item .env.example .env
```

To create or update the seeded accounts in Supabase Auth, also put `SUPABASE_SERVICE_ROLE_KEY` in an untracked `.env.testnet` (see `.env.example`).

### Run locally

Run each part from the repository root, in this order.

1. Start the database (port 5433):

   ```powershell
   powershell -ExecutionPolicy Bypass -File scripts/db.ps1 start
   ```

2. Start the local chain, then deploy the registry in a second terminal:

   ```powershell
   cd contracts; pnpm install; pnpm chain
   ```

   ```powershell
   cd contracts; pnpm deploy:local
   ```

3. Migrate the database and load the synthetic seed data:

   ```powershell
   cd api; uv sync; uv run --env-file ../.env python -m app.seed --reset
   ```

4. Start the API at http://127.0.0.1:8000/api/v1/docs:

   ```powershell
   cd api; uv run --env-file ../.env fastapi dev app/main.py
   ```

   Without `GEMINI_API_KEY`, everything works except skill fit, which returns 503 `AI_UNAVAILABLE`.

5. Give the web app the demo password, then start it at http://localhost:3000. Sign-in on `/signin` is a one-press demo sign-in for the seeded accounts in `api/app/seed.py`, and it uses `DEMO_PASSWORD`, which must equal your `SEED_PASSWORD`. `web/.env.local` is ignored by git.

   ```powershell
   cd web; Set-Content .env.local "DEMO_PASSWORD=<your SEED_PASSWORD>" -Encoding utf8
   pnpm install; pnpm dev
   ```

### Checks

```powershell
cd contracts; pnpm test; cd ..
cd api; uv run --env-file ../.env pytest; cd ..
cd web; pnpm lint; pnpm build; cd ..
```

The API tests need the database and a running chain. They use the separate `proofskill_test` database and empty it before every test.

Deployment to Vercel, Supabase, and Base Sepolia is described in [CLAUDE.md](CLAUDE.md) (Testing and Build) and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Documentation

[PRD](docs/PRD.md) · [Architecture](docs/ARCHITECTURE.md) · [Design](docs/DESIGN.md) · [Test evidence TC-01 to TC-16](docs/evidence/README.md)

---

Built by Kelompok 02 for II3120 Layanan Sistem dan Teknologi Informasi. All data is synthetic.
