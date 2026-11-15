# AI assistant

Everything in Kalketa works without AI. The AI is an optional assistant: it explains, reviews and proposes changes, but **never changes the calculation by itself**. A person decides about every change.

An AI connects in two ways:

- **The chat in Kalketa** (this page): Kalketa asks the chosen model itself, in the AI side pane.
- **[AI from outside (MCP)](AI-from-outside-MCP)**: your AI application (Claude Code, Claude Desktop, Strata, Cursor…) connects to Kalketa and works with the open sheet, on your own subscription, with no API key.

## Switching the chat on

1. **Tools → Settings… → AI (optional)**.
2. Choose the **AI provider**:
   - **Claude (Anthropic)**: needs an API key (the **How to get a key** link leads to Anthropic). The key stays on this computer and is never saved in a calculation file; it can be remembered, encrypted.
   - **LM Studio**, **Ollama**, or **Other server** with an OpenAI-compatible interface: a model running on your computer or in your company. An own server may want an API key; it is entered as for Claude.
3. Choose a model and click **Test connection**. Kalketa also learns the model's **context** (how many tokens it takes in) when the server reports it; otherwise fill it in yourself (e.g. 262144 for a model with a 256K context).
4. **Tools → Switch the AI on**; the chat opens with **View → AI chat**.

## What it does

- **Questions about the calculation:** "Why is the deflection so large?", "Where does the factor 0.85 come from?". The model sees the text of the sheet, its results, checks, Sources and auxiliary calculations.
- **Proposed changes:** each is a card with the changed lines and their effect on the results; **Accept** or **Reject**, or accept into a copy of the sheet. The line a proposal goes in after can be changed before accepting. Kalketa computes the sheet with the proposal at once and returns its errors to the model, which corrects the proposal itself; the corrected proposal replaces the first, so nothing goes in twice. After one proposal is accepted, the others follow their lines.
- **Check in Python:** the model checks a result another way (a simulation, an energy balance) in the built-in Python, which has no access to files or the network. Kalketa puts the results beside the values of the sheet; a script that agrees can be kept in the **Check in Python** layer, numbered and named.
- **Formula library and samples:** the model has the list of the [formula library](Formula-library) and the [sample calculations](Sample-calculations) and asks for the contents only when they help.
- **A new calculation from an intent:** **Tools → New calculation from an intent (AI)…**. Describe what you want to calculate; the AI asks what it needs and drafts a calculation, marked as a draft until you review it. It does not invent input data.
- **Sources:** reading PDF crops, turning formulas into Kalketa's notation, describing pictures.

Lines that came from the AI and nobody reviewed carry an **AI** mark at their number; it goes with **Mark as reviewed**. While such lines are in the sheet, Kalketa asks before printing and marks them in the printout.

## AI from a plain chat

ChatGPT, Claude.ai or Gemini in a browser work too, without any connection in Kalketa:

- Attach [`llms.txt`](https://raw.githubusercontent.com/janvanik123456789-del/kalketa/main/llms.txt) to the chat: the language of Kalketa for an AI, with a checklist.
- **File → Export for AI…** saves the calculation with its task, its messages and the rules of the language as one file and opens a small window to drag it into the chat.
- Paste the answer into Kalketa with **Ctrl+V**: a calculation as lines (with the same title it offers to replace the whole calculation), a table into a data layer or a cell of a table, a Python script into the layer Check in Python.

## Long conversations and a local model

- **Conversation window:** when a conversation outgrows about 60 % of the model's context, Kalketa sums up the older part once and sends the summary and the new messages from then on. A bar in the head of the pane shows how full the window is.
- **An unchanged sheet is not sent again,** so the conversation does not grow by the whole sheet with every question, and a server reads only what is new.
- **Run indicator:** a dot in the head and a line under the answer say what the model does (reads the question, thinks, writes) and for how long; when it sends nothing for a while, they turn amber.

## Privacy

Data leave the computer only when you ask the AI something, and only to the provider chosen. With a local model nothing leaves the computer. The AI's notes and conversations are in the AI notes layer and are saved with the calculation; **File → Save a copy without AI conversations…** saves the calculation without them, for a client, say. The file records which model proposed an accepted change and when.

[Česká verze](Pomocník-AI)
