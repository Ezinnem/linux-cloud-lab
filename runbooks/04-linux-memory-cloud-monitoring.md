# Runbook 04 — Linux memory signals in cloud support

**Status:** Assistant-prepared educational guide based on [Lab 02](../labs/2026-12-23-processes-and-resources.md) and public AWS documentation. The Ubuntu measurements were made by Ezinne on December 23, 2026. The cloud scenario is illustrative, not an actual AWS deployment or production incident.

## Symptom

An application is slow, but the CPU graph for its compute instance looks quiet. The monitoring dashboard has no guest-memory graph.

Do not conclude that either CPU or memory is healthy solely from the available graph.

## Safe Linux checks

On a Linux system you are authorized to inspect, collect a short read-only sample while the reported symptom is occurring:

```bash
free -h
vmstat 1 5
```

- In `free`, compare total and available RAM. Available memory estimates headroom for starting new applications without swapping; it is not a guarantee of future performance. The unused-memory column alone ignores reclaimable caches.
- In `vmstat`, interpret rate/CPU values in the interval rows after the first since-boot averages. Look at `si` and `so` (swap-in and swap-out), `id` (CPU idle), and `wa` (I/O wait). Process and memory fields are instantaneous.
- Existing swap occupancy and active swap traffic are different observations. A short sample cannot rule out intermittent workload pressure.

### Actual local practice evidence

| Observation | December 23, 2026 |
| --- | --- |
| CPU idle in four interval samples | 95–96% |
| RAM available | 2.3 GiB |
| Swap used | 3.2 GiB |
| Active swap-in/out in those interval samples | 0 |

These readings did not demonstrate immediate CPU saturation or active swapping. They did not establish an application root cause.

## Map the checks to AWS

| Question | Cloud signal | Caveat |
| --- | --- | --- |
| What is the compute load? | `AWS/EC2` `CPUUtilization` | Period and aggregation matter; instance and OS counters can differ. |
| Is there network traffic? | `AWS/EC2` `NetworkIn` / `NetworkOut` | Bytes received/sent are not the same as latency or application success. |
| How much guest memory is available? | A configured metric such as CloudWatch agent `mem_available` | The agent collects additional guest metrics when installed and configured. Missing metric data is not a measured zero. |

If you have approved monitoring access, check the instance, region, time range, metric namespace, dimensions, period and collection configuration. Compare those observations with a guest-side measurement from the same incident window. Adding an agent, metrics or permissions may incur charges and requires permission; do not enable or alter them solely to follow this guide.

## Escalate with useful evidence

Include the user-visible symptom and time window, measured CPU/memory/swap indicators, what is unknown, and the next safe diagnostic action. If the guest cannot be accessed or a metric is absent, record that limitation instead of guessing. Do not include credentials, raw customer logs, environment identifiers or employer data.

### Verify recovery

After an approved change, repeat the affected user workflow and compare a new measurement from the same environment. A graph becoming green does not prove the original workflow is restored.

## Practice (no cloud account needed)

Run the two read-only local commands. Write a three-line handoff: symptom (fictional), measured evidence, and one next check. Label any missing metric as unknown. This is a learning exercise and not a cloud certification.

## References (checked January 1, 2027)

- [procps-ng free(1)](https://man7.org/linux/man-pages/man1/free.1.html)
- [procps-ng vmstat(8)](https://man7.org/linux/man-pages/man8/vmstat.8.html)
- [Amazon EC2 metrics](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/viewing_metrics_with_cloudwatch.html)
- [CloudWatch agent metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/metrics-collected-by-CloudWatch-agent.html)
