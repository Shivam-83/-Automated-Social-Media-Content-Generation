# 🚀 Automated Social Media Content Generation using n8n & Google Gemini

An AI-powered automation workflow built with **n8n** that automatically generates and publishes LinkedIn posts from news articles.

The workflow monitors a Google Sheet for new entries, summarizes the article using **Google Gemini**, generates a professional LinkedIn post, and publishes it directly to LinkedIn.

---

## ✨ Features

- 📊 Monitors Google Sheets for new article links
- 🤖 Uses Google Gemini AI to summarize articles
- ✍️ Generates engaging LinkedIn posts
- 🚀 Automatically publishes to LinkedIn
- ⚡ Fully automated with no manual intervention

---

## 🛠 Tech Stack

- **n8n**
- **Google Sheets Trigger**
- **Google Gemini AI**
- **LinkedIn API**
- **LLM Chain**

---

## 📂 Workflow

```text
Google Sheets
      │
      ▼
Google Sheets Trigger
      │
      ▼
Summarize News Article
(Google Gemini)
      │
      ▼
Generate LinkedIn Post
(Google Gemini)
      │
      ▼
Publish to LinkedIn
```

---

## 📋 Workflow Steps

### 1. Google Sheets Trigger

- Watches a Google Spreadsheet
- Detects new rows automatically
- Reads the news article URL

---

### 2. Summarize News Article

Google Gemini summarizes the article into concise key points.

Example Prompt:

```
Summarize this article:
{{ $json.newsLinks }}
```

---

### 3. Generate LinkedIn Post

Gemini converts the summary into a professional LinkedIn post.

The generated post:

- Industry-focused
- Professional tone
- Includes insights
- Encourages engagement
- Ends with a Call-to-Action

---

### 4. Publish to LinkedIn

Automatically posts the generated content to your LinkedIn profile.

---

## 📁 Google Sheet Format

| newsLinks |
|-----------|
| https://example.com/article |

Simply add a new article URL into the sheet.

The workflow handles everything else automatically.

---

## ⚙️ Required Credentials

Configure the following credentials inside n8n:

- Google Sheets OAuth
- Google Gemini API
- LinkedIn OAuth

---

## 📦 Installation

### 1. Clone Repository

```bash
git clone https://github.com/yourusername/automated-social-media-content-generation.git
```

### 2. Import Workflow

- Open n8n
- Click **Import Workflow**
- Select

```
Automated Social Media Content Generation.json
```

### 3. Configure Credentials

Connect:

- Google Sheets
- Google Gemini
- LinkedIn

### 4. Activate Workflow

Turn the workflow ON.

---

## 📸 Example Workflow

```
Google Sheets
      │
      ▼
AI Summarization
      │
      ▼
AI LinkedIn Content
      │
      ▼
LinkedIn Publish
```

---

## 🎯 Use Cases

- AI News Sharing
- Company Updates
- Tech News Automation
- Startup Marketing
- Personal Branding
- Content Marketing
- Social Media Automation

---

## 📈 Benefits

- Saves time
- Consistent posting
- AI-generated professional content
- No coding required after setup
- Fully automated workflow

---

## 🔮 Future Improvements

- Twitter/X posting
- Facebook posting
- Instagram captions
- Multiple LLM support
- Image generation
- Hashtag optimization
- Scheduling posts
- Email notifications

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Shivam**

If you found this project helpful, consider giving it a ⭐ on GitHub!

```

This README is based on the uploaded workflow, which includes a Google Sheets trigger, two Google Gemini LLM steps (summarization and LinkedIn post generation), and a LinkedIn publishing node. :contentReference[oaicite:1]{index=1}
