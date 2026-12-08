# CityCare Patient Message Triage (n8n Workflow)

An automated n8n workflow that accepts patient messages via a web form, validates the input, classifies the message using an LLM into strict JSON (`category`, `priority`, `summary`, `confidence`), handles invalid/empty inputs via an error branch, and logs every run.

## How to Import and Run
1. Open n8n and create a new workflow.
2. Click the top-right menu (`...`) -> **Import from File** and select `citycare-n8n-intake.json`.
3. Open the LLM Chat Model node and add your own **Google Gemini** or **Groq** API key credential (no API keys are stored in `citycare-n8n-intake.json`).
4. Click **Execute Workflow** and test with valid, empty, and invalid messages.

## Test Results
- **Valid message:** Routed to the LLM, validated as strict JSON, and logged with `status: success`.
- **Empty message:** Caught by the input validation `IF` node, routed to the error branch, and logged with `status: error`.
- **Nonsense message:** Caught by validation, routed to the error branch, and logged with `status: error`.

## Demo Video
* **Watch the 3–5 minute demo:** ` https://drive.google.com/file/d/1ivMe49NjKv65PCdL54Z9nusOtZveJhdB/view?usp=sharing `
* Shows the workflow running on **good**, **bad**, and **unknown** inputs, plus how logs and errors are handled.

## Install
1. Open [n8n](http://localhost:5678) and go to **Overview**.
2. Import `citycare-n8n-intake.json` into your workspace.
3. Connect your **Google Gemini** credentials inside the **Google Gemini Chat Model** node (do not paste raw API keys inside workflow notes or files in this repository).
4. Make sure your local file path / folder permissions are ready for saving CSV log files.

## Run
1. Open `citycare-n8n-intake` in the [n8n](http://localhost:5678) editor.
2. Click **Execute workflow** (or open the intake form trigger) and submit a test message.
3. Check the execution path and output logs (`Format Success Log` or `Format Error Log`, `Convert to File`, and `Read/Write Files from Disk` writing `File.csv` / log files).

## Test
* See `TEST_CHECKLIST.md` for our test cases and results across **good**, **bad** (such as blank/empty text, very long text, or prompt-injection attempts), and **unknown** inputs.
* Test run CSV files are kept in the `logs/` folder so the main project folder stays neat.

## Limitations
* Depends on local [n8n](http://localhost:5678) availability, internet access, and the external AI model responding cleanly.
* Saves CSV log files locally on disk rather than a full production database or cloud monitoring system.
* Edge cases or unusual phrasing may still need review or extra rules over time.

## Must Not Be Used For
* **Real medical emergencies** (call emergency services or go to urgent care immediately).
* **Medical diagnosis, treatment plans, or replacing a licensed doctor.**
* **Handling sensitive personal/health records without proper security, privacy, and compliance setup.**
* **Bypassing human review or safety checks for high-risk decisions.**
