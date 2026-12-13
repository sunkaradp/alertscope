# AlertScope

[![ci](https://github.com/sunkaradp/alertscope/actions/workflows/ci.yml/badge.svg)](https://github.com/sunkaradp/alertscope/actions/workflows/ci.yml)

Alertmanager webhook that does the first look at an alert. It pulls the metrics, logs and pod
events around the alert, asks an LLM what is going on, and posts the answer to Slack.

I'm on call for a Kubernetes setup at work and most alerts start the same way: open Grafana,
find the pod, check restarts and memory, grep Loki, `kubectl describe`. I wanted that part done
before I open my laptop.

## Try it locally

Needs Docker. Starts Prometheus, Alertmanager, Loki, Alloy, Grafana, AlertScope and a small
service that breaks on purpose.

~~~bash
cp .env.example .env
make up
make break MODE=leak      # errors | slow | leak | crash
# wait a minute, then open http://localhost:3000/d/alertscope
make fix
make down
~~~

`make fire` sends a test alert straight to the webhook. The default model is `stub` (a few
regexes, no cloud account needed). Set `ALERTSCOPE_LLM_PROVIDER=bedrock` or `vertex` in `.env`
for a real model.

## What it does per alert

1. Re-runs the alert's own PromQL for the last 15 minutes.
2. If there is a `pod` label: restarts, memory against limit, CPU, last termination reason.
3. Error lines and recent lines for that pod from Loki.
4. Pod status and events from the Kubernetes API.
5. Asks Claude on Bedrock or Gemini on Vertex for cause, evidence, next steps and confidence (JSON).
6. Posts to Slack and writes one JSON log line, which the Grafana dashboard reads.

The same alert is skipped for 30 minutes. If Prometheus, Loki or the model fails, it posts
whatever it has.

## Deploy to GKE

The pod calls AWS Bedrock without access keys: AWS IAM trusts the GKE cluster as an OIDC
provider and only the `alertscope/alertscope` service account can assume the role. GitHub
Actions pushes images with Workload Identity Federation, so no keys in repo secrets either.

~~~bash
cd infra/gcp && cp terraform.tfvars.example terraform.tfvars
terraform init -backend-config="bucket=<project>-tfstate" && terraform apply

cd ../aws && cp terraform.tfvars.example terraform.tfvars   # cluster_oidc_issuer from gcp output
terraform init -backend-config="bucket=<bucket>" -backend-config="region=eu-central-1" && terraform apply

# Argo CD, then it syncs everything else from gitops/
kubectl create ns argocd
kubectl apply -n argocd --server-side -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl create ns alertscope
kubectl -n alertscope create secret generic alertscope-slack --from-literal=SLACK_WEBHOOK_URL=...
kubectl -n alertscope create secret generic alertscope-webhook --from-literal=ALERTSCOPE_WEBHOOK_TOKEN="$(openssl rand -hex 32)"
kubectl apply -f gitops/root.yaml
~~~

Set `PROJECT_ID` and `AWS_ACCOUNT_ID` in `gitops/values/`, and the repo variables
`GCP_WIF_PROVIDER`, `GCP_CI_SA` and `REGISTRY` from the Terraform outputs. Enable Anthropic
model access in the Bedrock console once.

Cost: 2 x `e2-standard-2` spot nodes is about $30-45 a month; I scale the node pool to 0 when idle.

## Operating it

- `/healthz`, `/readyz`, `/metrics/`, `/incidents` (acknowledge and resolve)
- Bearer token on the webhook and API via `ALERTSCOPE_WEBHOOK_TOKEN`; required in the GitOps values
- Returns 503 above `ALERTSCOPE_MAX_PENDING_TASKS` (default 100) so Alertmanager retries
- Incidents in SQLite on a 5 Gi PVC; keep one replica, move to PostgreSQL for more
- Metrics: alerts received and skipped, analyses by confidence, analysis and LLM latency, tokens, collector errors

Config: environment variables with the `ALERTSCOPE_` prefix, see [config.py](app/src/alertscope/config.py).

## Not done yet

- Measure how often it finds the right cause (each breaker mode about 10 times, per model)
- Let the model ask for extra queries instead of one prompt
- Link past incidents and their fixes

MIT · Durga Prasad Sunkara
