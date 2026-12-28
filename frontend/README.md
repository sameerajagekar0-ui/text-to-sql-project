# 🤖 Text-to-SQL RAG Chatbot

**An AI-powered chatbot that converts natural language questions into SQL queries and retrieves answers directly from a database.**

## 📌 Project Overview

Text-to-SQL RAG Chatbot is an AI-based application that enables users to interact with databases using simple English instead of writing SQL queries manually.

The system uses Retrieval-Augmented Generation (RAG) and Google Gemini AI to understand user questions, retrieve relevant database schema information, generate SQL queries, execute them on MySQL, and provide human-readable answers.

## ✨ Key Features

- Natural Language to SQL Conversion.
- RAG-based database schema retrieval.
- AI-powered SQL query generation.
- Automatic SQL execution.
- Read-only SQL query validation.
- Human-readable answers.
- Data analysis and calculations.
- Interactive chatbot interface.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend |
| Python | Backend |
| FastAPI | REST API |
| LangChain | RAG Integration |
| Gemini 2.5 Pro | SQL Generation |
| Gemini 2.5 Flash | Answer Generation |
| MySQL | Database |
| Uvicorn | Backend Server |

## 🏗️ System Workflow

```text
User Question
     ↓
React Frontend
     ↓
FastAPI Backend
     ↓
RAG Schema Retrieval
     ↓
Gemini AI (SQL Generation)
     ↓
SQL Validation
     ↓
MySQL Database
     ↓
Query Results
     ↓
Gemini AI (Answer Generation)
     ↓
Final Response
```

## 🚀 Installation & Setup

### 1. Clone Repository

```bash
git clone https://github.com/sameerajagekar0-ui/text-to-sql-project.git
cd text-to-sql-project
```

### 2. Backend Setup

```bash
cd backend

python -m venv venv
venv\Scripts\activate

pip install -r requirements.txt
```

Create a `.env` file in the backend folder and configure your credentials:

```env
GEMINI_API_KEY=your_api_key
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=retail_sales_db
DB_PORT=3306
```

Start the backend:

```bash
uvicorn main:app --reload
```

Backend: `http://127.0.0.1:8000`

API Documentation: `http://127.0.0.1:8000/docs`

### 3. Database Setup

Start MySQL and create the database:

```sql
CREATE DATABASE retail_sales_db;
```

Import the required project database tables and sample data.

### 4. Frontend Setup

Open a new terminal:

```bash
cd frontend

npm install
npm start
```

Frontend: `http://localhost:3000`

**Note:** Run MySQL, backend, and frontend simultaneously. Adjust database settings and backend commands according to your source code.

## 💡 Sample Queries

Users can ask questions such as:

- Calculate total sales quantity.
- Find total revenue of each category.
- Which category has the highest sales?
- Calculate average sales.

**Sample Results:**

| Category | Revenue |
|---|---:|
| Beauty | 1455 |
| Clothing | 5040 |
| Electronics | 5310 |

Total Sales Quantity: **67**

## 🔮 Future Enhancements

- Multiple database support.
- Voice-based queries.
- Marathi and Hindi language support.
- Data visualization and charts.
- Query history and user authentication.

## 👨‍💻 Project Team

**Project Guide:** Mr. R. B. More

**Team Members:**
1. Samir Ajagekar
2. Suraj Kadukar
3. Anish Nitturkar
4. Abujar Inamdar

## 🔗 Repository

[GitHub – Text-to-SQL RAG Chatbot](https://github.com/sameerajagekar0-ui/text-to-sql-project)

---

<p align="center">
  <b>Built with ❤️ using React, Python, FastAPI, MySQL and Google Gemini AI.</b>
</p>
