
import os
import telebot

TOKEN = os.getenv("BOT_TOKEN")

if not TOKEN:
    raise ValueError("BOT_TOKEN не настроен")

bot = telebot.TeleBot(TOKEN)

@bot.message_handler(commands=["start"])
def start(message):
    keyboard = telebot.types.ReplyKeyboardMarkup(
        resize_keyboard=True
    )

    keyboard.row("📊 Обучение", "💱 Валютные пары")
    keyboard.row("📚 Индикаторы", "ℹ️ О боте")

    bot.send_message(
        message.chat.id,
        "📊 POCKET SIGNALS\n\nДобро пожаловать!\nВыбери раздел:",
        reply_markup=keyboard
    )

@bot.message_handler(func=lambda message: True)
def menu(message):
    answers = {
        "📊 Обучение": "Здесь будут уроки по анализу рынка.",
        "💱 Валютные пары": "EUR/USD\nGBP/USD\nUSD/JPY\nAUD/USD",
        "📚 Индикаторы": "RSI, MACD и скользящие средние.",
        "ℹ️ О боте": "POCKET SIGNALS — учебный бот."
    }

    bot.send_message(
        message.chat.id,
        answers.get(message.text, "Нажми /start для открытия меню.")
    )

bot.infinity_polling()
