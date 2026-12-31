# ⚡ AI Agent for Electricity Consumption

An intelligent conversational AI agent built with **Langflow** (`v1.14.0`) designed to help users analyze household electricity consumption, identify energy wastage, calculate appliance power costs, and adopt practical energy-saving habits.

---

## 📋 Overview

The **AI Electricity Consumption Awareness Assistant** acts as an educational and analytical guide for everyday household energy management. Users can input appliance power ratings (in Watts), daily usage hours, and electricity tariff rates to receive structured daily/monthly consumption breakdowns, cost estimates, and tailored efficiency recommendations.

### Key Capabilities
* **Electricity Consumption Analysis:** Computes daily and monthly energy usage (in kWh) and estimates electricity bills based on user-provided unit rates.
* **Built-in Arithmetic & Date Tools:** Equipped with a zero-config safe AST calculator tool for accurate wattage/cost math and a current date tool for temporal context.
* **User Education & Awareness:** Explains electrical concepts (Watts, kWh, standby power, star ratings) using simple, real-life examples across common household appliances (ACs, refrigerators, water heaters, washing machines, etc.).
* **Actionable Energy-Saving Recommendations:** Delivers practical, situation-specific advice to reduce unnecessary power draw without fabricating savings guarantees.
* **Conversational Memory:** Retains context across up to 100 chat history messages within a session for seamless follow-up questions.

---

## 🏗️ Workflow Architecture

This Langflow pipeline consists of three connected nodes:

```text
┌──────────────────┐       Message       ┌──────────────────┐       Message       ┌───────────────────┐
│    Chat Input    │ ──────────────────► │      Agent       │ ──────────────────► │    Chat Output    │
│ (ChatInput-Vx8a7)│                     │  (Agent-5erz4)   │                     │(ChatOutput-mVwSd) │
└──────────────────┘                     └──────────────────┘                     └───────────────────┘
                                                  │
                                    ┌─────────────┴─────────────┐
                                    ▼                           ▼
                           [Calculator Tool]           [Current Date Tool]
```

### Node Breakdown
1. **Chat Input (`ChatInput-Vx8a7`)**
   * Captures user queries and optional file attachments from the Langflow Playground.
   * Stores conversation history per session (`should_store_message: true`).
2. **Agent (`Agent-5erz4`)**
   * **Model Provider:** Google Generative AI (`gemini-helium` selected by default; supports `gemini-4-neon`, `gemini-4-hydrogen`, `gemini-4-carbon`, `gemini-4-argon`, or custom tool-calling models).
   * **Context Window / Memory:** Retrieves up to `100` prior messages (`n_messages: 100`).
   * **Max Iterations:** `15` model call limit with automatic tool-call parsing error retries (`max_retries: 2`).
   * **Streaming:** Enabled (`stream: true`) for live token-by-token responses.
   * **Enabled Tools:** `Calculator` (`add_calculator_tool: true`) and `Current Date` (`add_current_date_tool: true`).
3. **Chat Output (`ChatOutput-mVwSd`)**
   * Formats and displays the agent's final response in the Playground chat interface.

---

## 🧮 Calculation Methodology

When analyzing appliance usage, the agent strictly adheres to standard electrical formulas:

$$\text{Electricity Consumption (kWh)} = \frac{\text{Power (Watts)} \times \text{Usage Hours}}{1000}$$

* **Daily Consumption:** Calculated directly from user-supplied wattage and daily hours.
* **Monthly Consumption:** Calculated over a standard **30-day** period (unless specified otherwise by the user).
* **Estimated Cost:** Calculated by multiplying total kWh by the user's electricity unit rate. *(If wattage, hours, or tariff rates are missing, the agent asks clarifying questions rather than guessing).*

---

## 🚀 Getting Started

### Prerequisites
* **Langflow** `v1.14.0` or compatible version installed and running.
* A valid **Google Generative AI API Key** (`GOOGLE_API_KEY`).

### Installation & Setup
1. **Open Langflow** in your browser.
2. **Import the Flow:**
   * Click **Import** (or drag and drop `AI Agent for Electricity Consumption.json` onto the workspace canvas).
3. **Configure Credentials:**
   * Click on the **Agent** node.
   * Enter your Google API key in the **API Key** field (or ensure `GOOGLE_API_KEY` is configured in your Langflow global environment variables).
4. **Launch the Playground:**
   * Click **Playground** in the top-right corner to start chatting with the assistant.

---

## 💬 Example Usage

### Sample Prompt
> *"I use a 1500W air conditioner for 6 hours a day and a 200W refrigerator running 24 hours a day. My electricity rate is ₹8 per unit (kWh). Can you analyze my monthly usage and cost?"*

### Expected Response Structure
For appliance analysis requests, the agent organizes its output into four clear sections:
1. **Electricity Consumption Analysis** – Breakdown of appliance name, power rating, daily hours, daily kWh, monthly kWh, and estimated cost.
2. **Observations** – Highlights which appliances drive the highest load and why.
3. **Energy-Saving Recommendations** – Tailored, practical steps to optimize usage.
4. **Expected Benefits** – Clear explanation of how those changes lower energy consumption and bills.

---

## 🛡️ Guardrails & Limitations
* **No Fabricated Data:** Never invents meter readings, appliance specifications, or guaranteed percentage savings.
* **Domain-Focused:** Politely declines off-topic queries unrelated to electricity consumption, household appliances, or energy conservation.