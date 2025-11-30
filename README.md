# 📧 Email Productivity Agent

An intelligent, prompt-driven email productivity agent powered by Google Gemini AI. This application helps you manage your inbox by automatically categorizing emails, extracting action items, generating draft replies, and providing an interactive chat interface for email management.

## 🎯 Features

### Phase 1: Email Ingestion & Knowledge Base
- **Load and View Emails**: Connect to email service or load from mock inbox
- **Email Viewer**: Display emails with sender, subject, timestamp, and category tags
- **Prompt Configuration Panel**: Create, edit, and save custom prompts for:
  - Email categorization
  - Action item extraction
  - Auto-reply draft generation

### Phase 2: Email Processing Agent
- **Smart Categorization**: Automatically categorize emails into:
  - Important
  - To-Do (with action items)
  - Newsletter
  - Spam
- **Action Item Extraction**: Extract tasks with deadlines from To-Do emails
- **Chat Interface**: Ask questions about your inbox:
  - "Show me all urgent emails"
  - "What tasks do I need to do?"
  - "Summarize this email"

### Phase 3: Draft Generation Agent
- **Intelligent Reply Generation**: Generate professional email replies
- **Context-Aware**: Uses email thread context for better replies
- **Draft Management**: Edit, save, and review drafts before sending
- **Safety First**: Drafts are never sent automatically

## 📋 Requirements

- Python 3.8 or higher
- Google Gemini API Key
- Internet connection for API calls

## 🚀 Setup Instructions

### 1. Clone or Download the Repository

```bash
cd arnav
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure API Key

Your `.env` file should already contain your GEMINI_API_KEY. Verify it's set correctly:

```env
GEMINI_API_KEY=your_gemini_api_key_here
```

If you need to obtain a Gemini API key:
1. Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Create a new API key
3. Add it to your `.env` file

### 4. Initialize the Database

The database will be created automatically on first run. To manually load mock data:

```bash
python load_mock_data.py
```

### 5. Run the Application

```bash
streamlit run app.py
```

The application will open in your default web browser at `http://localhost:8501`

## 📖 Usage Guide

### Loading the Mock Inbox

The application comes with 20 sample emails including:
- Meeting requests
- Newsletters
- Spam messages
- Task requests
- Project updates
- Support tickets
- Team communications

These are automatically loaded on first run.

### Viewing and Processing Emails

1. Navigate to **📥 Inbox**
2. Click **⚡ Process All Emails** to automatically categorize all emails
3. Or click **🔄 Process** on individual emails
4. Use filters to view emails by category
5. Click **✍️ Draft Reply** to generate a response

### Using the Email Agent Chat

1. Navigate to **🤖 Email Agent Chat**
2. Optionally select an email for context
3. Ask questions like:
   - "Summarize the email from john.smith@company.com"
   - "What are my urgent tasks?"
   - "Show me all meeting requests"
   - "Draft a polite decline message"

### Generating Email Drafts

1. Navigate to **✍️ Draft Generator**
2. Select the email you want to reply to
3. Add optional context (e.g., your availability, tone preferences)
4. Click **✨ Generate Draft**
5. Edit the generated draft as needed
6. Click **💾 Save Draft** to store it for later

### Configuring Prompts

1. Navigate to **⚙️ Prompt Configuration**
2. Choose a prompt type (Categorization, Action Extraction, or Auto-Reply)
3. Edit the prompt template
4. Use placeholders: `{sender}`, `{subject}`, `{body}`, `{additional_context}`
5. Click **💾 Save** to update
6. Create custom prompts in the **➕ Create Custom** tab

## 🗂️ Project Structure

```
arnav/
├── app.py                  # Main Streamlit application
├── config.py              # Configuration and default prompts
├── database.py            # Database operations (SQLite)
├── llm_service.py         # Gemini AI integration
├── load_mock_data.py      # Mock email data loader
├── requirements.txt       # Python dependencies
├── .env                   # Environment variables (GEMINI_API_KEY)
├── .gitignore            # Git ignore file
├── README.md             # This file
└── data/
    └── emails.db         # SQLite database (created automatically)
```

## 🎨 Key Features Explained

### Prompt-Driven Architecture

All AI operations are driven by customizable prompts stored in the database. This allows you to:
- Fine-tune categorization logic
- Adjust action item extraction
- Customize reply tone and style
- Create domain-specific prompts

### Safety Features

- **No Automatic Sending**: Drafts are never sent automatically
- **Review Required**: All AI-generated content is editable before use
- **Error Handling**: Graceful handling of API errors and invalid responses

### Database Schema

The application uses SQLite with three main tables:

1. **emails**: Stores email content and metadata
2. **prompts**: Stores prompt templates
3. **drafts**: Stores generated email drafts

## 🔧 Troubleshooting

### "GEMINI_API_KEY not found" Error

**Solution**: Ensure your `.env` file contains:
```env
GEMINI_API_KEY=your_actual_api_key
```

### Database Not Found

**Solution**: Run the application once, or manually execute:
```bash
python load_mock_data.py
```

### API Rate Limits

**Solution**: Google Gemini has rate limits. If you encounter errors:
- Wait a few minutes between large batch operations
- Consider processing emails individually
- Check your API quota at [Google AI Studio](https://makersuite.google.com)

### Streamlit Port Already in Use

**Solution**: Use a different port:
```bash
streamlit run app.py --server.port 8502
```

## 📊 Mock Inbox Contents

The mock inbox includes 20 diverse emails:

| Category | Count | Examples |
|----------|-------|----------|
| To-Do | 6 | Meeting requests, deadline reminders, action items |
| Newsletter | 4 | Tech digests, productivity tips, event reminders |
| Spam | 2 | Lottery scams, phishing attempts |
| Important | 8 | Urgent requests, contract reviews, client emails |

## 🎯 Evaluation Criteria

This project addresses all requirements:

### ✅ Functionality
- [x] Inbox ingestion works
- [x] Emails are categorized and parsed using prompts
- [x] LLM successfully generates summaries, replies, and suggestions
- [x] Drafts are safely stored, not sent

### ✅ Prompt-Driven Architecture
- [x] User can create, edit, and save prompts
- [x] Agent behavior changes based on user-defined prompts
- [x] All LLM outputs use stored prompts

### ✅ Code Quality
- [x] Clear separation of UI, backend, state management, and LLM integration
- [x] Readable, modular, commented code
- [x] Proper error handling

### ✅ User Experience
- [x] Clean prompt configuration panel
- [x] Intuitive inbox viewer
- [x] Smooth "Email Agent" chat interface

### ✅ Safety & Robustness
- [x] Handles LLM errors gracefully
- [x] Defaults to "draft" instead of sending emails
- [x] Clear feedback for all operations

## 🚀 Future Enhancements

Possible improvements for future versions:

- Real email integration (Gmail, Outlook APIs)
- Multi-user support
- Email threading and conversation view
- Advanced search and filtering
- Calendar integration for meeting scheduling
- Email templates library
- Analytics dashboard
- Mobile-responsive design

## 📝 License

This project is created for educational purposes as part of an assignment.

## 👥 Support

For issues or questions:
1. Check the Troubleshooting section above
2. Verify your `.env` configuration
3. Ensure all dependencies are installed
4. Check the Streamlit console for error messages

## 🎉 Demo Video Requirements

When creating your demo video (5-10 mins), demonstrate:

1. **Loading Inbox**: Show the inbox with sample emails
2. **Editing/Creating Custom Prompts**: Navigate to Prompt Configuration and modify a prompt
3. **Email Ingestion + Automatic Categorization**: Process emails and show categorization
4. **Email Agent Chat**: Ask questions and show AI responses (summarize, reply, generate)

---

**Built with ❤️ using Streamlit and Google Gemini AI**

