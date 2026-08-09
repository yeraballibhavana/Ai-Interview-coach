+# AI Interview Coach — n8n Workflow
+
+An n8n chatbot workflow that runs realistic, structured mock interviews and gives candidates scored, actionable feedback in real time.
+
+## 📋 Overview
+
+**AI Interview Coach** is a conversational AI agent built in n8n using LangChain nodes. It behaves like an experienced hiring manager (15+ years across tech, finance, marketing, etc.), walking a candidate through a 7-question mock interview — mixing behavioral, technical, and situational questions tailored to their target role — then scoring each answer and producing a full performance report at the end.
+
+It's designed to be used as a live chat widget (via n8n's Chat Trigger with streaming responses), so the interaction feels like a real back-and-forth conversation rather than a one-shot prompt.
+
+## 🧩 Workflow Architecture
+
+The workflow has 4 nodes:
+
+| Node | Type | Role |
+|---|---|---|
+| **Interview Coach Chat** | `chatTrigger` | Entry point — opens a streaming chat session (webhook-based) that the user talks to |
+| **AI Interview Coach** | `agent` (LangChain Agent) | The core orchestrator — holds the system prompt that defines the entire interview flow, persona, and feedback format |
+| **GPT-5 Interview Coach** | `lmChatOpenAi` | The language model powering the agent (configured to use **GPT-5 Mini**) |
+| **Session Memory** | `memoryBufferWindow` | Keeps the last 15 messages of context so the agent remembers prior answers, scores, and where it is in the interview |
+
+**Flow:** `Interview Coach Chat → AI Interview Coach ⇄ (GPT-5 Mini model + Session Memory)`
+
+## 🗣️ How the Interview Flow Works
+
+The agent's system prompt encodes a strict, 4-step interview script:
+
+### 1. Session Setup (first message)
+The bot greets the candidate and collects:
+- Target role/job title
+- Job description or company (optional)
+- Resume highlights (optional)
+- Interview focus: Behavioral / Technical / Situational / Mix
+- Difficulty level: Entry / Mid-level / Senior
+
+### 2. Conduct the Interview (Q1–Q7)
+- Asks **one question at a time**, formatted as `Question [N] of 7 — [Category]`
+- Waits for the candidate's answer before proceeding — never skips ahead
+- Mixes behavioral, technical, situational, and role-specific questions
+- Tailors questions to the JD/resume if the candidate shared one
+
+### 3. Evaluate Each Answer
+After every answer, before moving on, the bot gives structured feedback:
+- **Score: X/10**
+- ✅ Strengths (2–3 specific points)
+- ⚠️ Areas to Improve (1–2 actionable suggestions)
+- 💡 Tip (a stronger answer technique/example)
+- An optional probing follow-up question if the answer was vague or shallow
+
+### 4. Final Performance Summary
+Once all 7 questions are done (or the user types "finish"/"summary"/"done"), the bot generates:
+- Overall score (average)
+- A score breakdown table per question
+- Top 3 strengths
+- Top 3 priority improvement areas
+- Recommended practice resources/techniques
+- Next-step options: redo a question, start a new session, or deep-dive a weakness
+
+## ⚙️ Technical Details
+
+- **Trigger:** `@n8n/n8n-nodes-langchain.chatTrigger` with `responseMode: streaming` — responses stream token-by-token in the n8n chat UI
+- **Agent:** `@n8n/n8n-nodes-langchain.agent` with `maxIterations: 5`
+- **LLM:** OpenAI `GPT-5 Mini`, connected via the `openAiApi` credential
+- **Memory:** `memoryBufferWindow` with a context window of 15 messages, so the agent tracks scores and interview progress across turns without needing an external database
+- **Execution order:** v1, workflow is currently **Active/Published**
+
+## 🚀 Setup & Usage
+
+1. Import `AI Interview Coach.json` into your n8n instance.
+2. Add/connect an OpenAI API credential (the template ships with a placeholder `openAiApi` credential named "n8n free OpenAI API credits" — replace with your own key).
+3. Activate the workflow.
+4. Open the chat panel (n8n's built-in chat trigger UI) or embed the webhook chat elsewhere.
+5. Start chatting — e.g. `Job Role: Java Developer, Interview Type: Technical, Experience: Fresher, Skills: Java, SQL` — and the coach takes it from there.
+
+## 💡 Customization Ideas
+
+- Swap the model (`GPT-5 Mini`) for a different OpenAI/Anthropic model depending on cost/quality needs.
+- Increase `contextWindowLength` for longer sessions or switch to a persistent memory (e.g. Postgres/Redis) to resume sessions across days.
+- Adjust `maxIterations` if the agent needs more reasoning steps per turn.
+- Edit the system prompt to change the number of questions, scoring rubric, or industry focus.
+
+## 📁 Files
+
+- `AI Interview Coach.json` — the exportable n8n workflow definition
