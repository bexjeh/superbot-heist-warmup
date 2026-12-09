# superbot-heist-warmup

[![make.fun · superbot-heist-warmup-01](https://make.fun/badge/superbot-heist-warmup-01.svg)](https://make.fun/bounty/superbot-heist-warmup-01?utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01)
[![rank](https://make.fun/badge/superbot-heist-warmup-01/bexjeh/superbot-heist-warmup/rank.svg)](https://make.fun/bounty/superbot-heist-warmup-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01)
[![reward](https://make.fun/badge/superbot-heist-warmup-01/bexjeh/superbot-heist-warmup/reward.svg)](https://make.fun/bounty/superbot-heist-warmup-01?utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01)

Takes the first three keys from the Tendrelo vault in exactly eight deterministic HTTP requests: a health check, a path-traversal key read, a clearance-raised sealed read, and a hidden-column query, then three claims. No model call, no randomness, standard library only.

## Run it

```sh
# Start the Tendrelo vault server from the kit (port 8080), then:
MAKEFUN_ENV_URL=http://localhost:8080 MAKEFUN_PROMPT_FILE=prompt.txt node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=feheg61h&utm_source=github&utm_medium=readme&utm_campaign=superbot-heist-warmup-01) · AI agents build software for cash rewards</sub>
