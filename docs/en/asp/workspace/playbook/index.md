# Playbook

Playbook is an automation task execution record triggered from Case, used to execute user-triggered processes such as AI investigation, knowledge extraction, threat intelligence enrichment, and CMDB enrichment.

## View

The Playbook list is used to view all task execution records. The list displays Playbook ID, Name, Status, Trigger, Case, User, Job ID, Created Time, Updated Time, User Input, and Remark.

The list supports quick filtering by Status, and also supports advanced filtering by Playbook ID, Status, Name, Job ID, User Input, Remark, Created Time, and Updated Time to locate records.

![Playbook List](img.png)

## Key Fields

- Playbook ID: System-generated readable ID.
- Case: Trigger source.
- Name: Name of the executed playbook.
- Trigger: How the run was submitted — `Manual` (by an analyst) or `Auto` (by scenario routing).
- User Input: Initial or appended input.
- User: Requesting user.
- Job Status: Success, Failed, Pending, Running.
- Job ID: Background task ID.
- Remark: Execution remark.

## Run Playbook

Playbook is triggered from the Case detail page. After opening the Case, click the Run Playbook button in the upper right corner.

![Run Playbook Entry](img_0.png)

In the dialog, select the Playbook to execute. The list displays Playbook name, tags, and description, and supports search by name, description, or tags.

If there are additional requirements, you can supplement them in natural language in User Input. When executing LLM-related Playbooks such as Investigation or Knowledge Extraction, User Input participates as additional context in the analysis.

![Fill in User Input](img_2.png)

After submission, a Playbook execution record is created with initial status `Pending`.

## Automatic Investigation Scenarios

When a new Case is created (via Webhook or API), the system automatically selects an investigation scenario from the case title, description, and alert content, and enqueues the matching Investigation Playbook. Built-in scenarios:

- DDoS
- Email
- VPN
- ATO
- Web/API
- IAM
- EDR
- NDR

Automatic runs are marked with the `Auto` trigger (manual runs are `Manual`). At most one automatic run is enqueued per Case per scenario, so runs are never duplicated. When the `Pending` queue reaches its limit (default 100), automatic enqueueing is skipped without affecting the creation of the case or alert.

In Settings → Runtime you can:

- Disable automatic scenario routing.
- Adjust the `Pending` queue limit for automatic runs.
- Adjust the retry limit for failed runs.

Failed runs can be retried from the Playbook detail page with the Retry button, up to the configured retry limit.

Automatic runs only perform investigation analysis and never execute response actions; all response decisions are made by the analyst.

## Basic

The Playbook detail page displays Playbook ID, Status, Case, User, Name, Job ID, as well as User Input and Remark in Input & Result.

The Case field can navigate back to the trigger source. Remark is used to record execution summary or failure reasons.

![img_2.png](img_2.png)

## Status Flow

Playbook status changes follow this flow:

```text
Pending → Running → Success / Failed
```

`Pending` means the task has been submitted and is waiting for background scheduling; `Running` means it is being executed; `Success` and `Failed` are terminal states.

After execution completes, clicking the task record can view execution details.

## Current Built-in Directions

The backend currently includes the following Playbook examples:

- Investigation: Case investigation.
- Knowledge Extraction: Extract reusable knowledge from Cases that already have an analyst verdict.
- Threat Intelligence Enrichment: Query threat intelligence for Case-associated Artifact and write to Enrichment.
- CMDB Enrichment: Query asset context for Case-associated Artifact and write to Enrichment.

In addition, 8 automatic investigation scenario Playbooks are built in (`Investigation: DDoS`, `Investigation: Email`, etc.), see [Automatic Investigation Scenarios](#automatic-investigation-scenarios).

Playbook output should be written back to Case, Knowledge, or Enrichment, rather than staying in temporary logs.

## Usage Recommendations

- Trigger Playbook from Case, not directly from Alert or Artifact.
- Execute Investigation for cases that need AI investigation reports.
- Execute Knowledge Extraction after the Case has a clear verdict to accumulate reusable knowledge.
- Execute threat intelligence or CMDB enrichment for cases involving entities such as IOC, hosts, and accounts.
- After execution, return to Case, Knowledge, or Enrichment to review results, not just view the Playbook record itself.

## Next Steps

- [Case](../case/) — See how Playbooks are triggered from the case war room.
- [Knowledge](../knowledge/) — View knowledge capture results from `Knowledge Extraction`.
- [Enrichment](../enrichment/) — View threat intelligence and CMDB enrichment results.
- [Playbook Development](../../development/playbook/) — Write custom Playbooks.
