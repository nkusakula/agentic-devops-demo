# Three Rivers Bank — Error Investigation Runbook

## Trigger Keywords
`500 error`, `internal server error`, `HTTP 500`, `server error`, `application error`

## Scope
Three Rivers Bank backend (Spring Boot) running on Azure Container Apps.
Logs stored in Log Analytics Workspace linked to the Container App Environment.

## Application Architecture
- **Backend**: Spring Boot REST API serving credit card data from H2 in-memory database
- **Frontend**: React (Vite) app served via Nginx
- **API Base Path**: `/api/cards`
- **Health Check**: `/actuator/health`
- **BIAN Integration**: External API for supplementary transaction data (circuit breaker protected)

## Valid Azure Monitor Metric Names for Container Apps
**IMPORTANT: Use ONLY these metric names with `az monitor metrics list`:**
- `UsageNanoCores` — CPU usage
- `WorkingSetBytes` — Memory usage
- `Requests` — HTTP request count
- `RestartCount` — Container restarts (OOM indicator)
- `Replicas` — Active replica count

---

## Phase 1: Initial Triage

### 1.1 Container App Status
```bash
az containerapp show -g <resourceGroup> -n <backendAppName> --query "{status:properties.runningStatus, replicas:properties.template.scale}" -o json
```

### 1.2 Recent Logs
```bash
az containerapp logs show -g <resourceGroup> -n <backendAppName> --tail 300 --format text
```

### 1.3 Quick Error Count (KQL)
```kql
ContainerAppConsoleLogs_CL
| where TimeGenerated > ago(1h)
| where Log_s contains "error" or Log_s contains "exception" or Log_s contains "500"
| summarize ErrorCount = count() by bin(TimeGenerated, 5m)
| order by TimeGenerated desc
```

---

## Phase 2: Error Pattern Analysis

### 2.1 Top Errors by Message
```kql
ContainerAppConsoleLogs_CL
| where TimeGenerated > ago(1h)
| where Log_s contains "error" or Log_s contains "exception"
| extend ErrorMessage = extract("(Exception|Error|Failed).*", 0, Log_s)
| summarize Count = count(), FirstSeen = min(TimeGenerated), LastSeen = max(TimeGenerated) by ErrorMessage
| order by Count desc
| take 10
```

### 2.2 Error Rate Over Time
```kql
requests
| where timestamp > ago(1h)
| summarize
    Total = count(),
    Failed = countif(resultCode startswith "5"),
    ErrorRate = round(100.0 * countif(resultCode startswith "5") / count(), 2)
by bin(timestamp, 5m)
| order by timestamp desc
```

---

## Phase 3: Common Root Causes for Three Rivers Bank

### 3.1 NullPointerException in Service Layer
**Symptom**: All `/api/cards` requests return 500
**Root cause**: NPE in `CreditCardService.convertToDto()` or `getAllCreditCards()`
**File**: `backend/src/main/java/com/threeriversbank/service/CreditCardService.java`
```kql
ContainerAppConsoleLogs_CL
| where TimeGenerated > ago(1h)
| where Log_s contains "NullPointerException" or Log_s contains "convertToDto"
| project TimeGenerated, Log_s
| take 20
```

### 3.2 Slow Response Times
**Symptom**: GET /api/cards takes several seconds, timeouts
**Root cause**: Blocking call or resource contention in service layer
**File**: `backend/src/main/java/com/threeriversbank/service/CreditCardService.java`
```kql
requests
| where timestamp > ago(1h)
| where name contains "cards"
| summarize AvgDuration = avg(duration), P95 = percentile(duration, 95), P99 = percentile(duration, 99)
by bin(timestamp, 5m)
| order by timestamp desc
```

### 3.3 Bad Backend Image Tag
**Symptom**: Backend unreachable, 503 errors, image pull failures
**Root cause**: Container image tag changed to nonexistent version
**File**: `infra/terraform/variables.tf` or `infra/terraform/main.tf`
```bash
az containerapp show -g <resourceGroup> -n <backendAppName> --query "properties.template.containers[0].image" -o tsv
```

### 3.4 Port Mismatch
**Symptom**: 503 errors, health check fails
**Root cause**: Container target port changed from 8080 to wrong value
```bash
az containerapp show -g <resourceGroup> -n <backendAppName> --query "properties.configuration.ingress.targetPort" -o tsv
```

### 3.5 Bad BIAN API URL
**Symptom**: BIAN API calls fail, degraded card data (features/rates missing)
**Root cause**: `BIAN_API_BASE_URL` environment variable changed to invalid URL
**File**: `backend/src/main/resources/application.yml`
```bash
az containerapp show -g <resourceGroup> -n <backendAppName> --query "properties.template.containers[0].env[?name=='BIAN_API_BASE_URL'].value" -o tsv
```

### 3.6 Backend health environment drift
The December 6, 2026 drift check observed `MANAGEMENT_ENDPOINT_HEALTH_ENABLED=true`
and `MANAGEMENT_ENDPOINTS_WEB_EXPOSURE_INCLUDE=health,info` in the live backend,
but neither is declared in Terraform. The application already exposes `health,info`,
and the Terraform startup and readiness probes both use `/actuator/health` on port
8080. No outage was identified, and the origin of the live settings is unknown;
the presence of matching values in the chaos rollback script does not prove it ran.

**Provisional decision:** preserve both observed values; do not remove them solely
because Terraform omits them. If the service owner confirms they are intended,
declare both values in `infra/terraform/main.tf` so Terraform reflects the live
configuration. Do not reconcile production until the checks below are completed
and the change is approved.

1. Read the current backend revision, the two environment values and probe settings,
   then check `/actuator/health`, replica readiness, and probe failures without
   changing the app. Review Container App revision and Azure activity history and
   deployment records; record any evidence of the change, or that its origin remains
   unknown. Do not infer the actor from the rollback script.
2. In a safe environment using the same image and profile, verify health endpoint
   responses and startup/readiness probes with the observed values. If removal is
   proposed instead, also verify them with both variables absent before seeking
   approval for a controlled removal.
3. Generate a Terraform plan against the correct environment and remote state.
   Review the backend changes and any other planned changes, particularly environment
   variables and revision replacement; stop if the plan would remove the observed
   values unexpectedly or includes unrelated changes. Treat plan files as sensitive.
4. After approval, roll out safely and verify the new revision, probe health,
   `/actuator/health`, and application availability; monitor for regressions and
   roll back if necessary. The CD workflow runs `azd up` on eligible deployment
   branch pushes, so coordinate deployments until the plan has been reviewed.

---

## Phase 4: Resource Health

### 4.1 CPU and Memory Metrics
```bash
az monitor metrics list --resource <containerAppResourceId> --metric "UsageNanoCores" --interval PT5M
az monitor metrics list --resource <containerAppResourceId> --metric "WorkingSetBytes" --interval PT5M
```

### 4.2 Container Restarts
```kql
ContainerAppSystemLogs_CL
| where TimeGenerated > ago(1h)
| where Log_s contains "restart" or Log_s contains "crash" or Log_s contains "OOMKilled"
| project TimeGenerated, Log_s, ContainerName_s
| order by TimeGenerated desc
```

### Resource Thresholds
| Metric | Warning | Critical | Action |
|--------|---------|----------|--------|
| CPU % | > 70% | > 90% | Scale out replicas |
| Memory % | > 75% | > 90% | Scale up or fix leak |
| Response Time p95 | > 3s | > 10s | Check for blocking calls or resource starvation |
| Restart Count | > 0 | > 3 | Check OOM, health probes, image pull |

---

## Phase 5: GitHub Code Correlation

When investigating, always check recent commits for suspicious changes:
```
Search the repository for recent changes to:
- backend/src/main/java/com/threeriversbank/service/
- backend/src/main/java/com/threeriversbank/controller/
- backend/src/main/resources/application.yml
- infra/terraform/variables.tf
- infra/terraform/main.tf
```
