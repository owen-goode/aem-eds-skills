# AEM as a Cloud Service — Skills

> Source: `.bob/skills/plugins/aem/cloud-service/skills/`
> Last verified: November 2026

**Category:** [[INDEX]] | [[6.5-LTS]]
**Parent:** [[INDEX]]

---

## 1. Dispatcher

Dispatcher skills for Apache HTTPD and the Dispatcher module, scoped to AEMaaCS cloud workflows only.

| Skill | Purpose |
|-------|---------|
| `dispatcher` | Umbrella skill for Dispatcher work. Routes to the sub-skills below |
| `dispatcher/workflow-orchestrator` | Lifecycle work: design, implementation, validation, release readiness, incident troubleshooting |
| `dispatcher/technical-advisory` | Conceptual guidance with citations: `statfileslevel`, filters, URL decomposition, cache invalidation, rewrites, security headers |
| `dispatcher/config-authoring` | Create, modify, review, and harden `.any`, vhost, rewrite, cache, and filter configuration |
| `dispatcher/security-hardening` | Security audits of Dispatcher and HTTPD configuration |
| `dispatcher/performance-tuning` | Performance baseline and runtime verification |
| `dispatcher/incident-response` | Triage runtime incidents using runtime MCP evidence |

---

## 2. Content Distribution

| Skill | Purpose |
|-------|---------|
| `content-distribution` | Umbrella skill for publishing and distribution. Routes to the sub-skills below |
| `content-distribution/replication` | Publish, deactivate, and delete content through the Cloud Service Replication API (`Replicator`, `ReplicationOptions`, `ReplicationStatusProvider`), including workflow process steps and replication events |
| `content-distribution/sling-distribution` | Monitor and react to Sling Distribution events, queues, and lifecycle |

---

## 3. Code Assessment & Migration

Expert skills for assessing and migrating code to Cloud Service constraints.

| Skill | Purpose |
|-------|---------|
| `code-assessment` | Umbrella skill for code assessment. Routes to the sub-skills below |
| `code-assessment/unbounded-query` | Bound explicit unbounded queries (`p.limit=-1` or `setLimit(-1)`) or flag them for pagination |
| `code-assessment/tuning-oak-query-indexes` | Check that a JCR or Oak query is served by an index and propose an index definition change. The developer applies it |
| `code-assessment/scheduler` | Sling Scheduler: Runnable with OSGi properties, or Sling Jobs through `JobManager` |
| `code-assessment/resource-change-listener` | Migrate `EventListener` and resource-topic handlers to `ResourceChangeListener` with a `JobConsumer` |
| `code-assessment/event-migration` | Migrate OSGi Event Admin handlers to the lightweight `EventHandler` and `JobConsumer` split |
| `code-assessment/replication` | Migrate `Replicator` and Sling Replication Agent code to the Sling Distribution API |
| `code-assessment/asset-manager` | Migrate `AssetManager` create, upload, and delete calls to Direct Binary Access or the HTTP Assets API |
| `code-assessment/outdated-dependencies` | Upgrade outdated Maven dependencies in `pom.xml` |
| `code-assessment/remove-deprecated-api` | Remove deprecated API usage |
| `code-assessment/inject-in-sling-model` | Migrate `javax.inject.@Inject` fields in Sling Models to `@ValueMapValue`, `@OSGiService`, or `@SlingObject` |
| `migration` | Migration to Cloud Service |
| `create-component` | Create AEM components |
| `ensure-agents-md-cloud-service` | Ensure agent guidance for Cloud Service projects |

---

## 4. Workflows

| Skill | Purpose |
|-------|---------|
| `aem-workflow` | Umbrella skill for workflow tasks. Routes to the sub-skills below |
| `aem-workflow/workflow-orchestrator` | Master entry point for workflow development and production support |
| `aem-workflow/workflow-model-design` | Design models in the Workflow Model Editor or content package XML, including step types and variables |
| `aem-workflow/workflow-development` | [BETA] Java workflow components: `WorkflowProcess`, `ParticipantStepChooser`, and OSGi DS R6 registration |
| `aem-workflow/workflow-launchers` | Launchers that start workflows on JCR content changes |
| `aem-workflow/workflow-triggering` | Start workflows from the Timeline UI, `WorkflowSession.startWorkflow()`, the HTTP Workflow API, or Manage Publication |
| `aem-workflow/workflow-debugging` | Stuck or failed workflows, launcher failures, thread pool exhaustion, queue backlogs, permissions errors |
| `aem-workflow/workflow-triaging` | Classify workflow symptoms and map them to runbooks or Splunk searches |

---

## 5. Other

| Skill | Purpose |
|-------|---------|
| `aem-rde` | [BETA] Adobe I/O CLI plugin `aio aem rde` for Rapid Development Environments. Activates only on explicit RDE references |
