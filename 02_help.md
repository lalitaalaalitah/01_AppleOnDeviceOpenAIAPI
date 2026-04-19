# Using Apple On-Device Models via OpenAI API

This guide explains how to expose Apple’s local on-device LLM (available on macOS) as an OpenAI-compatible API and integrate it into your development workflow.

## 1. Prerequisites
*   **macOS Sequoia (15.0+)** or later (required for the latest on-device models).
*   **Apple Silicon (M1/M2/M3/M4)** for optimal performance.
*   **Apple On-device OpenAI API Tool**: Ensure you have the [Apple On-device OpenAI API](https://github.com/gety-ai/apple-on-device-openai) (or similar GitHub tool) installed and running.

---

## 2. Start the Local API Server
The tool acts as a bridge between Apple’s private framework and a standard HTTP server.

1.  Open your terminal.
2.  Run the bridge tool. To ensure it is accessible locally and across your private network, bind it to `0.0.0.0`:
    ```bash
    # Example command (adjust based on your specific tool's CLI)
    python3 main.py --host 0.0.0.0 --port 11535
    ```
3.  The server is now listening at `http://localhost:11535/v1`.

---

## 3. Setup: OpenAI-Compatible Chat Apps
If you are using apps like **Chatbox**, **TypingMind**, or **LibreChat**, use the following credentials:

*   **Provider**: OpenAI (or Custom)
*   **API Base URL**: `http://localhost:11535/v1`
*   **API Key**: `any-string` (the local server doesn't check this, but apps require it)
*   **Model Name**: `apple-on-device`

---

## 4. Setup: Continue (VS Code Extension)
To use Apple's on-device model for coding assistance, chat, and refactoring, you must edit your `config.json` in Continue.

1.  Open VS Code.
2.  Click the **gear icon** in the Continue sidebar to open `config.json`.
3.  Add the following block to the `models` array:

```json
{
  "name": "apple-on-device",
  "provider": "openai",
  "model": "apple-on-device",
  "apiBase": "http://127.0.0.1:11535/v1",
  "apiKey": "EMPTY",
  "roles": [
    "chat",
    "edit",
    "apply"
  ]
}
```

### Configuration Notes:
*   **apiBase**: Ensure it ends in `/v1`. Do **not** add `/chat/completions`, as Continue appends that automatically.
*   **Roles**:
    *   `chat`: Use the model in the sidebar.
    *   `edit`/`apply`: Use the model for `Cmd+I` (Edit) operations.
    *   *Note*: If you want to use it for **Autocomplete**, it is recommended to add it to the `tabAutocompleteModel` section separately.

---

## 5. Troubleshooting

### Connection Refused
*   **Check the Server**: Ensure the terminal running the API bridge is still active.
*   **Port Match**: Verify that the port in the terminal (e.g., `11535`) matches the port in your `config.json`.
*   **Host**: If `127.0.0.1` doesn't work, try `0.0.0.0` or `localhost`.

### Model is Slow
*   Apple’s on-device models are optimized for system tasks. For heavy coding tasks, ensure no other heavy applications are using your Mac's Unified Memory (RAM).

### Autocomplete is "Chatty"
*   If the model starts writing explanations instead of code completions, remove `autocomplete` from the `roles` list. Standard chat models often struggle with the "Fill-in-the-middle" format required for code completion.

---

## 6. Privacy Note
Since this setup runs entirely on your local machine via Apple's internal frameworks, **no code or chat data is sent to external servers (like OpenAI or Anthropic).** This makes it ideal for working on sensitive or proprietary codebases.
