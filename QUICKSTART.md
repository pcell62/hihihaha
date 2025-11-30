# 🚀 Quick Start Guide

## Get Started in 3 Steps

### Step 1: Verify Your API Key
Make sure your `.env` file contains your Gemini API key:
```env
GEMINI_API_KEY=your_key_here
```

### Step 2: Run Setup (First Time Only)
Double-click `setup.bat` or run:
```bash
pip install -r requirements.txt
python load_mock_data.py
```

### Step 3: Launch the App
Double-click `run.bat` or run:
```bash
streamlit run app.py
```

The app will open in your browser at http://localhost:8501

## 📱 First Time Use

1. **Inbox Tab**: Click "⚡ Process All Emails" to categorize all emails
2. **Email Agent Chat Tab**: Try asking "What are my urgent tasks?"
3. **Draft Generator Tab**: Select an email and click "✨ Generate Draft"
4. **Prompt Configuration Tab**: Customize how the AI processes emails

## 💡 Tips

- Use the chat interface to ask questions about your emails
- Edit prompts to customize AI behavior
- All drafts are saved locally and never sent automatically
- The mock inbox contains 20 diverse sample emails

## ⚠️ Troubleshooting

**App won't start?**
- Check that Python 3.8+ is installed
- Verify GEMINI_API_KEY is in .env file
- Run: `pip install -r requirements.txt`

**API Errors?**
- Check your API key is valid
- Verify internet connection
- Check rate limits at https://makersuite.google.com

**Database Issues?**
- Delete `data/emails.db` and run `python load_mock_data.py` again

---

Need more help? Check the full README.md

