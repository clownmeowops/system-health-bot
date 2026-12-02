# CPU Monitor Bot

A lightweight Telegram bot that monitors CPU load and sends alerts, packaged with Docker and a GitHub Actions CI/CD pipeline.

## Setup

Create a `.env` file in the project root:
```
BOT_TOKEN=your_telegram_bot_token
CHAT_ID=your_chat_id
```

## Run with Docker

```bash
docker-compose up -d
```

## Stack

- Python
- Docker
- GitHub Actions (CI/CD)
