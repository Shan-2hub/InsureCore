# InsureCore — Project 12

Digital Insurance Policy, Underwriting & Claims Management Platform.

## Source package
The complete source archive is split into ordered Base64 files under `insurecore-source/part000` through `part014`. Render's root Dockerfiles reconstruct this archive during the build. To download and reconstruct it locally, clone the repository and run:

```powershell
$parts = Get-ChildItem .\insurecore-source\part* | Sort-Object Name
$b64 = ($parts | ForEach-Object { Get-Content $_.FullName -Raw }) -join ''
[IO.File]::WriteAllText((Join-Path $PWD 'source.b64'), $b64)
certutil -decode .\source.b64 .\InsureCore-Project12-Submission.zip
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

## Technology
Next.js 15 / React 19 / TypeScript; Express / Node.js 22; PostgreSQL; FastAPI / Python; Redis; Docker Compose; GitHub Actions.

## Security and responsible use
Synthetic data only. Public registration creates policyholder accounts; staff accounts require controlled operator provisioning. Never commit .env, credentials, real customer records or production secrets. Payment, identity, object-storage and notification adapters remain sandbox/mock or local unless explicitly configured with providers.

## Assessment status
See `InsureCore/docs/ASSESSMENT-MATRIX.md` and `KNOWN-LIMITATIONS.md` in the source archive. The implementation is a demonstrable assessment baseline; not all 15 assessment items have full test/evidence coverage and it is not certified production insurance software.

## Shared PostgreSQL reuse
InsureCore uses `PG_SCHEMA=insurecore`. Future projects can reuse the dedicated Render PostgreSQL resource only by using a new schema and a distinct least-privilege DB role per application. See `docs/POSTGRES-SHARED-INSTANCE.md`. The Free Render database reports expiry on 9 January 2027 and must be upgraded or migrated before that date for longer-term retention. Free Redis is ephemeral (persistence off).
