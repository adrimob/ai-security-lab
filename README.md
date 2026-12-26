# AI Security and Systems Engineering Lab

Independent engineering research focused on low-latency systems, performance measurement, reliability, and security-oriented validation.

## Featured engineering case study

[Low-Latency Systems Engineering](CASE_STUDY.md)

## Experimental results

| Metric | Observed result |
|---|---:|
| Worst batch p99 | 7.632802 ms |
| Worst p99 reduction | 60.55% |
| Between-run p99 standard deviation reduction | 84.61% |
| Completed messages | 2,700,000 |
| Observed losses | 0 |
| Observed duplicates | 0 |
| Qualified repetitions | 3/3 |

## Experimental configuration

| Parameter | Value |
|---|---:|
| Workers | 3 |
| Batch size | 32 |
| Maximum in-flight batches | 64 |
| Offered rate | 30,000 messages/s |

## Engineering focus

- Low-latency systems
- Bounded concurrency
- Performance measurement
- Reliability validation
- Security-oriented engineering

## Limitations

- Batch-level latency measurements.
- Crash recovery not verified.
- Production readiness not verified.
- Independent security assessment pending.
- Observed zero losses and duplicates do not establish universal exactly-once guarantees.

## Validation status

**CONDITIONAL:** experimentally qualified configuration.

This repository documents experimental engineering results, not production certification.
