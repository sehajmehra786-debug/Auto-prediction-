import telebot
import schedule
import time
from datetime import datetime

BOT_TOKEN = "7331371129:AAGosM_kufD7pQkD1aE5XxRSVQwNGkfedQM"  # yaha apna BotFather ka token daalo
CHANNEL_ID = "[@your_channel_username](https://t.me/NumberSureshotsWingo)"  # apne channel ka username ya chat id

bot = telebot.TeleBot(7331371129:AAGosM_kufD7pQkD1aE5XxRSVQwNGkfedQM

# Prediction cycle
colors = ["🔴 RED", "🟢 GREEN", "🔴 RED", "🟢 GREEN", "🟣 VIOLET"]
index = 0

def send_prediction():
    global index
    prediction = colors[index % len(colors)]
    bot.send_message(CHANNEL_ID, f"🎯 Today’s Prediction: {prediction}")
    index += 1

# Fixed timings (IST)
schedule.every().day.at("10:00").do(send_prediction)
schedule.every().day.at("12:00").do(send_prediction)
schedule.every().day.at("13:30").do(send_prediction)
schedule.every().day.at("18:00").do(send_prediction)
schedule.every().day.at("21:00").do(send_prediction)

# Loop
while True:
    schedule.run_pending()
    time.sleep(1)
