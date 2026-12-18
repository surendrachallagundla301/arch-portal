# Game day 001: slow API responses

A planned failure test, run with Istio fault injection, to check how the portal behaves when the
API is slow. Results go in a postmortem written from [postmortems/TEMPLATE.md](postmortems/TEMPLATE.md),
saved as `postmortems/game-day-001-api-latency.md`.

## Hypothesis

If half of the requests to `/api/requests` take 6 seconds:

1. Requests still finish within the 15s route timeout. None fail with 504.
2. The request list shows a loading state and then loads, with no error message.
3. The Angular retry interceptor does **not** retry, because a slow 200 is not an error.
4. Outlier detection does **not** eject pods, because no 5xx is returned.
5. p95 latency on the API route rises to about 6s and returns to normal within a minute of
   removing the fault.

## Before you start

- Run it in a non-production cluster that has the `k8s/istio` overlay applied.
- Open the Istio dashboards in Grafana (request rate, error rate, p50/p95/p99 by route).
- Tell anyone who uses that environment.

## Steps

```bash
# 1. Baseline: 5 minutes of normal traffic, note p95 latency and error rate.
# 2. Inject the fault.
kubectl apply -f k8s/istio/game-days/api-latency.yaml
# 3. Use the portal for 10 minutes: search, open requests, submit one, record a decision.
# 4. Remove the fault (this restores the normal VirtualService).
kubectl apply -k k8s/istio
# 5. Watch for 5 minutes until latency is back to baseline.
```

## Abort if

- The error rate on any route goes above 5%.
- Anything outside the `arch-portal` namespace is affected.

Abort by running step 4.

## What to record

- p95 and p99 latency for `/api/requests` and `/api` during each phase.
- Count of 5xx and 504 responses.
- What a user sees on screen, with screenshots.
- Whether each part of the hypothesis held. Anything that did not hold becomes an action item.
