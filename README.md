# Kahaso Platform

**Multi-tenant automation platform for MSPs running Microsoft 365, Entra ID (hybrid or cloud-only), and Intune.**

Production infrastructure, deployed and operating on Azure. Two of four modules working end-to-end against a live M365 tenant. Pre-first-client — every claim below is scoped to what actually runs today.

🔗 **[Architecture walkthrough →](https://dm-kahaso-2026.github.io/kahaso-platform/)**

---

## What it does

An MSP technician opens the client portal and submits a request — offboard a departing staff member, onboard a new starter. The portal validates it server-side, signs it, and posts it as an HMAC-signed webhook to a self-hosted n8n instance running on a private Azure VM.

A data-driven router looks the request up in a catalog table and dispatches it to the right module handler. The handler resolves the target identity across both the cloud and on-prem planes, then fans out to capability sub-workflows that call Microsoft Graph, run app-only Exchange Online PowerShell through an Azure Automation runbook, and execute signed PowerShell against on-prem Active Directory via an RMM agent — no inbound firewall rule on the client's network.

Every run reduces to a single success / partial / failed outcome, writes one audit row plus per-step detail, notifies the requester in plain English, and increments a usage meter for billing.

---

## Architecture

```mermaid
flowchart TB
    subgraph client["Client tenant"]
        graph_api["Microsoft Graph"]
        exo["Exchange Online"]
        ad["On-prem Active Directory"]
    end

    portal["Client portal<br/><i>Next.js 16 · public</i>"]
    admin["Operator console<br/><i>Next.js 16 · VPN-only</i>"]

    portal -->|"HMAC-signed webhook"| verify

    subgraph n8n["Automation VM — no public IP"]
        verify["Verify request<br/><i>5-lane fail-closed</i>"]
        router["Router<br/><i>catalog lookup, not a switch</i>"]
        handler["Module handler<br/><i>6-stage spine</i>"]
        subs["Capability sub-workflows<br/><i>uniform envelope</i>"]
        reduce["Reduce · audit · notify · meter"]

        verify --> router --> handler --> subs --> reduce
    end

    subs --> graph_api
    subs -->|"Automation runbook"| exo
    subs -->|"RMM agent, outbound-only"| ad

    pg[("PostgreSQL 16<br/><i>8 least-priv roles</i>")]
    kv["Key Vault<br/><i>one per client</i>"]

    router -.->|"read-only role"| pg
    reduce -.-> pg
    portal -.->|"EXECUTE-only on gated functions"| pg
    admin -.-> pg
    subs -.->|"managed identity"| kv
```

---

## Module status

| Module | Status |
| --- | --- |
| **User Offboarding** | **Live end-to-end.** Blocks sign-in, revokes sessions and MFA methods, strips licences by SKU, removes cloud groups via Graph `$batch` and sweeps on-prem security groups, converts the mailbox and clears forwarding, handles OneDrive delete / leave / migrate. |
| **User Onboarding** | **Built.** Cloud path validated; hybrid path proven live in sequence (create AD user → add groups → force directory sync → poll for Entra arrival). Not currently submittable in production — tracked, not hidden. |
| **Mailbox & Calendar** | **Partial.** Mailbox handover is live (forward-to, grant inbox access, stop forwarding). The standalone calendar-delegation verbs are not built. |
| **Device Deployment** | **Designed, not built.** Graph permissions consented; the Intune/Autopilot sub-workflow is not written. |

Modules that aren't built are flagged `coming_soon` in the database, so the portal doesn't render a card that dead-ends. That flag shipped as its own migration — the UI lying to a client is a defect, not a cosmetic issue.

**Also shipped and live:** emergency account lock, scheduled tenant-directory sync, module-profile verification with a `draft → verifying → verified → failed` state machine, and platform health / version probes.

---

## Engineering highlights

### Fail-closed webhook ingress

Five lanes, in this order, and the order is the design: decode and parse → reject outside a ±5-minute timestamp window → **constant-time HMAC compare before any database lookup** → insert a nonce and treat the unique-violation as a replay → *only then* resolve the client.

The MAC covers the exact base64 string that was transmitted, so the bytes signed are the bytes sent — no raw-body versus re-serialisation ambiguity.

Two weaknesses were named in the project's own design review — an unauthenticated database read on attacker-controlled input, and no replay guard — documented as known constraints, then closed by this redesign. Verifying the signature before the lookup is what closes the first; the nonce table is what closes the second.

### Data-driven module routing

The router is a `SELECT` against a catalog table, not a switch node. Adding a module is a database row plus a JSONB form schema — no workflow edit, no redeploy.

The lookup uses a scalar subquery deliberately. A plain `WHERE` returning zero rows emits no item at all, which would leave the 404 branch unreachable and an unknown action type silently doing nothing. The subquery always emits one item, possibly null, so the not-found path stays live.

Form schemas are declarative only — never store or `eval` executable logic in them. Widgets and guards are string identifiers resolved against a code-side registry, and guards always execute server-side.

### Capability envelope and a generic reducer

Every sub-workflow returns the same shape: `{ block, attempted, success, events[] }`. One reducer folds N envelopes into an outcome with no per-block back-references anywhere in it:

```js
if      (attempted.length === 0) outcome = 'success';  // nothing declared
else if (failed.length    === 0) outcome = 'success';
else if (succeeded.length === 0) outcome = 'failed';
else                             outcome = 'partial';
```

That's the extensibility guarantee: a new capability drops into a reserved lane and wires into the existing merge. It adds a lane, not a rewrite.

### Multi-plane identity reconciliation

A hybrid client's unsynced, on-prem-only account is invisible to Graph. So a Graph 404 alone must never cancel a declared on-prem disable.

One lookup fetches the sync state and on-prem attributes together. The submitted form flags express *intent*; discovery confirms *actionability*; the run aborts as not-found only when no declared plane is actionable. Getting this backwards means a departing employee keeps a working domain account after the system reports success.

### The false-green rule

Any operation that completes asynchronously decides `success` **only** from a polled terminal state, with an elapsed-time and iteration backstop.

Recording success at submit time produces audit rows and client notifications claiming work that has not completed, and may never complete. Poll for the terminal state, cap the poll, and fail loudly when the cap is hit.

### Gated migration pipeline

Three stages, on every pull request:

1. **Scratch** — all migrations replay onto a fresh container from empty. Not just the new one; a migration that only works against the current production shape is a migration that can't rebuild the database.
2. **Gate** — a required human reviewer, and the job is *dynamically renamed* when a destructive migration is pending, so the approver sees the list before approving rather than after.
3. **Apply** — `pg_dump` first, apply over a local socket, then assert an **ownership invariant**: zero user-schema objects may be owned by the superuser that runs migrations. Anything it accidentally leaves owning is a silent privilege escalation, so migrations re-own explicitly and the pipeline fails if one forgets.

Config deploys get the same treatment: `nginx -t` must pass before any reload, and on failure the timestamped backup is restored *and re-tested* — rollback is verified, not assumed.

### Least privilege, then verified

Eight PostgreSQL roles. The bootstrap superusers are reachable over the local socket only — not over the network at all. The portal's role holds `EXECUTE`-only on membership-gated `SECURITY DEFINER` functions and **zero table grants**.

That makes the tenant wall a database function rather than application code. A forged client id produces an empty membership join and returns zero rows — fail-closed by construction, with nothing for an application bug to get wrong. `pg_hba.conf` is per-role and per-source with no wildcard line and no `trust`.

The same standard was then applied to Azure. A control-plane audit of the automation VM's managed identity found six over-grants — vault access it didn't need, `Contributor` and `User Access Administrator` on two resource groups. All six were removed; what's left is secrets-read on one vault, blob-read on one storage account, and machine-scoped access at the client.

### Management plane off the internet

The automation VM has no public IP. The operator console and the VPN admin surface are reachable only from the management VPN and return `403` from anywhere else — the health check treats that 403 as a pass, because it proves the access control is enforcing.

Client tenants expose nothing inbound: the on-prem agents are outbound-only. There is no listener port and no SSH from the platform into a client network.

CI runs on a self-hosted runner inside the VNet. Deploys are `git archive` → `scp` → build on the target host. Secrets are pulled at deploy time by the *target machine's own managed identity*, which only works from inside Azure — which is exactly why the runner lives there. The only credential GitHub holds is an SSH key.

### Metering that internal complexity can't inflate

Usage increments once per submission, weighted by action type, on the success path only, after the audit write. A handler must never compute usage from how many sub-workflows happened to run — otherwise refactoring a module changes the bill.

---

## Two debugging notes

**PowerShell variable names are case-insensitive.** A script parameter named `$Payload` silently clobbered the `$payload` reporting hashtable that every script in the library builds. Every field read after that point returned `$null`. It was misdiagnosed as an agent delivery fault for two sessions before the collision was spotted. The fix was a rename; the lesson was that "the data never arrived" and "the data arrived and was overwritten" look identical from the far end.

**The RMM agent injects a parameter's `default`, not its `value`,** when the two differ — the opposite of the documented assumption. An earlier end-to-end test never caught it because the convention at the time always set the two equal. A passing test can encode an assumption instead of checking it.

---

## Stack

| Layer | Technology |
| --- | --- |
| Apps | TypeScript, Next.js 16 (App Router), React 19, Tailwind v4, Zod, shared design-system package |
| Auth | Self-hosted — argon2id, RFC-6238 TOTP (mandatory), `jose`-signed cookies, DB-backed revocable sessions |
| Marketing site | Astro 4, Cloudflare Workers |
| Automation | Self-hosted n8n (queue mode + worker), ~38 versioned workflows |
| Scripting | PowerShell 5.1 (no external modules, .NET via `Add-Type`), Microsoft Graph, Exchange Online |
| Data | PostgreSQL 16 + pgaudit, dbmate migrations, TLS with a pinned internal CA |
| Infra | Docker Compose, nginx, Azure (VMs, Key Vault, Automation, Arc, managed identities), WireGuard |
| CI/CD | GitHub Actions on a self-hosted in-VNet runner, registry-free deploys |

## Scale

~22,000 lines of hand-written application and infrastructure code · 47 database migrations · ~38 n8n workflows, largest handler 61 nodes · 8 CI workflows · 3 deployed applications · 416 commits

---

## A note on the source

The implementation repository is private and stays that way — it contains live infrastructure configuration, tenant identifiers, database hardening rules, and security audit findings for a running production environment. This repository documents the architecture and the reasoning behind it.

Happy to walk through any part of it in detail.

---

<sub>David, trading as Kahaso — Melbourne, Australia.</sub>
