<img width="1461" height="920" alt="image" src="https://github.com/user-attachments/assets/44c92966-acfa-43f8-a8dd-e7bc702e2186" />
<img width="1442" height="819" alt="image" src="https://github.com/user-attachments/assets/48c4c01a-4013-48ee-a0e8-df141c9a95b4" />
<img width="1247" height="799" alt="image" src="https://github.com/user-attachments/assets/57160f3f-ad65-429f-afba-0c26393217de" />

# 🎬 AI Movie Information Extractor

A Streamlit-based web application that uses **LangChain + Mistral AI + Pydantic** to extract structured movie information from unstructured text paragraphs.

Users can paste any movie description, and the app automatically identifies and organizes details such as:

* Title
* Release Year
* Genre
* Director
* Cast
* Rating
* Summary

---

# 🚀 Features

## ✅ Intelligent Movie Data Extraction

Uses **Mistral AI** to process natural language descriptions and return structured JSON output.

## ✅ Clean Streamlit UI

Simple, responsive, and beginner-friendly interface.

## ✅ Pydantic Validation

Ensures extracted data follows a reliable schema.

## ✅ JSON Output + Human-Friendly Display

Provides both machine-readable and user-friendly results.

---

# 🛠️ Tech Stack

* **Python**
* **Streamlit**
* **LangChain**
* **Mistral AI API**
* **Pydantic**
* **dotenv**

---

# 📂 Project Structure

```bash
movie-info-extractor/
│
├── app.py               # Main Streamlit application
├── .env                 # API key storage
├── requirements.txt     # Dependencies
└── README.md            # Project documentation
```



## 4️⃣ Add your Mistral API Key

Create a `.env` file:

```env
MISTRAL_API_KEY=your_api_key_here
```

---

# ▶️ Running the App

```bash
streamlit run app.py
```

Then open:

```bash
http://localhost:8501
```

---

# 🧪 Example Input

```text
Inception, released in 2010, is a science fiction thriller directed by Christopher Nolan. The film stars Leonardo DiCaprio as Dom Cobb, alongside Joseph Gordon-Levitt, Ellen Page, Tom Hardy, and Ken Watanabe. It follows a skilled thief who enters people's dreams to steal secrets but is given the challenging task of planting an idea into someone’s subconscious. The movie is widely praised for its innovative storytelling, stunning visuals, and emotional depth, earning a rating of 8.8/10.
```

---

# 📌 Example Output

```json
{
  "title": "Inception",
  "release_year": 2010,
  "genre": ["Science Fiction", "Thriller"],
  "director": "Christopher Nolan",
  "cast": [
    "Leonardo DiCaprio",
    "Joseph Gordon-Levitt",
    "Elliot Page",
    "Tom Hardy",
    "Ken Watanabe"
  ],
  "rating": 8.8,
  "summary": "A skilled thief enters dreams to steal secrets and is tasked with planting an idea into someone's subconscious."
}
```

---

# 📦 requirements.txt

```txt
streamlit
langchain
langchain-core
langchain-mistralai
pydantic
python-dotenv
```

---

# 🧠 How It Works

1. User enters a movie paragraph.
2. LangChain formats the prompt.
3. Mistral AI extracts relevant details.
4. Pydantic validates structured output.
5. Streamlit displays results.

---

# 🔒 Environment Variables

| Variable          | Description             |
| ----------------- | ----------------------- |
| `MISTRAL_API_KEY` | Your Mistral AI API key |

---

# 🚨 Common Issues

## API Rate Limit Error (429)

If using free tier:

* Switch to `open-mistral-7b`
* Retry later
* Check API usage limits

---

## Python Compatibility Warning

Recommended Python version:

```bash
Python 3.11
```

---

# 🌟 Future Improvements

* Poster image fetching
* Multi-movie batch extraction
* Export to CSV/JSON
* Genre visualization dashboard
* User authentication

---

# 🤝 Contributing

Contributions are welcome.

1. Fork the repo
2. Create a feature branch
3. Commit changes
4. Submit pull request

---

# 📄 License

MIT License

---

# 👨‍💻 Author

Built for learning **LLM engineering, structured output parsing, and Streamlit deployment**.

---

# ⭐ Support

If you found this useful:

* Star the repository
* Share with developers
* Improve and customize it further
