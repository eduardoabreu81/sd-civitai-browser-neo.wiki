# Paid vs. Early Access

CivitAI runs **two different paywalls**, and the difference matters: one expires on its
own, the other never does. The browser labels them separately so you can tell at a glance
whether a model is worth waiting for.

| Badge | What it means | Does it become free? |
|---|---|---|
| 🟦 **Early Access** (aqua) | The creator opened a timed early-access window. Buzz unlocks it right now. | **Yes** — automatically, once the window closes. The detail panel shows the exact date: *"Early Access (free after 2026-08-10)"*. |
| 🟨 **Paid** (gold) | A permanent purchase with yellow Buzz. | **No** — never. The detail panel shows *"Paid (Buzz purchase)"*. |

Both badges appear on the model card next to the type badge, and both are repeated as a
suffix in the version dropdown — `v1.0 (Early Access)` vs `v1.0 (Paid)` — because a single
model can mix free, early-access and paid versions.

**How the two are told apart.** A populated `paidAccess` object is itself the gate signal;
its fields only say *which* gate applies:

| API shape | Reported as |
|---|---|
| `paidAccess: {permanent: false, endsAt: <future date>}` | Early Access |
| `paidAccess: {permanent: true, endsAt: null}` | Paid |
| `paidAccess: {permanent: false, endsAt: null}` | Paid |

The third shape is rare but real. It is reported as **Paid**, not Early Access, because
with no published date there is nothing to wait for and an "it becomes free later" label
would be a lie. An `endsAt` in the **past** means the window already closed — the version
is genuinely free again. `permanent` is evaluated before `endsAt`, so a stale end date
cannot downgrade a permanent purchase.

**Downloads are blocked before they start.** CivitAI answers a download request for a
gated version with a silent redirect to its purchase page, which used to surface as a
confusing Aria2 error. The browser now detects the gate up front and explains which one
applies, so you know whether waiting is an option.

The check looks at **the version you are downloading**, not the model as a whole. A model
whose newest versions are in early access can still have older versions that are free, and
those download normally. If the browser cannot tell which version a download belongs to, it
skips its own check and lets CivitAI decide: a gated version is still caught when CivitAI
redirects to its purchase page.

**Hiding them.** Two independent settings under **Settings → CivitAI Browser Neo**:

- **Hide early access models** — hides only the timed kind
- **Hide paid models** — hides only the permanent kind

> ⚠️ These were a single setting before. If you previously used *"Hide early access models"*
> to keep all paid content out of the grid, enable **both** — the old setting no longer
> covers permanently-paid versions.

An API key (**Settings → CivitAI Browser Neo → API key**) is still required to download
any gated model you have already purchased.

---

Related: [Downloads & Previews](Feature-Downloads) · [Settings Reference](Settings-Reference)
