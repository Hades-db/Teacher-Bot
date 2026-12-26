<p align="center"><img src="banner.svg" alt="Teacher-Bot: AI tutor that explains, sets tasks and reviews your code. A cat in round glasses at a chalkboard." width="100%"></p>

# Teacher-Bot

A Telegram bot that teaches programming. Pick a topic, get a short lesson and a task, send your code and the AI mentor reviews it.

## ✨ How a lesson goes

1. **Choose one of 25 topics:** Python, JavaScript, TypeScript, SQL, React, Git, deployment and more.
2. **Read a short lesson** with one code example and a practical task.
3. **Send your answer** as a message.
4. **Get a review** and the next task on the same topic.

The mentor plays a blunt senior developer: explains with simple metaphors and can use strong language. Lessons are in Russian. The character lives in `AI_SYSTEM_PROMPT` in `app/ui_text.py`, so you can change it.

## 🚀 How to run

You need a bot token from [@BotFather](https://t.me/BotFather) and a key from [Google AI Studio](https://aistudio.google.com/apikey).

1. Get the code and install the dependencies:
   ```bash
   git clone https://github.com/Hades-db/Teacher-Bot
   cd Teacher-Bot
   pip install -r requirements.txt
   ```
2. Create a `.env` file:
   ```env
   TOKEN_TG_BOT=your_telegram_bot_token
   AI_API_KEY=your_google_ai_studio_key
   ```
3. Start the bot:
   ```bash
   python main.py
   ```

## 📂 Structure

```text
Teacher-Bot/
├── main.py                 # start
└── app/
    ├── config.py           # settings from .env
    ├── ui_text.py          # bot messages and the mentor's character
    ├── keyboards/          # menu and the list of topics
    ├── handlers/
    │   ├── commands.py     # menu and profile
    │   └── education.py    # lessons and reviews
    └── services/
        ├── ai_engine.py    # requests to Gemini
        └── web_parser.py   # topic parser, not connected yet
```

**Built with** Python, aiogram 3, aiohttp and Gemini 3.5 Flash Lite. **License:** [MPL-2.0](LICENSE).
