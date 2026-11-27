Practical checks for problems encountered while installing MageLens or running tests and coverage.

## GitHub Actions fails without an error message

**Check available RAM first.** If a job stops abruptly without a useful PHP exception or test failure, the runner or a container may have run out of memory. Treat this as the first suspect, not a confirmed diagnosis.

A common cause is **cron launching too many PHP workers**, especially queue consumers. Combined with PHP-FPM, the database, OpenSearch and the browser, these processes can exhaust an **8 GB runner**. The operating system may kill a process before it can write an application error; the job log can simply stop or report that the runner lost communication.

### Debug locally with the same memory budget

1. Reproduce the failing job locally using the same MageLens revision, platform, theme, browser runner and commands.
2. Match the CI memory budget. A passing run on a workstation with much more RAM does not rule out memory exhaustion. With Docker Desktop or Colima, check the memory allocated to the Docker VM as well as the host's RAM; leave room for the host operating system.
3. Watch total RAM and container memory while the job runs. On a Linux runner, use `free -h`; use `docker stats` to watch containers. Check the PHP process list inside the PHP container for growing numbers of cron jobs or queue consumers.
4. Look for OOM-killer messages in the Linux host logs, if accessible, and inspect container state for `OOMKilled`. An exit code of `137`, `SIGKILL` or a `Killed` message is a clue, not proof of OOM. A killed child process may not mark the whole container as `OOMKilled`.

### Limit PHP workers during cron in GitHub Actions

- Run only the cron groups and queue consumers the test suite needs.
- Keep cron and consumer concurrency low on an 8 GB runner. Start with one worker per required consumer and increase only after measuring peak memory.
- Prevent overlapping cron invocations from accumulating workers. Use finite message limits and configure consumers to exit when their queues are empty, rather than waiting throughout the job.
- If a suite does not exercise background processing, disable unneeded cron or consumers in that CI environment. Keep the jobs required by the scenarios enabled.

Rerun the same failing job after reducing worker concurrency and compare peak RAM. If the workload still exceeds the memory budget, reduce other parallel work or use a runner with more RAM. Raising PHP's `memory_limit` alone does not add RAM and can make total memory pressure worse.
