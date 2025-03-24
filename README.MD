```markdown
# Telegram Analytics Toolkit 🚀

**Сбор статистики Telegram-каналов с экспортом в Google Sheets и Streamlit-дашбордом**

[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B-blue)](https://python.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green)](LICENSE)


## 🔥 Возможности

- **Автоматический сбор метрик**  
  Подписчики, просмотры, реакции, ER/ERR, топ постов.
- **Гибкие периоды анализа**  
  За последние N дней, произвольный диапазон или месяц.
- **Интеграции**  
  - Экспорт в Google Sheets 📊  
  - Веб-дашборд в Streamlit 🖥️  
  - Поддержка TGStat API (исторические данные) ⏳
- **Логирование**  
  Детальные логи с ротацией и фильтрацией по уровню.

## 🛠️ Быстрый старт

### 1. Установка
```bash
git clone https://github.com/yourusername/telegram-analytics.git
cd telegram-analytics
pip install -r requirements.txt
```

### 2. Настройка
1. **Telegram API**  
   Получите `API_ID` и `API_HASH` на [my.telegram.org](https://my.telegram.org/).

2. **Google Sheets**  
   - Создайте сервисный аккаунт в [Google Cloud Console](https://console.cloud.google.com/)  
   - Скачайте `credentials.json` → разместите в корне проекта  
   - Делитесь таблицей с email из `credentials.json`

3. **Настройте `.env`**  
   ```ini
   API_ID=your_telegram_api_id
   API_HASH=your_telegram_api_hash
   PHONE_NUMBER=your_phone_number
   SPREADSHEET_ID=your_spreadsheet_id
   TGSTAT_API_KEY=your_tgstat_api_key
   ```

### 3. Запуск
**Режим 1: Основной скрипт (Google Sheets)**  
```bash
python main.py
```

**Режим 2: Веб-интерфейс (Streamlit)**  
```bash
streamlit run app.py
```

**Режим 3: Ежедневный сбор (CRON)**  
```bash
# Пример для Linux
0 0 * * * /usr/bin/python3 /path/to/main.py --daily
```

## 📂 Структура проекта
```
telegram-analytics/
├── app.py                # Streamlit-интерфейс
├── main.py               # Основной скрипт
├── metrics_calculator.py # Логика расчёта метрик
├── google_sheets.py      # Работа с Google API
├── telegram_utils.py     # Авторизация в Telegram
├── channels.txt          # Список отслеживаемых каналов
└── logs/                 # Директория с логами (автосоздаётся)
```

## 🌟 Примеры использования


### Экспорт в CSV
```python
# В Streamlit-интерфейсе:
[📤 Экспорт данных] → Скачать CSV
```

## 🚨 Поиск неисправностей

**Проблема:** Ошибка авторизации в Telegram  
**Решение:**  
- Убедитесь, что `PHONE_NUMBER` в `.env` корректный  
- Проверьте интернет-соединение  
- Посмотрите логи: `tail -n 50 logs/app.log`

**Проблема:** Нет доступа к Google Sheets  
**Решение:**  
- Убедитесь, что сервисный аккаунт добавлен в редакторы таблицы  
- Проверьте путь к `credentials.json` в `.env`

---

**Автор:** Егор Матафонов | [Контакты](https://t.me/Phand0u)  
**Версия:** 4.0 | Обновлено: 23 марта 2025
```
