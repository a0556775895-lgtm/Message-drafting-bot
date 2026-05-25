# Hebrew Text Refining Bot with Sentiment Analysis 🤖💬

A conversational chatbot in Hebrew powered by **Google Gemini API** that:
- ✨ Refines and improves Hebrew text messages  
- 📊 Analyzes sentiment (feeling) of conversations
- 💾 Saves conversations to JSON files
- 📈 Visualizes sentiment trends over time

## Features

### Text Refinement
The bot acts as a Hebrew language expert, offering two versions for every response:
- **Short option**: Concise, witty, precise with 1-2 emojis
- **Long option**: Detailed, warm, comprehensive with opening, closing, and multiple emojis

### Sentiment Analysis  
Tracks the emotional tone of both user and bot messages using a Hebrew sentiment dictionary with 40+ key words.

### Conversation Management
- Interactive chat loop
- Auto-generates conversation names using Gemini
- Saves full history with timestamps to JSON
- Fallback naming if API fails

## Setup

### Requirements
- Python 3.8+
- Google Gemini API key

### Installation

1. **Clone or extract the project:**
```bash
cd Ayala_Zaks_Hebrew_Bot
```

2. **Set up environment variables:**
```bash
# Copy the example file to create your own .env file
cp .env.example .env
```

3. **Add your API key to `.env`:**
```
GEMINI_API_KEY=your_actual_api_key_here
```

4. **Install dependencies:**
```bash
pip install -r requirements.txt
```

## Usage

Run the notebook in Jupyter or VS Code:
```bash
# The notebook contains two main cells:
# 1. bot = myBot(); bot.conversation()  - Start interactive chat
# 2. bot.show_sentiment()               - Display sentiment graphs
```

### Example Conversation
```
User: "אני כל כך שמח עכשיו! 🎉"
Bot: [offers two refined versions with sentiment analysis]

User: "ביי"  [triggers end_words]
→ Conversation saved to JSON file
```

## File Structure

```
Ayala_Zaks_Hebrew_Bot/
├── Ayala_Zaks_my_final_project.ipynb  # Main notebook
├── README.md                            # This file
├── requirements.txt                     # Python dependencies
├── .env.example                         # Example environment variables
├── .env                                 # Your actual API key (gitignored)
├── .gitignore                           # Git ignore rules
└── *.JSON                               # Generated conversation files (gitignored)
```

## Security Notes

⚠️ **Never commit your API key!**
- Create a `.env` file from `.env.example` and add your API key there
- The `.env` file is in `.gitignore` and won't be uploaded
- The notebook automatically loads the API key from your `.env` file

## Key Classes

### `helper`
Simple wrapper for text messages

### `myBot`
Main bot class with:
- `conversation()` - Manages chat loop
- `save2JSON()` - Persists conversation
- `calculate_sentiment()` - Scores text sentiment
- `show_sentiment()` - Displays graphs

## Sentiment Visualization

The bot generates two graphs:
1. **Line chart**: Sentiment over conversation time
2. **Bar chart**: Average sentiment score comparison

## API Integration

Uses **Google Gemini Flash** (`gemini-flash-latest`) model for:
- Text refinement and rephrasing
- Smart conversation name generation

## Notes

- Conversations end with: "ביי", "להתראות", "סיימתי", "תודה ושלום", "סוף", "סיום", "זהו", "לסיים"
- Sentiment dictionary covers common Hebrew positive/negative words
- API key required - get one from [Google AI Studio](https://aistudio.google.com/apikey)

---

**Made by Ayala Zaks** ✨
