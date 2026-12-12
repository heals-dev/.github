<picture>
  <source media="(prefers-color-scheme: dark)" srcset="heals-dark.svg">
  <img src="heals-light.svg" alt="heals" height="56">
</picture>

**Self-healing for live systems.** When a running system goes bad, heals brings
it back to its last known-good state, and keeps the fix only if its health
contract holds again. Self-hosted, and able to run air-gapped.

Your detectors detect; heals contains, restores known-good and leaves proof.
Every step is signed, every fix is verified against a health contract, and a
person decides whenever it matters.

### The healer

| Repository | What's in it |
|---|---|
| [app](https://github.com/heals-dev/app) | The healer (Elixir/OTP): triage, health contracts, runbooks, the policy gate, approvals (CLI, webhooks, OIDC), signed steps and the hash-chained intent log. Also heal-k8s (Go) for Kubernetes, the BEAM probe for Elixir apps, and the probe protocol |

### Connect your services

| Repository | What's in it |
|---|---|
| [sdk-go](https://github.com/heals-dev/sdk-go) | Go SDK: register remedies, report signals and vitals, run signed treatments from the healer |
| [sdk-py](https://github.com/heals-dev/sdk-py) | Python SDK, the same for Python services |
| [sdk-rs](https://github.com/heals-dev/sdk-rs) | Rust SDK, the same for Rust services |

Services that already send OpenTelemetry or Prometheus Alertmanager alerts can
report to heals without any SDK.

### Try it and build with it

| Repository | What's in it |
|---|---|
| [cookbooks](https://github.com/heals-dev/cookbooks) | The polyglot shop (four services in Elixir, Go, Python and Rust) on kind or k3s, and recipes that break it on purpose: a poison message, a bad deploy, a shell in a pod (Falco, Tetragon), new outbound connections (Cilium with Hubble), a privileged deploy (Kyverno), an unsigned image (cosign), config drift and Shirudo. Each with a recording of a real run |
| [skills](https://github.com/heals-dev/skills) | Agent skills for putting heals on your own app: read the app, connect each service, write health contracts and runbooks, run a healer, prove it by breaking something. A Claude Code plugin marketplace |

### Docs

| Repository | What's in it |
|---|---|
| [docs](https://github.com/heals-dev/docs) | Design and architecture, the protocol and cryptography, health contracts, approvals, the security model, every security audit run with its fixes, ADRs, the roadmap, and the atlas: a visual overview of the whole project |

Also on [heals.dev](https://heals.dev): [Docs](https://heals.dev/docs.html) ·
[Developers](https://heals.dev/developers.html) ·
[Security](https://heals.dev/security.html) ·
[Roadmap](https://heals.dev/roadmap.html).

**Try it:** [the cookbooks](https://github.com/heals-dev/cookbooks) bring up the
shop with `./playground.sh up`, then break it and watch heals fix it.

**Learn more:** [heals.dev](https://heals.dev) ·
[Developers](https://heals.dev/developers.html) ·
[Cookbooks](https://heals.dev/cookbooks.html)

**Design partners:** we're working with a small group of teams running live
services on Kubernetes. [Apply on heals.dev](https://heals.dev/design-partners.html).

**Security:** please report vulnerabilities to contact@heals.dev with the
subject "Security report", not in a public issue. See
[heals.dev/security.html](https://heals.dev/security.html).

Apache License 2.0 · Copyright milsiz LLC · Contributions signed off with the DCO.
