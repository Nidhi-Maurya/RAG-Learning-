# Database and SQL Fundamentals

Educational reference notes for knowledge retrieval and study.

## Relational Data

A relational database stores data in tables composed of rows and columns. A primary key uniquely identifies a row. A foreign key represents a relationship and helps preserve referential integrity. Normalization reduces unnecessary duplication, while indexes can improve retrieval at the cost of storage and write overhead.

Practical workflow: First define the question and identify the system of record. Capture relevant identifiers and timestamps. Compare expected behaviour with observed behaviour. Gather evidence from approved dashboards, application logs, database records, and change history. Document each check and its result. If the issue is unresolved, state what is known, what remains unknown, the business impact, the next owner, and the next update time.

Example scenario: A user reports that a request is taking longer than usual. Confirm whether the issue affects one user, one location, one transaction type, or all users. Check service health and recent changes. Compare successful and unsuccessful requests using correlation identifiers. Look for elevated latency, timeouts, dependency errors, and resource saturation. Do not make production changes without authorization. After recovery, verify the user journey and record the evidence.

Good practice checklist:
1. Use approved access and follow change controls.
2. Record timestamps with timezone and preserve reference identifiers.
3. Separate facts, assumptions, and hypotheses.
4. Communicate in concise, audience-appropriate language.
5. Validate the outcome and update the knowledge base.
6. Protect customer, employee, and confidential information.

## Query Design

A readable SQL query uses explicit column names, clear joins, meaningful aliases, and deliberate filters. WHERE filters rows before grouping; HAVING filters groups after aggregation. LEFT JOIN preserves rows from the left table even when no matching right-side row exists. Always consider null values and duplicate-producing joins.

Practical workflow: First define the question and identify the system of record. Capture relevant identifiers and timestamps. Compare expected behaviour with observed behaviour. Gather evidence from approved dashboards, application logs, database records, and change history. Document each check and its result. If the issue is unresolved, state what is known, what remains unknown, the business impact, the next owner, and the next update time.

Example scenario: A user reports that a request is taking longer than usual. Confirm whether the issue affects one user, one location, one transaction type, or all users. Check service health and recent changes. Compare successful and unsuccessful requests using correlation identifiers. Look for elevated latency, timeouts, dependency errors, and resource saturation. Do not make production changes without authorization. After recovery, verify the user journey and record the evidence.

Good practice checklist:
1. Use approved access and follow change controls.
2. Record timestamps with timezone and preserve reference identifiers.
3. Separate facts, assumptions, and hypotheses.
4. Communicate in concise, audience-appropriate language.
5. Validate the outcome and update the knowledge base.
6. Protect customer, employee, and confidential information.

## Transactions

A transaction groups related operations into a single logical unit. ACID describes atomicity, consistency, isolation, and durability. Applications should keep transactions focused, handle errors, and retry only when the operation is safe to retry. Idempotency keys can prevent duplicate processing when clients repeat a request after a timeout.

Practical workflow: First define the question and identify the system of record. Capture relevant identifiers and timestamps. Compare expected behaviour with observed behaviour. Gather evidence from approved dashboards, application logs, database records, and change history. Document each check and its result. If the issue is unresolved, state what is known, what remains unknown, the business impact, the next owner, and the next update time.

Example scenario: A user reports that a request is taking longer than usual. Confirm whether the issue affects one user, one location, one transaction type, or all users. Check service health and recent changes. Compare successful and unsuccessful requests using correlation identifiers. Look for elevated latency, timeouts, dependency errors, and resource saturation. Do not make production changes without authorization. After recovery, verify the user journey and record the evidence.

Good practice checklist:
1. Use approved access and follow change controls.
2. Record timestamps with timezone and preserve reference identifiers.
3. Separate facts, assumptions, and hypotheses.
4. Communicate in concise, audience-appropriate language.
5. Validate the outcome and update the knowledge base.
6. Protect customer, employee, and confidential information.

## Performance

Database performance analysis starts with the actual query, execution plan, row counts, indexes, and wait patterns. Avoid assuming that an index is always beneficial. Selective predicates, suitable composite indexes, updated statistics, and smaller result sets can help. Measure before and after each change.

Practical workflow: First define the question and identify the system of record. Capture relevant identifiers and timestamps. Compare expected behaviour with observed behaviour. Gather evidence from approved dashboards, application logs, database records, and change history. Document each check and its result. If the issue is unresolved, state what is known, what remains unknown, the business impact, the next owner, and the next update time.

Example scenario: A user reports that a request is taking longer than usual. Confirm whether the issue affects one user, one location, one transaction type, or all users. Check service health and recent changes. Compare successful and unsuccessful requests using correlation identifiers. Look for elevated latency, timeouts, dependency errors, and resource saturation. Do not make production changes without authorization. After recovery, verify the user journey and record the evidence.

Good practice checklist:
1. Use approved access and follow change controls.
2. Record timestamps with timezone and preserve reference identifiers.
3. Separate facts, assumptions, and hypotheses.
4. Communicate in concise, audience-appropriate language.
5. Validate the outcome and update the knowledge base.
6. Protect customer, employee, and confidential information.
