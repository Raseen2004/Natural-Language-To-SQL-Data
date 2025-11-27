# 🧠 Natural Language to SQL using Streamlit & Ollama

A **Text-to-SQL system** that converts natural language questions into valid **SQL queries** using an **LLM (Mistral via Ollama)** and executes them on a **SQLite database** through a **Streamlit web interface**.

This project simplifies database interactions for **non-technical users** by eliminating the need to learn SQL syntax.

---

## 🚀 Features

- Convert **English text → SQL query**
- Uses **Ollama (Mistral 7B)** for SQL generation
- Simple and clean **Streamlit UI**
- Supports **CRUD operations**:
  - SELECT
  - INSERT
  - UPDATE
  - DELETE
- Executes queries on a **SQLite database**
- Real-time results displayed on the UI
- Error handling and query validation

---

## 🧑‍💻 Tech Stack

| Layer    | Technology                            |
| -------- | ------------------------------------- |
| Frontend | Streamlit                             |
| Backend  | Python                                |
| LLM      | Ollama (Mistral 7B)                   |
| Database | SQLite                                |
| API      | Local REST (`http://localhost:11434`) |

---

## 🏗️ Architecture

---

## 🛠️ Setup & Installation

### 1. Install required Python libraries

````bash
pip install streamlit requests

---

## 🛠️ Setup & Installation

### 1. Install required Python libraries

```bash
pip install streamlit requests

### 2. Install & Run Ollama

Download from:
https://ollama.com

Then run:
```bash
ollama pull mistral:7b
ollama run mistral:7b

Leave the Ollama server running in the background.

### ▶ How to Run the App

Make sure Ollama is running, then:
```bash
streamlit run app.py

Open in browser:
```bash
http://localhost:8501

✅ Example Prompts

Show all employees

List products where price > 500

Insert a new student named John

Update marks of student id 3

Delete order where id is 10

### 📂 Project Structure

```bash
Text-to-SQL-App/
│
├── app.py
├── mydb.db
├── README.md
└── requirements.txt

###🔐 Security Note

This project is for educational purposes only.
It uses a local LLM and a local database — no external data is shared online.


###🌱 Future Enhancements

Add MySQL / PostgreSQL support

User authentication and roles

Chat history and saved queries

Voice-to-text input

Export results as CSV / Excel

Fine-tuned LLM for higher SQL accuracy

###✍️ Author

Raseen Raja
Computer Science Engineering
Interested in AI + Backend Development
````
