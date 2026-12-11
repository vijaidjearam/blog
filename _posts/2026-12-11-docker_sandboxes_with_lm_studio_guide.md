---
date: 2026-12-11 14:48:00
title: Running Docker Sandboxes (`sbx`) Locally with LM Studio on Windows
category: docker
tags: docker sandbox lmstudio
---

Running AI coding agents like **Claude Code** or **OpenCode** inside isolated microVMs gives you strong security boundaries without giving up local inference. By pairing **Docker Sandboxes (`sbx`)** with **LM Studio**, you can run coding agents completely offline against local models hosted on your Windows machine.

This guide covers every command needed to configure `sbx`, register LM Studio as a custom model provider via `llmman`, and launch both Claude Code and OpenCode.

---

## Prerequisites

* **Docker Desktop** with Docker Sandboxes (`sbx`) installed and running.
* **LM Studio** installed on your Windows host.
* A local model loaded in LM Studio that supports **tool calling** and has a context window configured to at least **32,768 tokens (32k)** (coding agents send large system prompts and tool schemas).

---

## Step 1: Start the LM Studio Local Server

1. Open **LM Studio** and load your preferred model (e.g., `google/gemma-4-12b-qat` or `prism-ml/bonsai-27b`).
2. Open the model's **Load Settings** and set **Context Length** to `32768` (or higher).
3. Go to the **Local Server** tab and click **Start Server**.
4. Confirm the server is listening on the default address `http://localhost:1234` and copy the exact **Model Identifier** string shown in LM Studio.

---

## Step 2: Enable Custom Model Providers in `sbx`

Open **Windows Command Prompt (`cmd.exe`)** and enable experimental model selection features in `sbx`:

```batch
sbx settings set platform.allowExperimentalFeatures true
sbx settings set feature.model true
```

---

## Step 3: Register LM Studio as a Custom Provider

`sbx` uses an internal model router called `llmman` to proxy requests from the sandbox microVM to your host. Register LM Studio as a custom OpenAI-compatible provider:

### Using Windows Command Prompt (`cmd.exe`)
Because `cmd.exe` does not treat single quotes (`'...'`) as string delimiters, wrap the JSON in double quotes and escape the inner quotes with backslashes (`\"`):

```batch
sbx settings set model.providers "{\"lmstudio\": {\"url\": \"http://localhost:1234/v1\", \"wire\": \"openai\", \"name\": \"LM Studio\"}}"
```

### Using PowerShell
```powershell
sbx settings set model.providers '{"lmstudio": {"url": "http://localhost:1234/v1", "wire": "openai", "name": "LM Studio"}}'
```

*(Note: If your build of `llmman` doubles the `/v1` path and returns a `404` error, remove `/v1` from the URL so it reads `"http://localhost:1234"`.)*

Verify that the provider saved properly:

```batch
sbx settings get model.providers
```

---

## Step 4: Restart the `sbx` Daemon to Reload `llmman.conf`

If the `sbx` background daemon was already running before you updated `model.providers`, `llmman` will hold onto its old configuration. Restart the daemon so it picks up `lmstudio`:

```batch
sbx daemon restart
```

### Verify `llmman` Recognizes `lmstudio`
On Windows, `llmman providers` attempts to pipe output through the Unix `less` pager. Set `PAGER=more` in your session first so it prints cleanly in `cmd.exe`:

```batch
set PAGER=more
llmman providers
```

You should now see `lmstudio` listed alongside `llmman` and `ollama`.

---

## Step 5: Launch Your Sandbox Agent

Navigate to your project directory and launch your preferred coding agent using `--provider lmstudio` and `--model <your-lmstudio-model-id>`.

### Option A: Launch OpenCode
```batch
sbx run --provider lmstudio --model prism-ml/bonsai-27b opencode
```

### Option B: Launch Claude Code
```batch
sbx run --provider lmstudio --model prism-ml/bonsai-27b claude
```

> **Note for Claude Code users:** At startup, Claude Code may display a yellow notice:
> `⚠ Model "llmman.provider/lmstudio/..." isn't recognized · context assumed to be 1m tokens`
> This is a harmless UI warning because Claude Code only maintains a built-in table for official Anthropic model names. Your requests are still routed properly through `llmman` to LM Studio.

---

## Troubleshooting & Useful `llmman` Commands

| Issue | Command / Fix |
| :--- | :--- |
| **`the running model server kept its previous llmman.conf`** | Run `sbx daemon restart` or terminate any stale daemon with `taskkill /F /IM llmman.exe`. |
| **Port `17434` conflict (`port holder could not be verified`)** | Check what is listening on `llmman`'s default port (`17434`):<br>`netstat -ano \| findstr :17434`<br>Inspect the PID with `tasklist /FI "PID eq <PID>"` and stop it with `taskkill /F /PID <PID>`. |
| **Inspect requests routed to LM Studio** | Run `llmman log` on your Windows host to view incoming prompts and HTTP status codes (`200` vs `404`/`400`). |
| **Check token usage** | Run `llmman usage` to view local request counts and token totals per model. |
| **Direct container access (without `--provider`)** | Allow host network access for the LM Studio port and target `host.docker.internal`:<br>`sbx policy allow network localhost:1234`<br>Base URL inside sandbox: `http://host.docker.internal:1234/v1` |