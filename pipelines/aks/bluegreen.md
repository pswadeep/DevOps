Your YAML implements an AKS Blue-Green Deployment strategy using Helm, Kubernetes Services, and Azure DevOps Pipelines.

This is a good foundation for zero-downtime deployments. However, there are some important improvements I would recommend before using it in a production environment, particularly around automatic rollback, health checks, traffic switching, and release history.

I'll explain the complete architecture, how your YAML works, deployment procedures, rollback procedures, and alternative deployment methods.

# 1. Understand Blue-Green Deployment

Blue-Green deployment means maintaining two independent versions of your application inside the same AKS cluster.

- Blue: Currently running production version.
- Green: New version that you deploy and test.
- Traffic switching: Move users from Blue to Green after validation.

[Zero-Downtime Kubernetes Deployments | Medium](https://images.openai.com/static-rsc-4/zQSDH-dVOXFIq1ewNZHRd8rHxGLvKtWsUAadrZiBWkOczeozUxrQ_gq3GN2mrYdPVSECVzlcWXlM_I9W-_O072noSHNUVbR--y0P01Cmu0wzPiTWorF2K28_wXbnV8sDrPAKF3LqdfWkfEhoaFQvxH94YAFCRqcr_rT0ckUr_l0?purpose=inline)

[medium.com](https://medium.com/%40akhilmittal510/zero-downtime-kubernetes-deployments-using-ci-cd-a-practical-guide-for-cloud-engineers-13a4d189dc2a?utm_source=chatgpt.com)

### Example

Suppose your current application is running version 1.0.

| Component       | Blue         | Green        |
| --------------- | ------------ | ------------ |
| Application     | billing v1.0 | billing v2.0 |
| Kubernetes pods | 3            | 3            |
| Status          | Live         | Idle         |
| Traffic         | 100%         | 0%           |
| Health          | Healthy      | Testing      |

After successful deployment:

| Component   | Blue         | Green        |
| ----------- | ------------ | ------------ |
| Application | billing v1.0 | billing v2.0 |
| Status      | Idle         | Live         |
| Traffic     | 0%           | 100%         |
| Health      | Healthy      | Healthy      |

If version 2.0 has problems, switch traffic back to Blue.

The biggest advantage: You don't need to destroy your existing application before deploying the new version.

# 2. Understand your Azure DevOps YAML structure

Let's break down your pipeline.

## A. Pipeline name

```
name: aks-bluegreen-$(Date:yyyyMMdd)$(Rev:.r)
```

This generates a unique pipeline execution name.

Example:

```
aks-bluegreen-20261110.1
aks-bluegreen-20261110.2
aks-bluegreen-20261111.1
```

- `Date:yyyyMMdd`: Current date.
- `Rev:.r`: Incremental revision for that date.

This helps identify deployment executions.

## B. Trigger configuration

```
trigger: none
pr: none
```

This disables automatic execution.

Your pipeline will execute only when manually triggered or called by another pipeline.

This is useful for production release pipelines because you can separate:

1. CI pipeline – Build application.
2. CD pipeline – Deploy application.
3. Release pipeline – Switch production traffic.

## C. Parameters

```
parameters:
- name: environment
  type: string
  default: stage
  values: [stage, prod]

- name: imageTag
  displayName: Image tag (Build ID) to release
  type: string

- name: switchTraffic
  type: boolean
  default: false
```

These parameters control the deployment.

| Parameter     | Purpose              | Example      |
| ------------- | -------------------- | ------------ |
| environment   | Target environment   | stage / prod |
| imageTag      | Docker image version | 1052         |
| switchTraffic | Switch live traffic  | true / false |

Example execution:

```
environment = stage
imageTag = 1052
switchTraffic = false
```

This deploys the new application into the inactive environment without switching traffic.

Another execution:

```
environment = prod
imageTag = 1052
switchTraffic = true
```

This deploys and switches production traffic.

Important: `switchTraffic: false` does not mean the pipeline only tests. It still deploys the new release into the inactive color.

## D. Variable groups

```
variables:
- group: vg-shared
- group: vg-${{ parameters.environment }}
```

You are using Azure DevOps Library Variable Groups.

You should maintain three types of variables.

Azure DevOps Library

vg-shared

Common configuration for all environments.

- `acrLoginServer`
- `applicationName`
- `helmChartPath`
- `namespace`

vg-stage

- `rgName`
- `aksName`
- `replicaCount`
- `cpuLimit`
- `memoryLimit`

vg-prod

- `rgName`
- `aksName`
- `replicaCount`
- `cpuLimit`
- `memoryLimit`

The advantage is that you don't need to maintain separate YAML files for stage and production.

For secrets, use Azure Key Vault-backed variable groups or another secure secret-management integration.

## E. Stages and deployment jobs

```
stages:
- stage: bluegreen
  jobs:
  - deployment: release
```

You have one stage called `bluegreen`.

Inside that stage, you have a deployment job called `release`.

A deployment job is different from a normal job.

It supports Azure DevOps Environments, deployment history, approvals, and checks.

```
environment: ${{ parameters.environment }}
```

This associates your deployment with the corresponding Azure DevOps environment.

For example:

- `stage` → Azure DevOps Stage environment.
- `prod` → Azure DevOps Prod environment.

You can configure production approvals and checks in:

Azure DevOps → Pipelines → Environments → prod → Approvals and checks.

I recommend configuring manual approval before production traffic switching.

# 3. Detailed explanation of your deployment script

This is the most important part of your YAML.

## Step 1: Authenticate and prepare AKS

```
- checkout: self

- template: ../../templates/steps/aks-run.yml
```

You are calling a reusable YAML template.

Your template probably handles:

1. Azure service connection authentication.
2. AKS credentials.
3. Kubernetes context.
4. Executing the deployment script.

You pass:

```
parameters:
  serviceConnection: sc-azure-${{ parameters.environment }}
  resourceGroup: $(rgName)
  cluster: $(aksName)
```

For stage:

```
sc-azure-stage
```

For production:

```
sc-azure-prod
```

This is a good practice because authentication logic is maintained in one place.

## Step 2: Create or update the Kubernetes Service

```
kubectl apply -f k8s/bluegreen/service.yaml -n billing
```

This creates or updates the stable Kubernetes Service.

Example `service.yaml`:

```
apiVersion: v1
kind: Service

metadata:
  name: billing
  namespace: billing

spec:
  type: ClusterIP

  selector:
    app.kubernetes.io/name: orders-api
    color: blue

  ports:
    - name: http
      port: 8080
      targetPort: 8080
      protocol: TCP
```

This Service routes traffic to pods with these labels:

```
app.kubernetes.io/name = orders-api
color = blue
```

Currently, Blue is live.

[How to set up blue-green deployments with CircleCI - CircleCI](https://images.openai.com/static-rsc-4/NGYxqG8DS_Rj7YHGZ7wfiEdkoftHqdzQuKAaj_zpMudlmE8ehCJsAmC1b5IahoDgDg_wTIqAw4dr_NX46xNkpt6VPnML3rlSYlgiJA14yytyn53I5fMe-q0lQiyBJykLB6ogPSALZUAWh6qpuUse4qTeGJ7hEqx8I9rZQ6sDqXg?purpose=inline)

[circleci.com](https://circleci.com/blog/how-to-set-up-blue-green-deployments-with-circleci/?utm_source=chatgpt.com)

## Step 3: Identify the live color

```
LIVE=$(kubectl -n billing get svc billing \
  -o jsonpath='{.spec.selector.color}')
```

This reads the color from the existing Kubernetes Service selector.

Example:

```
LIVE=blue
```

This means Blue is currently receiving traffic.

## Step 4: Calculate the new color

```
NEW=$([ "$LIVE" = "blue" ] && echo green || echo blue)
```

The logic:

| Current LIVE | New NEW |
| ------------ | ------- |
| Blue         | Green   |
| Green        | Blue    |

This automatically chooses the inactive environment.

Example:

```
live=blue new=green
```

One important improvement: fail the pipeline if `LIVE` is empty or contains an unexpected value. Otherwise, your script silently assumes Blue is the correct initial deployment target.

## Step 5: Deploy the new version using Helm

```
helm upgrade --install billing-$NEW \
  k8s/helm/orders-api \
  -n billing \
  --set color=$NEW \
  --set service.enabled=false \
  --set image.repository=$(acrLoginServer)/billing \
  --set image.tag=${{ parameters.imageTag }} \
  --wait
```

This is where your new application version is deployed.

Let's understand every option.

| Command                 | Explanation                                  |
| ----------------------- | -------------------------------------------- |
| `helm upgrade`          | Upgrade an existing Helm release             |
| `--install`             | Install if release doesn't exist             |
| `billing-$NEW`          | Helm release name                            |
| `k8s/helm/orders-api`   | Helm chart location                          |
| `-n billing`            | Kubernetes namespace                         |
| `--set color=$NEW`      | Assign Blue or Green label                   |
| `service.enabled=false` | Disable the chart's normal Service           |
| `image.repository`      | ACR image repository                         |
| `image.tag`             | Image version                                |
| `--wait`                | Wait for supported resources to become ready |

Example:

```
Helm release: billing-green

Image:
myacr.azurecr.io/billing:1052

Namespace:
billing

Color:
green
```

Helm will create the new release independently of the existing release.

Important design consideration: You set `service.enabled=false`, but your next command tests `billing-green` as a Kubernetes Service.

```
curl http://billing-green:8080/healthz
```

If the chart does not create that Service, the test will fail.

You need to make sure that a separate Service named `billing-blue` and `billing-green` exists, or enable the chart Service and configure its name and selector correctly.

For a proper implementation, I recommend maintaining three Services:

```
billing          → Active traffic
billing-blue     → Blue-specific testing
billing-green    → Green-specific testing
```

The active Service is used by users. The color-specific Services are used for testing.

## Step 6: Test the inactive environment

```
kubectl -n billing run bg-test \
  --rm -i \
  --restart=Never \
  --image=curlimages/curl \
  -- curl -fsS http://billing-$NEW:8080/healthz
```

This creates a temporary Kubernetes pod.

Its purpose is to check whether the newly deployed application is healthy.

Example:

```
curl http://billing-green:8080/healthz
```

If the endpoint returns HTTP 200, the test succeeds.

If the endpoint returns an error, the pipeline stops:

```
|| {
  echo "idle colour unhealthy"
  exit 1
}
```

This is an important safety mechanism.

However, I recommend testing more than just `/healthz`.

For example:

- `/healthz` – Application process health.
- `/readyz` – Application readiness.
- `/api/version` – Verify the deployed version.
- `/api/billing/test` – Application-level integration test.
- Database connectivity.
- Dependency connectivity.

Also, Kubernetes readiness probes should be configured in your Helm chart.

## Step 7: Switch traffic

```
if [ "${{ parameters.switchTraffic }}" = "True" ]; then
  kubectl -n billing patch svc billing \
    -p "{\"spec\":{\"selector\":{\"app.kubernetes.io/name\":\"orders-api\",\"color\":\"$NEW\"}}}"
fi
```

This is the actual Blue-Green switch.

Before:

```
selector:
  app.kubernetes.io/name: orders-api
  color: blue
```

After:

```
selector:
  app.kubernetes.io/name: orders-api
  color: green
```

The Kubernetes Service now selects Green pods.

[Release Strategies in Kubernetes: From Canary Deployments to Progressive Delivery | by Salwan Mohamed | Medium](https://images.openai.com/static-rsc-4/6zENBbq6kq27WjXgtKEFSDrVt2lrDNY_k8QnGIlNep_835IQ6U-Y6EegHpWddPXn3TRrEXsnK-QIHE4l9V_BaoKjSpNDfQVm29ijRUs663t7e0p82D5pYlm_1Uppdm_q10HNu2yrg5mDAQJNtnvrMVDgjKcOoxi-YMeDTOfS6U4?purpose=inline)

[medium.com](https://medium.com/%40salwan.mohamed/release-strategies-in-kubernetes-from-canary-deployments-to-progressive-delivery-b8ea8fdf7906?utm_source=chatgpt.com)

The switch changes the Service selector. It does not immediately terminate Blue pods.

That is what makes rollback possible.

# 4. Complete deployment architecture

For an organization-level implementation, I recommend this structure.

## Azure DevOps → AKS Blue-Green CD

1\. CI Pipeline

Build → Test → Docker Build → Push to ACR

2\. Release Pipeline

Select Environment + Image Tag

3\. Pre-deployment validation

- Verify image exists in ACR
- Verify AKS connectivity
- Verify current live color
- Verify Helm release history
- Verify namespace and configuration

4\. Deploy inactive color

- Helm upgrade/install
- Create new pods
- Readiness probes
- Wait for rollout

5\. Validation

- Health checks
- API tests
- Integration tests
- Database connectivity
- Smoke tests

6\. Production approval

Manual approval and release checks

7\. Switch traffic

Change Kubernetes Service selector

8\. Post-deployment validation

- Verify active Service selector
- Smoke test production endpoint
- Monitor errors and latency
- Record deployment metadata

9\. Automatic rollback if needed

Switch Service back to previous color

One correction to the architecture: automatic rollback should run only when post-switch validation fails. A failure before switching should leave the previous live color untouched.

# 5. Rollback strategy – Important for production

Your existing YAML prints:

```
echo "Traffic now on $NEW. Rollback: patch the selector back to $LIVE"
```

But this is only a message. You haven't implemented an actual rollback mechanism.

There are three useful rollback methods.

## Method 1: Kubernetes Service selector rollback

This is the fastest rollback for Blue-Green deployments.

Suppose:

```
LIVE = blue
NEW = green
```

You deploy Green and switch traffic.

After deployment, Green has an issue.

Execute:

```
kubectl -n billing patch svc billing \
  --type=merge \
  -p '{"spec":{"selector":{"app.kubernetes.io/name":"orders-api","color":"blue"}}}'
```

Verify:

```
kubectl -n billing get svc billing \
  -o jsonpath='{.spec.selector.color}'
```

Expected:

```
blue
```



Recommended

&#x20;For your current architecture, this is the primary rollback mechanism.



Important: The old Blue pods must still exist and be healthy. Do not remove the previous release immediately after switching.

## Method 2: Helm rollback

Helm stores release history.

List releases:

```
helm list -n billing
```

Check history:

```
helm history billing-green -n billing
```

Rollback to the previous Helm revision:

```
helm rollback billing-green 1 \
  -n billing \
  --wait
```

Check deployment:

```
kubectl rollout status deployment \
  -n billing \
  --timeout=180s
```

However, there is an important difference:

- Kubernetes Service rollback changes which color receives traffic.
- Helm rollback changes the resources managed by a particular Helm release.

Helm rollback alone does not switch traffic back to Blue.

You need both operations if you want to restore an older version within the same color and redirect traffic appropriately.

## Method 3: Redeploy previous image tag

This method is useful when you want a controlled rollback using a known Docker image.

Example:

```
helm upgrade --install billing-blue \
  k8s/helm/orders-api \
  -n billing \
  --set color=blue \
  --set image.repository=myacr.azurecr.io/billing \
  --set image.tag=1045 \
  --wait
```

Here, `1045` is the previous known-good image tag.

After validating Blue:

```
kubectl -n billing patch svc billing \
  --type=merge \
  -p '{"spec":{"selector":{"app.kubernetes.io/name":"orders-api","color":"blue"}}}'
```

This is particularly useful when a previous version needs to be redeployed rather than simply reactivated.

# 6. Recommended automatic rollback implementation

I would add the following logic to your existing script.

The example assumes your Blue and Green deployments and color-specific Services already exist.

```
#!/bin/bash

set -euo pipefail

NAMESPACE="billing"
SERVICE="billing"
APP="orders-api"

LIVE=$(kubectl -n "$NAMESPACE" get svc "$SERVICE" \
  -o jsonpath='{.spec.selector.color}')

if [[ "$LIVE" != "blue" && "$LIVE" != "green" ]]; then
  echo "ERROR: Invalid active color: $LIVE"
  exit 1
fi

NEW=$([[ "$LIVE" == "blue" ]] && echo "green" || echo "blue")

echo "Current: $LIVE"
echo "Deploying: $NEW"

# Deploy inactive color
helm upgrade --install "billing-$NEW" \
  k8s/helm/orders-api \
  -n "$NAMESPACE" \
  --set color="$NEW" \
  --set service.enabled=false \
  --set image.repository="$(acrLoginServer)/billing" \
  --set image.tag="${IMAGE_TAG}" \
  --wait \
  --timeout 5m

# Check rollout
kubectl rollout status deployment \
  -n "$NAMESPACE" \
  -l "app.kubernetes.io/name=$APP,color=$NEW" \
  --timeout=180s

# Health check
kubectl -n "$NAMESPACE" run bg-test \
  --rm -i \
  --restart=Never \
  --image=curlimages/curl \
  -- curl -fsS "http://billing-$NEW:8080/healthz"

echo "Inactive deployment is healthy"

# Switch only when requested
if [[ "${SWITCH_TRAFFIC}" == "true" ]]; then

  echo "Switching traffic to $NEW"

  kubectl -n "$NAMESPACE" patch svc "$SERVICE" \
    --type=merge \
    -p "{\"spec\":{\"selector\":{\"app.kubernetes.io/name\":\"$APP\",\"color\":\"$NEW\"}}}"

  # Validate traffic
  if ! curl -fsS "$PRODUCTION_HEALTH_URL"; then

    echo "Production validation failed!"
    echo "Rolling back to $LIVE"

    kubectl -n "$NAMESPACE" patch svc "$SERVICE" \
      --type=merge \
      -p "{\"spec\":{\"selector\":{\"app.kubernetes.io/name\":\"$APP\",\"color\":\"$LIVE\"}}}"

    exit 1
  fi

  echo "Deployment successful: $NEW"

fi
```

This is an illustrative improved script, not a drop-in replacement yet. In particular, define `IMAGE_TAG`, `SWITCH_TRAFFIC`, and `PRODUCTION_HEALTH_URL` explicitly in the template, ensure the test Service exists, and use a retry-based health check rather than a single request.

Also, a single `curl` to the production health URL might not prove that the new color received the request. Validate the active selector and deployed version as well.

# 7. Different deployment methods in AKS

Blue-Green is only one of several deployment strategies.

Here are the major approaches used in enterprise DevOps.

[Understanding Kubernetes Pods Through YAML Configuration Files | by Pradyumna Kumar Das | Medium](https://images.openai.com/static-rsc-4/Y7HesA0UHza6iRofo8YrAdEd80Fq9xQp5nM6cx-KdgEdRaRX2uxptcdfrdZFKJlv4lOagWWnfN-vlLhaxBeA75eHlH3sOLm6uwCIiUw2DD11gp2lN8fMFu9vo8aWhiZOLR752n7U5Ig_pGx2KXIUG0Ek70QlmQz04xUMGAgS4ms?purpose=inline)

1\. Rolling Deployment

Gradually replaces old pods with new pods.

- Simple to implement.
- No duplicate full environment required.
- Possible coexistence of old and new versions.
- Rollback may take longer.

Best for standard applications

[Creating and Configuring Jenkins Agents | by Aruzhan Abduvali | Medium](https://images.openai.com/static-rsc-4/xBv8KyMzphc5VmJCzLrqDZ4UlHEb92KklQ0EyfNWq4yLvegC4Bebr33VAIWDYrX7zyYUqOfNLHWabfzUN64AHHDslRPitw4SKDu22znWCuDVmqtnWnq--hUt1E_Y8Bbzgi_G4IT9mRtj4o43baH72YlHWST1RZlFwVlXFE4R1Hw?purpose=inline)

2\. Blue-Green Deployment

Runs two versions independently and switches traffic.

- Fast traffic rollback.
- Full pre-production validation.
- Requires additional resources.

Best for critical releases

[Mastering Kubernetes Live Cluster Updates: A Complete DevOps and Platform Engineering Guide | by Salwan Mohamed | Medium](https://images.openai.com/static-rsc-4/A37L1UMbv-e8i6noWVs3wavk6L2JFVlQ_gcP7nMRdKDQK0Yn_ommzltK_Ss1H0hQrDMuK004IdEYlLjk8SdgqxCxvQWdlcRQzgUijna6O7HT2Sl0uTAwb1d4B8noWi0UE2Qk77-L8Wrlq5jga92oan1sZ_M_L9Y9Su11sgFoZLU?purpose=inline)

3\. Canary Deployment

Sends a small percentage of traffic to the new version.

Example:

- 95% → Old version.
- 5% → New version.

Gradually increases traffic after monitoring.

Best for high-traffic applications

[Release Strategies in Kubernetes: From Canary Deployments to Progressive Delivery | by Salwan Mohamed | Medium](https://images.openai.com/static-rsc-4/cJv-pV783BplnCagXuIGxMXBqXegytfCgb2d41e4L1IX2b9mRyj1mQ3xopxBN8MN81iTAJ39b2j7Osb6AhkIOuVlX5tNp4hJOVoSgoWRxWZeSjggWFFNZ4gCgGwEMAct72L7vXbZddVK5lE8azgCzPT-izJFcsihlrKBHd54J3A?purpose=inline)

4\. Progressive Delivery

Combines automated deployment, traffic management, metrics, and rollback.

Common technologies:

- Argo Rollouts
- Flagger
- Istio
- Prometheus

Best for enterprise platforms

[Day 12｜常見的四種 K8s 部署策略（Rolling / Recreate / Blue-Green / Canary - iT 邦幫忙::一起幫忙解決難題，拯救 IT 人的一天](https://images.openai.com/static-rsc-4/YmxnqeT40uQTdQkQugKApS7jSR8kmTlH44vRlvE2B2IW6v_l8RKbXko7CkgbaNhsPvmm7z9vl2PWGKZm3Vw3cJF0jQ6T14cEE4qO1ZqyQw1zUZmEc9Xo5OluGj2OKbkK3qNKAJYgO66WNsOCw8066XO7R6DCMaKC-jEoakLCutw?purpose=inline)

5\. Recreate Deployment

Stops the old version and starts the new version.

- Simple.
- Less infrastructure.
- Application downtime during replacement.

Useful for development environments or applications that cannot run two versions simultaneously.

## Comparison

| Strategy    | Downtime     | Extra resources | Rollback  |
| ----------- | ------------ | --------------- | --------- |
| Rolling     | Usually none | Low             | Moderate  |
| Blue-Green  | Usually none | High            | Very fast |
| Canary      | Usually none | Medium          | Fast      |
| Progressive | Usually none | Medium–High     | Automated |
| Recreate    | Yes          | Low             | Slower    |

# 8. Different traffic switching methods in AKS

Your current implementation uses a Kubernetes Service selector.

There are other ways to switch traffic.

| Method                    | How it works                              | Best use                      |
| ------------------------- | ----------------------------------------- | ----------------------------- |
| Kubernetes Service        | Changes pod selector                      | Simple Blue-Green             |
| NGINX Ingress             | Changes backend routing                   | Ingress-based applications    |
| Azure Application Gateway | Changes backend pool or routing           | Azure enterprise architecture |
| Istio                     | Routes traffic using VirtualService       | Advanced service mesh         |
| Gateway API               | HTTPRoute backend switching               | Modern Kubernetes networking  |
| Argo Rollouts             | Controls traffic and progressive releases | Automated delivery            |

For example, with Istio you can configure:

```
apiVersion: networking.istio.io/v1beta1
kind: VirtualService

metadata:
  name: billing

spec:
  hosts:
    - billing

  http:
    - route:
        - destination:
            host: billing
            subset: blue
          weight: 90

        - destination:
            host: billing
            subset: green
          weight: 10
```

You can start with 90/10 traffic and gradually move to 0/100.

This is Canary deployment rather than a simple Blue-Green switch.

# 9. Recommended project directory structure

For an organization-level Azure DevOps implementation, I would separate pipelines, reusable templates, Kubernetes manifests, Helm charts, and deployment scripts.

```
azure-devops-aks/
│
├── azure-pipelines/
│   │
│   ├── ci/
│   │   ├── build-api.yml
│   │   ├── build-frontend.yml
│   │   └── security-scan.yml
│   │
│   ├── cd/
│   │   ├── aks-rolling.yml
│   │   ├── aks-bluegreen.yml
│   │   ├── aks-canary.yml
│   │   └── aks-rollback.yml
│   │
│   └── templates/
│       │
│       ├── stages/
│       │   ├── build-stage.yml
│       │   ├── deploy-stage.yml
│       │   └── production-approval.yml
│       │
│       ├── jobs/
│       │   ├── deploy-helm.yml
│       │   ├── smoke-test.yml
│       │   └── rollback.yml
│       │
│       └── steps/
│           ├── aks-login.yml
│           ├── aks-run.yml
│           ├── acr-login.yml
│           └── helm-deploy.yml
│
├── k8s/
│   ├── bluegreen/
│   │   ├── service.yaml
│   │   ├── service-blue.yaml
│   │   └── service-green.yaml
│   │
│   └── helm/
│       └── orders-api/
│           ├── Chart.yaml
│           ├── values.yaml
│           └── templates/
│               ├── deployment.yaml
│               ├── service.yaml
│               ├── configmap.yaml
│               ├── ingress.yaml
│               └── hpa.yaml
│
├── scripts/
│   ├── deploy.sh
│   ├── switch-traffic.sh
│   ├── rollback.sh
│   ├── health-check.sh
│   └── validate-release.sh
│
└── README.md
```

This makes it easier to support multiple applications and environments.

# 10. Production-level improvements I recommend

Your current implementation is a good starting point, but I would address these before releasing it into production.

| Area               | Current implementation | Recommended                                                                 |
| ------------------ | ---------------------- | --------------------------------------------------------------------------- |
| Authentication     | Service connection     | Azure Resource Manager service connection with workload identity federation |
| Image validation   | Image tag supplied     | Verify image exists and is immutable                                        |
| Deployment         | Helm upgrade           | Helm upgrade with timeout and atomic deployment                             |
| Health check       | Single health endpoint | Readiness + integration + smoke tests                                       |
| Traffic            | Kubernetes selector    | Selector update with verification                                           |
| Rollback           | Manual instructions    | Automatic rollback                                                          |
| Approval           | Environment configured | Production approval/checks                                                  |
| Monitoring         | Not included           | Azure Monitor + Container Insights                                          |
| Deployment history | Pipeline run           | Record image digest, tag, color and revision                                |
| Cleanup            | Not included           | Retain previous healthy release                                             |
| Secrets            | Variable groups        | Key Vault integration                                                       |
| Concurrency        | Not included           | Serialize deployments per environment                                       |

A few particularly important details:

1\. Use `--atomic` with Helm

```
helm upgrade --install billing-green \
  k8s/helm/orders-api \
  -n billing \
  --atomic \
  --timeout 5m
```

This automatically rolls back a failed Helm upgrade. It does not roll back your stable Service traffic selector.

2\. Protect against concurrent deployments

Two release pipelines must not deploy and switch traffic simultaneously. Use Azure DevOps exclusive locks on the production environment.

3\. Preserve the old color

Do not automatically delete the previous deployment after a successful switch. Retain it until the rollback window expires.

4\. Database compatibility

This is often overlooked. If version 2.0 modifies database schemas, version 1.0 must still be able to operate against the updated schema during the rollback window.

Use backward-compatible expand-and-contract database migrations.

5\. Handle long-lived connections

Changing the Service selector does not instantly migrate existing connections. Account for connection draining, session persistence, and readiness propagation.

# 11. My recommended deployment strategy for your organization

If I were designing your Azure DevOps + AKS deployment framework, I would use the following combination:

| Environment              | Deployment method | Traffic method                     |
| ------------------------ | ----------------- | ---------------------------------- |
| Development              | Rolling           | Kubernetes Service                 |
| QA                       | Rolling           | Kubernetes Service                 |
| Stage                    | Blue-Green        | Kubernetes Service                 |
| Production               | Blue-Green        | Azure Application Gateway or Istio |
| Critical production APIs | Canary            | Istio / Argo Rollouts              |

This provides a good balance between infrastructure cost, reliability, and release safety.

# 12. Let's take your existing pipeline to the next level

There are three possible architectures worth considering for your next implementation.

Choose the architecture you want to implement

1\. Deployment architecture

Basic – Helm + Kubernetes Blue-Green

Enterprise – Azure DevOps + AKS + ACR + Key Vault + Monitoring

Advanced – Argo Rollouts + Canary + Blue-Green

2\. Traffic management

Kubernetes Service selector

Azure Application Gateway

Istio Service Mesh

3\. Rollback mechanism

Manual rollback

Automatic rollback after health checks

Automated rollback using monitoring metrics

Build my deployment framework&#x20;

My recommendation is Enterprise + Kubernetes Service selector initially + Automatic rollback, then introduce Istio or Argo Rollouts when you need controlled percentage-based traffic shifting.

That will give you a reusable deployment framework rather than just a single application deployment pipeline.
