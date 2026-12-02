# Final summary: Flight AI Assistant

This file explains the whole project in plain English: what it does, how it works, what I tried, and what the results are. The facts come from the notebook in this repo.

## 1. Summary

- **What it does:** A chat assistant for a sample airline, "FlightAI". It answers ticket price and discount questions.
- **Key method:** Tool calling. The model asks my code for the price, so it does not guess.
- **Model:** `gpt-4o-mini`. **App:** Gradio `ChatInterface`.
- **Later version:** [AirMate](https://github.com/AsutoshaNanda/AirMate) adds booking, pictures, voice and translation.

## 2. Final algorithm and model

- `gpt-4o-mini` with a system prompt and 2 tools: `get_ticket_price` and `get_discounted_price`.
- Each tool has a JSON description: name, purpose, and 1 required parameter (`destination_city`).

## 3. Inputs and outputs

| | What it is |
|---|---|
| **Input** | A chat message, for example "How much is a ticket to Paris?" |
| **Output** | A short answer with the normal or discounted price, or "Unknown". |

## 4. Libraries and frameworks

- Python, OpenAI SDK (chat and tool calling), json, python-dotenv, Gradio

## 5. Pipeline

1. Send the system prompt, the chat history and the new message with the tool list.
2. If the model replies with tool calls, run each tool and add the results as "tool" messages.
3. Call the model again to write the final answer.

## 6. What I tried

| What I tried | Result | What it taught me |
|---|---|---|
| A plain chat with no tools | The model can only guess prices | Facts must come from code. |
| 1 tool, 1 call at a time | Works for 1 city | Kept in the notebook as a comment. |
| 2 tools, several calls in 1 reply | Works for many cities at once | Loop over all tool calls. |

## 7. Problems and fixes

| Problem | Fix |
|---|---|
| The model can ask for several tools in 1 reply. | Loop over every tool call and return 1 result for each. |
| City names in different cases. | Change the name to lower case before the lookup. |
| Unknown cities. | Return "Unknown" or "Not Found". |
| Only 5 cities have prices. | Sample data only. A real price source is the next step. |

## 8. My own contribution

All commits in this repo are mine.

## 9. Impact and results

| Result | Value |
|---|---|
| Cities with prices | 5 (London, Paris, Tokyo, Berlin, Mumbai) |
| Accuracy or users | Not measured |

## 10. Lessons learned

- Tool calling is the safe way to give a model real facts.
- Handle many tool calls in 1 reply.
