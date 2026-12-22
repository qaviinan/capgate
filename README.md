# LLM Escrow

*A hard dollar cap for replicated LLM gateways*

Many deployments answer most requests with a small, cheap language model and pay a large model only for the hard ones, under a fixed spending budget. The gateway that makes that choice runs as many independent replicas. Today those replicas usually share a budget through a counter of spending that has already been billed, so calls still in flight push total spending past the cap.

**LLM Escrow** gives a replicated gateway a **hard dollar cap with no shared counter on the request path**, and keeps that cap through replica crashes, network partitions, lost messages and allocator failover.

CPS 512 (Distributed Systems), Duke University, Fall 2026. Sagnik Chakraborty and Qavi Inan.

## Results at a glance

Replaying 2,830 real questions answered by Qwen3-8B (cheap tier) and Claude Sonnet (expensive tier):

| | Result |
|---|---|
| Overshoot under every injected fault (14 runs, both provider crash behaviours) | **0** |
| Overshoot of a count-after shared counter (LiteLLM-style), caps of 10–50% | **1.8–2.8%** |
| Accuracy at 30% of the always-Sonnet cost | **0.826**, closing **46%** of the gap between always-Qwen (0.770) and always-Sonnet (0.893) |
| Requests answered during a 30 s allocator outage (5 s slices) | **81%** |
| Allocator messages per request (5 s slices) | **0.06** |

## How it works

Three ideas carry the design.

1. **Replicas spend only money they already hold.** An allocator divides the cap into small *budget slices*, sized in seconds of each replica's own spending. A replica reserves money from its slice before every paid call and never contacts the allocator on the request path.
2. **Log before effect, fenced by epoch.** Every grant and every confirmed return is appended to a durable log before it changes the allocator's state or is sent. A restarted allocator claims a new epoch and rebuilds its books by replaying the log. The log refuses appends from an older epoch, so a stale allocator stops on its first attempt to grant.
3. **Every paid call is bounded by a reservation the provider enforces.** An escalation is a chain of *continuation calls*, each with `max_tokens = 512` reserved in advance. Even a replica that crashes mid-answer cannot run up the bill, because the provider bills at most what was reserved.

Renewals carry an incarnation number and a sequence number, so retried or duplicated messages never produce a second grant or a second credit.

### The safety invariant

```
Bill  ≤  Reserved  ≤  Granted − Returned  ≤  Cap
```

- **Bill ≤ Reserved:** every paid call is preceded by a reservation of its input plus `max_tokens`, and the provider bills at most that, whether or not the caller is still alive.
- **Reserved ≤ Granted − Returned:** a replica reserves only from its own unreserved balance, which grows only by grants applied once per sequence number. Money held by a crashed replica is never returned, so it stays counted as spent.
- **Granted − Returned ≤ Cap:** the allocator grants only from what remains, and only after logging.

None of these steps depends on time. Slices have no expiry and the argument needs no synchronized clocks.

## Fault handling

| Fault | What the system does |
|---|---|
| Replica crash | Its slice is written off; it restarts as a new incarnation |
| Replica cut off from the allocator | Serves from its slice, then enters survival mode (cheap answers only, flagged) |
| Allocator crash | Replicas keep serving; the restarted allocator replays the log under a new epoch |
| Stale allocator | Its first append is refused by the log, and it stops |
| Lost or repeated messages | Sequence numbers return the stored reply; no second grant or credit |
| Crash mid-answer | The provider bills at most the current call's reserved limit |
| Runaway answer | Each continuation is prepaid; 16,000-token ceiling; pluggable detector |
| Idle money | Recalled by the allocator and logged before it is granted again |

## The main trade-off: slice size

Slice size is the single knob that sets the cost of safety. Small slices lose little budget when a replica crashes but stop serving when the allocator is unreachable. Large slices keep serving through outages but strand more money per crash.

| Slice | Answered during 30 s allocator outage | Budget lost per crash | Allocator msgs / request |
|---|---|---|---|
| One grant per paid call | 2% | 0.57% of cap | 4.44 |
| 1 s | 37% | 0.91% | 0.27 |
| 5 s (default) | 81% | 1.59% | 0.06 |
| 10 s | 100% | 2.05% | 0.04 |

## Running it

Requires Python 3.12 and [uv](https://docs.astral.sh/uv/).

```bash
uv sync                                        # add --extra ray for Ray Serve
uv run pytest -q                               # fault-injection test suite
uv run python -m capgate.run                   # stand-in rows
uv run python -m capgate.run PATH.parquet      # a recorded replay table
```

Everything runs under a simulated clock: a discrete-event simulator orders timed events in a priority queue, so a 500-second run of 10,000 requests finishes in under a second and faults can be injected at exact times. Both model tiers are replayed from answers recorded once, so no GPU is needed.

## Repository layout

| Path | Contents |
|---|---|
| `capgate/sim.py` | The simulated clock (discrete-event scheduler) |
| `capgate/allocator.py` | Leases, grants, returns and epochs |
| `capgate/replica.py` | One gateway replica: reservations, the keep-or-escalate rule and its price |
| `capgate/data.py` | Loads the replay table, or generates stand-in rows with the same columns |
| `capgate/run.py` | Bursty arrivals, N replicas, one run and its summary |
| `tests/` | Safety and fault-injection tests |
| `docs/walkthrough.html` | A plain-language walkthrough of the design |

## Limitations

- Results come from replayed answers, not live traffic; the Ray Serve deployment layer was not built.
- The allocator is a single process with a durable log. A long allocator outage eventually drains every slice.
- Money held by a crashed replica is lost for the rest of the budget period.
- Runaway answers are synthetic, and crash rates were chosen to stress the cap rather than to model a real cluster.

## Future work

- Run the grant log on Raft or etcd to remove the allocator as a single point of failure.
- Reconcile a crashed replica's slice against the provider's billing report and credit back the difference.
- Per-customer caps, so a runaway or adversarial tenant cannot drain budget other tenants need.
- A live deployment on Ray Serve against real endpoints.

## References

Key related work: FrugalGPT and RouteLLM (cascades and routers), ParetoBandit (budget pacing), LiteLLM (multi-instance budgets), leases (Gray and Cheriton), GFS and Chubby, Doorman (distributed rate limiting), and Kleppmann on fencing tokens. Full citations are in the project report.
