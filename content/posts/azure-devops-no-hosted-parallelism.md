---
title: "Azure DevOps \"No Hosted Parallelism Has Been Purchased or Granted\": How to Fix It (2026)"
date: 2026-12-03T00:00:00+05:30
draft: false
description: "Why new Azure DevOps organizations get 'No hosted parallelism has been purchased or granted', how to request the free grant, what to do while you wait, and how parallel job limits work."
tags: ["azure-devops", "azure", "ci-cd", "pipelines", "troubleshooting"]
author: "Ramya Kolli"
---

> **Azure DevOps Pipeline Errors — Series**
> 1. [Pipeline does not have permissions](/posts/azure-devops-pipeline-does-not-have-permissions/)
> 2. [No agent found in pool](/posts/azure-devops-no-agent-found-in-pool/)
> 3. **No hosted parallelism has been purchased or granted** ← you are here
> 4. Job ran longer than the maximum time *(coming soon)*
> 5. TF401019: Git repository does not exist *(coming soon)*
> 6. Template and YAML errors *(coming soon)*

You've just created a new Azure DevOps organization, written your first pipeline, and clicked Run. It fails in seconds:

```
##[error]No hosted parallelism has been purchased or granted. To request a free parallelism
grant, please fill out the following form https://aka.ms/azpipelines-parallelism-request
```

Nothing is wrong with your YAML. Your organization simply has **zero Microsoft-hosted parallel jobs**, so there's nothing allowed to run your pipeline.

This is probably the most common error for anyone starting with Azure Pipelines — students, people doing a course, and teams setting up a new organization. Here's why it happens, how to get the free grant, and how to keep working while you wait.

---

## What a "parallel job" is

A **parallel job** is permission to run one pipeline job at a time. One parallel job means one job running; anything else queues. Two means two at once, and so on.

There are two separate kinds, with separate limits:

- **Microsoft-hosted** — jobs that run on VMs Microsoft provides (`vmImage: ubuntu-latest` and so on).
- **Self-hosted** — jobs that run on agents you install on your own machines (see [Part 2](/posts/azure-devops-no-agent-found-in-pool/)).

The error above is about the **Microsoft-hosted** kind only.

---

## Why new organizations get zero

Azure DevOps used to give every new organization free hosted parallel jobs automatically. That changed in 2021 because the free VMs were being abused, mostly for cryptocurrency mining. Microsoft's announcement said that new organizations may not get the free tier in private projects automatically, and that you can request it with a form. Existing organizations weren't affected.

So today, a new organization often starts at **0 Microsoft-hosted parallel jobs** until someone at Microsoft approves a request.

---

## Step 1: Confirm your current limits

Go to **Organization settings → Pipelines → Parallel jobs**.

You'll see two rows:

```
Microsoft-hosted     Private projects     0 parallel jobs
Self-hosted          Private projects     1 parallel job
```

If Microsoft-hosted shows **0**, that's your error confirmed. Note that self-hosted usually shows 1 free job even when hosted shows 0 — that's your way to keep working (Step 3).

---

## Step 2: Request the free grant

Fill in the form from the error message: **https://aka.ms/azpipelines-parallelism-request**

What you get if it's approved, for **private projects**:

- 1 Microsoft-hosted parallel job
- 1,800 free minutes per month
- A maximum of 60 minutes per job

**Tips that help the request go through:**
- Use your **exact organization name** — the part after `dev.azure.com/`.
- Say whether your project is **private or public**.
- Describe what you're building in plain terms (for example: "personal learning project, building and testing a small web app"). A clear, honest description is better than a vague one.

**How long it takes:** requests are reviewed manually. Expect several business days, and there's no confirmation email beyond submitting the form — you'll just see the number change on the Parallel jobs page.

**If nothing happens after a week or two:** people on Microsoft's Q&A forum have been advised to email `azpipelines-freetier@microsoft.com` with the organization name, the dates you submitted, the project type, and a note that you haven't heard back.

---

## Step 3: Keep working while you wait — use a self-hosted agent

You don't have to sit idle for a week. A free organization includes **one self-hosted parallel job**, and you can run your own agent on your laptop or a small VM.

1. **Project Settings → Agent pools → Add pool** → **Self-hosted**. Name it, for example, `my-laptop`.
2. Open the pool → **New agent**, and follow the download and configure steps for your OS.
3. Start it (`run.cmd` on Windows, `./run.sh` on Linux/macOS).
4. Point your pipeline at it:
   ```yaml
   pool:
     name: my-laptop
   ```

Your pipeline now runs on your own machine. Keep in mind:
- The tools your pipeline uses (Node, .NET, Java, Docker and so on) must be installed on that machine — Microsoft-hosted images come with them preinstalled; your laptop doesn't.
- The job only runs while your agent is running.
- When the grant arrives, switch back to `vmImage: ubuntu-latest`.

If your pipeline then fails with "No agent found in pool", see [Part 2](/posts/azure-devops-no-agent-found-in-pool/).

---

## Step 4 (optional): Pay for it

If you can't wait, or you need more than one job at a time, you can buy parallel jobs:

1. **Organization settings → Billing** → link an Azure subscription.
2. **Organization settings → Parallel jobs** → **Change** under Microsoft-hosted, and set the number of paid jobs.

It's charged per parallel job per month, and it applies straight away. Self-hosted parallel jobs cost less than Microsoft-hosted ones, because you provide the machine. Check the Azure DevOps pricing page for current prices, and set a budget alert on the subscription so the cost doesn't surprise you.

If the free grant arrives later, you can reduce the paid count back to zero.

---

## Related messages that mean something different

These look similar but have different fixes:

**"Reached the maximum number of requests"**
```
This agent request is not running because you have reached the maximum number of requests
that can run for parallelism type 'Microsoft-Hosted Private'. Current position in queue: 1
```
You **do** have parallel jobs — they're all in use. Your job will start when another finishes. This isn't an error to fix unless the queue is regularly long; then you need more parallel jobs.

**Out of free minutes.** The free grant includes 1,800 minutes a month for private projects. When you use them up, hosted jobs stop running until the next month. Check usage on the same Parallel jobs page. Long-running builds eat minutes quickly — Part 4 of this series covers job timeouts.

**Public projects.** Public projects get a more generous free tier, but the same grant request applies to new organizations. Don't make a project public just to get free minutes — everything in it, including your code and pipeline logs, becomes visible to anyone.

---

## Quick reference

| What you see | What it means | Fix |
|---|---|---|
| "No hosted parallelism has been purchased or granted" | 0 Microsoft-hosted parallel jobs | Request the free grant; use a self-hosted agent meanwhile |
| Parallel jobs page shows 0 hosted, 1 self-hosted | Normal for a new organization | Run your own agent |
| No answer to the request after 1–2 weeks | Manual review backlog | Email `azpipelines-freetier@microsoft.com` with details |
| "Reached the maximum number of requests … Microsoft-Hosted Private" | All your parallel jobs are busy | Wait, or buy more |
| Hosted jobs stopped mid-month | Free 1,800 minutes used up | Wait for next month, buy jobs, or self-host |
| Need it working today | Grant takes days | Buy one parallel job; reduce later |

**The one-line takeaway:** this error means your new organization has no free hosted jobs yet. Submit the grant form, and run a self-hosted agent on your own machine so you can keep working while you wait.

---

*Next in the series: **The job ran longer than the maximum time** — default timeouts, the 60-minute free tier limit, and how to set `timeoutInMinutes` properly.*
