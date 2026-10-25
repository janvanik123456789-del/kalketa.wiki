# AI assistant

Everything in Kalketa works without AI. The AI is an optional assistant: it explains, reviews and proposes changes, but **never changes the calculation by itself**. A person decides about every change.

## Switching it on

1. **Tools → Settings… → AI (optional)**.
2. Choose the **AI provider**:
   - **Claude (Anthropic)**: needs an API key (the **How to get a key** link leads to Anthropic). The key stays on this computer and is never saved in a calculation file; it can be remembered, encrypted.
   - **LM Studio**, **Ollama**, or **Other server** with an OpenAI-compatible interface: a model running on your computer or in your company, with no key and no data leaving it.
3. Choose a model and click **Test connection**.
4. **Tools → Switch the AI on**; the chat opens with **View → AI chat**.

## What it does

- **Questions about the calculation:** "Why is the deflection so large?", "Where does the factor 0.85 come from?". The model sees the text of the sheet, its results, checks and Sources.
- **Review:** finds unit mistakes, forgotten factors, disagreements with the standard in Sources. It verifies results in Python and compares them with the sheet.
- **Proposed changes:** each is a card with the changed lines and their effect on the results; **Accept** or **Reject**, or accept into a copy of the sheet.
- **A new calculation from an intent:** **Tools → New calculation from an intent (AI)…**. Describe what you want to calculate; the AI asks what it needs and drafts a calculation, marked as a draft until you review it. It does not invent input data.
- **Sources:** reading PDF crops, turning formulas into Kalketa's notation, describing pictures.

The AI's notes and conversations are in the AI notes layer and are saved with the calculation. **File → Save a copy without AI conversations…** saves the calculation without them, for a client, say. The file records which model proposed an accepted change and when.

## Privacy

Data leave the computer only when you ask the AI something, and only to the provider chosen. With a local model (LM Studio, Ollama) nothing leaves the computer.

[Česká verze](Pomocník-AI)
