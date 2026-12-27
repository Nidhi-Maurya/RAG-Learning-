# Cloud and Infrastructure

Educational reference notes for knowledge retrieval and study.

## Cloud Concepts

Cloud computing provides on-demand access to compute, storage, networking, and managed services. Responsibility is shared: the provider secures the underlying cloud infrastructure, while customers remain responsible for areas such as identity, data configuration, network rules, and application security.

Practical workflow: First define the question and identify the system of record. Capture relevant identifiers and timestamps. Compare expected behaviour with observed behaviour. Gather evidence from approved dashboards, application logs, database records, and change history. Document each check and its result. If the issue is unresolved, state what is known, what remains unknown, the business impact, the next owner, and the next update time.

Example scenario: A user reports that a request is taking longer than usual. Confirm whether the issue affects one user, one location, one transaction type, or all users. Check service health and recent changes. Compare successful and unsuccessful requests using correlation identifiers. Look for elevated latency, timeouts, dependency errors, and resource saturation. Do not make production changes without authorization. After recovery, verify the user journey and record the evidence.

Good practice checklist:
1. Use approved access and follow change controls.
2. Record timestamps with timezone and preserve reference identifiers.
3. Separate facts, assumptions, and hypotheses.
4. Communicate in concise, audience-appropriate language.
5. Validate the outcome and update the knowledge base.
6. Protect customer, employee, and confidential information.

## Monitoring

Monitoring combines metrics, logs, traces, and events. Metrics show numerical trends such as latency, error rate, throughput, and resource use. Logs provide event detail. Traces connect work across services. Alerts should be actionable, have an owner, and include a runbook or next step.

Practical workflow: First define the question and identify the system of record. Capture relevant identifiers and timestamps. Compare expected behaviour with observed behaviour. Gather evidence from approved dashboards, application logs, database records, and change history. Document each check and its result. If the issue is unresolved, state what is known, what remains unknown, the business impact, the next owner, and the next update time.

Example scenario: A user reports that a request is taking longer than usual. Confirm whether the issue affects one user, one location, one transaction type, or all users. Check service health and recent changes. Compare successful and unsuccessful requests using correlation identifiers. Look for elevated latency, timeouts, dependency errors, and resource saturation. Do not make production changes without authorization. After recovery, verify the user journey and record the evidence.

Good practice checklist:
1. Use approved access and follow change controls.
2. Record timestamps with timezone and preserve reference identifiers.
3. Separate facts, assumptions, and hypotheses.
4. Communicate in concise, audience-appropriate language.
5. Validate the outcome and update the knowledge base.
6. Protect customer, employee, and confidential information.

## Deployment

A deployment pipeline typically validates code, runs tests, builds an artifact, performs security checks, and promotes the artifact through environments. A safe release uses health checks, gradual rollout where possible, clear ownership, and a tested rollback strategy.

Practical workflow: First define the question and identify the system of record. Capture relevant identifiers and timestamps. Compare expected behaviour with observed behaviour. Gather evidence from approved dashboards, application logs, database records, and change history. Document each check and its result. If the issue is unresolved, state what is known, what remains unknown, the business impact, the next owner, and the next update time.

Example scenario: A user reports that a request is taking longer than usual. Confirm whether the issue affects one user, one location, one transaction type, or all users. Check service health and recent changes. Compare successful and unsuccessful requests using correlation identifiers. Look for elevated latency, timeouts, dependency errors, and resource saturation. Do not make production changes without authorization. After recovery, verify the user journey and record the evidence.

Good practice checklist:
1. Use approved access and follow change controls.
2. Record timestamps with timezone and preserve reference identifiers.
3. Separate facts, assumptions, and hypotheses.
4. Communicate in concise, audience-appropriate language.
5. Validate the outcome and update the knowledge base.
6. Protect customer, employee, and confidential information.

## Security Basics

Apply least privilege, protect secrets, encrypt sensitive data in transit and at rest, patch dependencies, and audit access. Separate production credentials from development credentials. Avoid placing passwords or tokens in source control, logs, screenshots, or support tickets.

Practical workflow: First define the question and identify the system of record. Capture relevant identifiers and timestamps. Compare expected behaviour with observed behaviour. Gather evidence from approved dashboards, application logs, database records, and change history. Document each check and its result. If the issue is unresolved, state what is known, what remains unknown, the business impact, the next owner, and the next update time.

Example scenario: A user reports that a request is taking longer than usual. Confirm whether the issue affects one user, one location, one transaction type, or all users. Check service health and recent changes. Compare successful and unsuccessful requests using correlation identifiers. Look for elevated latency, timeouts, dependency errors, and resource saturation. Do not make production changes without authorization. After recovery, verify the user journey and record the evidence.

Good practice checklist:
1. Use approved access and follow change controls.
2. Record timestamps with timezone and preserve reference identifiers.
3. Separate facts, assumptions, and hypotheses.
4. Communicate in concise, audience-appropriate language.
5. Validate the outcome and update the knowledge base.
6. Protect customer, employee, and confidential information.
