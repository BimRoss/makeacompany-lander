# makeacompany-lander

Source for [lander.makeacompany.ai](https://lander.makeacompany.ai). Self-contained static HTML (inline CSS + JS, no build step). Deploys via Cloudflare Pages project `makeacompany-lander`. Migrated from orphan-source state per [#218](https://github.com/BimRoss/makeacompany-ai/issues/218) / [#221](https://github.com/BimRoss/makeacompany-ai/issues/221).

## Analytics

GA4 tag `G-29N1GMQ3NE` (BimRoss property `527260023`) injected inline in `<head>`. Mirrors the pattern used in `BimRoss/catalinacrew`, with the `ga_health_ping` synthetic event for tag-firing observability.

## Deploy

**TODO** — repoint the existing CF Pages project at this repo. Until then, the live site still serves the previous orphan deploy and changes in this repo will NOT go live.

Grant action (CF dashboard):
- Cloudflare dashboard → Workers & Pages → `makeacompany-lander` → Settings → Builds & deployments → Source → **Connect to Git** → select `BimRoss/makeacompany-lander`, branch `main`, build command empty, output directory `/`.

After repointing, also set repo secrets if we add a GitHub Actions deploy workflow later:
- `CLOUDFLARE_API_TOKEN`
- `CLOUDFLARE_ACCOUNT_ID`

(Currently no GitHub Actions deploy workflow — CF Pages' built-in Git integration handles deploys once repointed.)
