# Technology — Technical Assessment · AZ-TECH 20261023-1

**Muhammad Shoaib Amin** · shoaib@shoaibamin.com · +92 331 211 1050 · Karachi, Pakistan

---

## Declared experience, and declared gaps

**Operated in production.** At SpireTech, on open-banking products: Jenkins for
continuous integration, Kubernetes with Helm charts, ingress controllers, NodePort and
context-path routing, autoscaling and traffic routing across microservices, and secrets
in both AWS Secrets Manager and HashiCorp Vault — CLI, keys and policies. Containers on
DigitalOcean droplets and on AWS, built and provisioned by automation scripts. We
migrated the estate between AWS accounts off codified infrastructure applied through the
AWS CLI, which is the only reason the new account came up reproducibly. We moved service
communication off gRPC onto RabbitMQ when the synchronous coupling started showing up as
latency, and used caching to keep read paths off the database. As a product company we
also ran table replication for client data and supported the VPS estate it sat on.

At ServionZero and weFi: GitHub Actions pipelines, automated deployment to development
and test, **manual promotion to production**. Alongside that, Linux, Nginx, PostgreSQL
and Redis under systemd; AWS (EC2, ECS Fargate, Lambda, S3, RDS, IAM); Cloudflare (DNS,
CDN, R2); and a multi-tenant mail platform with its own SPF/DKIM/DMARC automation, TLS
renewal, monitoring and encrypted offsite backups with an exercised restore. The estate
I run today is 29 systemd services, 14 Nginx virtual hosts and 9 PostgreSQL databases.

**Not done, and I will not pretend otherwise.** Terraform, Ansible, Argo CD and Patroni
— none of them in production. No VMware vCloud Director, and no regional provider named
in the brief. On Kubernetes I have deployed and operated workloads rather than owned a
control plane: the etcd and certificate work in Q3(c) is read for, not run. And while I
have run table replication, I have never operated an **automated-failover** cluster or
performed a failover — my own estate today is PostgreSQL 16.16 at `wal_level = replica`
with zero replicas.

Each gap is marked at the part where it applies. What I would bring to the regional half
of this estate is Question 2: every managed service in it is one I have had to stand up
and operate without the managed version. The products differ; separating the capability
from the product and then carrying the pager does not.

Figures about my own systems were measured on 16 December 2026 with the commands shown.

---

## Q1 — Infrastructure as code across unequal providers

> No production Terraform. (a)–(c) reasoned and cited; (d) says so.

**(a) Repository and state layout.** One root module per provider per jurisdiction,
**separate state for each**, so a bad apply in Pakistan cannot touch Saudi and residency
is enforced by the state boundary, not by a reviewer.

```hcl
backend "s3" {
  bucket       = "meridian-tfstate-ksa"   # one per jurisdiction
  encrypt      = true
  use_lockfile = true                     # S3-native lock, Terraform >= 1.10
}
```

`use_lockfile` supersedes the DynamoDB table, now deprecated; Azure locks by **blob
lease**. The regional clouds have no such backend, so state lives in MinIO I operate,
**inside the same jurisdiction** — it holds identifiers and sometimes secrets, so it
inherits the residency obligation.

**(b) Credentials into CI.** On AWS, OIDC federation: the runner assumes a role whose
trust policy is scoped to one repository *and one branch*, so a forked pull request
cannot assume it; Azure has workload identity federation. The regional providers have
neither, so this degrades to a project-scoped stored secret, rotated every 90 days
because nothing else bounds its lifetime.

**(c) The boundary, and drift.** An official `vmware/vcd` provider exists, so the honest
claim is *partial* coverage: it models vApps, VMs, networks and edge gateway rules,
while anything reachable only by support ticket is outside it. Terraform owns networks,
VMs, disks, firewall rules and DNS; ticket-only changes get a runbook and a change
record; configuration management owns inside the guest. Against expiring sessions, keep
root modules small so an apply dying at resource 140 of 200 is resumable. Drift
detection is a nightly `terraform plan -detailed-exitcode`, which **exits 2 on a diff**
— raising a ticket rather than auto-applying, since silent correction destroys the audit
trail.

**(d) Unexpected plan output.** I have not run `terraform plan` in production and will
not invent one. What I have done is the adjacent thing: migrating an estate between AWS
accounts off codified infrastructure, applied through the AWS CLI, which is what made
the new account reproducible rather than hand-rebuilt — and that is the argument for (a)
and (c) from the other direction, because the migration was only possible to the extent
the infrastructure was already described in code. The parts that were not described were
the parts we discovered by their absence.

The review habit I would bring to a plan comes from destructive SQL migrations: read the
`-/+` and `destroy` lines before the adds, stop if anything stateful is being replaced,
and enumerate deletions exactly:

```bash
terraform show -json tfplan | jq '.resource_changes[]
  | select(.change.actions | contains(["delete"]))'
```

The cause is usually a provider upgrade changing a default, a computed value, or an
edited `ForceNew` attribute. Then apply **the saved plan file**, so what I reviewed is
what runs.

---

## Q2 — Rebuilding managed services where there are none

**(a) Three capabilities.**

| Capability | Public cloud | Regional substitute | What you lose |
|---|---|---|---|
| LB, health check, TLS | ALB / App Gateway | HAProxy pair + keepalived VIP, certbot | Provider redundancy and capacity; you own patching, renewal, failover path |
| Object storage | S3 / Blob | MinIO, erasure-coded | Eleven-nines durability, lifecycle, cross-region replication; you own disks |
| Secrets | Secrets Manager / Key Vault — both of which I have used | Vault — which I have also run, keys and policies | Managed rotation, HSM keys, audit trail; you own unseal and key custody |

**(b) The failure domain I now own.** The VIP, the node holding it, and the VRRP
election itself. Redundancy is two nodes advertising one virtual IP with a **track
script** — without it VRRP tracks the node, not the service, so a node whose HAProxy
died keeps the VIP while serving nothing. Established TCP connections drop on switch,
and if the provider filters gratuitous ARP for an address it did not issue, VRRP fails
entirely and the substitute becomes short-TTL DNS failover. **Paged:** the on-call
engineer, on VIP ownership changing. On a team this size that is me.

**(c) Hardest: object storage.** The other two substitutes cost operational time but can
be made functionally equivalent; S3's durability cannot. Eleven nines is a claim about
independent failure domains at a scale a tenant cannot rebuild: MinIO survives disk and
node loss, not the facility. With residency forbidding replication out of jurisdiction,
the honest substitute is a second provider *inside* it plus versioning and object-lock —
and the honest statement to an auditor is that this is weaker, not equal.

**(d) Cost.** Load balancer only, per jurisdiction:

```
Managed ALB                     ~$20/mo + LCU   ≈  $30/mo
Substitute  2 × small VM @ $25                  =  $50/mo
            HAProxy/keepalived/certbot (OSS)    =   $0
            engineering 4 h/mo @ $40/h          = $160/mo   <-- dominant
                                                  --------
                                                   $210/mo
```

The engineering line is the one candidates omit and usually the largest: patching,
renewals nobody notices until they fail, failover testing, on-call attention. Across
three substitutes and two jurisdictions it dominates — the argument for keeping the
regional footprint minimal rather than mirroring the hyperscale design.

**(e) One I built and run: daak.cc.** Multi-tenant mail hosting end to end — panel,
domain verification against live DNS, mailbox provisioning via SQL directory, Stripe
billing, DKIM/SPF/DMARC automation, backups with a tested restore. **What surprised
me:** deliverability is a property of the *IP*, not the configuration. SPF, DKIM and
DMARC were aligned and verified and mail still deferred, because unrelated outbound
traffic shared the sending address — reputation is accumulated, not configured. Second:
a message can pass SPF and still fail DMARC, because DMARC judges alignment against the
`From:` header domain while SPF authenticates the envelope sender, which is where
forwarded mail breaks.

---

## Q3 — Kubernetes, managed and self-managed

> Kubernetes, Helm, ingress controllers, NodePort and context-path routing in production
> at SpireTech. Workloads rather than control plane — (c) is the part I have read for.

**(a) Consistent deployment.** One Helm chart per service with a values file per
cluster, which is how I ran it at SpireTech, and **the chart never names a cluster** — a
difference that cannot live in the values file is a platform difference and belongs in
the platform layer. Images are referenced by digest, not tag, so "the same version"
means the same bytes everywhere.

**(b) Ingress, storage, LB without cloud integration.** On self-managed clusters `type:
LoadBalancer` does nothing — the service sits `pending` forever, because no
cloud-controller-manager actions it. So ingress controller as a DaemonSet on
`hostNetwork` behind the keepalived VIP from Q2(b), or MetalLB in layer-2 mode with the
same ARP caveat. The pattern I have run is an ingress controller fronting services with
context-path routing, and NodePort where an external load balancer had to reach in
directly — which is exactly the substitute when `type: LoadBalancer` is inert. With no
dynamic provisioner, storage is a CSI driver or `local` PersistentVolumes — which pin a
pod to one node, so a stateful workload loses availability with that node. Against a
20-minute RTO I keep state off these clusters and run PostgreSQL on VMs.

**(c) Control plane work.** `etcdctl snapshot save` on a schedule, shipped off-cluster,
and **restored into a scratch cluster periodically**, because an untested snapshot is
not a backup. kubeadm control-plane certificates expire one year from issue and a
cluster never upgraded never renews them — the classic self-managed outage — so `kubeadm
certs check-expiration` on a schedule. Plus three control plane nodes for etcd quorum,
and version skew discipline between API server and kubelets.

**(d) Node drain.** Identical commands in both classes; what differs is who replaces the
node afterwards.

```bash
kubectl get pdb -A          # maxUnavailable:0 blocks drain indefinitely
kubectl get pods -o wide --field-selector spec.nodeName=$NODE
kubectl get nodes -o wide   # headroom elsewhere for what I evict?
kubectl cordon $NODE
kubectl drain $NODE --ignore-daemonsets --delete-emptydir-data --timeout=300s
```

Checked before draining: whether a PodDisruptionBudget blocks it, whether any
single-replica or stateful workload lives there, and whether remaining nodes have
headroom — draining into a full cluster relocates the outage. Managed node pools replace
the node; self-managed, I do.

**(e) A Kubernetes failure.** `CrashLoopBackOff`, twice, from two different causes —
which is the useful part, because the symptom is identical and the fix is not.

**Memory.** Pods started, died and restarted on a lengthening backoff. `kubectl describe
pod` gave the diagnosis:

```
Last State:  Terminated
  Reason:    OOMKilled
  Exit Code: 137
Events:  Back-off restarting failed container
```

**Root cause:** the replica count we had scheduled did not fit the nodes — the sum of
what the pods actually used exceeded available RAM, so the kubelet killed containers and
restarted them into the same shortage. **Control:** reduce replicas to what the nodes
could hold, and set `requests` and `limits` from measured peak usage rather than a
guess, so the scheduler refuses to place a pod it cannot feed instead of admitting it
and killing it later. Exit code 137 is 128 + SIGKILL, which is how you tell this apart
from an application crash.

**Dependency.** The same `CrashLoopBackOff`, but no `OOMKilled` — the container exited
non-zero on startup because it could not reach PostgreSQL, and because the services were
interconnected, one unreachable database took several of them down together.
**Control:** the application must retry a dependency with backoff instead of exiting,
and readiness probes rather than liveness probes must gate traffic, so a service that is
merely waiting is marked not-ready instead of being killed and restarted forever.

---

## Q4 — High availability for PostgreSQL, and the 5-minute RPO

> I have run table replication for client data, but never an automated-failover cluster
> and never a failover. My own estate: 9 databases, `wal_level = replica`, **zero
> replicas**. (f) takes the offer the question makes.

**(a) What the managed service did.** Failover detection, promotion and endpoint
movement; backup scheduling, retention and PITR; minor-version patching; replica
provisioning; replication-lag monitoring — the last matters most, because unmonitored
replication silently stops being replication.

**(b) DCS and quorum loss.** etcd, three or five nodes, **never two** — two nodes have a
quorum of two, so either failure is fatal. Patroni states the consequence plainly: *"In
case the update of the leader lock fails, Postgres is immediately demoted and started as
read-only."* A healthy PostgreSQL stops accepting writes, because a node cannot
distinguish "the DCS is down" from "I am partitioned". The grace period is
`retry_timeout`; the escape hatch is `failsafe_mode`, **default false**. So the DCS must
be at least as available as the database, or you have added an outage mode rather than
removed one.

**(c) Synchronous versus asynchronous.** Async meets a 5-minute RPO comfortably — lag is
normally sub-second — but gives no *bound*: loss is whatever lag was at the instant of
failure. Synchronous costs "increased latency and reduced throughput on writes", a round
trip per commit. The trap is that plain `synchronous_mode` is not a guarantee either:
*"when no suitable standby is available, primary server will still accept writes, but
does not guarantee their replication."* Only `synchronous_mode_strict` holds, and it
converts a replica outage into a write outage. **I would choose async**, since a
5-minute RPO does not require synchronous and the latency is paid on every commit.
**Clients find the primary** via HAProxy health-checking Patroni's REST API, where
`/primary` returns 200 only on the leader — not DNS alone, since client caching outlives
failover.

**(d) Parameters.**

```yaml
ttl: 30                           # default 30, minimum 20
loop_wait: 10                     # default 10
retry_timeout: 10                 # default 10
maximum_lag_on_failover: 1048576  # default 1048576 bytes (1 MiB)
```

The documented constraint binds them: `loop_wait + 2 * retry_timeout <= ttl` — at the
defaults 10 + 20 = 30 ≤ 30, exactly at the limit, so raising `retry_timeout` forces
raising `ttl`, while lowering `ttl` fails over faster but makes spurious failover
likelier.

`maximum_lag_on_failover` is *"the maximum bytes a follower may lag to be able to
participate in leader election."* A byte threshold, not a time, so it is converted from
a measured rate:

```sql
SELECT wal_bytes, now() - stats_reset AS window,
       round(wal_bytes / extract(epoch FROM (now() - stats_reset))) AS bytes_per_sec
  FROM pg_stat_wal;   --  32826776757 | 264 days 13:39:57 | 1436
```

1,436 B/s × 300 s ≈ **431 KB** per 5 minutes, inside the 1 MiB default. But the mean is
the wrong statistic: sampling `pg_current_wal_lsn()` twice across 120 seconds returned a
delta of **zero bytes**, so the workload is bursty and 1,436 B/s describes no actual
minute of its life. I would set the value from per-minute peaks over a week at the 99th
percentile × acceptable loss seconds, inside the RPO so the parameter binds before the
contract does — better to refuse a lagging replica and spend RTO budget than to promote
one and breach RPO silently.

**(e) Split-brain.** The leader lock in etcd carries a TTL; one member holds it, must
renew within `ttl`, and promotion requires acquiring it — so two nodes cannot both hold
it. A node that cannot reach etcd cannot renew and demotes itself: (b) from the other
side. For one alive but hung on I/O, the lock is only a timing argument, and the answer
is fencing via Patroni's watchdog.

**(f) A failover I have performed — none.** What I would build first is the test, not
the cluster: three staging nodes on production parameters, synthetic writes at the
measured rate, from a client recording the last acknowledged transaction ID so loss is
*counted*, not estimated.

1. `kill -9` the primary postmaster — a clean shutdown always works, so it proves little.
2. Timestamp detection, promotion and first write, against the 20-minute RTO.
3. Count lost transactions by diffing acknowledged IDs against survivors, against the
5-minute RPO. That is the number the contract is about.
4. Confirm the application reconnected **without a restart**.
5. Repeat with `iptables -j DROP` isolating the primary rather than killing it, since it still believes it leads — where (e) earns its keep — and again with etcd losing quorum while PostgreSQL stays healthy.

I treat a backup as untested until a restore is asserted against row counts and a known
record — the same discipline, applied to failover.

---

## Q5 — Firewalls and web application firewalls

**(a) The layers, in order.**

```
Hyperscale: Internet → CDN/WAF edge → SG → managed LB (TLS) → SG → app
            → SG → managed PostgreSQL (private subnet, no IGW route)
Regional:   Internet → vCD edge gateway → nftables → HAProxy + ModSecurity (TLS)
            → nftables → app → nftables → PostgreSQL (pg_hba.conf, no default route)
```

In both the database has no route to the internet in either direction. Hyperscale gives
six independent enforcement points; regionally several collapse onto one box, so
compromising the load-balancer host crosses three at once — which is why regional hosts
keep their own firewall rather than trusting the edge.

**(b) Public cloud.** Managed WAF at the edge with managed rule groups and per-source
rate limiting, and security groups referencing each other **by group ID** rather than
CIDR, so a rule survives a subnet change. Origin bypass needs two controls, because an
allowlist alone is not enough — ranges change, and everyone else on that CDN shares
them. Ingress only from the edge provider's published managed prefix list, which updates
itself, **and** a rotated secret header the origin requires: the first excludes the
internet, the second excludes other tenants of that CDN.

**(c) Regional, no managed WAF.** ModSecurity v3 with the OWASP Core Rule Set, as a
module in the pair that already terminates TLS — after termination, where it sees
plaintext, and before the application. Current CRS is **4.31.0** with **4.25.2** as
Long-Term Support; I would run the LTS line, since CRS 3.3.x is end of life. Rules live
beside the Nginx configuration and deploy through the same pipeline — and **the
exclusions are in Git too**, because one added by hand at 03:00 is the one nobody can
explain to an auditor later. Redundancy is the Q2(b) pair, with the deployment asserting
rule-set version: a mismatched pair means protection depends on which node answered.

**(d) Rollout.** (1) `SecRuleEngine DetectionOnly`, nothing blocked, for a full business
cycle — two weeks, to catch the monthly job that runs once. (2) Collect would-block
counts by rule ID *and* endpoint, as a proportion of that endpoint's traffic: 0.01% is
tuning, 30% on the main API is an outage waiting. (3) Tune with exclusions scoped to one
rule, one parameter, one path — never a blanket `SecRuleRemoveById`. (4) Block one
low-risk path at low paranoia, watching 4xx rates and client reports, not only WAF logs.
(5) Widen path by path, then raise paranoia, re-running 1–3 each time, because a
paranoia increase is itself a new rollout. Rollback is one flag, confirmed before step
4.

**(e) A false positive.** Not a WAF rule, but a production filtering rule with the same
failure mode, and numbers reproducible from the database. **Rule:** a bounce classifier
treating every delivery failure as a dead recipient. **Endpoint:** the outbound send
path. **Affected:** of 373 addresses suppressed as "mailbox does not exist", about 310 —
**83%** — were working mailboxes. **Cause:** SMTP enhanced status codes in the `5.7.x`
class describe a *sender* policy decision and say nothing about whether the recipient
exists; the rule read only the leading `5` and concluded "permanent, therefore dead".
**Narrowest fix:** read the full code, suppress only on `5.1.x` (bad destination
address), and take the **non-destructive** branch when ambiguous — retry and flag rather
than retire. Which is why (d) starts in detection mode: a blocking rule that errs
destroys something.

---

## Q6 — CI/CD into heterogeneous targets

> Jenkins at SpireTech, GitHub Actions since. Argo CD I have not run.

**(a) Why both.** Jenkins is **imperative and terminating** — build, test, scan, sign,
publish an immutable artefact, exit. Argo CD is **declarative and continuous** — compare
cluster state to Git and reconcile, forever. Each covers the other's blind spot: CI
cannot notice someone running `kubectl edit` at the weekend, and Argo CD cannot build.
The seam is the artefact — CI writes an image digest to a manifest repository, Argo CD's
input — and that seam makes change reversible: a rollback is a git revert of a digest,
not a pipeline re-run.

**(b) Push versus pull.** Pull, and the regional estate is the reason: the cluster
reaches *outward* to Git, so **CI needs no inbound path into the regional network and
holds no credential to that cluster at all**. Push requires either a firewall exception
through a ticket-based provider, or a long-lived kubeconfig in CI — where a compromised
build agent inherits cluster admin on the residency-constrained estate. Argo CD
authenticates per cluster with a ServiceAccount bearer token, held as a `Secret`
labelled `argocd.argoproj.io/secret-type: cluster`, RBAC-scoped to the namespaces it
manages — not `cluster-admin`. One instance per jurisdiction, since a single one holding
all four clusters' credentials is both a residency question and the obvious
lateral-movement target.

**(c) The virtual machines.** Argo CD does not manage them, and pretending otherwise is
how the VM path becomes the unreviewed one. Ansible in Git, reviewed by pull request,
but run in **pull mode** — `ansible-pull` on a timer per host — so VMs reconcile on a
schedule, reporting changed-task counts to the same dashboard as Argo CD sync status. I
have the imperative half of this already — automation scripts that build the containers
and stand up the environments, plus systemd units and Nginx configuration under version
control. The gap I would close is the loop itself: those apply once, and nothing tells
me if the host drifts afterwards.

**(d) Pipeline security.** No long-lived secrets on the agent: OIDC to the hyperscalers,
short-lived per-job tokens elsewhere, and ephemeral agents — one container per build —
since a persistent agent accumulates other jobs' credentials. **A compromised agent
reaches** registry push credentials, the checked-out source, and any secret that job
injected; and if the signing key lives there, the ability to *sign* a malicious image,
which is worse than pushing one. So signing runs in a separate step with its own
identity.

| Check | Fails build | Warns |
|---|---|---|
| Unsigned image / signature verification failure | yes | |
| Critical or high CVE **with a fix available** | yes | |
| Critical CVE with **no** fix available | | tracked, expiry date and named owner |
| Policy violation (root, no limits, `:latest`) | yes | |
| Medium and low CVEs | | reported, reviewed on a cadence |
| SBOM generation failure | yes — no SBOM, no promotion (audit) | |

The third row surprises people: a critical CVE with no available fix cannot be resolved
by failing the build. Failing it only stops delivery of everything else, including
security fixes, so the team adds an exception — and the exception becomes permanent. An
expiry and a named owner is weaker but honest.

**(e) What I would not automate.** Destructive schema migrations — anything dropping a
column or table, or rewriting data in place — and the final promotion into the
residency-constrained estates. This is the arrangement I already run: at ServionZero and
weFi, development and test deploy automatically on merge while production promotion is a
deliberate manual step. Automation is safe where rollback is cheap, and these are the
two places it is not: a dropped column is recovered only from backup, spending RTO.
Expand, backfill and dual-write go through automatically; the contract step needs a
human to confirm the new path has been serving traffic. For production promotion the
reason is the audit — a regulated platform needs a named person who approved a change
into each jurisdiction.

---

## Q7 — Observability and incident response

**(a) Instrument versus alert.** Instrument broadly, alert narrowly: instrument
everything I might want *during* an incident, since I cannot add a metric at 03:00, and
alert only on what a human must act on now. An alert nobody acts on costs the on-call's
trust in the channel — once the pager is noise, the real alert is noise too. Every alert
names a symptom, has a runbook and an owner; one routinely acknowledged without action
is deleted at review. Alerts fire on symptoms rather than causes: "p99 latency above X
for five minutes", not "CPU above 80%", which fires when nothing is wrong and stays
silent when something is.

**(b) One view across both classes.** Agent-based collection pushing **outward**,
because the regional side has constrained egress and no inbound path — scrape-based
monitoring must reach in, the same problem as Q6(b). A Prometheus per site with
`remote_write` to a central store, outbound-initiated and TLS-authenticated; its
write-ahead log means an interruption delays telemetry rather than losing it — and the
window after an incident is when telemetry from during it matters most. **Residency
applies to logs**: they carry customer data, so full logs stay in-jurisdiction and only
metrics and redacted summaries ship centrally. I run netdata today — per-host, no
retention, no cross-host view — so the central store is what I add.

**(c) 03:00, no connection slots. First fifteen minutes.** The error is `FATAL: sorry,
too many clients already`. I connect **as a superuser**, because
`superuser_reserved_connections` (default 3) is the only reason I get in at all.

```sql
-- 1. Confirm saturation and attribute it: who holds the slots?
SELECT count(*), state, usename, application_name, client_addr
  FROM pg_stat_activity GROUP BY 2,3,4,5 ORDER BY 1 DESC;
-- 2. The usual culprit: slots held open doing nothing.
SELECT pid, now() - state_change AS held, left(query,60) FROM pg_stat_activity
 WHERE state LIKE 'idle in transaction%' ORDER BY held DESC;
-- 3. Stuck, or merely slow? Is anything blocked on a lock?
SELECT pid, wait_event, now() - query_start AS runtime, pg_blocking_pids(pid)
  FROM pg_stat_activity WHERE wait_event_type = 'Lock';
-- 4. The denominator I am reasoning against.
SHOW max_connections;
```

(1) separates one leaking application from every application retrying — the fork in the
road, because the second means connections are a symptom of something downstream. (2)
shows whether idle transactions hold the slots. (3) shows whether one transaction is the
root, where `pg_blocking_pids` names it and one kill fixes everything. (4) turns a count
into a percentage. At the shell, in parallel:

```bash
uptime; free -m                  # host saturation; memory pressure
df -h /var/lib/postgresql        # a full disk presents as connection failures
```

The disk check is not hypothetical: my own host runs at **91%** on `/`, and a data
directory reaching 100% stops writes in a way that looks, from the application, exactly
like this.

**(d) Restore, and what I will not do first.** Terminate the longest-held `idle in
transaction` sessions with `pg_terminate_backend(pid)`, oldest first, in small batches —
low risk, since those transactions were doing nothing — or the single blocking PID if
(3) found one. If the application is the source, restart or scale it down, or it refills
every slot I free. **Not** first: raising `max_connections`, which needs a restart,
costs memory on a host already under pressure, and raises the ceiling without touching
the leak. **Not** restarting PostgreSQL, which converts degradation into a full outage,
spends RTO, and destroys `pg_stat_activity` — the only evidence of the cause. It also
usually works, which is why it is tempting and why recurrence is guaranteed.

**(e) What closes it permanently.** **The real fix** is the code path that leaked the
transaction — a connection returned to the pool without commit or rollback, or one held
open around a call to an external service that hung. Nothing else here addresses the
cause. **The guardrails:** PgBouncer in transaction mode, so a 20-instance deployment
stops being a 20× multiplier on backends; `idle_in_transaction_session_timeout`,
currently `0` on my systems, which I will fix; and an alert on connection utilisation as
a **percentage of `max_connections`** at 80%, which turns this incident class from a
page into a ticket. The honest ranking: the alert and the pooler mean this never pages
anyone again, but only the code fix means it stops happening.

---

## Sources

Everything attributed below was read while writing, not recalled.

- Patroni, *Dynamic Configuration Settings* — `maximum_lag_on_failover` definition;
`ttl`/`loop_wait`/`retry_timeout` defaults and minimums; the `loop_wait + 2 *
retry_timeout <= ttl` constraint; `failsafe_mode` default:
<https://patroni.readthedocs.io/en/latest/dynamic_configuration.html>
- Patroni, configuration parameter defaults — `maximum_lag_on_failover: 1048576`:
<https://github.com/zalando/patroni/blob/master/docs/patroni_configuration.rst>
- Patroni, *Replication Modes* — "increased latency and reduced throughput on writes";
behaviour with no synchronous standby; `synchronous_mode_strict`:
<https://patroni.readthedocs.io/en/latest/replication_modes.html>
- Patroni, *DCS Failsafe Mode* — immediate read-only demotion on leader-lock update
failure: <https://patroni.readthedocs.io/en/latest/dcs_failsafe_mode.html>
- OWASP Core Rule Set — current 4.31.0, LTS 4.25.2, CRS 3.3.x end of life:
<https://coreruleset.org/>
- Terraform, S3 backend — `use_lockfile` native locking, `dynamodb_table` deprecation:
<https://developer.hashicorp.com/terraform/language/backend/s3>
- Terraform Registry — official `vmware/vcd` provider:
<https://registry.terraform.io/providers/vmware/vcd/latest/docs>

Figures describing my own systems were measured on 16 December 2026 with the commands
shown inline (`pg_stat_wal`, `pg_current_wal_lsn()`, `journalctl -k`, `df -h`), on
PostgreSQL 16.16 and nginx 1.24.0.
