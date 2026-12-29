<p align="center">
  <img src="assets/readme/autshift.svg" width="84" height="84" alt="AutShift — a crescent moon on the Shift key">
</p>
<h1 align="center">AutShift</h1>
<p align="center"><strong>The night shift for Codex</strong></p>
<p align="center"><strong>English</strong> · <a href="./README.ru.md" lang="ru">Русский</a></p>

AutShift takes a development plan you've approved, assigns tasks to Codex chats, and checks that the changes work together. You get one progress report for the whole project at the time you choose.

## Install with one command

Copy this line and send it **in a Codex chat**.

```text
$skill-installer https://github.com/Dakstar-cool/AutShift/tree/main/skills/autshift
```

Once installation succeeds, you can use `$autshift` in your next message. Installation alone won't start a shift.

<details>
<summary>Install manually or with PowerShell</summary>

Copy the entire [`skills/autshift`](skills/autshift) folder into your Codex skills directory. The default path to the skill file is `~/.codex/skills/autshift/SKILL.md`. If you've set `CODEX_HOME`, use it in place of `~/.codex`.

The PowerShell commands below require Git.

```powershell
git clone --depth 1 https://github.com/Dakstar-cool/AutShift.git
if ($LASTEXITCODE -ne 0) { throw 'Could not clone AutShift' }
$homeDir = if ($env:CODEX_HOME) { $env:CODEX_HOME } else { Join-Path $HOME '.codex' }
$skills = Join-Path $homeDir 'skills'
$target = Join-Path $skills 'autshift'
if (Test-Path -LiteralPath $target) { throw 'AutShift is already installed' }
New-Item -ItemType Directory -Force -Path $skills | Out-Null
Copy-Item -LiteralPath './AutShift/skills/autshift' -Destination $target -Recurse
```

</details>

## Your first shift

Open your project in Codex. If you've already agreed on a plan in the chat or in a project file, send a short message in your language.

```text
$autshift Report at 06:00 UTC+3.
```

AutShift asks questions and sends reports in the language of your request. Sending `$autshift` on its own keeps the conversation's language. You can also ask for replies in a different language.

If there's no plan, AutShift offers to draft one and waits for your approval. If you send `$autshift` without a report time, the coordinator asks when you'd like an update and starts work on the approved plan while you decide.

**Example morning report**

> As of 06:00, three of five import scenarios have passed. Uploading the same file twice no longer creates duplicates. The cancellation test is running, and recovery after a lost connection still needs testing. Work continues.

After the report, work continues until the plan is complete, subject to your limits. To stop at a specific time, give a separate deadline.

## Control the shift

| Goal | Message to send in Codex |
|---|---|
| Run the current plan | `$autshift` |
| Limit parallel work | `$autshift Use at most three chats. Don't push.` |
| Set a stop time | `$autshift Report at 06:00 UTC+3. Stop by 08:00 UTC+3.` |
| Get a plan only | `$autshift Draft a plan and wait for my approval.` |

### How AutShift assigns work

The coordinator keeps related changes with one worker and chooses a model and reasoning level for each independent task. It considers available Codex usage limits, CPU load, memory, and free disk space. For example, while a build occupies the test environment, another chat can review code in an existing checkout.

Features depend on your Codex environment. If separate chats are unavailable, work can continue in the current chat. Timed reports require a scheduler. AutShift follows project rules and respects the permissions you've granted. Publishing or changing production services requires explicit permission.

### Check local resources

The resource script reads local metrics and prints JSON. CPU load and available memory require `psutil`. Without it, you still get disk space and logical CPU counts. Pass `--nvidia` to query a local installation of `nvidia-smi`. A `null` value means the reading was unavailable.

Run the resource check and tests from the repository root.

```sh
python -I -B skills/autshift/scripts/resources.py
python -B -m unittest discover -s tests -v
```

## Further reading

The skill instructions and reference files are in English.

[Coordinator instructions](skills/autshift/SKILL.md) · [Example requests](skills/autshift/references/requests.md) · [Resource checks](skills/autshift/references/resources.md) · [Resuming work](skills/autshift/references/continuity.md)
