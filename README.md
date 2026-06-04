# AI/ML Governance — Policy as Code

ML workloads are different from regular application workloads in a few important ways: they use expensive GPU instances, they deploy models that need an audit trail, and in regulated environments (EU AI Act, GDPR) you need to know exactly what model version is running in production and who deployed it.

This repo implements governance at two layers:

**Terraform/Sentinel** — blocks unauthorized GPU instance types and missing cost tags at plan time, before anything is provisioned. Cheaper to fail here than to explain a surprise $10,000 cloud bill.

**Kubernetes/OPA Gatekeeper** — admission webhooks that prevent model deployments without required labels, model registry references, and risk classifications. The annotation requirements directly map to EU AI Act Article 9 (risk management) obligations.

## Two-layer enforcement

```
Developer writes Terraform
         │
         ▼
Sentinel policy checks plan
  ├── Approved GPU instance? (p3, g4dn, inf1 only)
  ├── Required tags present? (team, project, cost-centre, environment, model-name)
  └── Dev/staging GPU needs approval tag?
         │
         ▼ (passes Sentinel)
terraform apply → EKS cluster + node groups

Developer deploys model via kubectl
         │
         ▼
OPA Gatekeeper admission webhook
  ├── Required labels? (model-name, model-version, team, environment)
  ├── Model registry annotation present? (MLflow URI)
  └── Risk assessment annotation? (low/medium/high for EU AI Act)
         │
         ▼ (passes OPA)
Model deployment created in ml-workloads namespace
```

## Deploying

```bash
# Install Gatekeeper
kubectl apply -f https://raw.githubusercontent.com/open-policy-agent/gatekeeper/release-3.15/deploy/gatekeeper.yaml

# Apply constraint templates and constraints
kubectl apply -f opa-policies/templates/
kubectl apply -f opa-policies/constraints/

# Sentinel policies apply automatically in Terraform Cloud/Enterprise
# For local testing:
sentinel apply sentinel-policies/restrict-gpu-instances.sentinel
```

## Testing the policies

```bash
# This should be DENIED (missing required labels)
kubectl apply -f - <<EOF
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-model
  namespace: ml-workloads
spec:
  replicas: 1
  selector:
    matchLabels:
      app: my-model
  template:
    metadata:
      labels:
        app: my-model  # Missing: model-name, model-version, team, environment
    spec:
      containers:
        - name: model
          image: my-model:latest
EOF

# This should be ALLOWED
kubectl apply -f - <<EOF
...
metadata:
  labels:
    app: my-model
    model-name: churn-predictor
    model-version: v2.1.0
    team: data-science
    environment: production
  annotations:
    ml.pratik.io/model-registry-path: "models:/churn-predictor/Production"
    ml.pratik.io/risk-assessment: "low"
EOF
```

## EU AI Act alignment

The annotations enforced by OPA map to specific Act requirements:

| Annotation | EU AI Act Article |
|-----------|------------------|
| `model-version` | Art. 11 — Technical documentation with version |
| `ml.pratik.io/model-registry-path` | Art. 12 — Record keeping |
| `ml.pratik.io/risk-assessment` | Art. 9 — Risk management system |
| `team` | Art. 22 — Accountability |

---

## Architecture

The full architecture diagram is in [architecture.drawio](./architecture.drawio). Open it at [app.diagrams.net](https://app.diagrams.net) — File → Open from Device → select the file.
