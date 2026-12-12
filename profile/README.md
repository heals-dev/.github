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

| Repository | What's in it |
|---|---|
| [app](https://github.com/heals-dev/app) | The healer (Elixir), heal-k8s for Kubernetes, the BEAM probe, the protocol |
| [sdk-go](https://github.com/heals-dev/sdk-go) · [sdk-py](https://github.com/heals-dev/sdk-py) · [sdk-rs](https://github.com/heals-dev/sdk-rs) | SDKs that connect Go, Python and Rust services to heals |
| [cookbooks](https://github.com/heals-dev/cookbooks) | Recipes that break something real and show what heals does about it, on a polyglot shop (kind or k3s) |
| [skills](https://github.com/heals-dev/skills) | Agent skills for putting heals on your own app (a Claude Code plugin marketplace) |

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
