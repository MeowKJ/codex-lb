# KJ Fork Maintenance

This fork tracks `Soju06/codex-lb` while carrying early GPT-5.6 Codex support for the user's
`ai.mpas.top` deployment.

## Branches

- `main`: mirror of the fork default branch.
- `kj/stable`: clean tracking branch for `upstream/main`.
- `kj/gpt-5.6`: production candidate branch for `ai.mpas.top`.

## Current Patch Stack

The `kj/gpt-5.6` branch is based on `upstream/main` and carries:

- PR 1158: preserve Codex Responses Lite tools for GPT-5.6 models.
- PR 1159: preserve non-message developer input items.
- GPT-5.6 model catalog support.
- GPT-5.6 reasoning effort alignment.
- `/v1/models` catalog behavior for Codex clients.

## Local Verification

```bash
python3.13 -m venv .venv
. .venv/bin/activate
python -m pip install -e '.[metrics,tracing]' pytest pytest-asyncio pytest-timeout httpx
python -m pytest tests/unit/test_openai_requests.py -q
```

Expected focused result at creation time:

```text
109 passed
```

## Production Notes

Current production host:

```text
root@23.147.56.200
```

Current public endpoint:

```text
https://ai.mpas.top/backend-api/codex
```

Current production systemd service is expected to run the fork from:

```text
/opt/codex-lb-fork/current/venv/bin/codex-lb
```

Do not edit generated `uvx` cache directories or site-packages on the server. Deploy a fixed git
revision, wheel, or Docker image, then restart `codex-lb` and verify:

```bash
systemctl status codex-lb --no-pager -l
curl -sSI http://127.0.0.1:2455/ | grep -Ei 'HTTP|x-app-version'
sqlite3 /var/lib/codex-lb/.codex-lb/store.db \
  "select model,status,count(*) from request_logs where model like 'gpt-5.6%' group by model,status;"
```

At creation time:

- `gpt-5.6-sol` had successful requests.
- `gpt-5.6-terra` had successful requests.
- `gpt-5.6-luna` returned upstream `Model not found`, so do not use it as the local default.

## Sync Checklist

1. Fetch upstream and origin.
2. Rebase or reset `kj/stable` to `upstream/main`.
3. Rebase `kj/gpt-5.6` on `kj/stable`.
4. Check whether upstream merged or superseded PRs 1158 and 1159.
5. Run focused unit tests.
6. If Docker is available, build the image for the exact fork revision.
7. Push the branch only after tests pass.
8. Do not deploy to production unless the branch has a clear rollback point.
