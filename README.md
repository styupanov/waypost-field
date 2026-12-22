# Waypost & Field

A road-trip planning and travel-coverage web app built around real routing engines and geospatial analytics. Users plan multi-day trips with overnight stops and points of interest, confirm what they actually traveled, and see their explored roads on a personal "fog of war" map together with H3-based exploration suggestions.

## Highlights

- **Routing behind a provider-neutral facade.** HERE Routing in production, self-hosted Valhalla (OpenStreetMap) as a local fallback; the frontend never calls a routing engine directly, and route geometry, time and distance come only from the engines.
- **Trip domain model.** Multi-day itineraries, overnights, day composition, trip versions and finalization, with planned and traveled kept as distinct states.
- **Coverage map.** Fog-of-war masking and route coverage are generated only after travel is confirmed; MapLibre GL renders the personal map layers.
- **Exploration Intelligence.** Attractions are validated and aggregated into H3 cells (resolutions 4-10) in a transactional, versioned PostgreSQL read model that drives personalized suggestions.
- **Data pipeline.** Opt-in archiving of raw provider responses to S3 (date-partitioned), a standalone Python ETL that normalizes them to Parquet, and Terraform-managed AWS infrastructure.
- **Verification-first.** 30+ scripted checks (`npm run test:*`) cover routing, planning, persistence, ownership and map logic.

## Tech stack

| Layer | Technologies |
| --- | --- |
| Web app | Next.js (App Router), React, TypeScript, MapLibre GL, NextAuth |
| Geospatial | HERE Routing, Valhalla, H3 (h3-js), polygon clipping, GeoJSON |
| Data | PostgreSQL (SQL migrations, advisory locks, transactional rebuilds) |
| AI | Google Gemini (provider features) |
| ETL | Python 3.11, boto3, Parquet, unittest |
| Cloud | AWS: ECS Fargate, ECR, ALB, CloudFront, Cognito, RDS, S3, Step Functions, EventBridge, Glue; Terraform |

## Repository layout

```
src/              Next.js app: UI, API routes, domain logic, provider facades
db/migrations/    PostgreSQL schema migrations
scripts/          Migrations, data builds and verification scripts
etl/              Standalone Python ETL for archived provider responses
infra/terraform/  AWS infrastructure as code
docs/             Persistence, auth and inspection notes
```

## Local development

```bash
npm install
npm run db:migrate
npm run dev
```

Open http://localhost:3000. Server-side routing uses HERE when `ROUTING_PROVIDER` is unset or set to `here`; provide
`HERE_API_KEY` in either case. The optional local comparison fallback remains available
with `ROUTING_PROVIDER=valhalla` and `VALHALLA_URL=http://localhost:8002`. All product and
domain consumers use the provider-neutral routing facade.


## Raw HERE ingestion (opt-in)

Set `RAW_PROVIDER_ARCHIVE_ENABLED=true`, `RAW_PROVIDER_ARCHIVE_BUCKET=<your-bucket>`,
and `AWS_REGION=us-east-1` in the server environment. Locally, set `AWS_PROFILE=<your-sso-profile>`
and run `aws sso login --profile <your-sso-profile>` before starting Next.js. The SDK uses its default
credential chain; deployments can omit the profile and use an IAM role.

Successful HERE JSON bodies are wrapped with schema version, provider, domain, and UTC fetched time
and written under `raw/routing/here/year=YYYY/month=MM/day=DD/` before normalization.
Request URLs, headers, and credentials are never passed to ingestion. Writes are awaited with a
three-second limit and no SDK retries; failures produce a sanitized warning and routing continues.
This is best-effort ingestion with no retry queue or read path. HERE data remains provider-controlled
temporary content, separate from permanent trip data: configure S3 lifecycle expiration for this
prefix according to the applicable retention requirements before enabling it.

For a real smoke test, the SSO role needs `s3:PutObject` on the bucket's `raw/routing/here/*` prefix
(plus permissions required by its encryption policy). Enable the settings above, restart the app,
and calculate a fresh HERE final route with a configured `HERE_API_KEY`. With an identity that has
read/list access, inspect the new object under the current UTC date and verify the metadata and
original response body. Disable ingestion afterward if only testing.
`npm run test:here-routing` and `npm run test:raw-provider-archive` make no real AWS calls.

## Production web container

Build the standalone Next.js application from the repository root:

```powershell
docker build --platform linux/amd64 -t waypost-web:local .
```

The runtime image contains the traced standalone server, `public/` assets, and compiled
Next.js static assets. It runs as UID/GID `1001:1001`, listens on `0.0.0.0`, accepts `PORT`
at runtime, logs to stdout/stderr, and exposes `GET /api/health` without contacting the
database or an external provider.

For local Windows testing against Valhalla published on host port 8002, use
`host.docker.internal`; `localhost` inside the web container refers to that container:

```powershell
docker run --rm --name waypost-web -p 3000:3000 `
  -e PORT=3000 `
  -e ROUTING_PROVIDER=valhalla `
  -e VALHALLA_URL=http://host.docker.internal:8002 `
  -e DATABASE_URL=<local-container-reachable-postgres-url> `
  -e AUTH_SECRET=<development-auth-secret> `
  -e AUTH_TRUST_HOST=true `
  waypost-web:local
```

Provider features additionally require `HERE_API_KEY`, `GOOGLE_MAPS_API_KEY`,
`GEMINI_API_KEY`, and `GEMINI_MODEL`. Raw HERE archiving is opt-in through
`RAW_PROVIDER_ARCHIVE_ENABLED`, `RAW_PROVIDER_ARCHIVE_BUCKET`, and `AWS_REGION`; local
containers can receive AWS credentials through an explicit development-only mount or
credential source. Deployed containers must omit `AWS_PROFILE` and use their ECS task role.
Local credential authentication also remains opt-in through the documented
`LOCAL_AUTH_*` settings. No application environment variable uses a `NEXT_PUBLIC_` prefix,
so provider keys and database/auth configuration are server-only and are not embedded in
browser JavaScript.

For AWS RDS, set `RDS_SSL_ROOT_CERT=/app/certs/global-bundle.pem` and supply `DATABASE_URL`
as a secret. The production image contains the AWS RDS global CA bundle at that path. When
the CA variable is set, the application validates the PEM before creating the pool and uses
Node TLS with certificate and hostname verification. An optional URL `sslmode` must be
`verify-full`; insecure modes are rejected. Local connections keep their existing behavior
when `RDS_SSL_ROOT_CERT` is unset.

The bundled public CA comes from
`https://truststore.pki.rds.amazonaws.com/global/global-bundle.pem` and is pinned by SHA-256
`e5bb2084ccf45087bda1c9bffdea0eb15ee67f0b91646106e466714f9de3c7e3`.

Set `AUTH_TRUST_HOST=true` only when the container is behind the deployment's trusted ingress
(or for the local published-port smoke test). Keep the default false for untrusted direct-host
deployments.

## Exploration Intelligence read model

`public.attractions` is the source of truth for Exploration Intelligence. The runtime map
reads the derived `attraction_h3_category_aggregates` and `attraction_h3_cells` tables.
The rebuild scopes source rows to `source_group='attractions'`, validates every category
and coordinate, and generates H3 resolutions 4 through 10. Dataset growth requires no
hardcoded count changes.

Validate and aggregate locally without changing the read model:

```powershell
npm run data:validate-exploration-intelligence
```

Run the transactional local rebuild only after the dry-run passes:

```powershell
npm run data:build-exploration-intelligence
```

Known categories whose canonical mapping is `null`, including `Other`, remain in the generic
model and do not participate in personalization. Null-category rows are reported and skipped.
Unknown non-null categories or any invalid coordinate fail before replacement begins. A PostgreSQL advisory lock prevents
concurrent rebuilds. Replacement, integrity checks, and the metadata version update share
one transaction, so failure preserves the prior read model and model version. Runtime
normalization cache keys include this version and refresh naturally after a successful build.

The successful report gives source validation counts, per-resolution cell/count totals,
the resolution-4 centroid extent, transaction status, and active model version. Verify that
every resolution total equals `accepted_row_count` in
`public.exploration_intelligence_metadata` before treating the build as current.

```powershell
npm run data:verify-exploration-intelligence
```

For standalone Python processing of archived HERE responses into S3 analytics records,
see [the ETL setup, schema, and smoke-test commands](etl/README.md).

## Author

Sergei Tiupanov, Senior GIS / Geospatial Data Engineer - [LinkedIn](https://www.linkedin.com/in/sergei-tiupanov-gis)
