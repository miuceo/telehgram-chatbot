# AGENTS.md — Telegram Chatbot (`telehgram-chatbot`)

Shared instructions for AI coding agents working in `miuceo/telehgram-chatbot`.

## Project Purpose & Tech Stack

Free Google Gemini-powered Telegram AI chatbot built for local Windows execution (`ishga_tushirish.bat`) and 24/7 Render deployment (`RENDER_QOLLANMA.md`), with SQLite conversation memory (`bot_memory.db`).
- **Stack:** Python 3.11+, `bot.py`, `ai_service.py`, `config.py`, `database.py`.

## Project Rules & Conventions

1. **Secrets & runtime files:** Never commit `.env` (`TELEGRAM_BOT_TOKEN`, `GEMINI_API_KEY`), `bot_memory.db*`, or `temp/` audio/image files.
2. **Windows launcher:** Keep `ishga_tushirish.bat` working for 1-click local startup.

## Current Status & Where It Left Off (2026-12-06)

- **Branch:** `main` (`0336326`, `2026-11-12`). Complete Render & Windows-ready chatbot (`QOLLANMA.md`, `RENDER_QOLLANMA.md`).
- **How to run locally:** `pip install -r requirements.txt`, copy `.env.example` to `.env`, run `python bot.py` or `ishga_tushirish.bat`.
