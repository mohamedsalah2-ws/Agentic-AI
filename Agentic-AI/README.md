# Agentic AI

Hands-on notebooks on building LLM apps and agentic workflow patterns, built for Google Colab.

| Notebook | Topic | Colab Secret |
|---|---|---|
| `lec1_career_chatbot.ipynb` | Chatbot that answers from a CV | `Open_Api_Key` (OpenRouter) |
| `lec2_prompt_chaining.ipynb` | Prompt chaining | `GEMINI_API_KEY` |
| `lec2_router.ipynb` | Routing with code rules | `GEMINI_API_KEY` |
| `lec2_llm_routing.ipynb` | Routing decided by an LLM | `OPENAI_API_KEY` (holds an OpenRouter key) |
| `lec2_parallelization.ipynb` | Parallel LLM calls | `GEMINI_API_KEY` |

## How to run
1. Open a notebook in Google Colab.
2. Add the key from the table to Colab Secrets and enable notebook access.
3. For lecture 1, upload your CV to `/content/omar_cv.pdf`. Its text is sent to the model provider.
4. Run all cells.
