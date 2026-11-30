# 📅 Day 03 — LangChain LCEL, Conversation Memory, Automated Evaluation & Agents

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Raghukilli77/25P35A0577_DriveReady_OPC_2026/blob/main/DAY-03/day03.ipynb)

Hands-on lab from **Day 03** of the **One Person Company (Agentic AI Program)** at Aditya University (DoTT). Transitions from raw SDK calls to **LangChain** pipelines using LCEL, stateful conversation memory with `MessagesPlaceholder`, CSV-driven automated prompt evaluation, and `create_agent` initialization.

---

## 🎯 Key Concepts Covered
* **LangChain + Groq Integration:** Initializing `ChatGroq` (`openai/gpt-oss-120b` at `temperature=0.3`) via `langchain-groq` using Colab Secrets (`GROQ_API_KEY`).
* **LCEL Pipelines (`prompt | llm | StrOutputParser()`):** Composing a `ChatPromptTemplate` with a structured `SYSTEM` prompt (`ROLE`, `FACTS`, `RULES`, `FORMAT`), `MessagesPlaceholder("history")`, and string output parsing.
* **Multi-Turn Memory (`ask()`):** Appending `(human, ai)` message tuples to `history` so the assistant retains context (such as customer names) and switches seamlessly between English and Telugu.
* **Automated Prompt Testing (`run_tests()`):** Reading expected keyword assertions (`question,must_include`) from `/test.csv` using `csv.DictReader` to benchmark prompt accuracy and calculate pass rates (e.g., catching non-breaking spaces or hyphenation mismatches like `egg-less`).
* **LangChain Agent Initialization:** Creating a baseline agent instance with `langchain.agents.create_agent(model=llm, tools=[], system_prompt=SYSTEM)`.

---

## 🧪 Notebook Breakdown (`day03.ipynb`)
1. **Setup & Model Configuration:** Installs `langchain` and `langchain-groq`, loads `GROQ_API_KEY`, and configures `ChatGroq`.
2. **Dataset Inspection:** Reads `/test.csv` containing 5 bakery test cases covering pricing, eggless availability, 24-hour notice, unknown delivery locations (`Kakinada`), and bulk cupcake totals (`6 cupcakes` -> `480`).
3. **LCEL Chain & Memory Test:** Builds the Sweet Crumbs Home Bakery chain and verifies multi-turn recall (`"Hi, I'm Ravi..."` followed by `"What's my name?"`).
4. **CSV Evaluation Suite:** Executes `run_tests()` across all 5 test cases and logs `PASS`/`FAIL` metrics.
5. **Agent Instantiation:** Wraps the model and system prompt using `create_agent` and invokes a test query.

---

## 🚀 How to Run
1. Click the **Open In Colab** badge above.
2. Add `GROQ_API_KEY` to your Google Colab **Secrets** (🔑 icon on the left sidebar).
3. Upload `test.csv` to the root directory (`/test.csv`) in your Colab runtime before running the evaluation cells.
4. Execute all cells sequentially.
