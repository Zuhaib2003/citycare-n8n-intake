# CityCare Patient Message Triage (n8n Workflow)

An automated n8n workflow that accepts patient messages via a web form, validates the input, classifies the message using an LLM into strict JSON (`category`, `priority`, `summary`, `confidence`), handles invalid/empty inputs via an error branch, and logs every run.

## How to Import and Run
1. Open n8n and create a new workflow.
2. Click the top-right menu (`...`) -> **Import from File** and select `workflow.json`.
3. Open the LLM Chat Model node and add your own **Google Gemini** or **Groq** API key credential (no API keys are stored in `workflow.json`).
4. Click **Execute Workflow** and test with valid, empty, and invalid messages.

## Test Results
- **Valid message:** Routed to the LLM, validated as strict JSON, and logged with `status: success`.
- **Empty message:** Caught by the input validation `IF` node, routed to the error branch, and logged with `status: error`.
- **Nonsense message:** Caught by validation, routed to the error branch, and logged with `status: error`.