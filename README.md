# 🦜 LangChain SQL Agent

[![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-App-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/)
[![LangChain](https://img.shields.io/badge/LangChain-SQL%20Agent-1C3C3C)](https://www.langchain.com/)
[![Groq](https://img.shields.io/badge/LLM-Groq%20Llama%203.3%2070B-F55036?logo=groq&logoColor=white)](https://groq.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](#-license)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#)

An AI-powered chatbot that lets you **talk to your SQL database in plain English**. Ask a question, and the app translates it into SQL, runs it against SQLite or MySQL, and returns a clear, human-readable answer — powered by LangChain SQL Agents and Groq's Llama 3.3 70B Versatile model.

---

## 📑 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Workflow](#-project-workflow)
- [SQL Agent Internal Execution](#-sql-agent-internal-execution)
- [Folder Structure](#-folder-structure)
- [Installation](#-installation)
- [Requirements](#-requirements)
- [Usage](#-usage)
- [Example Prompts](#-example-prompts)
- [Future Improvements](#-future-improvements)
- [License](#-license)

---

## ✨ Features

- 💬 Chat with a local **SQLite** database (`student.db`) using natural language.
- 🔌 Dynamically connect to a **MySQL** database with your own credentials.
- 🤖 Automatic SQL query generation via the **LangChain SQL Agent**.
- 🛡️ Safe, sandboxed SQL execution through the **SQL Database Toolkit**.
- 🔍 Live visibility into the agent's reasoning via the **Streamlit Callback Handler**.
- 🖥️ Clean, interactive **Streamlit chat interface**.
- 🔁 Seamless **switching between SQLite and MySQL** from the sidebar.
- ⚡ **Streaming responses** from the LLM for a responsive feel.

> [!TIP]
> Use the SQLite sample database first to get a feel for the agent before connecting it to production data.

---

## 🧰 Tech Stack

| Category       | Technology                                  |
|-----------------|----------------------------------------------|
| Language         | Python                                        |
| UI               | Streamlit                                     |
| Orchestration    | LangChain, LangChain Community, LangChain Groq |
| LLM              | Groq — Llama 3.3 70B Versatile                |
| Database Layer   | SQLAlchemy                                    |
| Databases        | SQLite, MySQL                                 |
| DB Driver        | MySQL Connector Python                        |

---

## 🔄 Project Workflow

The high-level flow from user input to final response:

```mermaid
flowchart LR
    A[👤 User] --> B[🖥️ Streamlit Chat Interface]
    B --> C[🧠 LangChain SQL Agent]
    C --> D[🛠️ SQL Toolkit]
    D --> E[(🗄️ SQL Database)]
    E --> F[📊 SQL Result]
    F --> G[💬 LLM Generates Natural Language Response]
    G --> H[📺 Display Response to User]
```

---

## ⚙️ SQL Agent Internal Execution

The SQL Agent follows a **ReAct-style reasoning loop** — deciding whether a tool is needed before producing a final answer:

```mermaid
flowchart TD
    A[❓ User Question] --> B[🧭 Agent Executor]
    B --> C[🧠 LLM]
    C --> D{🔀 Decide: Is a Tool Needed?}
    D -- Yes --> E[🛠️ SQL Toolkit]
    E --> F[▶️ Execute SQL]
    F --> G[👁️ Observation]
    G --> C
    D -- No --> H[✅ Final Answer]
```

> [!NOTE]
> The agent may loop through this cycle multiple times — generating a query, observing the result, and refining its next action — before arriving at a final answer.

---

## 📂 Folder Structure

```text
langchain-sql-agent/
├── app.py                # Main Streamlit application
├── sqlite.py              # Script to create and seed the sample SQLite database
├── student.db              # Generated SQLite database (created by sqlite.py)
├── requirements.txt        # Python dependencies
├── .env                     # Environment variables (optional, not committed)
├── .gitignore
└── README.md
```

---

## 🚀 Installation

<details open>
<summary><strong>Step-by-step setup</strong></summary>

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/langchain-sql-agent.git
cd langchain-sql-agent
```

### 2. Create a virtual environment

```bash
python -m venv venv

# Activate it
# On macOS / Linux
source venv/bin/activate
# On Windows
venv\Scripts\activate
```

### 3. Install requirements

```bash
pip install -r requirements.txt
```

### 4. Generate the sample SQLite database

```bash
python sqlite.py
```

### 5. Run the Streamlit app

```bash
streamlit run app.py
```

### 6. Enter your Groq API Key

When the app opens in your browser, paste your **Groq API key** into the sidebar field. You can generate a free key at [console.groq.com](https://console.groq.com/keys).

</details>

> [!IMPORTANT]
> The app will not run without a valid Groq API key — it is required to initialize the `ChatGroq` LLM.

---

## 📦 Requirements

Create a `requirements.txt` file with the following:

```text
streamlit
langchain
langchain-community
langchain-classic
langchain-groq
sqlalchemy
mysql-connector-python
```

---

## 🧑‍💻 Usage

1. **Choose your database** from the sidebar:
   - **Use SQLite 3 Database — Student.db** (bundled sample database), or
   - **Connect to your MySQL Database**
2. **If using MySQL**, fill in the connection fields:
   - MySQL Host
   - MySQL User
   - MySQL Password
   - MySQL Database name
3. **Enter your Groq API Key** in the sidebar (required for both modes).
4. **Type your question** in natural language into the chat input box at the bottom of the page.
5. Watch the agent's **reasoning steps** stream in real time, followed by a clear, natural language answer.

> [!TIP]
> Click **"Clear message history"** in the sidebar at any time to reset the conversation and start fresh.

<details>
<summary><strong>🔍 What happens behind the scenes?</strong></summary>

1. Your question is sent to the LangChain SQL Agent.
2. The agent inspects the database schema using the SQL Toolkit.
3. The LLM decides which SQL query (if any) is needed to answer the question.
4. The query is executed against the connected database.
5. The result is observed by the LLM, which then crafts a natural language response.
6. The response is streamed back to you in the chat interface.

</details>

---

## 💡 Example Prompts

Try asking the agent things like:

- "How many students are there?"
- "Show all students older than 20."
- "What is the average age of students?"
- "List the top 5 students by GPA."
- "Count students in each department."

> [!NOTE]
> Exact results depend on the schema and data available in your connected database. The bundled sample database uses a `STUDENT` table with `NAME`, `CLASS`, `SECTION`, and `MARKS` columns.

---

## 🛣️ Future Improvements

- [ ] 🐘 Support for **PostgreSQL**
- [ ] 🧠 **Conversation memory** for multi-turn context
- [ ] 🔐 **Authentication** for multi-user access
- [ ] 📜 **Query history** logging and replay
- [ ] 📤 **Export results** to CSV / Excel
- [ ] 📊 **Charts & visualizations** for query results
- [ ] 🐳 **Docker deployment** support
- [ ] 🗃️ **Multi-database support** in a single session

---

## 📄 License

This project is licensed under the **MIT License**. See the [LICENSE](LICENSE) file for details.

---

<div align="center">

Made with 🦜 LangChain, ⚡ Groq, and ❤️ Streamlit

</div>