# 🧠 AI Task Prioritization Agent

A simple Python-based AI agent that reads a list of tasks from a file, sends them to **Google Gemini** for intelligent categorization, and outputs them as **High**, **Medium**, or **Low** priority.

---

## 📌 Features
- Reads tasks from a local text file (`tasks.txt`)
- Uses **Google Gemini API** (`gemini-2.5-flash`) to categorize tasks
- Returns neatly organized priorities
- Simple and minimal codebase

---

## 📂 Project Structure
```
AI-Agent/
├── task_agent.py # Main script for task categorization
├── tasks.txt # Your list of tasks
├── .env # Environment variables (GEMINI_API_KEY)
├── requirements.txt # Python dependencies
└── README.md # Project documentation
```

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Abhay-0103/AI-Agent.git
cd AI-Agent
```
2️⃣ Create a Virtual Environment (Optional but Recommended)
```bash
python -m venv venv
source venv/bin/activate    # Mac/Linux
venv\Scripts\activate       # Windows
```
3️⃣ Install Dependencies
```bash
pip install -r requirements.txt
```
4️⃣ Add Your Gemini API Key
Create a .env file in the root directory:
```
GEMINI_API_KEY=your_api_key_here
```
You can get your API key from Google AI Studio.

📝 Usage
Edit tasks.txt and add your tasks, one per line:
```
Finish project report
Buy groceries
Prepare for team meeting
Clean the workspace
```
Run the script:
```
python task_agent.py
```
Output example:
```
Task Summary
------------------------------
High Priority:
- Finish project report
- Prepare for team meeting

Medium Priority:
- Buy groceries

Low Priority:
- Clean the workspace
```

📦 Requirements
```
Python 3.8+

python-dotenv

google-generativeai
```

Install them via:
```
pip install python-dotenv google-generativeai
```

# 🙌Future Improvements

 ***Add due date parsing and deadline-based priority adjustments***

 ***Integrate with Google Calendar or Trello***

 ***Build a simple web interface***
