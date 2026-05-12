## n8n AI Agent: Gmail Integration

This repository contains an n8n workflow for an AI Agent powered by Google Gemini. The agent is designed to interact via a chat interface and has the capability to send emails through Gmail based on natural language instructions.

---

### Workflow Overview

The workflow utilizes the LangChain framework within n8n to create a conversational agent with memory and tool-access.

* **Trigger:** Chat Trigger (allows for manual interaction via the n8n chat interface).
* **AI Model:** Google Gemini (configured via the Google Gemini Chat Model node).
* **Memory:** Window Buffer Memory (retains context of previous messages in the conversation).
* **Tools:** Gmail Tool (configured to send messages).

### Prerequisites

To run this workflow, you will need an n8n instance and the following credentials:

1. **Google Gemini API Key:** Required for the language model to process prompts.
2. **Gmail OAuth2:** Required to authorize the agent to send emails on your behalf.

### Setup Instructions

1. **Importing the Workflow:**
* Download the `.json` file from this repository.
* In your n8n instance, click on the **Workflows** tab.
* Select **Import from File** and choose the downloaded JSON.


2. **Configuring Credentials:**
* Open the **Google Gemini Chat Model** node and select or create your Gemini API credentials.
* Open the **Send a message in Gmail** node and select or create your Gmail OAuth2 credentials.


3. **Activation:**
* Save the workflow.
* Toggle the **Active** switch in the top right corner if you intend to use it via production webhooks.



### Technical Details

* **n8n Version:** Created using version 1.x logic.
* **Node Types:** `@n8n/n8n-nodes-langchain.agent`, `n8n-nodes-base.gmailTool`, `@n8n/n8n-nodes-langchain.lmChatGoogleGemini`.
* **Security Note:** This JSON file contains workflow structures and credential IDs, but does not contain sensitive API keys or personal access tokens. You must provide your own credentials within your local n8n environment.
