# 🎥 Demo Video Script (5-10 minutes)

## Preparation (Before Recording)

1. Close unnecessary browser tabs
2. Set browser zoom to 100%
3. Have `.env` file ready with valid GEMINI_API_KEY
4. Run: `python load_mock_data.py`
5. Test run: `streamlit run app.py`
6. Prepare speaking points

## 🎬 Recording Script

### Opening (30 seconds)

**[Show desktop]**

> "Hello! Today I'll be demonstrating my Email Productivity Agent - an intelligent, AI-powered system that helps manage emails through categorization, action item extraction, and automatic draft generation. This entire system is prompt-driven, meaning you can customize how the AI behaves by editing the prompts."

**[Show project folder]**

> "Here's the project structure. We have a Streamlit-based UI, SQLite database, and integration with Google's Gemini AI."

---

### Part 1: Loading the Inbox (1.5 minutes)

**[Open terminal, type: `streamlit run app.py`]**

> "Let's start the application."

**[Wait for browser to open, show Inbox page]**

> "The application opens to the Inbox view. Here we have 20 mock emails representing various types - meeting requests, newsletters, spam, project updates, and more."

**[Scroll through emails, expand one or two]**

> "As you can see, we have emails from different senders with various subjects. Let me expand this one to show you the full content. This is a meeting request from John Smith."

**[Collapse and show another]**

> "And here's a newsletter about tech trends. Notice that none of these are categorized yet."

---

### Part 2: Prompt Configuration (2 minutes)

**[Navigate to ⚙️ Prompt Configuration]**

> "Before we process the emails, let me show you the heart of this system - the prompt configuration. This is what makes the agent 'prompt-driven'."

**[Click on Categorization tab]**

> "Here's the categorization prompt. This prompt tells the AI how to categorize emails into Important, Newsletter, Spam, or To-Do categories. Notice the placeholders for sender, subject, and body."

**[Scroll through the prompt]**

> "The key instruction here is that To-Do emails must include a direct request requiring user action. Let me modify this prompt to show how customizable it is."

**[Edit the prompt - add a line like: "Be especially strict about what qualifies as Important."]**

> "I'm adding an instruction to be strict about the Important category. Now I'll save this."

**[Click Save]**

> "And it's saved. This change will now affect how all future emails are categorized."

**[Click on Action Extraction tab]**

> "Here's the action item extraction prompt. It instructs the AI to extract tasks in JSON format."

**[Click on Auto-Reply tab]**

> "And this is the auto-reply prompt for generating email drafts. Each of these can be customized to match your organization's communication style."

**[Show All Prompts Overview at bottom]**

> "Down here you can see all configured prompts with their last update times."

---

### Part 3: Email Processing (2 minutes)

**[Navigate back to 📥 Inbox]**

> "Now let's see the system in action. I'm going to click 'Process All Emails' which will categorize all 20 emails and extract action items from the ones marked as To-Do."

**[Click ⚡ Process All Emails]**

> "The system is now calling the Gemini API for each email, applying our custom prompts. This will take about 20-30 seconds for 20 emails."

**[Wait for progress bar - you can talk during this]**

> "In a real-world scenario, this could process hundreds or thousands of emails. The system uses the prompts we just saw to make intelligent decisions about each email."

**[Once complete, show results]**

> "Excellent! Now all emails are categorized. Let's look at the results."

**[Expand a "To-Do" email]**

> "Here's one categorized as To-Do. Notice the orange badge. And look - it automatically extracted action items with deadlines. This one says 'Complete your self-assessment by EOD Friday'."

**[Expand a "Spam" email]**

> "This one was correctly identified as spam - it's that lottery scam email."

**[Expand an "Important" email]**

> "And this urgent client email was marked as Important."

**[Show filters]**

> "I can also filter by category. Let me show only To-Do items."

**[Select To-Do in filter]**

> "Now I'm seeing just the emails that require my action."

---

### Part 4: Email Agent Chat (1.5 minutes)

**[Navigate to 🤖 Email Agent Chat]**

> "Now let's explore the conversational interface. This allows me to interact with my inbox using natural language."

**[Type: "What are my urgent tasks?"]**

> "I'll ask: What are my urgent tasks?"

**[Wait for response]**

> "The AI analyzed my emails and is listing the urgent action items - completing the performance review, reviewing design mockups, and responding to the contract."

**[Select an email from dropdown]**

> "I can also provide context by selecting a specific email. Let me select this one from Sarah Johnson."

**[Type: "Summarize this email"]**

> "Now I'll ask it to summarize this email."

**[Wait for response]**

> "Perfect! It gave me a concise summary - Sarah is requesting a 2-week extension and wants to schedule a call."

---

### Part 5: Draft Generation (2 minutes)

**[Navigate to ✍️ Draft Generator]**

> "Finally, let's generate an automatic reply. This is where the system really shines."

**[Select the Sarah Johnson email about project deadline]**

> "I'll respond to Sarah's extension request. Let me add some context."

**[In Additional Context box, type: "I'm available Thursday afternoon and I'm okay with the extension."]**

> "I'm telling the system I'm available Thursday and I approve the extension."

**[Click ✨ Generate Draft]**

> "Now let's generate the draft."

**[Wait for generation]**

> "Excellent! The AI generated a complete professional email. Look at this:"

**[Read or highlight key parts]**

> "It acknowledged her request, approved the extension, and suggested Thursday afternoon for the call - exactly what I specified in the context. The tone is professional and friendly."

**[Scroll through draft]**

> "I can edit this if needed. Let me make a small change..."

**[Make a minor edit]**

> "...and now I'll save it."

**[Click 💾 Save Draft]**

**[Scroll to Saved Drafts]**

> "Here it is in my saved drafts. Notice it says 'Note: Drafts are saved but not sent automatically.' This is a critical safety feature - the system never sends emails on its own."

---

### Part 6: Additional Features (30 seconds)

**[Navigate back to Inbox]**

> "Let me quickly show a few more features."

**[Click on a single email's Process button]**

> "I can process individual emails instead of batch processing."

**[Show category filters again]**

> "Multiple filter options for organization."

**[Navigate back to Prompt Configuration]**

> "And remember, all of this behavior is customizable through the prompts."

---

### Closing (30 seconds)

**[Show project folder or README]**

> "To summarize: This Email Productivity Agent demonstrates:"
> 
> "1. Intelligent email categorization using AI"
> "2. Automatic action item extraction"
> "3. Context-aware draft generation"
> "4. A fully prompt-driven architecture that's completely customizable"
> "5. A safe, user-controlled system that never acts without permission"
>
> "The complete code, documentation, and setup instructions are included in the repository. Thank you for watching!"

**[End recording]**

---

## 📋 Pre-Recording Checklist

- [x] Install all dependencies
- [x] Load mock data
- [x] Test API key works
- [x] Close unnecessary applications
- [x] Clear browser cache/cookies
- [x] Set screen resolution to 1920x1080 (if possible)
- [x] Enable "Do Not Disturb" mode
- [x] Practice run (2-3 times)

## 🎤 Speaking Tips

1. **Pace**: Speak clearly and at moderate pace
2. **Enthusiasm**: Show excitement about features
3. **Pause**: Brief pauses after clicking buttons (for UI to respond)
4. **Highlight**: Point out key features explicitly
5. **Recovery**: If something doesn't work, calmly explain and retry

## 🎨 Visual Tips

1. **Cursor**: Move cursor deliberately, not frantically
2. **Scrolling**: Smooth, slow scrolls
3. **Reading**: Briefly highlight text you're reading
4. **Transitions**: Smooth transitions between pages
5. **Timing**: Don't rush, let features sink in

## ⏱️ Timing Breakdown

| Section | Duration | Key Points |
|---------|----------|------------|
| Opening | 0:30 | Intro, show structure |
| Inbox | 1:30 | Show emails, explain content |
| Prompts | 2:00 | Show prompts, edit, explain |
| Processing | 2:00 | Process all, show results |
| Chat | 1:30 | Ask questions, show responses |
| Drafts | 2:00 | Generate, edit, save draft |
| Closing | 0:30 | Summary, key features |
| **Total** | **10:00** | |

## 🎬 Alternate Shorter Version (5 minutes)

If you need a 5-minute version:

1. Opening: 0:30
2. Quick inbox tour: 0:45
3. Show prompt editing: 1:00
4. Process emails: 1:15
5. Agent chat: 0:45
6. Draft generation: 1:15
7. Closing: 0:30

**Skip the detailed walkthrough of each email type and focus on key features.**

## 🔧 Backup Plan

If something goes wrong during recording:

1. **API Error**: "The API call failed, but the system handles this gracefully. In practice, you'd retry or check your connection."

2. **Slow Response**: "The AI is processing... this typically takes 2-3 seconds depending on email complexity."

3. **Unexpected Categorization**: "Interesting - the AI categorized this differently than expected. This shows why the prompt-driven approach is valuable - we can tune the prompts to improve accuracy."

4. **UI Glitch**: "Let me refresh the page... there we go. The data is safely persisted in the database."

## 📤 After Recording

1. Review footage
2. Check audio levels
3. Trim beginning/end
4. Add title slide (optional)
5. Export in high quality (1080p recommended)
6. Upload with project submission

---

**Demo Ready**: ✅ Follow this script for a professional demo!

**Estimated Recording Time**: 10-15 minutes (including potential retakes)

**Final Video Length**: 5-10 minutes

