# Зимний Telegram-бот (один файл)

Вся логика бота находится в `main.py`.

## Установка

1. Установите Python 3.10+.
2. Выполните: `pip install -r requirements.txt`
3. Создайте `.env` на основе `.env.example` и укажите `BOT_TOKEN` и `OWNER_ID`.
4. Запустите: `python main.py`

При первом запуске база `data.db` создаётся автоматически.

`assets/winter_banner.png` — баннер главного меню, `badwords.txt` — список слов для фильтра.
