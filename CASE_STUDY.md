# AI Security and Low-Latency Systems Engineering

Author: Adrian Moreno Botello
Independent engineering research project.

## Objective
Evaluate bounded concurrency and experimental processing reliability under controlled workloads.

## Experimental configuration
- Offered load: 30,000 messages/s.
- Baseline: two workers.
- Selected configuration: three workers.
- Batch size: 32 messages.
- Maximum in-flight batches: 64.
- Three repetitions per configuration.

## Results
- Baseline worst batch p99: 19.350147 ms.
- Selected configuration worst batch p99: 7.632802 ms.
- Worst observed run-level p99 reduction: 60.55%.
- Between-run p99 standard deviation reduction: 84.61%.
- Reported completed messages: 5,400,000 across both configurations.
- Batch latency samples: 168,750.
- Observed losses, duplicates and rejections: zero.
- Experimental SLO acceptance: 3/3 selected runs.

## Evidence integrity
- 240 manifest-listed files verified using SHA-256.
- Six original experimental records reconciled.

## Limitations
- Batch-level latency, not individual-message latency.
- Observational comparison, not causal proof.
- Crash recovery and production readiness not verified.
- Independent security assessment pending.
- Three repetitions do not establish universal reliability.

## Verdict
CONDITIONAL: experimentally qualified configuration.
