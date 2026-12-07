# sample-hello-api

Minimal Mule 4 app (Mule 4.13.1, Java 17) with a GitHub Actions pipeline that builds,
runs MUnit tests, publishes to Exchange and deploys to CloudHub 2.0.

## Endpoints
| Method | Path | Example response |
|---|---|---|
| GET | `/api/hello?name=Mule` | `{"message":"Hello, Mule!","environment":"dev",...}` |
| GET | `/api/health` | `{"status":"UP"}` |

Run locally in Anypoint Studio, then `curl http://localhost:8081/api/hello?name=Mule`.

## Pipeline (`.github/workflows/ci-cd.yml`)
- **Pull request → main**: build + MUnit tests only.
- **Push to main**: build, test, deploy to `DEV`.
- **Manual run (Actions → MuleSoft CI/CD → Run workflow)**: deploy to `DEV`, `SIT` or `PROD`.

The app is deployed as `sample-hello-api-<env>` with version `1.0.<run number>`.

## One-time setup

### 1. Connected App (Anypoint → Access Management → Connected Apps)
Create an app that **acts on its own behalf (client credentials)** with these scopes on
the business group and target environments:
- Exchange: **Exchange Contributor**
- Runtime Manager: **Create Applications**, **Delete Applications**, **Read Applications**,
  **Manage Settings**, **Read Servers**
- General: **View Environment**, **View Organization**

### 2. GitHub repository secrets (Settings → Secrets and variables → Actions)
| Secret | Value |
|---|---|
| `ANYPOINT_CLIENT_ID` | Connected app client ID |
| `ANYPOINT_CLIENT_SECRET` | Connected app client secret |

### 3. GitHub environments (Settings → Environments)
Create `DEV`, `SIT`, `PROD` (add required reviewers on `PROD`). Optional variables per
environment (defaults in brackets):
| Variable | Meaning |
|---|---|
| `ANYPOINT_ENVIRONMENT` | Anypoint environment name [`Sandbox`] |
| `CH2_TARGET` | CloudHub 2.0 region or private space name [`Cloudhub-US-East-2`] |
| `REPLICAS` | Replica count [`1`] |
| `VCORES` | vCores per replica [`0.1`] |

### 4. Org ID
`groupId` in `pom.xml` must be your Anypoint org / business group ID
(currently `c8def9ee-896d-4050-8f92-f2590e910673`).
