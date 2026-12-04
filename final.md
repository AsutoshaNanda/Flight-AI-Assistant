# Final summary: Flight AI Assistant

This file explains the whole project in plain English: what it does, how it works, what I tried, and what the results are. The facts come from the notebook in this repo.

## 1. Summary

- **What it does:** A chat assistant for a sample airline, "FlightAI". It answers ticket price and discount questions.
- **Key method:** Tool calling. The model asks my code for the price, so it does not guess.
- **Model:** `gpt-4o-mini`. **App:** Gradio `ChatInterface`.
- **Later version:** [AirMate](https://github.com/AsutoshaNanda/AirMate) adds booking, pictures, voice, and translation.

## Words used in this file

| Word | Meaning |
|---|---|
| **Tool calling** | The model does not answer directly. It returns the name of a function and its inputs. My code runs the function and sends the result back. |
| **Tool description** | A JSON text that tells the model each tool's name, purpose, and inputs. |
| **System prompt** | Fixed instructions that tell the model how to behave. |

## 2. Final algorithm and model

- `gpt-4o-mini` with a system prompt and 2 tools: `get_ticket_price` and `get_discounted_price`.
- Each tool has a JSON description with 1 required input (`destination_city`).

## 3. Inputs and outputs

| | What it is |
|---|---|
| **Input** | A chat message. |
| **Output** | A short answer with the normal or discounted price, or "Unknown". |

**1 real example: how the assistant picks an action.**

- **State:** The system prompt, the chat history, the new message, and the 2 tool descriptions.
- **Actions:** Answer in text, or call 1 or both tools, 1 or more times.
- **Example:** "How much is a ticket to Paris?" The model returns a tool call `get_ticket_price(destination_city="Paris")`. My code changes the name to lower case and finds `"paris": "$899"`. The model then answers with $899. For a discount question, the other tool returns `$699`.

## 4. Libraries and frameworks

- Python, OpenAI SDK (chat and tool calling), json, python-dotenv, Gradio

## 5. Pipeline

1. Send the system prompt, the chat history, and the new message with the tool list.
2. If the model replies with tool calls, run each tool and add the results as "tool" messages.
3. Call the model again to write the final answer.

## 6. How I checked the app

- **Manual use:** The chat page is the only check. The prices come from the code, so a correct tool call always gives the correct price.
- **Not measured:** No test set of questions, so the share of correct tool choices is unknown.

## 7. What I tried

| What I tried | What it is | Result | What I learned |
|---|---|---|---|
| No tools | A plain chat | The model can only guess prices | Facts must come from code. |
| 1 tool | 1 price tool, 1 call at a time | Works for 1 city | Kept in the notebook as a comment. |
| 2 tools, many calls | Price and discount tools, several calls in 1 reply | Works for many cities at once | Loop over all tool calls. |

## 8. Problems and fixes

| Problem | Fix |
|---|---|
| The model can ask for several tools in 1 reply. | Loop over every tool call and return 1 result for each. |
| City names in different cases. | Change the name to lower case before the lookup. |
| Unknown cities. | Return "Unknown" or "Not Found". |
| Only 5 cities have prices. | Sample data only. A real price source is the next step. |

## 9. How to repeat the result

| Item | What the repo has |
|---|---|
| Data | The 5 prices and 5 discount prices are in the notebook. |
| Model | `gpt-4o-mini`, no temperature and no seed. The tool results are fixed, but the answer text can change. |
| Library versions | Not fixed. There is no `requirements.txt` file. |
| How to run | Put `OPENAI_API_KEY` in a `.env` file and run [Flight AI Assistant.ipynb](Flight%20AI%20Assistant.ipynb). |

## 10. Impact and results

| Result | Value |
|---|---|
| Cities with prices | 5 (London, Paris, Tokyo, Berlin, Mumbai) |
| Tools | 2 (price, discount) |

## 11. Lessons learned

- Tool calling is the safe way to give a model real facts.
- Handle many tool calls in 1 reply.
