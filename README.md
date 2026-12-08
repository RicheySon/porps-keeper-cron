# porps-keeper-cron
GitHub Actions schedule that pings `https://porps-markets.vercel.app/api/keeper` every 5 minutes so Porps Markets rounds keep opening even when the box keeper is down. No secrets: the keeper key lives in the Vercel project env.

## Enable
Move `keeper.yml.template` to `.github/workflows/keeper.yml` (needs a token with the `workflow` scope, or paste it in via github.com > Actions > New workflow).
