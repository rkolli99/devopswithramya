---
title: "Azure DevOps \"No Agent Found in Pool\" and \"Waiting for an Available Agent\": Causes and Fixes (2026)"
date: 2026-12-01T00:00:00+05:30
draft: false
description: "Why your Azure DevOps pipeline job can't find an agent or sits waiting forever — demands and capabilities, offline agents, busy pools, agent versions and retired hosted images — and how to fix each."
tags: ["azure-devops", "azure", "ci-cd", "pipelines", "troubleshooting"]
author: "Ramya Kolli"
---

> **Azure DevOps Pipeline Errors — Series**
> 1. [Pipeline does not have permissions](/posts/azure-devops-pipeline-does-not-have-permissions/)
> 2. **No agent found in pool** ← you are here
> 3. [No hosted parallelism has been purchased or granted](/posts/azure-devops-no-hosted-parallelism/)
> 4. Job ran longer than the maximum time *(coming soon)*
> 5. TF401019: Git repository does not exist *(coming soon)*
> 6. Template and YAML errors *(coming soon)*

Your pipeline queues, and then nothing happens. Either the job fails straight away:

```
##[error]No agent found in pool build-pool-linux which satisfies the following demand: maven.
All demands: maven, Agent.Version -gtVersion 3.232.1
```

Or it just sits there:

```
Waiting for an available agent
The agent request is not running because all potential agents are running other requests.
Current position in queue: 3
```

These look similar but mean different things. The first says **no agent in the pool is capable** of running this job. The second says capable agents exist, but **none are free** — or none are online.

Here's how to tell which problem you have, and how to fix each one.

---

## Step 1: Read the demands in the error

When the error lists demands, that line is the whole diagnosis:

```
All demands: maven, Agent.Version -gtVersion 3.232.1
```

A **demand** is something the job needs. A **capability** is something an agent has. A job only runs on an agent whose capabilities cover **every** demand.

Demands come from two places:

- **Your YAML**, if you wrote them yourself:
  ```yaml
  pool:
    name: build-pool-linux
    demands:
      - maven
      - Agent.OS -equals Linux
  ```
- **The tasks in your pipeline**, automatically. Some tasks declare demands for the tools they need, and a task that needs a newer agent adds `Agent.Version -gtVersion ...`. You never wrote these, which is why they're confusing.

---

## Step 2: Look at the agents themselves

Go to **Project Settings → Agent pools →** your pool → **Agents**. For each agent you'll see:

- **Status** — Online, Offline or Running a job.
- **Enabled** — a toggle. A disabled agent never picks up work.
- **Capabilities** tab — everything the agent reported when it started, plus anything added by hand.

Or from the command line:

```bash
az pipelines pool list --org https://dev.azure.com/<org> --output table
az pipelines agent list --pool-id <pool-id> --include-capabilities --org https://dev.azure.com/<org>
```

Compare the demands from Step 1 with the agents' capabilities. The gap is your problem.

---

## The common causes and how to fix each one

### 1. No agent has the capability (`satisfies the following demand`)

The job needs `maven`, `npm`, `java`, `docker` or `msbuild`, and no agent in the pool reports it.

**Why it happens:** agents scan for installed tools **once, when the agent service starts**. If you install Maven on the build machine afterwards, the agent doesn't know until it restarts.

**Fix it:**
1. Install the tool on the agent machine (or check it's on the `PATH` for the account the agent service runs as).
2. Restart the agent so it re-scans its capabilities.

   Linux:
   ```bash
   cd /path/to/agent
   sudo ./svc.sh stop
   sudo ./svc.sh start
   ```

   Windows (PowerShell, as admin):
   ```powershell
   Get-Service vstsagent* | Restart-Service
   ```
3. Check the **Capabilities** tab again.

If the tool is installed somewhere the scan doesn't find, add it as a **user-defined capability** on the agent's Capabilities tab (name `maven`, value = the install path). Only do this if the tool really is there — otherwise jobs will start on that agent and fail later instead.

### 2. Every agent is offline

The agents exist but show **Offline**. The job waits, or fails with "no agent found" if nothing online matches.

**Common reasons:**
- The VM is shut down or deallocated (auto-shutdown schedules are a frequent culprit).
- The agent service stopped or crashed.
- The machine can't reach Azure DevOps — a proxy, firewall or DNS change.

**Fix it:** start the VM and the service, then check the agent's own logs. They're in the `_diag` folder inside the agent directory:

```bash
ls -t /path/to/agent/_diag | head
tail -n 50 /path/to/agent/_diag/Agent_<latest>.log
```

The last lines usually show exactly why it disconnected — connection refused, a proxy error, or an authentication failure.

### 3. The agent is disabled

Easy to miss: someone turned off the **Enabled** toggle during maintenance and never turned it back on. The agent shows Online but never picks up work.

**Fix it:** turn the toggle back on.

### 4. All agents are busy (`Current position in queue`)

```
The agent request is not running because all potential agents are running other requests.
Current position in queue: 3
```

Nothing is broken. You have more jobs than capable agents.

**Fix it:**
- Check whether one long job is blocking the pool (the Agents tab shows what each agent is running).
- Add more agents, or switch to **Azure Virtual Machine Scale Set agents**, which scale out when the queue grows.
- If only **one** agent has a rare capability, every job that needs it queues behind that one agent. Install the tool on more agents.

If the message mentions **parallelism** instead of "other requests", the limit is your parallel job count, not your agents — that's [Part 3](/posts/azure-devops-no-hosted-parallelism/) of this series.

### 5. The agent is too old (`Agent.Version -gtVersion`)

```
No agent found in pool build-pool-linux which satisfies the following demand: Agent.Version.
All demands: Agent.Version -gtVersion 3.232.1
```

A task in your pipeline needs a newer agent than the ones in your pool. Self-hosted agents normally update themselves, but not if auto-update is blocked — for example, the machine can't download the new version through the firewall.

**Fix it:** in **Agent pools →** your pool, use **Update all agents**. If they don't update, check the `_diag` logs for download errors, or download the latest agent and reconfigure it by hand.

### 6. Wrong pool, or a retired hosted image

**Wrong pool name.** The pool name in YAML must match a pool **added to this project**. An organization-level pool that hasn't been added to the project can't be used here. If the error says the pool "does not exist or has not been authorized", that's a permissions problem — see [Part 1](/posts/azure-devops-pipeline-does-not-have-permissions/).

**Mixing self-hosted and Microsoft-hosted syntax.** `vmImage` only applies to Microsoft-hosted agents. For a self-hosted pool, use `name`:

```yaml
# Microsoft-hosted
pool:
  vmImage: ubuntu-latest

# Self-hosted
pool:
  name: build-pool-linux
```

**Retired images.** Microsoft removes old hosted images on a schedule. A pipeline pinned to a retired image (for example `ubuntu-20.04` or `windows-2019`) can no longer find an agent. Switch to a current image, or use `ubuntu-latest` / `windows-latest` if you don't need a fixed version.

---

## Scale set agents: waiting is normal at first

If your pool uses **Virtual Machine Scale Set** agents with a minimum of zero idle agents, the first job after a quiet period waits while Azure creates a VM and the agent starts. Several minutes in "Waiting for an available agent" is expected here.

If it's always slow, set a small number of **standby agents** in the pool settings, so there's usually one ready. You pay for them while they sit idle, so it's a trade-off between speed and cost.

---

## Try it yourself (15 minutes, free)

A free Azure DevOps organization includes one self-hosted parallel job, so you can reproduce this on your own laptop:

1. **Project Settings → Agent pools → Add pool.** Choose **Self-hosted**, name it `demo-pool`.
2. In the pool, click **New agent** and follow the steps to download and configure the agent on your laptop. Run it interactively (`run.cmd` on Windows, `./run.sh` on Linux/macOS).
3. Create a pipeline:
   ```yaml
   trigger: none
   pool:
     name: demo-pool
     demands:
       - maven
   steps:
     - script: echo "Found an agent"
   ```
4. Run it. Unless Maven is installed on your laptop, it fails with **"No agent found in pool demo-pool which satisfies the following demand: maven"**.
5. Open the agent's **Capabilities** tab, add a user-defined capability named `maven` with any value, and run again. It runs.
6. Now stop the agent (`Ctrl + C` in its window) and run again. The job waits — the agent shows **Offline**.

Remove the `maven` capability afterwards — on a real build agent, a capability for a tool that isn't installed causes confusing failures later.

---

## Quick reference

| What you see | Likely cause | Fix |
|---|---|---|
| `satisfies the following demand: <tool>` | No agent reports that capability | Install the tool, restart the agent |
| `Agent.Version -gtVersion` demand | Agents too old | Update all agents; check auto-update isn't blocked |
| Agents show Offline | VM off, service stopped, network | Start them; read `_diag` logs |
| Agent Online but never runs jobs | Agent disabled | Turn the Enabled toggle on |
| `Current position in queue` | All capable agents busy | More agents, or a scale set |
| Pool "does not exist or not authorized" | Permissions, or pool not in project | See Part 1; add pool to project |
| Pinned old `vmImage` | Hosted image retired | Use a current image or `-latest` |
| Scale set, first job slow | VM being created | Expected; set standby agents if needed |

**The one-line takeaway:** "No agent found" means no agent is *capable* — compare the demands in the error with the agent's Capabilities tab. "Waiting for an available agent" means none are *free* or *online* — check the Agents tab.

---

*Next in the series: **[No hosted parallelism has been purchased or granted](/posts/azure-devops-no-hosted-parallelism/)** — what parallel jobs are, why new organizations get this error, and how to get a free grant.*
