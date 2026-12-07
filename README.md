# mule-test-api

Minimal Mule 4 app (Mule 4.13.1, Java 17) with a GitHub Actions pipeline that builds,
runs MUnit tests, publishes to Exchange and deploys to CloudHub 2.0.

## Endpoints
| Method | Path | Example response |
|---|---|---|
| GET | `/api/hello?name=Mule` | `{"message":"Hello, Mule!","environment":"dev",...}` |
| GET | `/api/health` | `{"status":"UP"}` |

Run locally in Anypoint Studio, then `curl http://localhost:8081/api/hello?name=Mule`.

## Pipelines
- `.github/workflows/build.yml` – on push to `develop` / `main`: packages the app and uploads the JAR.
- `.github/workflows/deploy.yml` – manual (Actions → mulesoft-deployment-pipeline → Run workflow):
  choose `DEV` / `SIT` / `PROD`, replicas and vCores. Publishes `1.0.0` to Exchange if it
  isn't there yet, then deploys `mule-test-api-dev` / `-sit` / `mule-test-api` (PROD).
  DEV/SIT deploy to private space `Cloudhub-US-East-2`; PROD uses secret `ANYPOINT_TARGET_PROD`.

## Required GitHub configuration
Secrets: `ANYPOINT_CLIENT_ID_{DEV,SIT,PROD}`, `ANYPOINT_CLIENT_SECRET_{DEV,SIT,PROD}`,
`ANYPOINT_ENV_ID_{DEV,SIT,PROD}`, `ANYPOINT_ORG_ID`, `ANYPOINT_TARGET_PROD`.
Optional variables: `PUBLIC_URL_{DEV,SIT,PROD}` (this app uses the default CloudHub URL, so leave unset).
GitHub environments: `DEV`, `SIT`, `PROD`.

The deploy workflow rewrites `target`, `environment`, `applicationName`, `replicas`,
`vCores` and `javaVersion` in `cloudhub2Deployment` and rejects any unresolved `${...}`,
`instanceType`, enabled autoscaling or `properties` blocks, so keep `pom.xml` free of those.

`groupId` in `pom.xml` must be the Anypoint org ID (`6532180a-1fbf-4f5a-bd16-a00c851d06a4`).
Bump `<version>` to publish a new Exchange version; the same version is otherwise reused.
