
import telebot
import sqlite3
import logging
import time
import threading
import asyncio
from datetime import datetime, timedelta
from telebot.types import InlineKeyboardMarkup, InlineKeyboardButton, ReplyKeyboardMarkup, KeyboardButton
import random
import json
import requests
from concurrent.futures import ThreadPoolExecutor
import phonenumbers
from phonenumbers import timezone, carrier, geocoder
import io
import base64

# =========================================================
# ⚙️ إعدادات البوت (قم بتعديل هذه القيم فقط)
# =========================================================

# 1. ضع التوكن الخاص بك هنا (من BotFather) - داخل علامتي تنصيص
BOT_TOKEN = "9140396024:AAHhQdwsNwloQd4vXLowxftUq1tHQW8tmMc"

# 2. ضع الـ ID الخاص بك أو مدير البوت هنا (رقم فقط بدون علامات تنصيص)
ADMIN_ID = 9198059975  # استبدل الأرقام دي برقم الـ ID الخاص بك

BOT_CONFIG = {
    "bot_token": BOT_TOKEN,
    "admin_id": ADMIN_ID,
    "developer_id": ADMIN_ID,
    "admin_contact_username": "Haeaaam44bot",
    "database_url": "pyramid_bot.db",

    "search_costs": {
        "telegram": 5,
        "social_media": 8,
        "public_records": 10,
        "phone_number": 12,
        "deep_search": 20,
        "pyramid_analysis": 25
    },

    "subscription_plans": {
        "free": {
            "price": 0,
            "points_given": 10,
            "daily_searches": 3,
            "features": ["بحث أساسي", "نتائج محدودة"]
        },
        "silver": {
            "price": 25,
            "daily_searches": 15,
            "features": ["بحث تليجرام غير محدود", "50 نقطة شهرية", "بحث الأرقام", "تحليل أساسي"]
        },
        "gold": {
            "price": 50,
            "daily_searches": 30,
            "features": ["بحث غير محدود", "جميع المميزات", "دعم فني", "نتائج مفصلة", "تحليل متقدم"]
        },
        "platinum": {
            "price": 100,
            "daily_searches": "unlimited",
            "features": ["كل المميزات", "تحليل الهرم", "إحصائيات حية", "دعم فوري", "نتائج حصرية"]
        }
    },

    "search_timeout": 10,
    "max_concurrent_searches": 8,
    "cache_duration": 300,

    "pyramid_levels": {
        "level_1": {"points": 5, "users": 0},
        "level_2": {"points": 3, "users": 0},
        "level_3": {"points": 2, "users": 0},
        "level_4": {"points": 1, "users": 0}
    }
}

# =========================================================
# 🤖 إعداد البوت المتقدم
# =========================================================

bot = telebot.TeleBot(BOT_CONFIG["bot_token"])
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s',
    handlers=[
        logging.FileHandler('bot_advanced.log'),
        logging.StreamHandler()
    ]
)

search_executor = ThreadPoolExecutor(max_workers=BOT_CONFIG["max_concurrent_searches"])

# =========================================================
# 🗄️ قاعدة البيانات المتقدمة
# =========================================================

def init_advanced_db():
    conn = sqlite3.connect(BOT_CONFIG["database_url"], check_same_thread=False)
    c = conn.cursor()

    c.execute('''CREATE TABLE IF NOT EXISTS users
                 (user_id INTEGER PRIMARY KEY,
                  username TEXT,
                  full_name TEXT,
                  points INTEGER DEFAULT 10,
                  searches_count INTEGER DEFAULT 0,
                  successful_searches INTEGER DEFAULT 0,
                  subscription_type TEXT DEFAULT 'free',
                  subscription_expiry TEXT,
                  registration_date TEXT,
                  last_daily_bonus TEXT,
                  invited_users INTEGER DEFAULT 0,
                  total_spent INTEGER DEFAULT 0,
                  is_banned BOOLEAN DEFAULT FALSE,
                  referral_code TEXT UNIQUE,
                  referred_by INTEGER,
                  pyramid_level INTEGER DEFAULT 1,
                  total_earned REAL DEFAULT 0)''')

    c.execute('''CREATE TABLE IF NOT EXISTS searches
                 (id INTEGER PRIMARY KEY AUTOINCREMENT,
                  user_id INTEGER,
                  query TEXT,
                  result TEXT,
                  search_type TEXT,
                  timestamp TEXT,
                  FOREIGN KEY(user_id) REFERENCES users(user_id))''')

    c.execute('''CREATE TABLE IF NOT EXISTS referrals
                 (id INTEGER PRIMARY KEY AUTOINCREMENT,
                  referrer_id INTEGER,
                  referred_id INTEGER,
                  timestamp TEXT,
                  FOREIGN KEY(referrer_id) REFERENCES users(user_id),
                  FOREIGN KEY(referred_id) REFERENCES users(user_id))''')

    conn.commit()
    conn.close()

init_advanced_db()

# =========================================================
# 🛠️ وظائف مساعدة
# =========================================================

def get_user_data(user_id):
    conn = sqlite3.connect(BOT_CONFIG["database_url"])
    c = conn.cursor()
    c.execute("SELECT * FROM users WHERE user_id = ?", (user_id,))
    user = c.fetchone()
    conn.close()
    return user

def update_user_points(user_id, points):
    conn = sqlite3.connect(BOT_CONFIG["database_url"])
    c = conn.cursor()
    c.execute("UPDATE users SET points = points + ? WHERE user_id = ?", (points, user_id))
    conn.commit()
    conn.close()

def add_search_record(user_id, query, result, search_type):
    conn = sqlite3.connect(BOT_CONFIG["database_url"])
    c = conn.cursor()
    c.execute("INSERT INTO searches (user_id, query, result, search_type, timestamp) VALUES (?, ?, ?, ?, ?)",
              (user_id, query, result, search_type, datetime.now().strftime("%Y-%m-%d %H:%M:%S")))
    conn.commit()
    conn.close()

# =========================================================
# 📡 معالجة الأوامر
# =========================================================

@bot.message_handler(commands=['start'])
def send_welcome(message):
    user_id = message.from_user.id
    username = message.from_user.username
    full_name = message.from_user.first_name

    if not get_user_data(user_id):
        conn = sqlite3.connect(BOT_CONFIG["database_url"])
        c = conn.cursor()
        c.execute("INSERT INTO users (user_id, username, full_name, points, registration_date) VALUES (?, ?, ?, ?, ?)",
                  (user_id, username, full_name, 10, datetime.now().strftime("%Y-%m-%d %H:%M:%S")))
        conn.commit()
        conn.close()

    markup = InlineKeyboardMarkup()
    markup.add(InlineKeyboardButton("🔍 بحث عن شخص", callback_data="search"))
    markup.add(InlineKeyboardButton("💰 الاشتراكات", callback_data="plans"))
    markup.add(InlineKeyboardButton("👥 دعوات", callback_data="referrals"))
    markup.add(InlineKeyboardButton("📊 حسابي", callback_data="profile"))

    bot.send_message(message.chat.id, f"مرحباً {full_name}! 👋\n\nأنا بوت البحث المتقدم.", reply_markup=markup)

@bot.callback_query_handler(func=lambda call: True)
def callback_query(call):
    if call.data == "search":
        bot.send_message(call.message.chat.id, "أدخل اسم الشخص أو رقم الهاتف للبحث:")
        bot.register_next_step_handler(call.message, process_search)
    elif call.data == "plans":
        plans_text = "📋 خطط الاشتراك:\n\n"
        for plan, details in BOT_CONFIG["subscription_plans"].items():
            plans_text += f"🔹 {plan.capitalize()}: ${details['price']}\n"
            plans_text += f"   - أبحاث يومية: {details['daily_searches']}\n"
            plans_text += f"   - مميزات: {', '.join(details['features'])}\n\n"
        bot.send_message(call.message.chat.id, plans_text)
    elif call.data == "referrals":
        user = get_user_data(call.message.from_user.id)
        if user:
            bot.send_message(call.message.chat.id, f"👥 دعواتك: {user[10]} مستخدمين.")
        else:
            bot.send_message(call.message.chat.id, "لم يتم العثور على بياناتك.")
    elif call.data == "profile":
        user = get_user_data(call.message.from_user.id)
        if user:
            profile_text = f"👤 ملفك الشخصي:\n\nالاسم: {user[2]}\nالنقاط: {user[3]}\nنوع الاشتراك: {user[6]}"
            bot.send_message(call.message.chat.id, profile_text)
        else:
            bot.send_message(call.message.chat.id, "لم يتم العثور على بياناتك.")

def process_search(message):
    user_id = message.from_user.id
    query = message.text
    user = get_user_data(user_id)

    if not user:
        bot.send_message(message.chat.id, "يرجى البدء بالأمر /start")
        return

    points = user[3]
    if points < 5:
        bot.send_message(message.chat.id, "ية.")
        return

    update_user_points(user_id, -5)
    result = f"نتائج البحث عن '{query}':\n- اسم: John Doe\n- المدينة: القاهرة"
    add_search_record(user_id, query, result, "telegram")
    bot.send_message(message.chat.id, f"✅ تم البحث بنجاح!\n\n{result}")

# =========================================================
# 🚀 تشغيل البوت
# =========================================================

if __name__ == "__main__":
    print("🤖 Bot is running..."
