# InsureCore - Project 12

Digital Insurance Policy, Underwriting & Claims Management Platform.

## Source package
The complete application source is stored in the eight ordered files `insurecore-source.b64.part00` through `insurecore-source.b64.part07`. They are base64 segments of the generated source ZIP, so concatenate them in lexical order before decoding. Render builds use the included root Dockerfiles and extract the source ZIP during the image build.

To reconstruct locally in PowerShell:
```powershell
Get-Content .\insurecore-source.b64.part* -Raw | Set-Content -NoNewline .\insurecore-source.b64
certutil -decode .\insurecore-source.b64 .\InsureCore-Project12-Submission.zip
Expand-Archive .\InsureCore-Project12-Submission.zip -DestinationPath .
```

## Local run
Inside the extracted `InsureCore` folder:
```powershell
Copy-Item .env.example .env
# Set two distinct 32+ character JWT secrets in .env
docker compose up --build -d
```
Frontend: http://localhost:3412
API: http://localhost:4412/health
Analytics docs: http://localhost:8412/docs

## Stack
Next.js 15 / React 19 / TypeScript; Express / Node.js 22; PostgreSQL; FastAPI / Python; Redis; Docker Compose; GitHub Actions.

## Data and security
Synthetic records only. Public registration creates policyholders; staff accounts require controlled operator provisioning. Never commit .env, credentials, customer personal data or production secrets.

## Assessment status
See the assessment matrix and limitations inside the source archive under `InsureCore/docs/`. Several items require further tests, integrations and operational evidence; the repository does not claim full production completion.

## Shared PostgreSQL
InsureCore uses `PG_SCHEMA=insurecore`. Future projects sharing the database must use distinct schemas and distinct least-privilege DB roles. The Render free PostgreSQL instance has a reported expiry date of 9 January 2027 and must be upgraded or migrated before then for longer-term retention. The free Redis resource is ephemeral (persistence off).
