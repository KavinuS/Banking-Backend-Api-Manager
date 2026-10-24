# Open the Project

How to start, use and stop the Lanka Horizon Bank WSO2 API Manager POC.

## 1. Go to the project folder

```bash
cd ~/Documents/Amma/Api-Manager
```

To edit the code in VS Code, run `code .`.

## 2. Start everything

There are two ways to start it:

**Normal start** (WSO2 plus the banking backend):

```bash
./scripts/start-all.sh
```

When it finishes, it prints a status code for `publisher`, `devportal`, `admin`, `gateway` and `backend`. They should all show 200 or similar, not `down`. It also prints how many WSO2 errors happened since the last start.

**Demo-ready start** (use this before presenting). It restores the clean stage-b snapshot, clears the old audit logs, starts everything, sends one warm-up call and runs the security tests:

```bash
./scripts/reset-demo.sh
```

Wait until it prints **`READY: demo state restored and all security checks pass.`** That takes about 45 seconds.

## 3. Open the web consoles

Open these in your browser. Accept the self-signed certificate warning the first time.

| Console | URL |
|---|---|
| Developer Portal | https://localhost:9443/devportal |
| Publisher | https://localhost:9443/publisher |
| Admin Portal | https://localhost:9443/admin |
| Gateway (API calls) | `https://localhost:8243/lhb/accounts/v2/...` |
| Backend health | http://127.0.0.1:8080/actuator/health |

The login passwords are in `~/.lhb-poc.env`, which is kept outside the repo. You can view them with `cat ~/.lhb-poc.env`.

## 4. Get a token and make a test call (optional)

```bash
TOKEN=$(./scripts/get-token.sh PAYLANKA)
curl -sk -H "Authorization: Bearer $TOKEN" https://localhost:8243/lhb/accounts/v2/accounts/ACC-1001
```

## 5. Stop everything

```bash
./scripts/stop-all.sh
```

## Demo-day tips

- Run `caffeinate -di` in a spare terminal so the Mac doesn't go to sleep.
- Open the browser tabs logged out, in this order: Developer Portal, then Publisher, then Admin Portal.
- The full step-by-step walkthrough is in [docs/demo-script.md](docs/demo-script.md).
