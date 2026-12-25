# Performance and load tests

## Start with a target

A performance test needs a number to pass or fail against, such as "p95 under 200 ms at 50 requests a second" or "16.6 ms a frame". Look in the spec and architecture docs. If there isn't one, ask. Until you have one, you can measure and report, but you can't call the result a pass or a fail.

## Choose the kind

| Question | Kind |
| --- | --- |
| How fast is this function? | Micro-benchmark |
| Does it meet the target at expected traffic? | Load test |
| Where does it break, and how? | Stress test |
| Does it survive a sudden jump? | Spike test |
| Does it leak or slow down over hours? | Soak test |
| Did this change make it slower? | Comparison with a baseline |

## Safety

- Run load, stress, spike and soak tests only on a local or dedicated test system that the user owns. Before starting, tell them the target, the rate and the duration, and get their agreement if it isn't local.
- Never load production or a third-party service without the owner's explicit permission. Stub third parties.
- Set a maximum rate, a duration and a condition that stops the test. Check whether a cloud target will cost money.

## Measuring

- Use the **release build** and production-like settings and data size.
- Warm up first, and leave those results out.
- Repeat the run, and report the spread as well as the middle value.
- For latency, report p50, p95, p99 and the maximum. An average hides slow requests.
- Track errors and throughput too. Fast failures aren't good performance.
- Keep a constant arrival rate when testing latency under load. If each client waits for its reply before sending again, a slow server gets less load and looks better than it is.
- Check that the load generator isn't the bottleneck.
- In micro-benchmarks, use the result, or the compiler may remove the work.

## Comparing two versions

Run both on the same machine, close together in time and more than once, alternating between them. A difference smaller than the normal variation between runs isn't a finding. Shared CI machines are noisy, so use wide limits there, or count something stable such as allocations, instructions or queries.

## Reporting

Give the target, result, hardware, build, data size, load pattern, duration and number of runs. If the target was missed, profile it before naming a cause, and write a [bug report](bug-report.md) with the profile as evidence. Don't optimise the code unless asked.

Keep these tests out of the default suite if they're slow. Give them their own command.
