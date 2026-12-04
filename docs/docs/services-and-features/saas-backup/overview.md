# Overview

The Cloud Backup for SaaS Applications Public APIs provide programmatic access to your backup jobs. Use these APIs to list jobs, retrieve job details, monitor backup outcomes, and integrate backup status into custom reports or operational workflows.

## APIs

|Method|Endpoint|Permission|Documentation|
|-|-|-|-|
|GET|`/backup/saas/confluence/jobs`|saasbackup.confluence.jobs.read.all|[List Confluence Jobs](./jobs/list-confluence-jobs.md)|
|GET|`/backup/saas/confluence/jobs/{jobId}`|saasbackup.confluence.jobs.read.all|[Retrieve Confluence Job Details](./jobs/retrieve-confluence-job-details.md)|
|GET|`/backup/saas/jira/jobs`|saasbackup.jira.jobs.read.all|[List Jira Jobs](./jobs/list-jira-jobs.md)|
|GET|`/backup/saas/jira/jobs/{jobId}`|saasbackup.jira.jobs.read.all|[Retrieve Jira Job Details](./jobs/retrieve-jira-job-details.md)|
