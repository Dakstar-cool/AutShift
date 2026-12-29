# Allocate work based on available resources

Check resource limits before starting or resuming a shift. For a simulation, use only observations the user has authorized or data supplied in the scenario. Make it clear which actions you recommend and which tasks have actually started.

## 1. Check Codex usage and active work

- If `get_usage_limits` is available, follow its instructions to read the current usage windows. In Codex, prefer `rateLimitsByLimitId` and fall back to `rateLimits` if needed. For each known window, calculate the remaining percentage as `100 − usedPercent`, clamped to 0–100. Convert `resetsAt` from Unix seconds to the user's local time. Check whether ordinary usage is allowed and account for any model-specific limits shown.
- Usage limits apply across the account. The remaining percentage alone cannot tell you how many workers, tokens, or hours are available. If you have two readings, consider the overall rate of consumption and whether the window has reset. Leave room for integration, verification, and the final report. When little capacity remains, prioritize the most important task and defer optional parallel runs. Do not buy credits or change the subscription plan.
- Compare the shift log with available chat statuses, for example through `list_threads`. Distinguish the coordinator, workers on this shift, other active chats, and local processes. The list may be incomplete. Check subagent limits separately. An active chat neither represents a free slot nor proves a build is running.

## 2. Check the computer and test environments

From the project directory, run the [local resource check](../scripts/resources.py) using a trusted Python 3 interpreter in isolated mode. Supply the absolute path to the script in the installed skill. Add one `--path` argument per additional directory, keeping track of the order. Use only existing local directories. For a planned checkout, check its parent directory.

~~~text
python -I -B "<skill directory>/scripts/resources.py" --path "<cache directory>"
~~~

- The script reads local metrics without writing files. It groups the project directory, temporary directory, and additional paths by filesystem. Match `extra-1`, `extra-2`, and subsequent labels to the order of the arguments. Include the actual build and cache directories if they differ from the session's temporary directory. Count free space on each volume only once.
- With `psutil`, the script takes three short CPU utilization samples and reports available RAM. Without it, you still get disk space and the logical CPU count. Use built-in OS tools if needed. Do not install dependencies just to take a reading. In a container, also account for any known CPU and memory limits on the container itself.
- Add `--nvidia` only for work that uses a local NVIDIA GPU. A missing value, unavailable tool, or inaccessible path means the reading is unknown. It tells you nothing about spare capacity. Local GPU readings cannot tell you the load on a remote machine. Check remote hosts, devices, ports, and test environments only through authorized sources, without starting services or taking control of devices.

## 3. Decide what can run together

1. Identify tasks that can use an existing checkout and operations that put a substantial load on the machine. For each build, new checkout, emulator, or data processing job, use readings from comparable work to estimate **peak additional resource use**, including intermediate files. Compare those estimates with available RAM and free space on each required volume. Allow for system reserves, user limits, and tasks already assigned but not yet started. Available RAM already accounts for memory in use, so avoid subtracting it twice.
2. Run operations together only if their combined additional peaks leave a margin. One low CPU reading is insufficient. Defer new heavy tasks if CPU utilization stays near capacity, disk space is scarce, or memory is under pressure. If demand is unknown and there's enough headroom, start one necessary operation and measure the actual load before adding more. If a resource is clearly insufficient, skip even a trial build.
3. Account for the resources each chat needs. If a new chat requires a separate checkout, check disk space before creating the chat. When space is tight, keep analysis and review in existing checkouts. Do not clear caches, stop other people's processes, or move the project to free up resources.
4. Measure again when a resource becomes available, before starting another batch, after a pause, or when signs of overload appear. Increase parallelism gradually. If conditions haven't changed, wait for a specific event and avoid continuous polling. If all work is blocked, identify the resource you need and what would let you resume.

The following example illustrates how to explain a disk space constraint. Write the actual update in the user's language.

> I'll keep the two active chats on code review and hold off on new checkouts and builds. The project volume has 2 GiB free, and the last build needed an extra 5 GiB. I'll check again when the current packaging job finishes.
