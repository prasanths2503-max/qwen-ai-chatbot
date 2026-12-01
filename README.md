# Qwen 2.5 AI Chatbot 🤖

## 📌 Project Overview

Qwen 2.5 AI Chatbot is a conversational AI application built using Python, PyTorch, and Hugging Face Transformers.

It uses the **Qwen2.5-0.5B-Instruct** pretrained language model to understand user questions and generate intelligent responses.

The chatbot maintains conversation history, allowing it to provide contextual responses throughout the conversation.

## 🚀 Features

- AI-powered conversational chatbot
- Uses the Qwen 2.5 0.5B Instruct model
- Maintains conversation history
- Generates context-aware responses
- Interactive command-line interface
- Adjustable text generation parameters

## 🛠️ Technologies Used

- Python
- PyTorch
- Hugging Face Transformers
- Qwen 2.5 0.5B Instruct

## 📂 Project Structure

```text
qwen-ai-chatbot/
│
├── app.py
├── requirements.txt
├── README.md
└── .gitignore
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/qwen-ai-chatbot.git
```

### 2. Navigate to the Project Directory

```bash
cd qwen-ai-chatbot
```

### 3. Create a Virtual Environment (Optional)

```bash
python -m venv .venv
```

Activate the environment on Windows:

```bash
.venv\\Scripts\\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the Application

```bash
python app.py
```

## 🧠 Model Information

**Model:** Qwen/Qwen2.5-0.5B-Instruct

The chatbot uses a pretrained instruction-tuned language model from Hugging Face.

The model is automatically downloaded when the application runs for the first time.

## 💬 Example Interaction

```text
Qwen AI Chatbot Started!
Type exit to stop

You: Hello

Bot: Hello! How can I help you today?

You: What is Python?

Bot: Python is a popular programming language
known for its simplicity and versatility.

You: exit

Bot: Goodbye!
```

*Example output is illustrative.*

## ⚡ Text Generation Configuration

The chatbot uses the following generation parameters:

| Parameter          | Value |
| ------------------ | ----: |
| max_new_tokens     |    50 |
| temperature        |   0.7 |
| top_p              |   0.9 |
| repetition_penalty |   1.1 |

## 📋 Requirements

- Python 3.10 or later
- PyTorch
- Transformers
- Internet connection for the initial model download
- Sufficient RAM and storage to load the model

## 👨‍💻 Author

**Prasanth**

---

⭐ If you find this project interesting, consider giving it a star!
