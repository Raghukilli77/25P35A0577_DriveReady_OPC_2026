# 📅 Day 04 — Custom Agent Tools, Pydantic Validation & Google Sheets Integration

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Raghukilli77/25P35A0577_DriveReady_OPC_2026/blob/main/DAY-04/day04.ipynb)

Hands-on lab from **Day 04** of the **One Person Company (Agentic AI Program)** at Aditya University (DoTT). Focuses on equipping a LangChain agent with custom Python `@tool` functions, enforcing structured order inputs via **Pydantic**, and persisting live customer orders directly into **Google Sheets** using `gspread`.

---

## 🎯 Key Concepts Covered
* **Google Sheets Automation (`gspread`):** Authenticating Google Colab (`google.colab.auth`), creating/opening a `"Sweet Crumbs Orders"` spreadsheet, initializing header columns (`name`, `item`, `qty`, `date`, `eggless`, `total`), and appending rows dynamically.
* **Structured Data Validation with Pydantic:** Defining an `Order(BaseModel)` schema with strict `Literal` menu item constraints (`"plum cake"`, `"chocolate cake"`, `"cupcake"`), minimum quantity checks (`ge=1`), pickup date strings, and boolean `eggless` flags.
* **Custom Agent Tools (`@tool`):**
  * `get_price(item, qty)`: Calculates total cost in rupees from `MENU` without letting the LLM guess prices.
  * `is_open(day)`: Looks up daily operating hours from `HOURS` (Mon–Sat `9 am to 8 pm`, Sun `10 am to 6 pm`).
  * `log_order(name, item, qty, date, eggless)`: Validates order fields via `Order` and writes confirmed bookings to Google Sheets.
* **Stateful Tool-Calling Agent:** Binding `[get_price, is_open, log_order]` to `ChatGroq` (`openai/gpt-oss-20b`, `temperature=0.2`) via `create_agent`, preserving full message traces in `history` across multi-turn customer conversations.

---

## 🧪 Notebook Breakdown (`day04.ipynb`)
1. **Environment & Google Sheets Setup:** Installs `langchain`, `langchain-groq`, and `gspread`, authenticates the Google account, and initializes the `Sweet Crumbs Orders` worksheet.
2. **Schema & Menu Data:** Defines `MENU`, `HOURS`, and the `Order` Pydantic model.
3. **Tool Definitions:** Implements `@tool` wrappers for pricing, store timings, and spreadsheet order logging.
4. **Multi-Turn Order Simulation:** Tests the agent across realistic customer interactions—checking Sunday hours and pricing (`2 chocolate cakes` -> `₹1,300`), collecting missing customer details (`Raghu`, pickup `tomorrow night`), and logging a complete order (`Ravi`, `2 eggless chocolate cakes` for `24 Dec`).

---

## 🚀 How to Run
1. Click the **Open In Colab** badge above.
2. Add `GROQ_API_KEY` to your Google Colab **Secrets** (🔑 icon on the left sidebar).
3. Run Cell 1 and complete the Google OAuth prompt to grant Google Sheets access. *(Note: After the first run, switch `gc.create("Sweet Crumbs Orders")` to `gc.open("Sweet Crumbs Orders")` to avoid duplicate sheets.)*
4. Run all remaining cells sequentially to test tool calls and verify new rows in your Google Sheet.
