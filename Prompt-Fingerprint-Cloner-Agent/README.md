cat << 'EOF' > README.md
# 🧠 Prompt Fingerprint Cloner Agent

> An AI-powered agent that learns **how you write prompts**, stores your **prompting style**, and lets you **rewrite new prompts in that style** — all offline and API-free.

---

## 🚀 Features

✅ Detects your unique prompt style ("prompt fingerprint")  
✅ Classifies tone (e.g., polite, urgent, excited, formal)  
✅ Stores prompts locally with vector embeddings  
✅ Lets you **rewrite any prompt** in the style of a previous one  
✅ Runs offline — no OpenAI or cloud APIs  
✅ Built using Python, Streamlit, Sentence-Transformers, FAISS

---

## 📸 Demo

![Demo](assets/demo.gif)

---

## 🖥️ How to Use

### 1. 🔧 Setup

\`\`\`bash
git clone https://github.com/YOUR_USERNAME/Prompt-Fingerprint-Cloner-Agent.git
cd Prompt-Fingerprint-Cloner-Agent

# (optional but recommended)
python3 -m venv venv
source venv/bin/activate

pip install -r requirements.txt
\`\`\`

---

### 2. ▶️ Run Streamlit UI

\`\`\`bash
streamlit run app/streamlit_app.py --server.port=8501 --server.address=0.0.0.0
\`\`\`

In Codespaces or Dev Containers: open the **forwarded port 8501** or click the link shown in terminal.

---

### 3. 🧠 Test It

- Enter a prompt (e.g., “Generate a SQL query for monthly sales.”)
- Click **“Analyze & Save”**
- Enter a new prompt
- Click **“Clone Style from Saved Prompts”**
- It shows a rewritten prompt in the closest past style

---

## 📂 Project Structure

\`\`\`
Prompt-Fingerprint-Cloner-Agent/
├── app/
│   ├── main.py
│   ├── streamlit_app.py
│   └── style_transfer.py
├── core/
│   ├── fingerprint.py
│   ├── tone_detector.py
│   ├── vector_store.py
│   └── prompts_data.json
├── models/
│   ├── embedding_model.py
│   └── personas.json
├── utils/
│   ├── text_cleaner.py
│   └── prompt_stats.py
├── assets/
├── README.md
├── LICENSE
└── requirements.txt
\`\`\`

---

## 🛠️ Built With

- [Python 3.10](https://www.python.org/)
- [Streamlit](https://streamlit.io/)
- [sentence-transformers](https://www.sbert.net/)
- [FAISS](https://github.com/facebookresearch/faiss)

---

## 📜 License

MIT – free to use, fork, and improve.

---

## 💡 Future Improvements

- Add predefined personas (Elon Musk, sarcastic teacher, etc.)
- Add real LLM-based style rewriter (Mistral, GPT4All)
- Visual prompt analytics (tone frequency, clusters)
EOF
