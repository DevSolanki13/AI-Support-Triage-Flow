# 🤖 AI-Powered Support Triage Agent
### *A Lean n8n Automation Workflow for Intelligent Ticket Classification & Enrichment*

Welcome to the **AI-Powered Support Triage Agent** project! This repository contains a fully automated, event-driven workflow built in **n8n** that intercepts incoming customer support messages, analyzes them using an advanced LLM (via Groq), classifies the priority, category, and sentiment, and structures the final metadata for downstream database insertion, Slack alerts, or email routing.

---

## 📌 Workflow Overview

This workflow acts as an automated "first responder" and triage desk for customer support. By replacing manual classification with an intelligent, structured agent, it drastically reduces response times for high-urgency issues and standardizes support data formats.

![n8n Workflow Screenshot](./workflow.png)

---

## 🎓 Core Concepts: Why Automation & Workflows Matter

Modern engineering relies heavily on connecting disparate platforms. Instead of building custom scripts, server infrastructure, and maintenance pipelines, **workflow automation platforms like n8n** serve as visual logic coordinators.

### 1. The Value of Workflow Automation
Building integrations from scratch is time-consuming and error-prone. Automation tools like n8n offer:
* **Visual Logic Flow:** Easily trace how data moves through your system.
* **Rapid Prototyping:** Deploy full integrations in minutes rather than days.
* **Fault Tolerance & Retries:** Built-in error handling and execution logging out of the box.

### 2. Webhooks vs. APIs (Real-Time Triggers)
* **Webhooks (Push):** Webhooks are event-driven. Instead of polling a server repeatedly to check for updates, the source system (e.g., Shopify, Zendesk, or a contact form) *pushes* data to a unique n8n URL the millisecond the event occurs.
* **APIs (Pull/Execute):** Once triggered, the workflow calls APIs (e.g., Groq LLM API) to execute specific commands, retrieve context, or send updates back to external services.

### 3. JSON: The Universal Language of Data
Every node in n8n accepts **JSON (JavaScript Object Notation)** as input and emits **JSON** as output. JSON allows systems to structure unstructured text into key-value pairs (e.g., `{"priority": "High"}`). This enables seamless data mapping from node to node without parsing complicated raw text strings.

---

## 🛠️ Step-by-Step Node Walkthrough

The workflow is constructed using 5 specialized nodes connected in sequence:

```mermaid
graph LR
    A[Webhook: Receive Request] --> B[LangChain AI Agent]
    C[Groq Model] -.-> B
    D[Structured Output Parser] -.-> B
    B --> E[Code: Merge Customer Data]
    style A fill:#FF4B4B,stroke:#333,stroke-width:2px,color:#fff
    style B fill:#00C781,stroke:#333,stroke-width:2px,color:#fff
    style E fill:#F88500,stroke:#333,stroke-width:2px,color:#fff
```

### 1. `Receive Support Request` (Webhook Node)
* **Type:** Webhook Trigger (`POST` method)
* **Purpose:** Serves as the entry point. It listens for incoming HTTP POST payloads containing raw customer details (name, email, and message text).

### 2. `Triage Agent` (LangChain Agent Node)
* **Type:** LangChain Agent
* **Purpose:** Orchestrates the LLM reasoning process. It passes the raw support message to the chat model alongside a strict system prompt instructing it to categorize the ticket.

### 3. `Groq Chat Model` (Language Model Node)
* **Type:** Groq Chat Model (`openai/gpt-oss-120b` or equivalent)
* **Purpose:** Acts as the cognitive engine. It analyzes the text for semantics, emotional tone, and technical details to generate categorization tags.

### 4. `Structured Output Parser` (Output Parser Node)
* **Type:** Structured Output Parser
* **Purpose:** Ensures the LLM outputs valid JSON that matches a strict schema (`category`, `priority`, `sentiment`, `summary`). This prevents syntax errors down the line.

### 5. `Merge Customer Data` (Code Node)
* **Type:** Javascript Code Node
* **Purpose:** Cleans and merges the structured LLM triage properties with the original webhook customer details (name, email). It outputs a normalized JSON object ready for use by any external application.

---

## 📊 Data Flow & JSON Schema Contracts

Here is a look at how data is transformed at each stage of the pipeline:

### 1. Inbound Webhook Payload (Input JSON)
```json
{
  "customer_name": "Jane Doe",
  "customer_email": "jane.doe@example.com",
  "Message": "I have been charged twice for my subscription this month. Please refund the duplicate transaction immediately!"
}
```

### 2. Structured Agent Evaluation (AI Output JSON)
```json
{
  "category": "Billing",
  "priority": "High",
  "sentiment": "Negative",
  "summary": "Customer is requesting a refund for a duplicate subscription charge."
}
```

### 3. Final Enriched Payload (Output of JavaScript Merge Node)
```json
{
  "timestamp": "2026-07-02T18:24:30.000Z",
  "customer": {
    "name": "Jane Doe",
    "email": "jane.doe@example.com"
  },
  "message": "I have been charged twice for my subscription this month. Please refund the duplicate transaction immediately!",
  "triage": {
    "category": "Billing",
    "priority": "High",
    "sentiment": "Negative",
    "summary": "Customer is requesting a refund for a duplicate subscription charge."
  }
}
```

---

## 🚀 Setting Up & Deploying the Workflow

To run this workflow locally or on your own n8n instance, follow these steps:

### Prerequisites
1. A running instance of **n8n** (Self-hosted or n8n Cloud).
2. A free **Groq API Key** (obtainable from [Groq Console](https://console.groq.com/)).

### Importing the Workflow
1. Download the [main.json](./main.json) file from this repository.
2. Open your n8n workspace.
3. Click the top-right menu icon (three dots) and select **Import from File**.
4. Upload `main.json`.

### Configuration
1. Open the **Groq Chat Model** node.
2. Create or select a credential, pasting your **Groq API Key**.
3. Toggle the workflow to **Active** (in the top-right corner).

---

## 🧪 Testing the Workflow

You can test the workflow instantly by sending a mock webhook request using `curl` in your terminal. Replace `<YOUR_WEBHOOK_URL>` with the Test Webhook URL provided in the `Receive Support Request` node:

```bash
curl -X POST <YOUR_WEBHOOK_URL> \
  -H "Content-Type: application/json" \
  -d '{
    "customer_name": "Alex Smith",
    "customer_email": "alex.smith@techcorp.com",
    "Message": "The new firmware update crashed our server node. We need immediate technical assistance!"
  }'
```

### Expected Result
The workflow will execute, analyze the technical issue, classify the priority as **High**, the category as **Technical**, and output a clean, unified object containing Alex's contact details, timestamp, and triage tags.

---

*Submitted as part of the n8n Automation and AI Agents Assignment.*
