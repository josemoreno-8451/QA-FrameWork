# QMetry for Jira (QTM4J) – Automation Framework Documentation

## 1. Why Use QMetry (QTM4J)

1. **True End-to-End Traceability**: Connects requirements (stories, epics), test cases, executions, and defects all inside Jira.
2. **Multi-format & Multi-framework Support**: Supports Cucumber, JUnit, TestNG, SpecFlow, HP UFT, QAF, etc.
3. **Normalization & Versioning of Test Assets**: Rich metadata (labels, components, priorities, custom fields) enables governance and audits.
4. **Native Automation of Ingestion**: Automatically creates or reuses test cycles and test cases from execution results.
5. **Process Flexibility**: Configurable hierarchies (`automationHierarchy`), custom fields, labels, reusable cycles, and granular step matching.
6. **Continuous Improvement & Reporting**: Dashboards and analytics for coverage, velocity, defect density, and test effectiveness.

---

## 2. Framework Objective

Automate:
- Test Plans (release / theme / module grouping)
- Test Cycles (execution batches per sprint, build, environment)
- Test Cases (derived from automated results or from BDD definitions)
- Test Executions (status, timings, comments, enrichment)

Primary API Endpoints:
- `POST /rest/api/automation/importresult`
- `PUT {uploadUrl returned by POST}`
- `GET /rest/api/automation/importresult/track?trackingId=...`

---

## 3. Phase-Based Roadmap

### Phase 0 – Foundations & Governance
- Define owners (QA Lead, DevOps, Automation Engineer)
- Inventory test frameworks (JUnit, TestNG, Cucumber, SpecFlow, QAF, etc.)
- Naming conventions:
  - Test Cycle: `R<release>-S<sprint>-<env>` (e.g. `R25-S12-CHROME`)
  - Test Case: `<module>.<feature>.<method|scenario>`
  - Test Plan: `<release>-<theme>` (e.g. `R25-PAYMENTS`)
- Map priorities, statuses, labels → QMetry taxonomy (ensure consistency with Jira usage)

### Phase 1 – Architecture Design
Components:
1. **Config Manager**: API key, base URL, retries, flags (`matchTestSteps`, `automationHierarchy`)
2. **Parsers**: JUnit XML, TestNG XML, Cucumber JSON, SpecFlow JSON, QAF ZIP
3. **Normalizer**: Unified internal structure:
   ```json
   {
     "cycleKeyHint": "R25-S12-CHROME",
     "module": "payments",
     "testCaseName": "payments.refund.flow",
     "steps": [],
     "status": "PASSED",
     "duration": 1543,
     "labels": ["regression"],
     "components": ["payments-core"],
     "customFields": {}
   }
   ```
4. **Payload Builder**: Creates import JSON aligned with QMetry schema
5. **Uploader**: Handles POST (slot creation), PUT (file upload), GET (tracking)
6. **Orchestrator**: End-to-end flow controller (logging, retries, metrics)
7. **Custom Field Mapper** (YAML/JSON)
8. **Notification Module**: Slack/Teams/Email integration

### Phase 2 – Automated Import Implementation
Pipeline flow:
1. Gather test result artifacts from CI workspace.
2. (Optional) ZIP if `isZip=true` or for QAF/multiple result files.
3. Detect framework → assign `format`.
4. Build JSON with hierarchy, cycle summary, metadata.
5. `POST /automation/importresult`.
6. Extract `url`, `trackingId` from response.
7. `PUT` raw file (no multipart/form-data).
8. Poll tracking endpoint until `SUCCESS` or `FAILED`.
9. Post-processing: associate cycles with Test Plan (labeling or linking strategies).

### Phase 3 – Test Plan Handling
If no direct Test Plan API:
- Use Jira issue type as surrogate container.
- Label cycles: `testplan:<plan>`.
- JQL dashboards filter by label rule.
- Optional script: aggregate cycle stats → comment updates on Test Plan issue.

### Phase 4 – CI/CD Integration
- Run importer right after test execution stage in Jenkins / GitHub Actions / GitLab CI.
- Secure variables: `QTM_API_KEY`, `QTM_BASE_URL`.
- Retry logic:
  - 400 (validation) → fail fast (do not retry).
  - 403 (expired URL) → redo POST + PUT sequence.
- Branch-based hierarchy strategy:
  - Release branches → `automationHierarchy=2`.
  - Hotfix branches → `automationHierarchy=1` for speed.

### Phase 5 – Observability
Metrics:
- New vs reused test cases.
- Import duration (POST → SUCCESS).
- Failure ratio per framework.
- Coverage vs planned.
- Defects linked per cycle (via Jira issue links).

### Phase 6 – Hardening
- Pre-validate labels/components/folderId against QMetry/Jira catalog.
- Cache IDs (folderId, sprintId, fixVersionId) to minimize lookups.
- Circuit breaker on N consecutive failures.
- Optional checksum for artifact integrity.
- Structured logs for analytics (JSON lines).

---

## 4. Hierarchy Strategy (`automationHierarchy`)

| Framework | Value | QTM4J Mapping | Use Case |
|-----------|-------|---------------|----------|
| TestNG    | 1     | Test Name = Test Case; Methods = Steps | Minimal object count |
| TestNG    | 2     | Test Name = Test Cycle; Methods = Test Cases | Logical grouping by test names |
| TestNG    | 3     | Suite Name = Test Cycle; Methods = Test Cases | Suite-level grouping |
| JUnit     | 1     | Suite/Class = Test Case; Methods = Steps | Simple functional view |
| JUnit     | 2     | Suite = Test Cycle; Test Case = Test Case | Larger regressions, modular |
| JUnit     | 3     | Single cycle; methods = Test Cases | Consolidated execution |
| Cucumber  | N/A   | Scenario = Test Case; Steps = Step results | Natural BDD mapping |

---

## 5. Sequential Flow (Pseudo Code)

```text
loadConfig()
files = discoverResults(config.resultsPath)
framework = detectFramework(files)
normalized = parseAndNormalize(files, framework)

payload = buildImportPayload(
  framework=framework,
  normalized=normalized,
  matchTestSteps=true,
  automationHierarchy=chooseHierarchy(framework, config.strategy),
  cycleMetadata=deriveCycleMetadata(normalized, config)
)

respPost = POST /rest/api/automation/importresult (apiKey, JSON payload)
uploadUrl = respPost.url
trackingId = respPost.trackingId

artifact = prepareArtifact(files, isZip=config.isZip)
PUT uploadUrl (raw binary)
loop:
  track = GET /rest/api/automation/importresult/track?trackingId=trackingId
  if track.importStatus == SUCCESS: notify & exit
  if track.importStatus == FAILED: log & alert & exit
  sleep(pollInterval)
```

---

## 6. Python Payload Builder Example

```python
import json

def build_payload(framework,
                  cycle_summary,
                  env,
                  build_version,
                  hierarchy=1,
                  match_steps=True,
                  cycle_fields={},
                  case_fields={},
                  execution_fields={}):
    return {
        "format": framework,
        "environment": env,
        "build": build_version,
        "matchTestSteps": match_steps,
        "automationHierarchy": hierarchy,
        "fields": {
            "testCycle": {
                "summary": cycle_summary,
                **cycle_fields
            },
            "testCase": {
                **case_fields
            },
            "testCaseExecution": {
                **execution_fields
            }
        }
    }

payload = build_payload(
    framework="junit",
    cycle_summary="R25-S12-CHROME Regression",
    env="Chrome",
    build_version="1.0.0-beta",
    hierarchy=2,
    match_steps=True,
    cycle_fields={
        "labels": ["regression", "sprint12"],
        "priority": "High",
        "status": "To Do",
        "folderId": 1234
    },
    case_fields={
        "labels": ["regression"],
        "priority": "High",
        "description": "Generated from CI"
    },
    execution_fields={
        "comment": "Automated execution via pipeline",
        "actualTime": "00:05:12"
    }
)

print(json.dumps(payload, indent=2))
```

---

## 7. Common Errors & Remedies

| Error | Cause | Action |
|-------|-------|--------|
| Framework ‘xyz’ is not supported | Wrong detection/custom wrapper | Validate allowed formats before POST |
| Zip file format is required for QAF | `isZip=false` while using QAF | Package results into ZIP |
| Validation failed for fields | Unknown labels/components/folderId | Pre-fetch & validate metadata |
| Custom Field(s) 'SLTs' required | Missing required test case custom field | Add mandatory custom fields in builder |
| Custom Field(s) 'CYC' required | Missing required test cycle custom field | Same as above |
| 403 (URL expired) | Delay > 5 min between POST and PUT | Re-run import sequence |
| SignatureDoesNotMatch | Modified headers/payload format | Ensure raw PUT; no multipart/form-data |
| Tracking = FAILED | Corrupted file / parsing failure | Inspect detailedMessage; reprocess artifact |

---

## 8. API Key Security

- Store securely (Vault / Secrets Manager / CI encrypted vars)
- Never commit the actual key (use placeholder like `QTM_API_KEY`)
- Rotate periodically (e.g. quarterly)
- Restrict exposure to automation jobs only
- Mask in logs and notifications

---

## 9. Test Plan Strategy (If No Direct API)

1. Apply label convention: `testplan:<plan_name>`
2. Ensure each imported cycle includes that label.
3. Use JQL for dashboards: `labels ~ "testplan:R25-PAYMENTS"`
4. Optional post-import script: aggregate cycle stats → comment/update Test Plan issue.

---

## 10. KPIs to Monitor

- Test case reuse percentage
- Import duration (POST → SUCCESS)
- Framework failure ratio
- Coverage (executed vs planned)
- Defects found per cycle (linked issues)
- Pass rate trend per sprint

---

## 11. PoC Kickoff Checklist

- [ ] Collect sample result files (JUnit XML, Cucumber JSON)
- [ ] Implement parsers (start with JUnit & Cucumber)
- [ ] Implement POST + PUT + tracking logic
- [ ] Validate asset creation in QMetry UI
- [ ] Add metadata enrichment (labels, folderId, customFields)
- [ ] Integrate into CI pipeline (secure API key)
- [ ] Add polling & error handling logic
- [ ] Document hierarchy decision rules
- [ ] Extend to TestNG / SpecFlow / QAF as needed
- [ ] Add dashboards (Jira filters, QMetry widgets)

---

## 12. Suggested Directory Structure (Example)

```text
qmetry-automation-framework/
├─ config/
│  ├─ settings.yaml
│  ├─ custom_field_mappings.yaml
├─ parsers/
│  ├─ junit_parser.py
│  ├─ testng_parser.py
│  ├─ cucumber_parser.py
├─ normalizer/
│  ├─ normalize.py
├─ payload/
│  ├─ builder.py
├─ uploader/
│  ├─ import_client.py
├─ orchestrator/
│  ├─ run_import.py
├─ utils/
│  ├─ logging.py
│  ├─ validation.py
│  ├─ retry.py
├─ ci/
│  ├─ github_actions_example.yml
│  ├─ jenkinsfile_example
└─ docs/
   ├─ ARCHITECTURE.md
   ├─ ROADMAP.md
```

---

## 13. Extension Ideas

- Tag extraction from test annotations (e.g. `@priority=High`, `@component=Payments`)
- Auto-create Jira defects on FAILED scenarios
- Pass/fail trend charts → Confluence publishing
- Delta imports (only changed test sets)
- SLA enforcement for import completion time

---

## 14. Next Steps

Possible follow-ups:
- Provide GitHub Actions workflow example
- Add Cucumber-specific payload generation rules
- Provide Java implementation variant
- Expand retry logic with backoff + circuit breaker

---

## 15. Quick Reference: Import Endpoint Fields

| Field | Mandatory | Notes |
|-------|-----------|-------|
| format | Yes | cucumber, testng, junit, qaf, hpuft, specflow |
| testCycleToReuse | No | If provided, cycle fields ignored |
| environment | No | Execution environment name |
| build | No | Build identifier |
| isZip | No | true for ZIP upload |
| attachFile | No | Attach execution artifacts |
| matchTestSteps | No | true for granular step mapping |
| appendTestName | No | JUnit/TestNG hierarchy 2 or 3 only |
| automationHierarchy | No | Controls asset mapping (JUnit/TestNG) |
| fields.testCycle | Conditional | Ignored if cycle reused |
| fields.testCase | Conditional | Created or reused |
| fields.testCaseExecution | No | Execution enrichment data |

---

## 16. Sample JSON Request (Generic)

```json
{
  "format": "cucumber",
  "environment": "Chrome",
  "build": "1.0.0-beta",
  "matchTestSteps": true,
  "automationHierarchy": 2,
  "fields": {
    "testCycle": {
      "summary": "Sprint 12 - Chrome Regression",
      "labels": ["regression", "sprint12"],
      "priority": "High",
      "status": "To Do",
      "folderId": 1000
    },
    "testCase": {
      "labels": ["regression"],
      "priority": "High",
      "description": "Auto-generated test case"
    },
    "testCaseExecution": {
      "comment": "Imported from CI pipeline",
      "actualTime": "00:05:12"
    }
  }
}
```

---

## 17. Tracking Poll Example (Response)

```json
{
  "format": "QAF",
  "fileName": "1558945546874_840ba1e3-bf14-4f08-b19c-e5de6447711b.zip",
  "processStatus": "VALIDATION/PARSING/CREATING_ASSETS/SUCCESS",
  "importStatus": "INPROCESS",
  "startTime": "2019-05-27T08:25:47.000+0000",
  "fileSize": 1500,
  "trackingId": "840ba1e3-bf14-4f08-b19c-e5de6447711b",
  "files": []
}
```

---

## 18. Logging Example

```json
{
  "event": "import_complete",
  "trackingId": "f52a7866-a345-4cad-b93e-a930135868d7",
  "cycleSummary": "R25-S12-CHROME Regression",
  "framework": "junit",
  "status": "SUCCESS",
  "timestamp": "2025-11-26T14:05:12Z"
}
```

---

## 19. Security Reminder

Replace any real API key with a placeholder (e.g. `QTM_API_KEY`). Never commit secrets. Use organization-approved secret management solution.

---

## 20. Frequently Asked Questions

| Question | Answer |
|----------|--------|
| Can I reuse cycles? | Yes, set `testCycleToReuse`; cycle fields then ignored. |
| Do I need ZIP always? | Only for QAF or when bundling multiple result files. |
| Why 403 after PUT? | Likely expired upload URL or wrong Content-Type. |
| Can I merge manual and automated results? | Yes, they coexist; automated imports enrich repository. |
| How to handle custom fields? | Use `customFields` array with `name` and `value`; include required ones. |
| Step granularity needed? | Use `matchTestSteps=true`; set to false for speed if not needed. |

---

## 21. Suggested Enhancements (Backlog)

- Parallel imports per module
- Automatic defect creation on recurring failures
- Integration with analytics (Grafana/ELK) for trends
- Delta imports to reduce payload size
- SLA monitoring (warn if import > predefined threshold)

---

## 22. Conclusion

This blueprint establishes a scalable, secure, and observable automation pipeline to integrate test execution outputs into QMetry for Jira. Following the phased roadmap and applying strong governance on naming, metadata, and hierarchy yields faster feedback loops and stronger release traceability. Adjust components iteratively to expand framework coverage and operational resilience.

---

*End of Documentation*
