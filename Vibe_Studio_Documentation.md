# 🎬 Vibe Coding Studio: Documentation & Roadmap
**Owner:** Karthik Sridhar  
**System:** MacBook Pro M4  
**Date:** April 25, 2026

---

## 🛠 1. Infrastructure Setup (The Director's Studio)
The following commands were used to install the core AI and automation engines.

### Foundations
```bash
# Install Homebrew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install core tools
brew install --cask docker ollama visual-studio-code
brew install uv
```

### AI Engines (Ollama)
```bash
# Pull the standard text model
ollama pull llama3.2:3b

# Pull the vision model (for image/screenshot JDs)
ollama pull llama3.2-vision
```

### Automation Hub (n8n via Docker)
```bash
docker run -d --name n8n -p 5678:5678 -v ~/.n8n:/home/node/.n8n docker.n8n.io/n8nio/n8n
```
*Access via: http://localhost:5678*

---

## 📂 2. Project 1: The Job Application Studio
A high-performance, local web app to automate job applications with a "Human Vibe."

### Structured Directory Logic
- **Root:** `~/Developer/VibeStudio/`
- **Source:** `~/Developer/VibeStudio/src/app.py`
- **Output:** `~/Library/Mobile Documents/com~apple~CloudDocs/Karthik Sridhar/Germany/Job Search/GEMCoverLetters/`

### How to Launch the App
```bash
cd ~/Developer/VibeStudio
source .venv/bin/activate
streamlit run src/app.py
```

### Key Features
1. **Multimodal Input:** Accepts Text, PDF, DOCX, and Images (OCR).
2. **German-to-English:** Automatically translates German JDs into English cover letters.
3. **The "Karthik Voice":** Infuses 7+ years of SAP CX metrics and "E2E Process" philosophy.
4. **Director's Reasoning:** Explains the AI's strategic choices for each draft.
5. **Chat Refinement:** Allows iterative editing via a local LLM chat interface.

---

## 🚀 3. The "Director's" Roadmap
Remaining "Adventure Projects" for your M4 Studio:

1. **The Private Researcher (RAG):** Feed your "Job Search/Interview Prep" folder into a local vector database to quiz Ollama on specific SAP technicalities and your own past projects.
2. **The Librarian Agent (n8n):** Create a background workflow that automatically sorts all incoming career-related PDFs in your `Downloads` folder into your iCloud `Job Search` subfolders.
3. **The LinkedIn Vibe-Check:** A script that compares a Job Description against your `Profile_Latest_Apr_2026.pdf` and highlights exactly which skills you need to "accentuate" or "acquire."

---

## 📝 4. The 'No-Code' Command Reference
Use these prompts with Gemini to keep the studio running without writing syntax:
- *"Write a Streamlit function to [new feature] using the Ollama Python client."*
- *"Help me update the requirements.txt for my VibeStudio project using 'uv add'."*
- *"Debug this Python error I got in the terminal: [paste error]."*

