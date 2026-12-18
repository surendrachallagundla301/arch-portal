# Postmortem: <short title>

| | |
| --- | --- |
| **Date** | YYYY-MM-DD |
| **Status** | Draft / In review / Final |
| **Severity** | SEV-1 / SEV-2 / SEV-3 |
| **Authors** | |
| **Incident window** | start → end (UTC), total duration |

This is a blameless review. It describes what the systems and processes did, not who is at fault.

## Summary

Two or three sentences: what broke, who was affected, how it was fixed.

## Impact

- Users or teams affected, and how (errors, slowness, data not saved).
- Numbers: failed requests, error rate, p95/p99 latency, minutes of SLO error budget used.

## Timeline (UTC)

| Time | Event |
| --- | --- |
| hh:mm | First symptom (alert, user report, dashboard) |
| hh:mm | On-call acknowledges |
| hh:mm | Mitigation applied |
| hh:mm | Recovery confirmed |

## Detection

How we found out. Did an alert fire, and how long after the problem started? Would a better
signal have caught it sooner?

## Root cause

The chain of causes, down to the one that, if fixed, stops it happening again.
Use evidence: graphs, log lines, traces, config diffs.

## Mitigation and resolution

What stopped the bleeding, and what fixed it for good.

## What went well / what went poorly / where we got lucky

## Action items

| Action | Type (prevent / detect / mitigate) | Owner | Ticket | Due |
| --- | --- | --- | --- | --- |
| | | | | |
