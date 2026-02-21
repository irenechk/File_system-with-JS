# 📁 AI File System Agent (LangChain + Ollama)

## 📖 Description

This project demonstrates how to build a simple AI agent using LangChain and Ollama that can read content from a file, process it using a local language model, and generate a response. It showcases the integration of file system operations with an AI agent workflow in Node.js using TypeScript.

---

# 🚀 Features

✅ Reads data from a local file
✅ Uses Ollama local LLM (e.g., Qwen / Llama models)
✅ Processes text using a LangChain agent
✅ Writes AI response back to a file
✅ Demonstrates async file handling in Node.js

---

# 🛠️ Tech Stack

* Node.js
* TypeScript
* LangChain
* Ollama (Local LLM)
* File System (fs module)

---

# 📂 Project Workflow

1. Write text into a file (`test.txt`)
2. Read file content using Node.js
3. Send content to the AI agent
4. Generate response using Ollama model
5. Save response to another file (`output.txt`)

---

# ⚙️ Installation

```bash
npm install
```

Install dependencies manually if needed:

```bash
npm install langchain @langchain/ollama
npm install -D typescript @types/node
```

---

# 🤖 Ollama Setup (Important)

Make sure Ollama is installed and running:

```bash
ollama serve
```

Pull a model:

```bash
ollama pull qwen3:8b
```

---

# ▶️ Run the Project

```bash
node file_system.ts
```

---

# 📁 Example Output

Input file:

```
Hello World!
```

AI Output:

```
The file contains the text "Hello World!"
```

---

# 🎯 Learning Objectives

This project helps understand:

* What AI agents are
* How LangChain works
* Local LLM integration with Ollama
* File system automation with AI
* Async programming in Node.js

---

# 👩‍💻 Author

Created as a learning project for understanding AI Agents with LangChain and Node.js.
