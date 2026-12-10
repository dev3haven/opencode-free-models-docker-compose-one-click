### What is it
The project can **bypass some limits** of free [OpenCode](https://opencode.ai/) LLM models. The main goal of the project is an **easy configuration**.

### `opencode2api-opencode2api-compose.yaml`

1. Run `docker compose -f ./blabla/compose.yml up`. It will create `data/` dir near the `compose.yml` file with config files.
2. Copy `providers` (an **opencode2api-cloudflare-proxy** or an **opencode2api-no-cloudflare-proxy** block) section from `data/cloudflare-proxy/opencode.jsonc` or `data/no-cloudflare-proxy/opencode.jsonc` to `c:\Users\user\.config\opencode\opencode.json`.
3. Copy the matching `opencode2api-cloudflare-proxy.key` or `opencode2api-no-cloudflare-proxy.key` file to `c:\Users\user\.config\opencode\` dir.
4. In **opencode** choose an **opencode2api-cloudflare-proxy** or an **opencode2api-no-cloudflare-proxy** model.

The **cloudflare-proxy** variant goes through Cloudflare WARP (`http://localhost:38080`), the **no-cloudflare-proxy** one goes directly from this machine (`http://localhost:38082`). WebUI URLs with the generated login-password are in `data/*/CREDENTIALS.txt`.

### `opencode2api-opencode2api-proxy-example-compose.yaml`

1. It is the same as `opencode2api-opencode2api-compose.yaml` but with an example for proxy.
2. Replace `socks5h://host.docker.internal:31184` in the `x-proxy-url` block at the top of the file with your login-password-proxy.

### `requesty2api-llmkeyproxy-compose.yaml`

1. Go to https://app.requesty.ai and sign up/in.
2. Create an api key and paste your keys to `REQUESTY_API_KEY_1`, `REQUESTY_API_KEY_2` in the `x-provider-env` block at the top of the `requesty2api-llmkeyproxy-compose.yaml` (add `_3`, `_4`, ... lines for more keys - they are rotated automatically).
3. Run `docker compose up`, copy a provider from `data-requesty/opencode.jsonc` to `c:\Users\user\.config\opencode\opencode.json` and the `llmkeyproxy.key` file to `c:\Users\user\.config\opencode\` dir.

Free tier: 20 requests/min and 200/day per organisation, shared across all free models.

### `naga2api-llmkeyproxy-compose.yaml`

1. Go to https://naga.ac and sign up.
2. Open "API Keys" in the dashboard, create an api key and paste your keys to `NAGA_API_KEY_1`, `NAGA_API_KEY_2` in the `x-provider-env` block at the top of the `naga2api-llmkeyproxy-compose.yaml` (add `_3`, `_4`, ... lines for more keys - they are rotated automatically). Site logins/passwords are not used by this compose file.
3. Run `docker compose up`, copy a provider from `data-naga/opencode.jsonc` to `c:\Users\user\.config\opencode\opencode.json` and the `llmkeyproxy.key` file to `c:\Users\user\.config\opencode\` dir.

Free tier: 10 requests/min and 100/day per account, shared across all free models.

### `qwen2api-qwenproxy-compose.yaml`

1. Go to https://chat.qwen.ai and sign up.
2. Paste these login-password pairs to the `x-qwen-accounts` block at the top of the `qwen2api-qwenproxy-compose.yaml`.
3. Run `docker compose up`, copy a provider from `data/opencode.jsonc` to `c:\Users\user\.config\opencode\opencode.json` and the `qwenproxy.key` file to `c:\Users\user\.config\opencode\` dir.

### Clean up

- Run `docker compose --profile reset run --rm xxxxxxx-reset` from a `compose.yaml`, where `xxxxxxx-reset` is `opencode2api-reset`, `opencode2api-proxy-firefox-us-reset`, `llmkeyproxy-reset` or `qwenproxy-reset`. It stops and removes the stack containers, volumes and networks and wipes the `data` dir.

### A bonus part

**IF A MODEL WAS BLOCKED FOR YOUR LOCATION BY IP** you can run OpenCode through a proxy

```bat
@echo off
setlocal

set "HTTP_PROXY=http://localhost:31184"
set "HTTPS_PROXY=http://localhost:31184"
set "NO_PROXY=localhost,127.0.0.1,::1,0.0.0.0,*.localhost,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16,169.254.0.0/16,fe80::/10,fc00::/7,.local,*.local,*.docker.internal,%COMPUTERNAME%"

start "" "%LOCALAPPDATA%\Programs\OpenCode\OpenCode.exe"

endlocal
exit /b 0
```
