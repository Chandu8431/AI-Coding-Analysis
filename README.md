# AI Coding Analysis – Python & Maths Assistant

**Your Personal Python & Maths Assistant**

An intelligent desktop assistant designed to help with Python code debugging, code analysis, mathematical problem-solving, and conversation history in one workspace.

## 🚀 Features

### 1. Python AI
- Analyze Python code.
- Identify bugs and errors.
- Suggest code improvements and optimizations.
- Explain code functionality.
- Understand time and space complexity.

### 2. Maths Solver
- Solve mathematical equations.
- Perform calculations.
- Provide step-by-step explanations.
- Help understand mathematical problems.

### 3. History
- Access previous conversations.
- Review past coding and mathematics sessions.
- Maintain a record of analysis sessions.

### 4. Recent Chat
- Quickly access the latest 10 messages.
- Continue recent conversations.

## 🖥️ Interface Features

- **LOAD EXAMPLE:** Load sample coding examples.
- **CLEAR:** Clear the current workspace.
- **EXPORT:** Export conversation or analysis.
- **NEW CHAT:** Start a fresh conversation.
- **Status Indicator:** Displays `PYTHON CODING AI — READY`.
- **Smart Input Box:** Multi-line prompt editor.
- **Keyboard Shortcuts:**
  - `ENTER` – Send message.
  - `SHIFT + ENTER` – Add a new line.
- Dedicated SEND button.

## 💻 Example: Python Code Analysis

**Sample Function**

```python
from collections import Counter

def replace_unique_chars(text, replacement="*"):
    counts = Counter(text)

    return "".join(
        replacement if counts[char] == 1 else char
        for char in text
    )

print(replace_unique_chars("banana"))
```

**AI Analysis Tasks**

- Explain how the function works.
- Identify possible edge cases.
- Explain time and space complexity.
- Suggest improvements and optimized approaches.

## 🛠️ Technologies

- Python
- Tkinter – Desktop graphical user interface
- AI integration – Intelligent coding assistance
- Python standard libraries

## 📂 Project Structure

```text
AI-Coding-Analysis/
│
├── ai_coding_analysis.py
└── README.md
```

The application is designed as a single Python file with a Tkinter-based interface.

## ⚙️ Installation & Setup

**1. Install Python**

Install Python 3.10 or later.

**2. Clone the repository**

```bash
git clone YOUR_REPOSITORY_URL
```

**3. Open the project directory**

```bash
cd AI-Coding-Analysis
```

**4. Run the application**

```bash
python ai_coding_analysis.py
```

## 🎯 Project Objective

To create a personal AI-powered workspace that makes Python programming and mathematical problem-solving easier through code explanations, debugging assistance, equation solving, and conversation management.

## 🔮 Future Improvements

- Advanced Python code debugging.
- More mathematical problem-solving capabilities.
- Improved AI-generated explanations.
- Code export and sharing.
- Enhanced conversation management.

## 👨‍💻 Author

**Chandrakant Doddamani**

---

⭐ If you find this project useful, consider giving the repository a star!
