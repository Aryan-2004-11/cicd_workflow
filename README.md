# cicd_workflow — Centralized CI/CD for Palmonas-Demifi

All GitHub Actions logic for the org lives here **once**, as reusable
(`workflow_call`) workflows. Every app repo calls them with a tiny stub instead
of copy-pasting hundreds of lines of YAML. Update a workflow here → every repo
gets it on its next run.

- **Auth:** GitHub → AWS via **OIDC** (no static keys).
- **Deploy:** GitHub → EC2 via **SSM** (no SSH, no open port 22).
- **Release model:** build once on `dev`, promote the *same image* on `main`.

---

## Architecture

All logic lives here. The **PR gate is enforced org-wide via a ruleset** — Go
app repos need **no PR-check file at all**. The only per-repo file is a tiny
`cd.yml` (CD needs per-repo values like the ECR repo and EC2 instance id).

```
┌──────────────────────────────────────────────────────────┐
│  Palmonas-Demifi/cicd_workflow   (THIS REPO)               │
│  .github/workflows/                                        │
│    reusable-pr-check.yml   (workflow_call)                 │
│    reusable-cd-dev.yml     (workflow_call)                 │
│    reusable-cd-main.yml    (workflow_call)                 │
│    org-pr-gate.yml         (standalone → calls pr-check)   │ ← ruleset runs this
└──────────────────────────────────────────────────────────┘
        │                                          │
        │ Org Ruleset (target: Go repos by         │ cd.yml stub:
        │ property `stack = go`) runs org-pr-gate   │ uses: ...@main
        ▼ on every PR — NO file in the app repo     ▼  + secrets: inherit
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│ cicd_test    │      │ service-b    │      │ service-c    │   ← Go app repos
│  cd.yml only │      │  cd.yml only │      │  cd.yml only │
└──────────────┘      └──────────────┘      └──────────────┘
   PR gate: enforced centrally, zero file in the repo
   CD:      one small cd.yml stub per repo
```

- **PR gate (CI):** org ruleset → `org-pr-gate.yml` → `reusable-pr-check`. **No
  code in the app repo.** Tag a new Go repo with the property → instantly covered.
- **CD:** each repo keeps a small `cd.yml` (it runs on *push* and needs per-repo
  `ECR_REPOSITORY` / `EC2_INSTANCE_ID`).

---

## The pipeline

```
feature/* --PR--> dev --PR--> main
    │              │           │
    │ pr-check     │ pr-check  │ pr-check          (pull_request)
    │              │ push      │ push
    │              ▼           ▼
    │      reusable-cd-dev   reusable-cd-main
    │      ┌──────────────┐  ┌─────────────────────────────┐
    │      │ PR gate+tests│  │ promote :dev → :prod/:latest │
    │      │ docker build │  │ deploy to EC2 via SSM:       │
    │      │ push ECR     │  │   docker login (runner token)│
    │      │  :dev :<sha> │  │   run postgres + pull :prod  │
    │      └──────────────┘  │   run app on :80             │
    │                        └─────────────────────────────┘
```

An image is built and validated **once** on `dev`; `main` promotes the same
bytes and deploys them. Prod runs exactly what was tested.

### Image tagging
Merging `dev → main` creates a new merge commit (different SHA), so we **don't**
promote by SHA. On `dev` we push `:<git-sha>` (audit) **and** a moving `:dev`
tag; on `main` we re-tag the existing `:dev` manifest as `:prod`/`:latest`.

### CD hardening
- **`clean()`** strips stray whitespace/newlines from inputs (a trailing newline
  in a secret silently breaks `docker login`).
- **ECR idempotency** — on `dev`, skip build/push if the SHA image already exists.
- **`concurrency: cancel-in-progress: false`** on CD — never cancel an in-flight
  build/promote/deploy. (PR gate uses `true` to save CI minutes.)

---

## Reusable workflows

| File | App-repo trigger | What it does |
|---|---|---|
| `reusable-pr-check.yml` | `pull_request` → dev/main | gofmt · vet · test · race · coverage ≥80% (core pkgs) · golangci-lint v2 · govulncheck · gosec · gitleaks · trivy · docker-build · docs/structure. **No Sonar/CodeQL.** |
| `reusable-cd-dev.yml` | `push` → dev | runs the PR gate, builds the image, pushes `:<sha>` + `:dev` to ECR (OIDC). |
| `reusable-cd-main.yml` | `push` → main | promotes `:dev` → `:prod`/`:latest`, then **deploys to EC2 via SSM** (postgres + app on :80). |

---

## What the PR gate checks (`reusable-pr-check`)

Every job runs on each PR. The hard-gate ones must pass before merge (enforced
via branch protection or a ruleset).

| Job | Tool | What it verifies | Blocks merge? |
|---|---|---|:---:|
| **Test & Coverage** | `go` | deps resolve & verify, `gofmt` clean, `go vet`, **all tests pass**, **race-free** (`-race`), **core coverage ≥ 80%** | ✅ |
| **golangci-lint** | golangci-lint v2 | 14 linters: `govet, staticcheck, errcheck, ineffassign, unused, misspell, revive, gosec, funlen (≤40 lines), gocognit, nestif, dupl, errorlint, gocritic` | ✅ |
| **govulncheck** | govulncheck | no **known-vulnerable** code paths in deps/stdlib | ✅ |
| **gosec** | gosec | insecure code patterns (logged) | ✅ (scan) |
| **Docker Build** | buildx | the `Dockerfile` actually builds | ✅ |
| **Structure & Docs** | shell | `README.md`, `STRUCTURE.md`, `DEPLOYMENT.md`, `docs/API.md` + `deployment/{docker,k8s,nginx}` exist | ✅ |
| **gitleaks** | gitleaks | committed secrets/credentials | ⚪ non-blocking (needs org license) |
| **trivy** | trivy | dependency CVEs / misconfig | ⚪ report-only |

> Net effect: a PR that doesn't compile, isn't formatted, fails a test, drops
> coverage below 80%, violates a coding standard, pulls in a vulnerable
> dependency, or breaks the Docker build **cannot be merged.** Reviewers spend
> time on design, not mechanics.

---

## App-repo files — what you actually need

There are two paths for the **PR gate**; **CD always needs `cd.yml`**.

| File in app repo | With org ruleset (recommended) | Without ruleset (manual stubs) |
|---|:---:|:---:|
| `pr-check.yml` | ❌ **not needed** — ruleset runs `org-pr-gate.yml` centrally | ✅ copy the stub |
| `cd.yml` | ✅ **required** (push-triggered; needs per-repo ECR repo + instance id) | ✅ required |

So once the **org ruleset** is enabled, each Go repo needs **only `cd.yml`** plus
its variables/secrets — **no `pr-check.yml`.** Delete any old monolithic
`pr-check.yml` / `deploy.yml`. The example stubs live in
[`examples/app-repo/.github/workflows/`](examples/app-repo/.github/workflows).

> ⚠️ **Caller-permission rule.** Any workflow that calls a reusable must grant
> the permissions the reusable requests, or the run fails at startup
> ("requesting '…: write' but only allowed '…: none'").
> - `cd.yml` declares `permissions: { id-token: write, contents: read }` (OIDC).
> - The ruleset path is already handled: `org-pr-gate.yml` carries
>   `contents: read`, so app repos need nothing for the PR gate.

---

## Required secrets & variables

Set at **org level** (shared) or per-repo. `secrets: inherit` passes them down.

| Name | Type | Scope | Used by | Example |
|---|---|---|---|---|
| `AWS_ROLE_ARN` | secret | org | cd-dev, cd-main | `arn:aws:iam::<ACCOUNT_ID>:role/github-actions-ecr` |
| `AWS_REGION` | variable | org | cd-dev, cd-main | `ap-south-1` |
| `ECR_REPOSITORY` | variable | **per-repo** | cd-dev, cd-main | `cicd_test` |
| `EC2_INSTANCE_ID` | variable | **per-repo** | cd-main (deploy) | `i-0abc…` |
| `APP_JWT_SECRET` | secret | per-repo | cd-main (deploy) | `openssl rand -hex 32` (only if the app uses JWT) |
| `GITLEAKS_LICENSE` | secret | org | pr-check | (only for org repos) |

---

## One-time AWS setup (CloudShell)

Set your values once:
```bash
ACCOUNT_ID=<your-account-id>; REGION=ap-south-1; ORG=Palmonas-Demifi
```

### 1. GitHub OIDC provider (once per account)
```bash
aws iam create-open-id-connect-provider \
  --url https://token.actions.githubusercontent.com \
  --client-id-list sts.amazonaws.com \
  --thumbprint-list 6938fd4d98bab03faadb97b34396831e3780aea1 || true
```

### 2. Role `github-actions-ecr` (GitHub → AWS)
Trust scoped to the org; permissions for ECR push **and** pull, plus SSM send.
```bash
cat > trust.json <<EOF
{ "Version":"2012-10-17","Statement":[{
  "Effect":"Allow",
  "Principal":{"Federated":"arn:aws:iam::${ACCOUNT_ID}:oidc-provider/token.actions.githubusercontent.com"},
  "Action":"sts:AssumeRoleWithWebIdentity",
  "Condition":{"StringEquals":{"token.actions.githubusercontent.com:aud":"sts.amazonaws.com"},
               "StringLike":{"token.actions.githubusercontent.com:sub":"repo:${ORG}/*"}}}]}
EOF
aws iam create-role --role-name github-actions-ecr --assume-role-policy-document file://trust.json

# ECR push + PULL (GetDownloadUrlForLayer is required to pull!)
cat > ecr-policy.json <<EOF
{ "Version":"2012-10-17","Statement":[
  {"Sid":"Auth","Effect":"Allow","Action":"ecr:GetAuthorizationToken","Resource":"*"},
  {"Sid":"PushPull","Effect":"Allow","Action":[
     "ecr:BatchCheckLayerAvailability","ecr:InitiateLayerUpload","ecr:UploadLayerPart",
     "ecr:CompleteLayerUpload","ecr:PutImage","ecr:BatchGetImage",
     "ecr:GetDownloadUrlForLayer","ecr:DescribeImages"],
   "Resource":"arn:aws:ecr:${REGION}:${ACCOUNT_ID}:repository/*"}]}
EOF
aws iam put-role-policy --role-name github-actions-ecr --policy-name ecr-push-promote --policy-document file://ecr-policy.json

# SSM send (so CD can command the EC2 instance)
cat > ssm-policy.json <<EOF
{ "Version":"2012-10-17","Statement":[
  {"Sid":"SSMSend","Effect":"Allow","Action":"ssm:SendCommand","Resource":[
     "arn:aws:ec2:${REGION}:${ACCOUNT_ID}:instance/*",
     "arn:aws:ssm:${REGION}::document/AWS-RunShellScript"]},
  {"Sid":"SSMRead","Effect":"Allow",
   "Action":["ssm:GetCommandInvocation","ssm:ListCommandInvocations","ssm:ListCommands"],
   "Resource":"*"}]}
EOF
aws iam put-role-policy --role-name github-actions-ecr --policy-name ssm-deploy --policy-document file://ssm-policy.json

aws iam get-role --role-name github-actions-ecr --query 'Role.Arn' --output text  # → AWS_ROLE_ARN
```

### 3. Role `ec2-cicd-app` (the EC2 instance)
```bash
cat > ec2-trust.json <<'EOF'
{ "Version":"2012-10-17","Statement":[{"Effect":"Allow","Principal":{"Service":"ec2.amazonaws.com"},"Action":"sts:AssumeRole"}]}
EOF
aws iam create-role --role-name ec2-cicd-app --assume-role-policy-document file://ec2-trust.json
aws iam attach-role-policy --role-name ec2-cicd-app --policy-arn arn:aws:iam::aws:policy/AmazonSSMManagedInstanceCore       # SSM receive
aws iam attach-role-policy --role-name ec2-cicd-app --policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly # ECR pull
aws iam create-instance-profile --instance-profile-name ec2-cicd-app
aws iam add-role-to-instance-profile --instance-profile-name ec2-cicd-app --role-name ec2-cicd-app
```

### 4. Per-app: ECR repo + EC2 instance
```bash
# ECR repo (MUTABLE so main can re-tag) — one per app
aws ecr create-repository --repository-name <repo> --region $REGION --image-tag-mutability MUTABLE

# EC2 instance: Ubuntu/AL2023, t3.micro, instance-profile ec2-cicd-app,
# SG open on :80, user-data installs Docker + compose. (See app repo deployment/.)
```

> **SSM is two halves:** *send* = `ssm-deploy` on `github-actions-ecr`; *receive*
> = `AmazonSSMManagedInstanceCore` on `ec2-cicd-app`. Both are required.

---

## One-time GitHub setup

1. This repo holds the three reusable workflows.
2. **Settings → Actions → General → Access → "Accessible from repositories in
   the organization"** (so app repos can call these workflows).
3. In each app repo: add the two stubs; set its `ECR_REPOSITORY`,
   `EC2_INSTANCE_ID` variables + `APP_JWT_SECRET` secret.
4. Branch protection: `dev` requires the PR gate; `main` requires PR + approvals.
5. Pin reusables at `@main`; move to `@v1` tags later for stability.

---

## Zero-stub enforcement (org-wide — for org owners)

The stubs above are **opt-in** (each repo adds 2 small files). To enforce the PR
gate on **every** repo with **no file committed to those repos at all**, an org
owner can use **Organization Rulesets → Required workflows**.

**1.** ✅ Already provided — this repo ships
[`.github/workflows/org-pr-gate.yml`](.github/workflows/org-pr-gate.yml), a
standalone wrapper that calls `reusable-pr-check`. (A required workflow must be
standalone, not `workflow_call`-only — this is the "stub", hosted centrally
instead of copied into every repo.)

**2.** Tag your Go repos with a **custom property** (so targeting auto-scales):
- Org → **Settings → Custom properties** → new property, e.g. `stack` with
  values `go` / `node` / `python`.
- Set `stack = go` on each Go repo (Repo → Settings → Custom properties).

**3.** Org → **Settings → Rules → Rulesets → New branch ruleset**:
- **Target repositories:** choose **"Dynamic list by property"** → `stack = go`
  (or "Select repositories" by name pattern like `*-service`). ⚠️ **not "All
  repositories"** — a Go gate would fail on a Python/Node repo.
- **Target branches:** `main` (and `dev`).
- **Rule:** *"Require workflows to pass before merging"* → select
  `Palmonas-Demifi/cicd_workflow` → `org-pr-gate.yml@main`.

**4.** Now every targeted repo's PRs run the gate **automatically** — nothing
committed to those repos, and they **can't remove or bypass it.** Tag a brand-new
Go repo `stack = go` and it's instantly covered (no ruleset edit needed).

### Selecting target repos — the 3 options
| Option | How | Best for |
|---|---|---|
| **By property** (recommended) | `stack = go` dynamic list | auto-onboards new Go repos |
| **Select repositories** | name patterns (`*-api`, `go-*`) + include/exclude | a fixed known set |
| **All repositories** | every repo | org-wide policies (not a Go-specific gate) |

### What this does and doesn't cover
| | Stub approach | Required-workflow (zero-stub) |
|---|---|---|
| File in each app repo | 2 tiny files | **none** |
| Who configures | any dev | **org owner only** |
| Can a repo opt out | yes (edit its stub) | **no (enforced)** |
| **PR gate (CI)** | ✅ | ✅ |
| **CD (build/promote/deploy)** | ✅ via `cd.yml` | ⚠️ still needs the `cd.yml` stub |

> The **PR gate** is perfect for zero-stub org enforcement. **CD** still uses the
> `cd.yml` stub because it runs on *push* and needs **per-repo values**
> (`ECR_REPOSITORY`, `EC2_INSTANCE_ID`) — those differ per service, so they can't
> be fully blanket-enforced. (You can shrink that too with naming conventions +
> org variables, but a small `cd.yml` is the practical norm.)

---

## Onboarding a NEW app repo

The shared pieces (OIDC provider, both IAM roles) already exist — **don't redo
them.** Per new repo you only:
1. `aws ecr create-repository --repository-name <repo> --image-tag-mutability MUTABLE`
2. Launch (or reuse) an EC2 instance with the `ec2-cicd-app` profile.
3. Add the 2 stub files (`pr-check.yml`, `cd.yml`).
4. Set repo variables `ECR_REPOSITORY`, `EC2_INSTANCE_ID` + secret `APP_JWT_SECRET`.

> The PR gate + dev build/push are fully generic. The **deploy** step is shaped
> for a Go+Postgres app; a different app needs its own runtime env (parameterize
> `reusable-cd-main` if you run varied app types).

---

## Troubleshooting (lessons learned)

| Symptom | Cause | Fix |
|---|---|---|
| `requesting 'security-events: write' but only allowed 'none'` | reusable asked for a permission the caller didn't grant | grant it in the caller stub, or drop it from the reusable (we removed SARIF upload) |
| `requesting 'id-token: write' but only allowed 'none'` | OIDC needs id-token in the **caller** | add `permissions: { id-token: write, contents: read }` to `cd.yml` |
| `Package 'awscli' has no installation candidate` (Ubuntu 24.04) | no `awscli` apt package | fetch the ECR token on the **runner** and pass it; instance only needs Docker |
| `not authorized to perform: ecr:GetDownloadUrlForLayer` | push perms ≠ pull perms | add `ecr:GetDownloadUrlForLayer` to the role |
| "Re-run failed jobs" ignores a workflow fix | re-run **pins** the reusable to the original SHA | push a **new** commit to trigger a fresh run (re-resolves `@main`) |
| deploy gets `instanceIds=[]` | `EC2_INSTANCE_ID` empty | set it as a **repo Variable** (not Secret, not Environment) |

---

## Security notes
- **OIDC, not static keys** — short-lived creds, nothing to leak.
- **SSM, not SSH** — no key pairs, no inbound port 22.
- ⚠️ The app's `JWT_SECRET` currently rides inside the SSM command (base64,
  visible in SSM history). For production, store it in **SSM Parameter Store /
  Secrets Manager** and have the instance fetch it at runtime.
- Scope the trust policy to your org (`repo:Palmonas-Demifi/*`), never `*`.
