# AI Engineer Intelligence Pipeline: Data Freshness and Checkpoint Recovery

## Overview

The AI Engineer Intelligence Pipeline collects continuously changing information from heterogeneous external sources.

These sources include:

- AI startup databases
- Research paper repositories
- GitHub repositories
- AI news feeds
- Job boards
- Product information sources

Maintaining data freshness is essential for producing useful intelligence.

This guide documents recommended freshness monitoring and checkpoint recovery practices.

## 1. Data Freshness

Data freshness describes how recently information was retrieved or updated relative to its source.

Freshness should be evaluated using timestamps and source-specific update requirements.

A recently retrieved record is not necessarily accurate if the original source contains outdated information.

## 2. Freshness Target

The project architecture describes a goal of maintaining a 24-hour-fresh intelligence graph.

This should be treated as an operational target unless measured evidence demonstrates compliance.

Different sources may require different refresh schedules.

Examples:

- AI news: Frequent updates
- GitHub activity: Periodic enrichment
- Research papers: Scheduled ingestion
- Startup metadata: Periodic verification
- Job listings: Frequent expiration checks

## 3. Rolling Ingestion Windows

Rolling ingestion windows limit processing to relevant time periods.

Potential benefits include:

- Reduced redundant processing
- Improved ingestion efficiency
- Better freshness tracking
- More predictable workloads

Windows should account for delayed publication and source updates.

## 4. Source Update Tracking

Recommended metadata includes:

- Source identifier
- Last successful retrieval
- Last attempted retrieval
- Last observed source update
- Ingestion status
- Record version
- Next scheduled refresh

These fields help distinguish successful updates from failed attempts.

## 5. Stale Record Detection

A record may be considered stale when its freshness age exceeds a configured threshold.

Example:

Freshness Age = Current Time - Last Successful Retrieval Time

Potential handling strategies include:

- Marking records as stale
- Scheduling re-enrichment
- Displaying freshness warnings
- Preserving previous verified values
- Recording refresh failures

Stale records should not be silently represented as recently verified.

## 6. Source-Specific Freshness

Different entity types may require different refresh policies.

### GitHub Repositories

Potential refresh fields:

- Star count
- Fork count
- Open issues
- Last commit activity

### Research Papers

Potential refresh fields:

- Publication metadata
- Repository associations
- Citation-related enrichment

### Job Listings

Potential refresh fields:

- Listing availability
- Posting date
- Expiration status
- Employer information

### AI News

Potential refresh fields:

- Publication timestamp
- Updated timestamp
- Source availability
- Duplicate article status

## 7. Checkpoint-Based Recovery

Checkpointing preserves ingestion progress.

Recommended checkpoint fields include:

- Job identifier
- Source identifier
- Pagination cursor
- Last processed record
- Processing timestamp
- Completion status

Checkpoints allow interrupted ingestion jobs to resume without restarting all completed work.

## 8. Worker Failure Recovery

Workers may fail because of:

- Network outages
- Process crashes
- Resource exhaustion
- Provider errors
- Unexpected response formats

Recommended recovery process:

1. Detect the failure.
2. Record the error.
3. Preserve completed work.
4. Identify the latest valid checkpoint.
5. Resume processing safely.
6. Verify idempotent writes.
7. Report unresolved failures.

## 9. Partial Ingestion Runs

An ingestion job may complete some sources while failing others.

Recommended behavior:

- Record successful sources.
- Identify failed sources.
- Preserve valid checkpoints.
- Avoid reporting partial success as full completion.
- Retry recoverable failures.
- Surface unresolved errors.

## 10. Idempotency

Checkpoint recovery may cause records to be processed more than once.

Idempotent processing prevents repeated operations from creating unintended duplicate records.

Potential safeguards include:

- Stable identifiers
- Content fingerprints
- Unique constraints
- Database upserts
- Deduplication checks

## 11. Distributed Locking

Multiple workers may attempt to process the same source simultaneously.

Distributed locking can help coordinate ingestion ownership.

Recommended considerations include:

- Lock expiration
- Worker ownership
- Recovery after worker crashes
- Duplicate task prevention
- Safe checkpoint updates

## 12. Freshness Monitoring Metrics

Recommended metrics include:

- Average record freshness age
- Maximum record freshness age
- Percentage of records meeting freshness targets
- Last successful ingestion time
- Failed refresh count
- Source availability
- Checkpoint recovery count
- Ingestion completion rate
- Stale record count

Metrics should be measured rather than assumed.

## 13. Recommended Validation Scenarios

Suggested tests include:

- Successful scheduled refresh
- Source temporarily unavailable
- Source permanently unavailable
- Worker interruption
- Checkpoint restoration
- Duplicate processing attempt
- Stale record detection
- Partial ingestion completion
- Expired job listing
- Distributed lock expiration

These are recommended scenarios, not evidence that additional tests have been executed.

## 14. Operational Recommendations

Recommended practices include:

- Define freshness service-level objectives.
- Monitor source-specific refresh failures.
- Preserve source provenance.
- Track ingestion timestamps.
- Use bounded retries.
- Validate checkpoint consistency.
- Monitor stale records.
- Alert on persistent ingestion failures.

## 15. Future Improvements

Potential enhancements include:

- Automated freshness dashboards
- Source-specific refresh scheduling
- Adaptive ingestion windows
- Freshness alerts
- Automated stale record reprocessing
- Distributed checkpoint coordination
- Freshness regression testing

These are proposed improvements rather than claims of existing functionality.

## Conclusion

Data freshness and checkpoint recovery are essential for maintaining a reliable AI intelligence graph.

The AI Engineer Intelligence Pipeline should combine source-specific refresh schedules, freshness monitoring, checkpoint recovery, and idempotent processing.

These practices support continuously updated intelligence while reducing the operational impact of ingestion failures.
