To effectively organize your project, you should have a clear directory structure. Here’s an example directory layout that corresponds to the services you described:

```
telegram-mini-app/
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py
│   │   ├── models.py
│   │   ├── routers/
│   │   │   ├── __init__.py
│   │   │   └── items.py
│   │   ├── schemas.py
│   │   └── database.py
│   ├── Dockerfile
│   └── requirements.txt
├── bot/
│   ├── bot.py
│   ├── Dockerfile
│   └── requirements.txt
├── frontend/
│   ├── public/
│   ├── src/
│   ├── Dockerfile
│   ├── package.json
│   ├── package-lock.json
│   └── .env
├── docker-compose.yml
└── README.md
```

### Directory Details

1. **backend/**:
   - Contains the FastAPI backend service.
   - `app/` directory holds the main application code.
   - `main.py` is the entry point for the FastAPI app.
   - `models.py` defines your data models.
   - `routers/` holds the route definitions.
   - `schemas.py` contains Pydantic models for request and response validation.
   - `database.py` handles database connections.
   - `Dockerfile` for building the backend service.
   - `requirements.txt` lists Python dependencies for the backend.

2. **bot/**:
   - Contains the Telegram bot code.
   - `bot.py` is the main script for the bot.
   - `Dockerfile` for building the bot service.
   - `requirements.txt` lists Python dependencies for the bot.

3. **frontend/**:
   - Contains the React frontend code.
   - `public/` and `src/` directories are standard for a React app.
   - `Dockerfile` for building the frontend service.
   - `package.json` and `package-lock.json` for Node.js dependencies.
   - `.env` for environment variables needed by the React app.

4. **docker-compose.yml**:
   - Defines the services and their configurations.
   - Specifies how the different containers interact with each other.

5. **README.md**:
   - Provides documentation for your project.
   - Explains how to set up and run the project.

### Example Code Snippets

**backend/app/main.py**:
```python
from fastapi import FastAPI
from .routers import items
from .database import engine, Base

app = FastAPI()

@app.on_event("startup")
async def startup():
    Base.metadata.create_all(bind=engine)

app.include_router(items.router)

@app.get("/")
def read_root():
    return {"Hello": "World"}
```

**bot/bot.py**:
```python
from telegram import Update
from telegram.ext import Updater, CommandHandler, CallbackContext

def start(update: Update, context: CallbackContext) -> None:
    update.message.reply_text('Hello!')

def main() -> None:
    updater = Updater("YOUR_TELEGRAM_TOKEN")
    dispatcher = updater.dispatcher

    dispatcher.add_handler(CommandHandler("start", start))

    updater.start_webhook(listen="0.0.0.0", port=443, url_path="YOUR_TELEGRAM_TOKEN")
    updater.bot.set_webhook("https://your_domain.com/" + "YOUR_TELEGRAM_TOKEN")

    updater.idle()

if __name__ == '__main__':
    main()
```

**frontend/src/index.js**:
```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import './index.css';
import App from './App';

ReactDOM.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
  document.getElementById('root')
);
```

### Running the Application

1. **Build and Run with Docker Compose**:
   ```sh
   docker-compose up --build
   ```

2. **Access Your Services**:
   - The frontend React app will be available on port 443.
   - The Telegram bot will listen on port 443 for webhook updates.
   - The FastAPI backend can be accessed internally by the other services.

This directory structure and setup should help keep your project organized and manageable, making it easier to develop and deploy your Telegram mini app.