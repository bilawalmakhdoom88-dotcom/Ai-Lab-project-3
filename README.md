# Ai-Lab-project-3
# 🤖 AI Chatbot using OpenAI & Gemini APIs

This project demonstrates how to build an AI-powered chatbot using Python inside a Jupyter Notebook.  
The chatbot integrates with modern Large Language Models (LLMs) such as OpenAI GPT and Google Gemini.

The notebook includes:
- API setup
- Environment variable configuration
- AI model integration
- Prompt handling
- Response generation
- Secure API management

---

# 📌 Project Overview

Artificial Intelligence chatbots are applications that can understand and respond to user input in natural language.  
This project shows how to connect Python applications with AI APIs to create intelligent conversational systems.

The project is implemented in a Jupyter Notebook for easy experimentation and learning.

---

# 🚀 Features

✅ OpenAI API integration  
✅ Google Gemini API integration  
✅ Environment variable support using `.env`  
✅ AI-generated responses  
✅ Jupyter Notebook implementation  
✅ Secure API key handling  
✅ Beginner-friendly code structure  

---

# 📂 Project Structure

```text
.
├── week9-chatbot-ipynb (1).ipynb
├── README.md
├── requirements.txt
└── .env
```

---

# 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Programming language |
| Jupyter Notebook | Development environment |
| OpenAI API | AI chatbot responses |
| Google Gemini API | Alternative AI model |
| python-dotenv | Environment variable management |

---

# ⚙️ Installation

## Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/your-repository-name.git
cd your-repository-name
```

---

## Step 2: Create Virtual Environment (Optional but Recommended)

### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

### Mac/Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

---

## Step 3: Install Required Libraries

```bash
pip install openai google-generativeai python-dotenv jupyter
```

Or install from requirements file:

```bash
pip install -r requirements.txt
```

---

# 🔑 API Key Setup

Create a `.env` file in the root directory.

Example:

```env
OPENAI_API_KEY=your_openai_api_key
GEMINI_API_KEY=your_gemini_api_key
```

---

# 🔒 Security Best Practices

⚠️ Never upload API keys to GitHub.

Add the following to `.gitignore`:

```gitignore
.env
```

If keys are exposed accidentally:

1. Delete exposed keys immediately
2. Generate new API keys
3. Update `.env`
4. Push cleaned files again

---

# ▶️ Running the Project

## Start Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook file:

```text
week9-chatbot-ipynb (1).ipynb
```

Run all cells step-by-step.

---

# 🧠 OpenAI Example

```python
from openai import OpenAI
import os
from dotenv import load_dotenv

# Load environment variables
load_dotenv()

# Create OpenAI client
client = OpenAI(
    api_key=os.getenv("OPENAI_API_KEY")
)

response = client.chat.completions.create(
    model="gpt-4o-mini",
    messages=[
        {"role": "user", "content": "Hello"}
    ]
)

print(response.choices[0].message.content)
```

---

# 🌟 Gemini API Example

```python
import google.generativeai as genai
import os
from dotenv import load_dotenv

# Load environment variables
load_dotenv()

# Configure Gemini API
genai.configure(
    api_key=os.getenv("GEMINI_API_KEY")
)

model = genai.GenerativeModel("gemini-pro")

response = model.generate_content("Hello")

print(response.text)
```

---

# 📖 Learning Objectives

This project helps you learn:

- How AI chatbots work
- API integration in Python
- Using environment variables securely
- Working with OpenAI models
- Working with Gemini models
- Handling chatbot responses
- Jupyter Notebook workflows

---

# 📷 Example Workflow

1. Install libraries  
2. Configure API keys  
3. Load environment variables  
4. Connect to AI model  
5. Send prompt  
6. Receive AI response  
7. Display chatbot output  

---

# 🔮 Future Improvements

Possible future enhancements:

- Add chatbot memory
- Create GUI using Streamlit
- Add voice input/output
- Deploy chatbot online
- Add conversation history
- Support multiple AI models
- Build web application version

---

# 🐞 Common Errors & Solutions

## Error: API Key Not Found

### Solution

Make sure:

- `.env` file exists
- API key names are correct
- `load_dotenv()` is used

---

## Error: Module Not Found

### Solution

Install missing libraries:

```bash
pip install library-name
```

---

## Error: Invalid API Key

### Solution

Generate a new API key from:
- OpenAI dashboard
- Google AI Studio

---

# 📚 Requirements File Example

Create `requirements.txt`:

```text
openai
google-generativeai
python-dotenv
jupyter
```

---

# 🤝 Contributing

Contributions are welcome.

You can improve this project by:
- Adding new features
- Improving chatbot responses
- Fixing bugs
- Enhancing documentation

---

# 📄 License

This project is for educational and learning purposes only.

---

# 👨‍💻 Author

Developed for learning AI chatbot development using Python and modern LLM APIs.

---

# ⭐ Acknowledgements

Special thanks to:

- OpenAI
- Google Gemini
- Python Community
- Jupyter Project

---
