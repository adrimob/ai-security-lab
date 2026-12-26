# AI Security and Systems Engineering Lab

Independent engineering research project.

## Experimental results
- Workers: 3
- Batch size: 32
- Maximum in-flight batches: 64
- Offered rate: 30000 messages/s
- Completed messages: 2700000
- Observed losses: 0
- Observed duplicates: 0
- Worst batch p99: 7.632802 ms
- Worst p99 reduction: 60.55%
- Between-run p99 standard deviation reduction: 84.61%
- Qualified repetitions: 3/3

## Limitations
- Batch-level latency measurements.
- Crash recovery not verified.
- Production readiness not verified.
- Independent security assessment pending.

## Verdict
CONDITIONAL: experimentally qualified configuration.
