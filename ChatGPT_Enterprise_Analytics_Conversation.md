# ChatGPT Enterprise Analytics and Multi-Agent System Design

**Conversation scope:** This document captures the full technical conversation around what data ChatGPT Enterprise administrators can access, how that data can be consumed for analytics, whether message/tool usage can be analyzed, how a multi-agentic analytics system can be designed, and what database schema an ingestion agent can populate.

**Primary sources referenced during the conversation:**

- OpenAI Help: Workspace Analytics for ChatGPT Enterprise and Edu — https://help.openai.com/en/articles/10875114-workspace-analytics-for-chatgpt-enterprise-and-edu
- OpenAI Help: Compliance API for Enterprise customers — https://help.openai.com/en/articles/9261474-compliance-api-for-enterprise-customers
- OpenAI Help: Data access for your managed ChatGPT account — https://help.openai.com/en/articles/20001067-data-access-for-your-managed-chatgpt-account
- OpenAI Help: Admin and Audit Logs API for the API Platform — https://help.openai.com/en/articles/9687866-admin-and-audit-logs-api-for-the-api-platform
- OpenAI Enterprise Privacy — https://openai.com/enterprise-privacy/
- OpenAI Help: Admin controls, security, and compliance in apps — https://help.openai.com/en/articles/11509118-admin-controls-security-and-compliance-in-apps-enterprise-edu-and-business
- OpenAI Help: Connectors in ChatGPT — https://help.openai.com/en/articles/11487775-connectors-in-chatgpt
- OpenAI Help: Deep Research in ChatGPT — https://help.openai.com/en/articles/10500283-deep-research-in-chatgpt
- OpenAI Help: Projects in ChatGPT — https://help.openai.com/en/articles/10169521-projects-in-chatgpt
- OpenAI Help: Managing Impact Surveys in Workspace Analytics — https://help.openai.com/en/articles/20001149-managing-impact-surveys-in-workspace-analytics

---

## 1. What data can an administrator get from ChatGPT Enterprise?

### User question

> Can you give me what sort of data an administrator can get from Enterprise edition of ChatGPT?

### Answer

In **ChatGPT Enterprise**, an administrator can access several categories of data, but there is an important distinction between **usage analytics** and **compliance/export/audit visibility**.

### 1.1 Workspace usage analytics

From **Workspace settings → Workspace analytics**, Enterprise admins, owners, and analytics viewers can see adoption and usage trends.

| Area | Example data available |
|---|---|
| Adoption | Unique active users, daily/weekly active users |
| Usage volume | Total messages, messages per user |
| User grouping | Usage breakdown by SCIM groups, if configured |
| GPT usage | GPT messages and GPT usage trends |
| Tool usage | Tool messages, tool interactions |
| Projects | Project usage trends |
| Apps/connectors | App usage, connector interactions |
| Skills | Skill usage trends |
| Workspace health | High-level usage/adoption health indicators |

OpenAI’s Workspace Analytics documentation describes dashboard metrics such as unique active users, total messages, GPT messages, tool messages, project/app/skill usage trends, and SCIM group breakdowns where configured.

### 1.2 User, seat, role, and access management data

Admins can see and manage:

| Area | Example data |
|---|---|
| Members | Users in the workspace |
| Seats | Standard ChatGPT seats, Codex seats |
| Roles | Owner, admin, member, analytics viewer, custom roles |
| Groups | Groups if SCIM/identity integration is configured |
| Invites | Pending/accepted/deleted invitations |
| Access | Which users/roles can access models, apps, connectors, GPTs, Codex, agent mode, etc. |

ChatGPT Enterprise includes centralized member management, workspace administration, domain verification, SSO, SCIM, and usage insights.

### 1.3 Apps, connectors, and permissions data

Enterprise admins can control which apps/connectors are enabled, which roles can use them, and what actions they are allowed to perform.

| Area | Example |
|---|---|
| Enabled apps | Google Drive, Slack, SharePoint, Notion, custom MCP connectors, etc. |
| App permissions | Read-only, selected actions, write actions |
| Role access | Which groups/roles can use each app |
| Connector interactions | Usage of connected sources in analytics/logging where supported |

### 1.4 Compliance logs, audit, and export data

For Enterprise and Edu customers, OpenAI provides a **Compliance Platform** that gives access to logs and metadata from the ChatGPT workspace for eDiscovery, DLP, SIEM, audit, and compliance workflows.

Depending on configuration and applicable law, administrators may be able to access/export/audit:

| Data type | Examples |
|---|---|
| User submitted content | Prompts, uploaded files |
| Generated content | ChatGPT outputs |
| Conversation data | Conversation history, shared workspace content |
| Metadata | Sign-in activity, device/session info, feature usage |
| Security settings | Security and privacy controls tied to the managed account |
| Retention/deletion | Data retention and deletion controls |

OpenAI’s managed account notice says organization administrators may be able to access, export, audit, retain, and delete managed account data, including prompts, uploaded files, outputs, conversation history, usage/activity metadata, and security/privacy settings, where enabled by configuration and applicable law.

### 1.5 API Platform admin and audit data

Separate from ChatGPT workspace analytics, OpenAI also has **Admin and Audit Logs APIs** for the API Platform. These let organization owners and security teams manage and audit API Platform organizations.

The Admin API can manage invites, users, roles, projects, service accounts, and API keys. The Audit Logs API can track API key lifecycle, invitations, user/service account lifecycle, role changes, login/logout failures, organization configuration updates, and project lifecycle events.

### 1.6 What admins may not automatically see

In normal usage analytics, admins are generally seeing **operational and adoption metrics**, not automatically reading every user’s private chats through the analytics dashboard.

However, in **managed Enterprise accounts**, the organization may configure compliance, retention, export, and audit capabilities that can expose prompts, files, outputs, and conversation history to authorized administrators/compliance teams.

### 1.7 Summary

An Enterprise admin can typically get:

- **Usage/adoption data:** active users, total messages, messages per user, GPT usage, tool usage, project usage, app/connector usage, skill usage, trends, group-level breakdowns.
- **User/admin data:** users, seats, roles, groups, invites, SSO/SCIM status, permissions.
- **Security/compliance data:** audit logs, authentication events, workspace changes, app access, connected-source usage, Codex usage logs where enabled.
- **Content data, if configured through compliance controls:** prompts, uploaded files, outputs, conversation history, shared workspace content, and related metadata.

---

## 2. Can Workspace Analytics be accessed from an API or connectors?

### User question

> Can we access ChatGPT Workspace Analytics from API or some sort of connectors? How can this data be consumed for analytics point of view?

### Answer

Yes, but with one important caveat:

**Workspace Analytics itself is primarily an admin-console dashboard with CSV export. It is not currently positioned as a full analytics API endpoint.** OpenAI documentation says Workspace Analytics exports are generated as **on-demand CSV reports** for data types such as **Users, GPTs, Projects, and Impact survey**.

For analytics consumption, there are three practical routes.

### 2.1 Route 1: CSV export from Workspace Analytics

This is the most direct route for adoption analytics.

You can export CSV reports from:

```text
Workspace settings → Workspace analytics → Export data
```

Available exports currently include:

| Export area | Useful for |
|---|---|
| Users | User-level adoption, active users, messages, GPT/tool/project/connector activity |
| GPTs | GPT-level usage and reach |
| Projects | Project-level usage and reach |
| Impact survey | User-reported productivity/impact signals |

From an analytics point of view, this is suitable for dashboards like:

| Dashboard | Metrics |
|---|---|
| Adoption dashboard | DAU/WAU/MAU, active users, inactive users |
| Department dashboard | Usage by SCIM group, department, business unit |
| Power-user dashboard | Top users, high-frequency users, tool adoption |
| GPT dashboard | Most-used GPTs, active GPTs, GPT reach |
| Project dashboard | Active projects, project-level engagement |
| Connector dashboard | Connector usage trends |
| ROI dashboard | Impact survey + usage + business-unit mapping |

Workspace Analytics is not real-time streaming data; it refreshes periodically and is suitable for operational/adoption dashboards.

### 2.2 Route 2: Compliance Platform / Compliance API for raw logs

For deeper ingestion into a data lake, SIEM, DLP, audit, or eDiscovery platform, OpenAI points Enterprise customers to the **Compliance Platform**.

This is more useful when you want event-level or compliance-level analytics, such as:

| Use case | Possible data consumption pattern |
|---|---|
| Security monitoring | Send logs to Splunk, Sentinel, QRadar, Datadog, etc. |
| DLP monitoring | Detect sensitive-data sharing patterns |
| Compliance audit | Retain immutable records for audit |
| App/connector governance | Track app calls and connected-source usage |
| Legal discovery | Search/export conversations and related metadata |
| Data lake analytics | Land logs in S3/ADLS/BigQuery/Snowflake/Fabric |

For apps/connectors, OpenAI indicates that user conversations using apps are available in the Compliance API and that app calls are logged as part of the Compliance Logs platform.

### 2.3 Route 3: API Platform Admin / Audit / Usage APIs

This is separate from ChatGPT workspace analytics. ChatGPT Enterprise workspace access and API Platform organization access are separate membership systems.

The API Platform Audit Logs API tracks things like:

| API Platform audit data | Examples |
|---|---|
| API key lifecycle | Creation, update, deletion |
| Invitations | Sent, accepted, deleted |
| Users/service accounts | Creation, update, deletion, role changes |
| Login/logout failures | Security monitoring |
| Organization config | Org-level setting changes |
| Projects | Creation, updates, archival |

### 2.4 Recommended analytics architecture

For adoption analytics:

```text
ChatGPT Enterprise Workspace
        |
        | 1. Workspace Analytics CSV export
        v
Landing Zone / Data Lake
ADLS Gen2 / S3 / GCS / Snowflake Stage
        |
        v
ETL / ELT Pipeline
ADF / Fabric Data Factory / Airflow / dbt
        |
        v
Analytics Warehouse
Fabric Warehouse / Synapse / Snowflake / BigQuery
        |
        v
Power BI / Tableau / Looker
```

For compliance/event analytics:

```text
ChatGPT Enterprise Compliance Platform
        |
        | API / JSONL logs / scheduled ingestion
        v
Raw Log Store
ADLS / S3 / SIEM
        |
        v
Parser + Normalizer
Python / Spark / dbt
        |
        v
Curated Tables
users, conversations, app_calls, connectors, files, gpts, projects
        |
        v
Dashboards + Alerts
Power BI / Sentinel / Splunk / Datadog
```

### 2.5 Practical consumption layers

| Layer | Purpose |
|---|---|
| Raw zone | Store original CSV/log files exactly as received |
| Bronze tables | Parsed records with minimal transformation |
| Silver tables | Cleaned users, groups, GPTs, projects, connectors, app calls |
| Gold tables | Business KPIs, adoption metrics, department rollups, ROI metrics |
| Semantic model | Power BI/Tableau measures and relationships |
| Governance | Retention, masking, RBAC, audit trail |

### 2.6 Example analytics data model

Dimensions:

| Table | Examples |
|---|---|
| dim_user | user_id, email, name, role, seat_type, department |
| dim_group | SCIM group, business unit, geography |
| dim_time | date, week, month, quarter |
| dim_gpt | gpt_id, gpt_name, creator, visibility |
| dim_project | project_id, project_name, owner |
| dim_connector | connector_name, app_name, capability |
| dim_tool | tool_name, tool_category |

Facts:

| Table | Example measures |
|---|---|
| fact_user_usage | messages, active days, GPT messages, tool messages |
| fact_gpt_usage | GPT messages, active users, reach |
| fact_project_usage | project messages, users, activity |
| fact_connector_usage | connector calls, users, app interactions |
| fact_impact_survey | reported time saved, satisfaction, impact rating |
| fact_compliance_events | event count, event type, actor, timestamp |

### 2.7 KPIs that can be derived

| KPI | Why it matters |
|---|---|
| Adoption rate | How many licensed users are actually active |
| Activation rate | New users becoming active within first week |
| Stickiness | DAU/WAU or WAU/MAU |
| Messages per active user | Depth of usage |
| Tool adoption | Whether users are using only chat or advanced tools |
| Connector adoption | Whether enterprise data integration is being used |
| GPT adoption | Whether custom GPTs are actually valuable |
| Project adoption | Whether users are organizing work into repeatable contexts |
| Power users | Champions for internal enablement |
| Dormant users | License optimization opportunity |
| Department usage | Which business units are getting value |
| Impact survey score | Perceived productivity benefit |
| Risk indicators | Sensitive data patterns, unauthorized app usage, unusual activity |

### 2.8 Important limitation

Workspace Analytics is not a raw log interface and does not expose message text, file contents, or item-level compliance records. For those needs, use the Compliance API or Compliance Logs.

---

## 3. Can we know what kind of messages users are sending and what tools they are using?

### User question

> Can we get what kind of message they are sending and what tools they are using like search, research or document summarization?

### Answer

Yes — **but at different levels of detail**.

### 3.1 Message type visibility

From Workspace Analytics, you can infer message type only indirectly. Workspace Analytics is mainly for **usage and adoption**, not semantic classification of prompts.

It does not provide a built-in dashboard like:

```text
40% summarization, 20% research, 15% code generation, 10% email writing
```

From Workspace Analytics alone, you may get:

| Question | Possible from Workspace Analytics? |
|---|---|
| Who is active? | Yes |
| How many messages are users sending? | Yes |
| Which GPTs/projects/tools are used? | Yes |
| Which department/group uses ChatGPT more? | Yes, especially with SCIM groups |
| What exact task type was the user doing? | Not directly |
| Was the user summarizing a document? | Not directly, unless inferred from tool/GPT/project/context |
| What was the actual prompt? | No, not via Workspace Analytics |

### 3.2 Tool usage visibility

Workspace Analytics includes tool messages and usage trends for tools, apps, projects, GPTs, and skills.

You can likely track usage patterns such as:

| Tool/activity | Visibility |
|---|---|
| GPT usage | Yes |
| Project usage | Yes |
| Tool messages | Yes |
| App/connector usage | Yes |
| Skill usage | Yes |
| Deep Research usage | Likely visible as tool/app/activity telemetry where supported |
| Canvas usage | Likely visible as tool-message activity where supported |
| Search/web usage | Depends on how OpenAI exposes that tool category in your workspace analytics/compliance data |
| Document/file activity | Better through compliance logs, not only analytics |

### 3.3 Prompt, document, output, and response visibility

Actual prompts, uploaded documents, summaries, and responses are not available through normal Workspace Analytics. They may be available through Enterprise compliance controls, depending on configuration and policy.

If Compliance API/logs are enabled, you can build a pipeline to classify messages into categories such as:

| Message category | How to detect |
|---|---|
| Document summarization | Prompt text + file upload + output pattern |
| Research | Deep Research/tool invocation + prompt wording |
| Web search | Search/tool event metadata, if exposed |
| Coding | Code-like content, Codex/tool usage, file extensions |
| Data analysis | File upload + Python/data-analysis tool usage |
| Email drafting | Prompt/output classification |
| HR/legal/finance use case | Semantic classifier over prompt/output metadata |
| Risky/sensitive data sharing | DLP/entity detection on prompt/files/output |

### 3.4 Recommended analytics design

```text
ChatGPT Workspace Analytics CSV
        |
        v
Adoption Analytics
- active users
- messages per user
- department usage
- GPT/project/tool adoption
- dormant users
- power users
```

```text
ChatGPT Compliance API / Logs
        |
        v
Event + Content Analytics
- prompt classification
- document upload patterns
- research/search usage
- summarization activity
- sensitive data detection
- policy violations
- audit/eDiscovery
```

### 3.5 Example categorization pipeline

```text
Compliance Logs / Exported Conversations
        |
        v
Raw Storage
ADLS / S3 / Snowflake / Fabric
        |
        v
Parser
Extract user, timestamp, prompt, tool events, file metadata, response metadata
        |
        v
Classifier
Classify task type:
- Research
- Summarization
- Coding
- Data analysis
- Email writing
- Legal drafting
- HR/recruitment
- Meeting preparation
- General Q&A
        |
        v
Analytics Mart
Power BI / Tableau / Looker
```

A safer pattern is to store only analytics-safe derived records:

| Store | Avoid storing |
|---|---|
| User ID / department | Full prompt text, unless required |
| Timestamp | Uploaded file content |
| Tool used | Full generated response |
| Task category | Sensitive entities |
| Risk score | Raw PII |
| Token/message counts | Confidential business text |
| Connector name | Exact retrieved document content |

### 3.6 Practical answer

- **Yes, you can know what tools users are using**, such as GPTs, projects, tool messages, apps/connectors, and possibly Deep Research/Canvas/Search depending on what is exposed in your tenant analytics and logs.
- **You cannot get rich task categories like “document summarization” directly from Workspace Analytics alone.** You need to derive that using Compliance API/logs, prompt classification, file metadata, tool events, and perhaps custom GPT/project naming.
- **You can access actual prompts, files, outputs, and conversation logs only through Enterprise compliance/audit capabilities**, subject to organization configuration, legal basis, and internal policy.

---

## 4. Can we build a multi-agentic system for these analytics?

### User question

> Can we have AI multi agentic system to build these analytics?

### Answer

Yes. A **multi-agentic system is a strong fit** for building analytics on top of ChatGPT Enterprise usage, workspace analytics, compliance logs, tool usage, and adoption data.

But it should be designed as an **AI-assisted analytics and governance platform**, not as a fully autonomous system that freely reads everyone’s conversations. The architecture should respect privacy, RBAC, auditability, and enterprise policy.

### 4.1 What the multi-agent system can do

| Agent | Responsibility |
|---|---|
| Ingestion Agent | Pull Workspace Analytics CSVs, Compliance Logs, API audit logs, HR/SCIM group data |
| Schema Mapping Agent | Normalize users, groups, tools, GPTs, projects, connectors, events |
| Classification Agent | Classify messages into task types: research, summarization, coding, document drafting, data analysis, legal, HR, finance, etc. |
| Tool Usage Agent | Detect usage of tools like search, Deep Research, file upload, data analysis, connectors, custom GPTs |
| DLP/Risk Agent | Identify possible PII, confidential data, source-code leakage, legal/financial sensitivity |
| Adoption Agent | Find power users, dormant users, department-wise adoption, training needs |
| ROI Agent | Estimate productivity impact using survey data, usage volume, task category, and time-saved assumptions |
| Dashboard Agent | Generate metrics, charts, Power BI semantic model suggestions, and executive summaries |
| Governance Agent | Check policy violations, unusual usage, risky connectors, high-risk prompts |
| Recommendation Agent | Suggest enablement actions: training, license optimization, GPT consolidation, connector controls |

### 4.2 High-level architecture

```text
ChatGPT Enterprise Workspace
        |
        | Workspace Analytics CSV
        | Compliance Logs / Compliance API
        | App / Connector logs
        | Admin / Audit logs
        v
Raw Data Landing Zone
ADLS / S3 / GCS / Snowflake Stage
        |
        v
Ingestion + Normalization Layer
ADF / Airflow / Python / Spark / dbt
        |
        v
Curated Analytics Store
Fabric / Synapse / Snowflake / BigQuery / PostgreSQL
        |
        v
Multi-Agentic Analytics Layer
        |
        |-- Classification Agent
        |-- Tool Usage Agent
        |-- DLP/Risk Agent
        |-- Adoption Agent
        |-- ROI Agent
        |-- Governance Agent
        |-- Insight Agent
        |
        v
Dashboards + Copilot Interface
Power BI / Tableau / Looker / Custom Chat UI
```

### 4.3 Better enterprise architecture: deterministic layer plus agentic layer

For enterprise, separate the system into **deterministic pipelines** and **AI agents**.

Deterministic layer:

| Component | Job |
|---|---|
| Data ingestion | Pull CSVs/logs/files |
| Validation | Check schema, duplicates, missing fields |
| PII masking | Mask or tokenize sensitive fields |
| Data quality checks | Ensure completeness and freshness |
| Metric calculation | Active users, messages, GPT usage, tool usage |
| Dashboard tables | Gold-layer analytics tables |

Agentic layer:

| Agentic capability | Example |
|---|---|
| Prompt classification | “This looks like document summarization” |
| Use-case clustering | “Many users in Legal are drafting contract clauses” |
| Risk analysis | “User pasted confidential client data” |
| Trend explanation | “Finance usage increased after connector rollout” |
| Recommendations | “Create training for low-adoption groups” |
| Executive narrative | “Weekly AI adoption is growing but tool depth is low” |

Metrics must be reliable, so agents should interpret facts rather than being the sole system of record.

### 4.4 Suggested agent design

#### Ingestion Agent

Purpose: collect data from all available sources.

Inputs:

```text
Workspace Analytics CSV
Compliance JSONL logs
User/group data from SCIM/IdP
OpenAI API Platform audit logs, if applicable
Connector/app logs
Impact survey exports
```

Outputs:

```text
raw_workspace_users
raw_gpt_usage
raw_project_usage
raw_tool_messages
raw_compliance_events
raw_app_calls
raw_audit_events
```

#### Normalization Agent

Purpose: map raw data into a common enterprise schema.

Example tables:

```text
dim_user
dim_department
dim_group
dim_gpt
dim_project
dim_tool
dim_connector
fact_user_usage_daily
fact_tool_usage_daily
fact_prompt_classification
fact_risk_events
fact_adoption_score
```

#### Message Classification Agent

This is the key agent for understanding what users are doing.

| Category | Detection signal |
|---|---|
| Research | Search/Deep Research tool usage, long synthesis prompts |
| Document summarization | File upload + “summarize/extract/analyze this document” intent |
| Coding | Code blocks, repo references, Codex/tool usage |
| Data analysis | Spreadsheet upload, Python/data-analysis tool usage |
| Writing | Draft, rewrite, email, blog, proposal |
| Legal drafting | Contract, petition, compliance, clause, judgment |
| HR/talent | JD, resume, interview, candidate, skills |
| Translation | Translate, convert language |
| Learning | Explain, teach, tutorial, examples |
| Business analysis | Strategy, market, competitor, ROI |

The classification record should avoid broad exposure of full prompts. Store only:

```text
message_id_hash
user_id_hash
department
timestamp
task_category
confidence_score
tool_used
risk_score
contains_file
contains_connector
```

#### Tool Usage Agent

Purpose: answer questions like:

```text
How many users used web search?
How many used Deep Research?
Who used file upload?
Which departments use custom GPTs?
Which connectors are heavily used?
Which tools are underused?
```

#### DLP / Governance Agent

Purpose: check risky behavior.

| Risk | Example detection |
|---|---|
| PII | Aadhaar, PAN, SSN, passport, employee ID |
| Confidential data | Client names, contract values, source code |
| Regulated data | Health, financial, legal, HR-sensitive content |
| Unauthorized connector use | Sensitive source accessed by wrong group |
| Policy violation | Prompt asks for disallowed or risky content |
| Data exfiltration | Large copy/paste or repeated file uploads |

#### Adoption and ROI Agent

Example outputs:

| Insight | Example |
|---|---|
| Adoption | “65% of licensed users were active in the last 30 days.” |
| Stickiness | “WAU/MAU is 0.62, suggesting repeat usage.” |
| Department adoption | “Legal and Engineering are leading adoption.” |
| License optimization | “18% of seats have no activity in 45 days.” |
| Tool maturity | “Most users are chatting, but only 12% use tools/connectors.” |
| ROI estimate | “Document summarization and drafting are the top time-saving categories.” |

### 4.5 Example dashboard structure

Executive dashboard:

```text
Total seats
Active users
Adoption rate
Messages per active user
Top departments
Top use cases
Estimated hours saved
Risk events
Connector/tool adoption
```

Operational dashboard:

```text
Daily active users
Weekly active users
Power users
Dormant users
New users activated
GPT usage
Project usage
Tool usage
Department-wise usage
```

Use-case intelligence dashboard:

```text
Research %
Summarization %
Coding %
Writing %
Data analysis %
Legal %
HR %
Finance %
Unknown/uncategorized %
```

Governance dashboard:

```text
Sensitive prompts
Sensitive file uploads
High-risk departments
Risk trends
Policy violations
Connector risk
DLP detections
Audit events
```

### 4.6 Example classification output

```json
{
  "event_id": "evt_123_hash",
  "user_id": "user_456_hash",
  "department": "Legal",
  "timestamp": "2026-05-12T10:15:00Z",
  "task_category": "Document Summarization",
  "subcategory": "Contract Review",
  "tools_used": ["file_upload", "chat"],
  "content_stored": false,
  "pii_detected": false,
  "risk_score": 2,
  "confidence": 0.91
}
```

### 4.7 Where agents should not be used blindly

Do not let agents directly decide:

| Area | Why |
|---|---|
| Final compliance decision | Needs deterministic rules + human review |
| Employee discipline | High-risk, must be governed |
| Raw content exposure | Privacy issue |
| Official usage numbers | Should come from validated tables |
| License chargeback | Needs auditable metrics |
| Legal retention policy | Must follow enterprise policy |

### 4.8 Recommended tech stack

| Layer | Suggested technology |
|---|---|
| Landing zone | Azure Data Lake Storage Gen2 |
| Pipeline | Azure Data Factory / Fabric Data Factory / Airflow |
| Processing | Python, PySpark, dbt |
| Warehouse | Microsoft Fabric Warehouse / Synapse / PostgreSQL / Snowflake |
| Vector/search | Azure AI Search / OpenSearch / pgvector |
| Agent framework | LangGraph / OpenAI Agents SDK / Semantic Kernel |
| API layer | FastAPI / Flask |
| Dashboard | Power BI |
| Security | Entra ID, RBAC, Purview, Key Vault |
| Monitoring | Azure Monitor / Sentinel |

### 4.9 Multi-agent flow

```text
User asks:
"Show me how ChatGPT is being used in the Legal department."

        |
        v
Analytics Orchestrator Agent
        |
        |-- Queries curated usage tables
        |-- Calls Classification Agent for task distribution
        |-- Calls Governance Agent for risk summary
        |-- Calls ROI Agent for productivity estimate
        |
        v
Response:
- Legal has 74% adoption
- Top use cases: summarization, contract drafting, legal research
- Deep Research used by 21 users
- 4 high-risk sensitive-data events found
- Recommend training on safe document handling
```

### 4.10 Final recommendation

Build it as a **multi-agentic analytics system**, but keep this principle:

> Data pipelines calculate facts. Agents interpret facts. Governance controls what agents can see and say.

For a first POC, start with three agents only:

| Agent | Why first |
|---|---|
| Usage Classification Agent | Classifies prompts/conversations into business use cases |
| Tool Usage Agent | Tracks search, research, file, GPT, connector usage |
| Insight Agent | Generates dashboards, narratives, and recommendations |

Then add the **DLP/Governance Agent** once the ingestion and RBAC model are stable.

---

## 5. Database schema for the Ingestion Agent

### User question

> Based on best of documentation available, can you design database schema in which ingestion agent can put data?

### Answer

Below is a practical database schema for the **Ingestion Agent** to store data coming from:

1. ChatGPT Workspace Analytics CSV exports
2. ChatGPT Enterprise Compliance API / Compliance Logs
3. OpenAI API Platform Admin/Audit APIs, if the enterprise also uses API Platform
4. SCIM / IdP / HR master data
5. Derived AI classification outputs, such as research, summarization, coding, document analysis, etc.

### 5.1 Recommended schema layers

Use a layered model:

```text
raw
  Stores original ingested files/events exactly as received.

stg
  Parsed and lightly cleaned records.

core
  Normalized business entities: users, groups, GPTs, projects, tools, connectors.

fact
  Analytics facts: daily usage, tool usage, GPT usage, project usage, compliance events.

ai
  AI-derived classification: task category, risk score, use-case clustering, summaries.

audit
  Ingestion job logs, source file tracking, data quality checks.
```

### 5.2 High-level ER model

```text
dim_user
  |
  |---- fact_user_usage_daily
  |---- fact_tool_usage_event
  |---- fact_conversation_event
  |---- fact_prompt_classification
  |---- fact_risk_event
  |
dim_group / dim_department
  |
  |---- user_group_membership
  |
dim_gpt
  |
  |---- fact_gpt_usage_daily
  |
dim_project
  |
  |---- fact_project_usage_daily
  |
dim_tool / dim_connector / dim_app
  |
  |---- fact_tool_usage_event
  |---- fact_connector_usage_event
```

### 5.3 PostgreSQL schema design

The schema uses PostgreSQL style DDL because PostgreSQL gives good support for `jsonb`, partitioning, analytics, and later integration with `pgvector` if needed.

#### Create schemas

```sql
CREATE SCHEMA IF NOT EXISTS raw;
CREATE SCHEMA IF NOT EXISTS stg;
CREATE SCHEMA IF NOT EXISTS core;
CREATE SCHEMA IF NOT EXISTS fact;
CREATE SCHEMA IF NOT EXISTS ai;
CREATE SCHEMA IF NOT EXISTS audit;
```

### 5.4 Raw ingestion tables

#### Source system

```sql
CREATE TABLE core.source_system (
    source_system_id      BIGSERIAL PRIMARY KEY,
    source_name           VARCHAR(100) NOT NULL UNIQUE,
    source_type           VARCHAR(50) NOT NULL,
    description           TEXT,
    is_active             BOOLEAN DEFAULT TRUE,
    created_at            TIMESTAMPTZ DEFAULT NOW()
);
```

Example source names:

```text
chatgpt_workspace_analytics_users_csv
chatgpt_workspace_analytics_gpts_csv
chatgpt_workspace_analytics_projects_csv
chatgpt_impact_survey_csv
chatgpt_compliance_logs
openai_api_platform_audit_logs
entra_id_scim
hr_master
```

#### Raw file batch

```sql
CREATE TABLE raw.ingestion_batch (
    batch_id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_system_id      BIGINT NOT NULL REFERENCES core.source_system(source_system_id),
    source_file_name      TEXT,
    source_file_path      TEXT,
    source_format         VARCHAR(20) NOT NULL, -- csv, jsonl, json, api
    extraction_start_time TIMESTAMPTZ,
    extraction_end_time   TIMESTAMPTZ,
    reporting_start_date  DATE,
    reporting_end_date    DATE,
    record_count          BIGINT,
    checksum_sha256       TEXT,
    status                VARCHAR(30) DEFAULT 'received',
    error_message         TEXT,
    created_at            TIMESTAMPTZ DEFAULT NOW()
);
```

#### Raw record store

```sql
CREATE TABLE raw.raw_event (
    raw_event_id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    batch_id              UUID NOT NULL REFERENCES raw.ingestion_batch(batch_id),
    source_system_id      BIGINT NOT NULL REFERENCES core.source_system(source_system_id),
    source_record_id      TEXT,
    source_event_type     TEXT,
    event_timestamp       TIMESTAMPTZ,
    raw_payload           JSONB NOT NULL,
    row_number_in_file    BIGINT,
    payload_hash          TEXT,
    created_at            TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_raw_event_batch ON raw.raw_event(batch_id);
CREATE INDEX idx_raw_event_source_type ON raw.raw_event(source_system_id, source_event_type);
CREATE INDEX idx_raw_event_timestamp ON raw.raw_event(event_timestamp);
CREATE INDEX idx_raw_event_payload_gin ON raw.raw_event USING GIN(raw_payload);
```

### 5.5 Core dimension tables

#### Users

```sql
CREATE TABLE core.dim_user (
    user_key              BIGSERIAL PRIMARY KEY,
    workspace_user_id     TEXT,
    external_user_id      TEXT,
    email_hash            TEXT NOT NULL,
    email_domain          TEXT,
    display_name_hash     TEXT,
    user_status           VARCHAR(30),
    seat_type             VARCHAR(50),
    role_name             VARCHAR(100),
    is_admin              BOOLEAN DEFAULT FALSE,
    is_owner              BOOLEAN DEFAULT FALSE,
    first_seen_at         TIMESTAMPTZ,
    last_seen_at          TIMESTAMPTZ,
    source_system_id      BIGINT REFERENCES core.source_system(source_system_id),
    effective_from        TIMESTAMPTZ DEFAULT NOW(),
    effective_to          TIMESTAMPTZ,
    is_current            BOOLEAN DEFAULT TRUE,
    created_at            TIMESTAMPTZ DEFAULT NOW(),
    updated_at            TIMESTAMPTZ DEFAULT NOW(),

    UNIQUE (workspace_user_id, effective_from)
);

CREATE INDEX idx_dim_user_workspace_user_id ON core.dim_user(workspace_user_id);
CREATE INDEX idx_dim_user_email_hash ON core.dim_user(email_hash);
CREATE INDEX idx_dim_user_current ON core.dim_user(is_current);
```

Use hashes for email and display name in the analytics warehouse unless there is a strong business/legal need to store plain text.

#### Department / business unit

```sql
CREATE TABLE core.dim_department (
    department_key        BIGSERIAL PRIMARY KEY,
    department_code       VARCHAR(100),
    department_name       VARCHAR(255),
    parent_department_key BIGINT REFERENCES core.dim_department(department_key),
    business_unit         VARCHAR(255),
    region                VARCHAR(100),
    country               VARCHAR(100),
    is_active             BOOLEAN DEFAULT TRUE,
    created_at            TIMESTAMPTZ DEFAULT NOW()
);
```

#### Groups

```sql
CREATE TABLE core.dim_group (
    group_key             BIGSERIAL PRIMARY KEY,
    external_group_id     TEXT,
    group_name            VARCHAR(255) NOT NULL,
    group_type            VARCHAR(50), -- scim, entra, okta, hr, manual
    department_key        BIGINT REFERENCES core.dim_department(department_key),
    is_active             BOOLEAN DEFAULT TRUE,
    created_at            TIMESTAMPTZ DEFAULT NOW(),

    UNIQUE (external_group_id)
);
```

#### User-group membership

```sql
CREATE TABLE core.user_group_membership (
    user_group_membership_id BIGSERIAL PRIMARY KEY,
    user_key                 BIGINT NOT NULL REFERENCES core.dim_user(user_key),
    group_key                BIGINT NOT NULL REFERENCES core.dim_group(group_key),
    membership_start_at      TIMESTAMPTZ DEFAULT NOW(),
    membership_end_at        TIMESTAMPTZ,
    is_current               BOOLEAN DEFAULT TRUE,
    source_system_id         BIGINT REFERENCES core.source_system(source_system_id),

    UNIQUE (user_key, group_key, membership_start_at)
);
```

#### GPT dimension

```sql
CREATE TABLE core.dim_gpt (
    gpt_key               BIGSERIAL PRIMARY KEY,
    workspace_gpt_id      TEXT,
    gpt_name              TEXT,
    gpt_name_hash         TEXT,
    creator_user_key      BIGINT REFERENCES core.dim_user(user_key),
    visibility            VARCHAR(50), -- private, shared, workspace, public, unknown
    gpt_category          VARCHAR(100),
    created_in_workspace_at TIMESTAMPTZ,
    first_seen_at         TIMESTAMPTZ,
    last_seen_at          TIMESTAMPTZ,
    is_active             BOOLEAN DEFAULT TRUE,
    metadata              JSONB,
    created_at            TIMESTAMPTZ DEFAULT NOW(),

    UNIQUE (workspace_gpt_id)
);

CREATE INDEX idx_dim_gpt_creator ON core.dim_gpt(creator_user_key);
CREATE INDEX idx_dim_gpt_metadata ON core.dim_gpt USING GIN(metadata);
```

#### Project dimension

```sql
CREATE TABLE core.dim_project (
    project_key           BIGSERIAL PRIMARY KEY,
    workspace_project_id  TEXT,
    project_name          TEXT,
    project_name_hash     TEXT,
    owner_user_key        BIGINT REFERENCES core.dim_user(user_key),
    project_visibility    VARCHAR(50),
    project_type          VARCHAR(100),
    created_in_workspace_at TIMESTAMPTZ,
    first_seen_at         TIMESTAMPTZ,
    last_seen_at          TIMESTAMPTZ,
    is_active             BOOLEAN DEFAULT TRUE,
    metadata              JSONB,
    created_at            TIMESTAMPTZ DEFAULT NOW(),

    UNIQUE (workspace_project_id)
);
```

#### Tool dimension

```sql
CREATE TABLE core.dim_tool (
    tool_key              BIGSERIAL PRIMARY KEY,
    tool_code             VARCHAR(100) NOT NULL UNIQUE,
    tool_name             VARCHAR(255) NOT NULL,
    tool_family           VARCHAR(100), -- search, research, file, code, connector, gpt, project, canvas
    tool_category         VARCHAR(100), -- built_in, connector, custom, api
    description           TEXT,
    is_sensitive          BOOLEAN DEFAULT FALSE,
    is_active             BOOLEAN DEFAULT TRUE,
    metadata              JSONB,
    created_at            TIMESTAMPTZ DEFAULT NOW()
);
```

Suggested initial records:

```text
chat
file_upload
web_search
deep_research
data_analysis
canvas
image_generation
custom_gpt
project
connector_google_drive
connector_sharepoint
connector_slack
connector_gmail
codex
```

#### Connector / app dimension

```sql
CREATE TABLE core.dim_connector (
    connector_key         BIGSERIAL PRIMARY KEY,
    connector_code        VARCHAR(100) NOT NULL UNIQUE,
    connector_name        VARCHAR(255) NOT NULL,
    connector_type        VARCHAR(100), -- google_drive, sharepoint, slack, gmail, custom_mcp, etc.
    provider              VARCHAR(100),
    permission_model      VARCHAR(100), -- read_only, read_write, action_based
    is_enabled            BOOLEAN DEFAULT TRUE,
    is_high_risk          BOOLEAN DEFAULT FALSE,
    metadata              JSONB,
    created_at            TIMESTAMPTZ DEFAULT NOW()
);
```

#### Date dimension

```sql
CREATE TABLE core.dim_date (
    date_key              INTEGER PRIMARY KEY, -- YYYYMMDD
    full_date             DATE NOT NULL UNIQUE,
    day_of_week           INTEGER,
    day_name              VARCHAR(20),
    week_of_year          INTEGER,
    month_number          INTEGER,
    month_name            VARCHAR(20),
    quarter_number        INTEGER,
    year_number           INTEGER,
    is_weekend            BOOLEAN
);
```

### 5.6 Fact tables for Workspace Analytics

#### User daily usage

```sql
CREATE TABLE fact.fact_user_usage_daily (
    user_usage_id         BIGSERIAL PRIMARY KEY,
    date_key              INTEGER NOT NULL REFERENCES core.dim_date(date_key),
    user_key              BIGINT NOT NULL REFERENCES core.dim_user(user_key),
    department_key        BIGINT REFERENCES core.dim_department(department_key),

    is_active_user        BOOLEAN DEFAULT FALSE,
    messages_count        INTEGER DEFAULT 0,
    gpt_messages_count    INTEGER DEFAULT 0,
    tool_messages_count   INTEGER DEFAULT 0,
    project_messages_count INTEGER DEFAULT 0,
    connector_messages_count INTEGER DEFAULT 0,

    active_projects_count INTEGER DEFAULT 0,
    active_gpts_count     INTEGER DEFAULT 0,
    files_uploaded_count  INTEGER DEFAULT 0,

    first_activity_at     TIMESTAMPTZ,
    last_activity_at      TIMESTAMPTZ,

    source_batch_id       UUID REFERENCES raw.ingestion_batch(batch_id),
    created_at            TIMESTAMPTZ DEFAULT NOW(),

    UNIQUE (date_key, user_key, source_batch_id)
);

CREATE INDEX idx_fact_user_usage_date ON fact.fact_user_usage_daily(date_key);
CREATE INDEX idx_fact_user_usage_user ON fact.fact_user_usage_daily(user_key);
CREATE INDEX idx_fact_user_usage_dept ON fact.fact_user_usage_daily(department_key);
```

#### GPT daily usage

```sql
CREATE TABLE fact.fact_gpt_usage_daily (
    gpt_usage_id          BIGSERIAL PRIMARY KEY,
    date_key              INTEGER NOT NULL REFERENCES core.dim_date(date_key),
    gpt_key               BIGINT NOT NULL REFERENCES core.dim_gpt(gpt_key),

    active_users_count    INTEGER DEFAULT 0,
    messages_count        INTEGER DEFAULT 0,
    conversations_count   INTEGER DEFAULT 0,
    reach_count           INTEGER DEFAULT 0,

    creator_user_key      BIGINT REFERENCES core.dim_user(user_key),
    source_batch_id       UUID REFERENCES raw.ingestion_batch(batch_id),
    created_at            TIMESTAMPTZ DEFAULT NOW(),

    UNIQUE (date_key, gpt_key, source_batch_id)
);
```

#### Project daily usage

```sql
CREATE TABLE fact.fact_project_usage_daily (
    project_usage_id      BIGSERIAL PRIMARY KEY,
    date_key              INTEGER NOT NULL REFERENCES core.dim_date(date_key),
    project_key           BIGINT NOT NULL REFERENCES core.dim_project(project_key),

    active_users_count    INTEGER DEFAULT 0,
    messages_count        INTEGER DEFAULT 0,
    conversations_count   INTEGER DEFAULT 0,
    files_count           INTEGER DEFAULT 0,
    tools_used_count      INTEGER DEFAULT 0,

    owner_user_key        BIGINT REFERENCES core.dim_user(user_key),
    source_batch_id       UUID REFERENCES raw.ingestion_batch(batch_id),
    created_at            TIMESTAMPTZ DEFAULT NOW(),

    UNIQUE (date_key, project_key, source_batch_id)
);
```

#### Impact survey fact

```sql
CREATE TABLE fact.fact_impact_survey_aggregate (
    impact_survey_id      BIGSERIAL PRIMARY KEY,
    date_key              INTEGER REFERENCES core.dim_date(date_key),
    department_key        BIGINT REFERENCES core.dim_department(department_key),
    group_key             BIGINT REFERENCES core.dim_group(group_key),

    survey_name           TEXT,
    question_id           TEXT,
    question_text         TEXT,
    response_option       TEXT,
    response_count        INTEGER,
    average_score         NUMERIC(10,2),

    aggregation_level     VARCHAR(50), -- workspace, department, group
    source_batch_id       UUID REFERENCES raw.ingestion_batch(batch_id),
    created_at            TIMESTAMPTZ DEFAULT NOW()
);
```

### 5.7 Compliance and event-level tables

#### Conversation event

```sql
CREATE TABLE fact.fact_conversation_event (
    conversation_event_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    raw_event_id          UUID REFERENCES raw.raw_event(raw_event_id),
    source_event_id       TEXT,
    event_type            VARCHAR(100), -- conversation.created, message.created, file.uploaded, tool.invoked, etc.
    event_timestamp       TIMESTAMPTZ NOT NULL,

    conversation_id_hash  TEXT,
    message_id_hash       TEXT,
    parent_message_id_hash TEXT,

    user_key              BIGINT REFERENCES core.dim_user(user_key),
    department_key        BIGINT REFERENCES core.dim_department(department_key),
    project_key           BIGINT REFERENCES core.dim_project(project_key),
    gpt_key               BIGINT REFERENCES core.dim_gpt(gpt_key),

    message_role          VARCHAR(50), -- user, assistant, system, tool
    message_direction     VARCHAR(50), -- inbound, outbound, internal

    has_prompt_text       BOOLEAN DEFAULT FALSE,
    has_response_text     BOOLEAN DEFAULT FALSE,
    has_file              BOOLEAN DEFAULT FALSE,
    has_connector_context BOOLEAN DEFAULT FALSE,
    has_tool_call         BOOLEAN DEFAULT FALSE,

    prompt_text_hash      TEXT,
    response_text_hash    TEXT,

    prompt_char_count     INTEGER,
    response_char_count   INTEGER,

    prompt_token_count    INTEGER,
    response_token_count  INTEGER,
    total_token_count     INTEGER,

    retention_policy      VARCHAR(100),
    content_redacted      BOOLEAN DEFAULT TRUE,

    metadata              JSONB,
    created_at            TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_conversation_event_time ON fact.fact_conversation_event(event_timestamp);
CREATE INDEX idx_conversation_event_user ON fact.fact_conversation_event(user_key);
CREATE INDEX idx_conversation_event_conv_hash ON fact.fact_conversation_event(conversation_id_hash);
CREATE INDEX idx_conversation_event_type ON fact.fact_conversation_event(event_type);
CREATE INDEX idx_conversation_event_metadata ON fact.fact_conversation_event USING GIN(metadata);
```

#### Secure content vault — optional and restricted

Only create this if legal/compliance policy allows storing content. Keep this separate with stronger access control.

```sql
CREATE TABLE fact.secure_message_content (
    secure_content_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    conversation_event_id UUID NOT NULL REFERENCES fact.fact_conversation_event(conversation_event_id),

    content_type          VARCHAR(50), -- prompt, response, tool_output
    encrypted_content     BYTEA NOT NULL,
    encryption_key_id     TEXT NOT NULL,

    pii_redacted_content  TEXT,
    content_hash          TEXT NOT NULL,

    access_policy         VARCHAR(100) DEFAULT 'restricted_compliance_only',
    created_at            TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_secure_content_event ON fact.secure_message_content(conversation_event_id);
```

#### Tool usage event

```sql
CREATE TABLE fact.fact_tool_usage_event (
    tool_usage_event_id   UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    conversation_event_id UUID REFERENCES fact.fact_conversation_event(conversation_event_id),
    raw_event_id          UUID REFERENCES raw.raw_event(raw_event_id),

    event_timestamp       TIMESTAMPTZ NOT NULL,
    user_key              BIGINT REFERENCES core.dim_user(user_key),
    department_key        BIGINT REFERENCES core.dim_department(department_key),

    tool_key              BIGINT NOT NULL REFERENCES core.dim_tool(tool_key),
    connector_key         BIGINT REFERENCES core.dim_connector(connector_key),

    project_key           BIGINT REFERENCES core.dim_project(project_key),
    gpt_key               BIGINT REFERENCES core.dim_gpt(gpt_key),

    tool_invocation_id_hash TEXT,
    tool_status           VARCHAR(50), -- started, completed, failed, blocked
    latency_ms            INTEGER,

    input_token_count     INTEGER,
    output_token_count    INTEGER,
    files_used_count      INTEGER,
    connector_items_used_count INTEGER,

    metadata              JSONB,
    created_at            TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_tool_usage_time ON fact.fact_tool_usage_event(event_timestamp);
CREATE INDEX idx_tool_usage_user ON fact.fact_tool_usage_event(user_key);
CREATE INDEX idx_tool_usage_tool ON fact.fact_tool_usage_event(tool_key);
CREATE INDEX idx_tool_usage_connector ON fact.fact_tool_usage_event(connector_key);
```

#### File event

```sql
CREATE TABLE fact.fact_file_event (
    file_event_id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    conversation_event_id UUID REFERENCES fact.fact_conversation_event(conversation_event_id),
    raw_event_id          UUID REFERENCES raw.raw_event(raw_event_id),

    event_timestamp       TIMESTAMPTZ NOT NULL,
    user_key              BIGINT REFERENCES core.dim_user(user_key),
    department_key        BIGINT REFERENCES core.dim_department(department_key),

    file_id_hash          TEXT,
    file_name_hash        TEXT,
    file_extension        VARCHAR(20),
    mime_type             VARCHAR(100),
    file_size_bytes       BIGINT,

    file_action           VARCHAR(50), -- uploaded, referenced, summarized, analyzed, deleted
    derived_document_type VARCHAR(100), -- pdf, docx, pptx, spreadsheet, image, code, unknown

    is_sensitive_detected BOOLEAN DEFAULT FALSE,
    pii_detected          BOOLEAN DEFAULT FALSE,
    metadata              JSONB,

    created_at            TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_file_event_time ON fact.fact_file_event(event_timestamp);
CREATE INDEX idx_file_event_user ON fact.fact_file_event(user_key);
CREATE INDEX idx_file_event_doc_type ON fact.fact_file_event(derived_document_type);
```

#### Connector usage event

```sql
CREATE TABLE fact.fact_connector_usage_event (
    connector_usage_event_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    conversation_event_id UUID REFERENCES fact.fact_conversation_event(conversation_event_id),
    raw_event_id          UUID REFERENCES raw.raw_event(raw_event_id),

    event_timestamp       TIMESTAMPTZ NOT NULL,
    user_key              BIGINT REFERENCES core.dim_user(user_key),
    department_key        BIGINT REFERENCES core.dim_department(department_key),

    connector_key         BIGINT NOT NULL REFERENCES core.dim_connector(connector_key),
    action_type           VARCHAR(100), -- search, read, retrieve, write, create, update
    action_status         VARCHAR(50), -- success, failed, denied, blocked

    target_object_type    VARCHAR(100), -- document, email, calendar_event, slack_message
    target_object_hash    TEXT,

    records_retrieved_count INTEGER,
    records_modified_count  INTEGER,

    metadata              JSONB,
    created_at            TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_connector_usage_time ON fact.fact_connector_usage_event(event_timestamp);
CREATE INDEX idx_connector_usage_connector ON fact.fact_connector_usage_event(connector_key);
CREATE INDEX idx_connector_usage_user ON fact.fact_connector_usage_event(user_key);
```

### 5.8 API Platform admin/audit tables

#### API audit event

```sql
CREATE TABLE fact.fact_api_platform_audit_event (
    api_audit_event_id    UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    raw_event_id          UUID REFERENCES raw.raw_event(raw_event_id),
    source_event_id       TEXT,
    event_timestamp       TIMESTAMPTZ NOT NULL,

    event_type            VARCHAR(150) NOT NULL,
    actor_type            VARCHAR(50), -- user, service_account, system
    actor_id_hash         TEXT,
    actor_user_key        BIGINT REFERENCES core.dim_user(user_key),

    organization_id_hash  TEXT,
    project_id_hash       TEXT,
    target_resource_type  VARCHAR(100),
    target_resource_id_hash TEXT,

    ip_address_hash       TEXT,
    user_agent_hash       TEXT,

    outcome               VARCHAR(50), -- success, failure
    risk_level            VARCHAR(50),

    metadata              JSONB,
    created_at            TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_api_audit_time ON fact.fact_api_platform_audit_event(event_timestamp);
CREATE INDEX idx_api_audit_type ON fact.fact_api_platform_audit_event(event_type);
CREATE INDEX idx_api_audit_actor ON fact.fact_api_platform_audit_event(actor_user_key);
```

### 5.9 AI-derived classification tables

#### Task taxonomy

```sql
CREATE TABLE ai.dim_task_category (
    task_category_key     BIGSERIAL PRIMARY KEY,
    category_code         VARCHAR(100) NOT NULL UNIQUE,
    category_name         VARCHAR(255) NOT NULL,
    parent_category_key   BIGINT REFERENCES ai.dim_task_category(task_category_key),
    description           TEXT,
    is_active             BOOLEAN DEFAULT TRUE,
    created_at            TIMESTAMPTZ DEFAULT NOW()
);
```

Initial categories:

```text
research
deep_research
document_summarization
document_extraction
document_drafting
coding
debugging
data_analysis
spreadsheet_analysis
email_writing
proposal_writing
legal_drafting
hr_recruitment
learning_tutoring
translation
image_generation
meeting_preparation
general_qna
unknown
```

#### Prompt / conversation classification

```sql
CREATE TABLE ai.fact_prompt_classification (
    prompt_classification_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    conversation_event_id UUID NOT NULL REFERENCES fact.fact_conversation_event(conversation_event_id),
    user_key              BIGINT REFERENCES core.dim_user(user_key),
    department_key        BIGINT REFERENCES core.dim_department(department_key),
    event_timestamp       TIMESTAMPTZ NOT NULL,

    task_category_key     BIGINT REFERENCES ai.dim_task_category(task_category_key),
    subcategory           VARCHAR(255),

    classification_method VARCHAR(50), -- llm, rules, hybrid, human
    classifier_model      VARCHAR(100),
    classifier_version    VARCHAR(100),

    confidence_score      NUMERIC(5,4),
    explanation_summary   TEXT,

    content_was_redacted  BOOLEAN DEFAULT TRUE,
    content_stored        BOOLEAN DEFAULT FALSE,

    source_batch_id       UUID REFERENCES raw.ingestion_batch(batch_id),
    created_at            TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_prompt_classification_time ON ai.fact_prompt_classification(event_timestamp);
CREATE INDEX idx_prompt_classification_task ON ai.fact_prompt_classification(task_category_key);
CREATE INDEX idx_prompt_classification_user ON ai.fact_prompt_classification(user_key);
```

#### Tool classification bridge

```sql
CREATE TABLE ai.prompt_tool_bridge (
    prompt_tool_bridge_id BIGSERIAL PRIMARY KEY,

    prompt_classification_id UUID NOT NULL REFERENCES ai.fact_prompt_classification(prompt_classification_id),
    tool_key              BIGINT NOT NULL REFERENCES core.dim_tool(tool_key),
    connector_key         BIGINT REFERENCES core.dim_connector(connector_key),

    usage_role            VARCHAR(100), -- primary, supporting, context_source, output_action
    confidence_score      NUMERIC(5,4),

    created_at            TIMESTAMPTZ DEFAULT NOW()
);
```

#### Risk category

```sql
CREATE TABLE ai.dim_risk_category (
    risk_category_key     BIGSERIAL PRIMARY KEY,
    risk_code             VARCHAR(100) NOT NULL UNIQUE,
    risk_name             VARCHAR(255) NOT NULL,
    risk_domain           VARCHAR(100), -- pii, ip, legal, security, compliance, hr
    severity_default      VARCHAR(50), -- low, medium, high, critical
    description           TEXT,
    is_active             BOOLEAN DEFAULT TRUE,
    created_at            TIMESTAMPTZ DEFAULT NOW()
);
```

Initial categories:

```text
pii_detected
financial_data
health_data
legal_sensitive
source_code_exposure
client_confidential
credential_or_secret
large_file_upload
unauthorized_connector_access
policy_violation
```

#### Risk event

```sql
CREATE TABLE ai.fact_risk_event (
    risk_event_id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    conversation_event_id UUID REFERENCES fact.fact_conversation_event(conversation_event_id),
    file_event_id         UUID REFERENCES fact.fact_file_event(file_event_id),
    connector_usage_event_id UUID REFERENCES fact.fact_connector_usage_event(connector_usage_event_id),

    user_key              BIGINT REFERENCES core.dim_user(user_key),
    department_key        BIGINT REFERENCES core.dim_department(department_key),
    event_timestamp       TIMESTAMPTZ NOT NULL,

    risk_category_key     BIGINT NOT NULL REFERENCES ai.dim_risk_category(risk_category_key),
    severity              VARCHAR(50) NOT NULL,
    risk_score            NUMERIC(10,4),

    detection_method      VARCHAR(50), -- regex, dlp, llm, hybrid, human
    detector_version      VARCHAR(100),

    evidence_summary      TEXT,
    evidence_hash         TEXT,
    content_stored        BOOLEAN DEFAULT FALSE,

    review_status         VARCHAR(50) DEFAULT 'open', -- open, reviewed, false_positive, escalated, closed
    reviewed_by_user_key  BIGINT REFERENCES core.dim_user(user_key),
    reviewed_at           TIMESTAMPTZ,

    created_at            TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_risk_event_time ON ai.fact_risk_event(event_timestamp);
CREATE INDEX idx_risk_event_user ON ai.fact_risk_event(user_key);
CREATE INDEX idx_risk_event_category ON ai.fact_risk_event(risk_category_key);
CREATE INDEX idx_risk_event_severity ON ai.fact_risk_event(severity);
```

### 5.10 Aggregated analytics marts

#### Daily adoption mart

```sql
CREATE TABLE fact.mart_adoption_daily (
    date_key              INTEGER NOT NULL REFERENCES core.dim_date(date_key),
    department_key        BIGINT REFERENCES core.dim_department(department_key),

    licensed_users_count  INTEGER,
    active_users_count    INTEGER,
    inactive_users_count  INTEGER,
    new_active_users_count INTEGER,

    total_messages_count  BIGINT,
    avg_messages_per_active_user NUMERIC(12,2),

    gpt_messages_count    BIGINT,
    tool_messages_count   BIGINT,
    project_messages_count BIGINT,
    connector_messages_count BIGINT,

    adoption_rate         NUMERIC(8,4),
    tool_adoption_rate    NUMERIC(8,4),
    project_adoption_rate NUMERIC(8,4),

    created_at            TIMESTAMPTZ DEFAULT NOW(),

    PRIMARY KEY (date_key, department_key)
);
```

#### Daily task category mart

```sql
CREATE TABLE fact.mart_task_category_daily (
    date_key              INTEGER NOT NULL REFERENCES core.dim_date(date_key),
    department_key        BIGINT REFERENCES core.dim_department(department_key),
    task_category_key     BIGINT NOT NULL REFERENCES ai.dim_task_category(task_category_key),

    classified_message_count BIGINT,
    classified_conversation_count BIGINT,
    active_users_count    INTEGER,
    avg_confidence_score  NUMERIC(5,4),

    created_at            TIMESTAMPTZ DEFAULT NOW(),

    PRIMARY KEY (date_key, department_key, task_category_key)
);
```

#### Daily tool usage mart

```sql
CREATE TABLE fact.mart_tool_usage_daily (
    date_key              INTEGER NOT NULL REFERENCES core.dim_date(date_key),
    department_key        BIGINT REFERENCES core.dim_department(department_key),
    tool_key              BIGINT NOT NULL REFERENCES core.dim_tool(tool_key),
    connector_key         BIGINT REFERENCES core.dim_connector(connector_key),

    usage_event_count     BIGINT,
    active_users_count    INTEGER,
    successful_event_count BIGINT,
    failed_event_count    BIGINT,

    avg_latency_ms        NUMERIC(12,2),
    files_used_count      BIGINT,
    connector_items_used_count BIGINT,

    created_at            TIMESTAMPTZ DEFAULT NOW(),

    PRIMARY KEY (date_key, department_key, tool_key, connector_key)
);
```

#### Daily risk mart

```sql
CREATE TABLE fact.mart_risk_daily (
    date_key              INTEGER NOT NULL REFERENCES core.dim_date(date_key),
    department_key        BIGINT REFERENCES core.dim_department(department_key),
    risk_category_key     BIGINT NOT NULL REFERENCES ai.dim_risk_category(risk_category_key),
    severity              VARCHAR(50) NOT NULL,

    risk_event_count      BIGINT,
    affected_users_count  INTEGER,
    open_events_count     BIGINT,
    escalated_events_count BIGINT,
    false_positive_count  BIGINT,

    avg_risk_score        NUMERIC(10,4),

    created_at            TIMESTAMPTZ DEFAULT NOW(),

    PRIMARY KEY (date_key, department_key, risk_category_key, severity)
);
```

### 5.11 Agent execution and lineage tables

#### Agent registry

```sql
CREATE TABLE audit.agent_registry (
    agent_id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agent_name            VARCHAR(255) NOT NULL,
    agent_type            VARCHAR(100), -- ingestion, normalization, classification, risk, insight
    agent_version         VARCHAR(100),
    model_name            VARCHAR(100),
    description           TEXT,
    is_active             BOOLEAN DEFAULT TRUE,
    created_at            TIMESTAMPTZ DEFAULT NOW()
);
```

#### Agent run

```sql
CREATE TABLE audit.agent_run (
    agent_run_id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agent_id              UUID NOT NULL REFERENCES audit.agent_registry(agent_id),

    batch_id              UUID REFERENCES raw.ingestion_batch(batch_id),
    run_status            VARCHAR(50) DEFAULT 'started',
    started_at            TIMESTAMPTZ DEFAULT NOW(),
    completed_at          TIMESTAMPTZ,

    input_record_count    BIGINT,
    output_record_count   BIGINT,
    error_record_count    BIGINT,

    prompt_template_hash  TEXT,
    config_snapshot       JSONB,
    error_message         TEXT,

    created_at            TIMESTAMPTZ DEFAULT NOW()
);
```

#### Agent decision log

```sql
CREATE TABLE audit.agent_decision_log (
    agent_decision_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    agent_run_id          UUID NOT NULL REFERENCES audit.agent_run(agent_run_id),

    target_entity_type    VARCHAR(100), -- message, conversation, file, user, risk_event
    target_entity_id      TEXT,

    decision_type         VARCHAR(100), -- classify_task, detect_risk, normalize_tool, recommend
    decision_value        TEXT,
    confidence_score      NUMERIC(5,4),

    reasoning_summary     TEXT,
    input_hash            TEXT,
    output_hash           TEXT,

    human_review_required BOOLEAN DEFAULT FALSE,
    created_at            TIMESTAMPTZ DEFAULT NOW()
);
```

Do not store full chain-of-thought. Store concise reasoning summaries and decision evidence.

### 5.12 Data quality tables

```sql
CREATE TABLE audit.data_quality_check (
    dq_check_id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    batch_id              UUID REFERENCES raw.ingestion_batch(batch_id),

    table_name            TEXT NOT NULL,
    check_name            TEXT NOT NULL,
    check_type            VARCHAR(100), -- null_check, uniqueness, referential, freshness, volume
    check_status          VARCHAR(50), -- passed, failed, warning

    expected_value        TEXT,
    actual_value          TEXT,
    failed_record_count   BIGINT,

    created_at            TIMESTAMPTZ DEFAULT NOW()
);
```

### 5.13 Privacy and governance controls

#### Access policy

```sql
CREATE TABLE core.access_policy (
    access_policy_id      BIGSERIAL PRIMARY KEY,
    policy_name           VARCHAR(255) NOT NULL UNIQUE,
    policy_type           VARCHAR(100), -- analytics, compliance, admin, legal, security
    description           TEXT,
    allowed_roles         JSONB,
    allowed_purposes      JSONB,
    restricted_fields     JSONB,
    retention_days        INTEGER,
    created_at            TIMESTAMPTZ DEFAULT NOW()
);
```

#### Field-level sensitivity catalog

```sql
CREATE TABLE core.data_sensitivity_catalog (
    sensitivity_id        BIGSERIAL PRIMARY KEY,
    schema_name           VARCHAR(100) NOT NULL,
    table_name            VARCHAR(100) NOT NULL,
    column_name           VARCHAR(100) NOT NULL,

    sensitivity_level     VARCHAR(50), -- public, internal, confidential, restricted
    data_category         VARCHAR(100), -- pii, content, metadata, audit, derived
    masking_strategy      VARCHAR(100), -- none, hash, tokenize, redact, encrypt

    created_at            TIMESTAMPTZ DEFAULT NOW(),

    UNIQUE (schema_name, table_name, column_name)
);
```

### 5.14 Minimum viable schema for POC

For a first POC, start with these tables:

```text
core.source_system
raw.ingestion_batch
raw.raw_event

core.dim_user
core.dim_department
core.dim_group
core.user_group_membership

core.dim_gpt
core.dim_project
core.dim_tool

fact.fact_user_usage_daily
fact.fact_tool_usage_event
fact.fact_conversation_event

ai.dim_task_category
ai.fact_prompt_classification
ai.dim_risk_category
ai.fact_risk_event

audit.agent_registry
audit.agent_run
audit.agent_decision_log
```

This is enough to answer:

```text
Who is using ChatGPT?
Which departments are using it?
How many messages are being sent?
Which GPTs/projects/tools are used?
What types of work are users doing?
Are users doing summarization, research, coding, writing?
Are there sensitive-data risks?
Which groups need enablement?
```

### 5.15 Example ingestion mapping

Workspace Analytics Users CSV:

```text
CSV row
  -> raw.raw_event
  -> core.dim_user
  -> fact.fact_user_usage_daily
```

Workspace Analytics GPTs CSV:

```text
CSV row
  -> raw.raw_event
  -> core.dim_gpt
  -> fact.fact_gpt_usage_daily
```

Workspace Analytics Projects CSV:

```text
CSV row
  -> raw.raw_event
  -> core.dim_project
  -> fact.fact_project_usage_daily
```

Compliance log event:

```text
JSONL event
  -> raw.raw_event
  -> fact.fact_conversation_event
  -> fact.fact_tool_usage_event
  -> fact.fact_file_event
  -> fact.fact_connector_usage_event
  -> ai.fact_prompt_classification
  -> ai.fact_risk_event
```

API Platform Audit Log:

```text
Audit API event
  -> raw.raw_event
  -> fact.fact_api_platform_audit_event
```

### 5.16 Example analytics queries

#### Top task categories by department

```sql
SELECT
    d.department_name,
    tc.category_name,
    COUNT(*) AS classified_messages,
    ROUND(AVG(pc.confidence_score), 3) AS avg_confidence
FROM ai.fact_prompt_classification pc
JOIN ai.dim_task_category tc
    ON pc.task_category_key = tc.task_category_key
LEFT JOIN core.dim_department d
    ON pc.department_key = d.department_key
WHERE pc.event_timestamp >= NOW() - INTERVAL '30 days'
GROUP BY d.department_name, tc.category_name
ORDER BY classified_messages DESC;
```

#### Tool usage by department

```sql
SELECT
    d.department_name,
    t.tool_family,
    t.tool_name,
    COUNT(*) AS usage_events,
    COUNT(DISTINCT tue.user_key) AS active_users
FROM fact.fact_tool_usage_event tue
JOIN core.dim_tool t
    ON tue.tool_key = t.tool_key
LEFT JOIN core.dim_department d
    ON tue.department_key = d.department_key
WHERE tue.event_timestamp >= NOW() - INTERVAL '30 days'
GROUP BY d.department_name, t.tool_family, t.tool_name
ORDER BY usage_events DESC;
```

#### Document summarization trend

```sql
SELECT
    dd.full_date,
    d.department_name,
    COUNT(*) AS summarization_messages
FROM ai.fact_prompt_classification pc
JOIN ai.dim_task_category tc
    ON pc.task_category_key = tc.task_category_key
JOIN core.dim_date dd
    ON dd.date_key = TO_CHAR(pc.event_timestamp::date, 'YYYYMMDD')::INTEGER
LEFT JOIN core.dim_department d
    ON pc.department_key = d.department_key
WHERE tc.category_code = 'document_summarization'
GROUP BY dd.full_date, d.department_name
ORDER BY dd.full_date;
```

#### Risk events by severity

```sql
SELECT
    rc.risk_name,
    re.severity,
    COUNT(*) AS event_count,
    COUNT(DISTINCT re.user_key) AS affected_users
FROM ai.fact_risk_event re
JOIN ai.dim_risk_category rc
    ON re.risk_category_key = rc.risk_category_key
WHERE re.event_timestamp >= NOW() - INTERVAL '30 days'
GROUP BY rc.risk_name, re.severity
ORDER BY event_count DESC;
```

### 5.17 Design principle

The most important design principle is:

```text
Raw layer stores evidence.
Core/fact layer stores normalized metadata.
AI layer stores classification and risk outputs.
Secure content layer stores actual content only when legally required.
Dashboard layer uses aggregates, not raw conversations.
```

Recommended first version:

```text
PostgreSQL + JSONB for POC
ADLS/S3 raw storage for original CSV/JSONL
Power BI for dashboards
Python/FastAPI ingestion services
LangGraph or OpenAI Agents SDK for classification/risk agents
```

Then, for enterprise scale, move the curated facts and marts to:

```text
Microsoft Fabric / Synapse / Snowflake / BigQuery
```

while keeping the same logical schema.

---

## 6. Suggested next-step implementation roadmap

### Phase 1: POC foundation

| Workstream | Deliverable |
|---|---|
| Data model | PostgreSQL schema with raw, core, fact, ai, audit schemas |
| Ingestion | CSV ingestion for Workspace Analytics Users/GPTs/Projects |
| Master data | User, group, department mapping from SCIM/HR extract |
| Dashboard | Power BI adoption dashboard |
| Agent | Basic classification agent for prompt/task categories using sample or compliance-derived events |

### Phase 2: Compliance/event analytics

| Workstream | Deliverable |
|---|---|
| Compliance ingestion | JSONL/API ingestion into raw.raw_event |
| Event parser | Populate conversation, tool, file, connector event facts |
| Risk agent | PII/secrets/confidential-data detection |
| Governance mart | Risk, policy, connector usage dashboards |
| RBAC | Restricted access to content-sensitive tables |

### Phase 3: Enterprise-grade analytics platform

| Workstream | Deliverable |
|---|---|
| Warehouse | Fabric/Synapse/Snowflake curated marts |
| Agent orchestration | LangGraph/OpenAI Agents SDK orchestration |
| Natural language BI | Chat interface over curated metrics |
| Executive reporting | Weekly summaries and adoption narratives |
| ROI model | Time-saved and business-value estimation |
| Auditability | Agent run logs, lineage, data quality reports |

---

## 7. Final architecture principle

For a mature enterprise solution:

```text
Deterministic pipelines should own ingestion, validation, metric calculation, and governance controls.
AI agents should classify, explain, summarize, detect anomalies, and recommend actions.
Dashboards should read curated aggregate marts, not raw conversations.
Compliance teams should have controlled access to restricted content only when justified.
```

This approach gives the organization strong visibility into ChatGPT Enterprise adoption, tool usage, use-case patterns, compliance risks, and ROI without turning analytics into uncontrolled employee surveillance.
