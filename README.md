import telebot
import os

# ⛔ IMPORTANT: set your token safely in Replit Secrets as BOT_TOKEN
BOT_TOKEN = os.getenv("BOT_TOKEN")
if not BOT_TOKEN:
    raise ValueError("❌ Please set BOT_TOKEN in Replit Secrets before running!")

bot = telebot.TeleBot(BOT_TOKEN)

# Links
AFFILIATES = [
    ("Jet4Bet", "https://jet4bet.live?ref_code=HiKYZQAb50"),
    ("Wild Fortune", "https://www.wildfortune6.io/register?ref_code=OJae6337Iv9")
]
PAYPAL = "https://paypal.me/chuckzcasino"

# Start command
@bot.message_handler(commands=['start', 'help'])
def send_welcome(message):
    bot.reply_to(
        message,
        "🎰 Welcome to CW Mastermind — ChuckzCasino!\n\n"
        "Tap a link below to explore our offers:\n"
        + "\n".join([f"{name}: {url}" for name, url in AFFILIATES]) +
        f"\n\nSupport 💵 {PAYPAL}"
    )

# Respond to all other messages
@bot.message_handler(func=lambda message: True)
def echo_all(message):
    bot.reply_to(
        message,
        "💡 Type /start to get the latest casino links and rewards!"
    )

# Auto-run
print("🤖 CW Mastermind Telegram Bot is running...")
bot.infinity_polling()import threading
import subprocess

# Run Flask web server
def run_web():
    subprocess.run(["python3", "main.py"])

# Run Telegram bot
def run_bot():
    subprocess.run(["python3", "bot.py"])

# Start both
threading.Thread(target=run_web).start()
threading.Thread(target=run_bot).start()python3 run_all.py