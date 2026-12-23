# Reliability and recovery

Different tests answer different questions. Pick the smallest experiment that can reproduce the behavior you care about.

| Question | Evidence | Limit |
| --- | --- | --- |
| Can a worker resume after approval arrives offline? | [Restart one worker](https://github.com/debrajrout/sutra#restart-a-real-worker) and compare run IDs. | Shipping is simulated. An external provider must handle duplicate requests. |
| How much work finished across the short trials? | [Mac and Windows data](https://github.com/debrajrout/sutra/tree/main/benchmarks/results/2026-12-14-15) covers 10,605,650 completions across 1,161 phases. | The totals span different configurations and databases. |
| Did the earlier VM keep up for 48 hours? | [The pre-beta.4 report](https://github.com/debrajrout/sutra/blob/main/docs/testing/results/2026-12-22-vm-endurance-progress.md) shows the queue growing after about 43.5 hours. The run ended at 46.2 hours with 48,905 unfinished workflows. | That run failed its endurance goal. See [issue #8](https://github.com/debrajrout/sutra/issues/8) for follow-up evidence. |
| How does the client behave after database promotion? | The [failover lab](https://github.com/debrajrout/sutra/tree/main/test/failover) stops a primary and explicitly promotes a standby. | Both instances share a Docker host. Automatic election and loss of the host are outside this test. |

## Sharing a result

Record the commit, database version, machine size, offered rate, duration and interruption times. Compare accepted starts against terminal and outstanding runs. Report the oldest waiting task alongside queue depth and completion rate. Keep the original data private until you have removed secrets and reviewed payloads.

Start with [dashboard tests](Testing-your-change) if you want to help without running a long trial.
