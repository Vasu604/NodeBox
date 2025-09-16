NodeBox – Visual Automation Builder

NodeBox is a visual automation platform inspired by [n8n], built for people who want to automate anything with the power of Python.

<p align="center"> <img src="https://img.shields.io/badge/Built%20With-Python-blue?style=for-the-badge" /> <img src="https://img.shields.io/badge/Desktop-Application-orange?style=for-the-badge" /> <img src="https://img.shields.io/github/license/shreyansh-shankar/NodeBox?style=for-the-badge" /> <img src="https://img.shields.io/github/stars/shreyansh-shankar/NodeBox?style=for-the-badge" /> <img src="https://img.shields.io/github/issues/shreyansh-shankar/NodeBox?style=for-the-badge" /> </p>
📖 Table of Contents

🎨 How NodeBox Works

⚡ Key Idea

🤖 AI Integration with Ollama

🚀 What You Can Do

💻 Installation Guide

⚙️ Create Your First Automation

🔧 Example Use Cases

🤝 Contributing

📜 License

🎨 How NodeBox Works

At its core, NodeBox lets you design workflows on a canvas-like interface, where you can:

🎯 Drag, drop, and connect nodes

🧩 Each node is just Python code: it can receive inputs, process them, and return outputs

🔗 Combine nodes to build simple scripts → advanced multi-step automations

💡 Unlike traditional automation tools with pre-defined actions, NodeBox gives you the full flexibility of Python — limited only by your creativity.

⚡ Key Idea

👉 If you can write Python, you can automate it with NodeBox.

🤖 AI Integration with Ollama

One of the standout features of NodeBox is its deep integration with Ollama
.

With NodeBox, you can:

🔍 Browse Ollama models

⬇️ Download & manage models locally

🔗 Integrate LLMs directly into your workflows

✨ This enables AI-powered automations without expensive API keys — everything runs locally, offline, and under your control.

🚀 What You Can Do with NodeBox

⚙️ Automate repetitive tasks

🧠 Build custom AI-driven workflows

🌐 Connect & process data from multiple sources

🔒 Stay private with local execution

💻 Installation Guide
<details> <summary>🔽 Expand Installation Steps</summary>
1️⃣ Prerequisites

Python 3.10+

Ollama

Install PyQt6:

pip install PyQt6

2️⃣ Clone Repository
git clone https://github.com/shreyansh-shankar/NodeBox.git
cd NodeBox

3️⃣ Create a Virtual Environment (Recommended)
python -m venv venv


Activate it:

Linux/Mac:

source venv/bin/activate


Windows:

venv\Scripts\activate

4️⃣ Setup Ollama

Install Ollama using the guide

Verify installation:

ollama --version


Run server:

ollama serve


If you see ollama is already running, you’re good to go ✅

5️⃣ Run the Application
python main.py

</details>
⚙️ How to Create Your First Automation
1. Open the Application – Start the app.
2. Browse Models – Head to Browse Models section.
3. Download a small model (recommended for first setup).
4. Verify in "View Local Models".
5. Create a New Automation – Give it a name.
6. Open Automation Editor – Select & click Edit.
7. Add a Node – Right-click canvas → Add Node.
8. Edit the Node – Write custom Python code.
9. Run & Test – Check outputs and logs.
10. Connect More Nodes – Input → Process → Output.
11. Run Workflow – Click Run.
12. Debug & Iterate – Adjust if something breaks.
13. Save – Don’t forget to save your automation.


💡 Tip: Start simple (e.g., text → transform → output) before building complex pipelines.

🔧 Example Use Cases

🤖 Run a local LLM to summarize documents

📂 Watch a folder & auto-organize files

🌍 Scrape and process website data

🔔 Send system notifications

⚙️ Chain AI + Python scripts for powerful workflows

🤝 Contributing

We welcome contributions from the community! 🎉

Steps to Contribute

Fork the repo

Clone your fork

Create a feature branch

Make changes with meaningful commits

Push your branch

Open a Pull Request

Contribution Guidelines

Keep code clean & documented

Follow existing coding style

Write meaningful commit messages

Test before submitting

🌐 More details: nodeboxlab.web.app

📜 License

This project is licensed under the MIT License – free to use, modify, and distribute.

✨ With these improvements:

Added badges (stars, issues, license).

Added Table of Contents for easy navigation.

Installation steps are now in a collapsible section.

Improved structure & consistency of headings.

Clearer examples & tips for first-time users.
