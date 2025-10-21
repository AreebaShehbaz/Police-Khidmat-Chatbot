

---

# 👮‍♀️ Police Khidmat Chatbot – AI-Powered Assistant (LLM + Flask + OpenAI)

This project is an **AI chatbot** designed for the **Police Khidmat Markaz**, helping users access verified information about services such as license renewal, character certificates, and vehicle verification.

The chatbot extracts data from the official website, generates embeddings using an **LLM**, and uses **OpenAI** to answer user queries based on that extracted context.
The model was developed and tested inside a **Jupyter Notebook (`.ipynb`)**.

---

## 🧩 Project Workflow

1. **Data Extraction:**

   * Scraped and cleaned official Police Khidmat Markaz web pages.

2. **Embedding Generation:**

   * Used sentence embeddings (OpenAI / LangChain) to encode website content.

3. **Question Answering:**

   * Compared user query embeddings to stored context vectors.
   * Used **OpenAI GPT API** to generate answers *only from matched website content*.

4. **Flask Integration:**

   * The last cell of the notebook runs a small **Flask app** that provides a simple web interface for chat interaction.

---

## ⚙️ Technologies Used

| Component            | Technology                                             |
| -------------------- | ------------------------------------------------------ |
| Language             | Python                                                 |
| Notebook Environment | Jupyter Notebook                                       |
| Framework            | Flask                                                  |
| Embeddings           | OpenAI / SentenceTransformers                          |
| API                  | OpenAI GPT Models                                      |
| Libraries            | Flask, BeautifulSoup, OpenAI, LangChain, NumPy, Pandas |
| Interface            | HTML, CSS (through Flask templates)                    |

---

## 🚀 How to Run the Notebook

1️⃣ Clone this repository:

```bash
git clone https://github.com/AreebaShehbaz/Police-Khidmat-Chatbot.git
cd Police-Khidmat-Chatbot
```

2️⃣ Install dependencies:

```bash
pip install -r requirements.txt
```

3️⃣ Add your OpenAI API key in a `.env` file or directly in the notebook:

```
OPENAI_API_KEY = "your_api_key_here"
```

4️⃣ Run the Jupyter Notebook:

```bash
jupyter notebook chatbot.ipynb
```

5️⃣ Scroll to the **last cell** and run it — this starts the **Flask web app**.

6️⃣ Open your browser and go to:

```
http://localhost:5000/
```

---


---

## 💡 Future Improvements

* Add Urdu language support
* Integrate with Police Khidmat live API (real-time data)
* Add chatbot memory for follow-up questions
* Deploy on Render / AWS / Azure

---

## 👩‍💻 Developer

**Areeba Shehbaz**
AI & Web Developer | BS Software Engineering

---

## 🪶 License

This project was created for educational and research purposes.

---
