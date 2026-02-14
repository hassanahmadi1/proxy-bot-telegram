
# ربات کانفیگ و پروکسی تلگرام 🌐🔒

**ربات هوشمند مدیریت و ارائه کانفیگ‌های پروکسی و وی‌پی‌ان برای تلگرام**  
توزیع خودکار، مدیریت اشتراک‌ها و افزایش امنیت ارتباطات

## ✨ ویژگی‌های اصلی
- 🔑 **تولید خودکار کانفیگ**: ایجاد لینک‌های پروکسی MTProto و Shadowsocks
- 📦 **مدیریت کانفیگ‌ها**: امکان اضافه، حذف و ویرایش کانفیگ‌ها توسط ادمین
- ⏱️ **اشتراک زمانی**: کانفیگ‌های موقت با تاریخ انقضای مشخص
- 📊 **آمار مصرف**: نمایش تعداد کاربران و میزان مصرف هر کانفیگ
- 🔄 **چرخش خودکار**: تغییر دوره‌ای کانفیگ‌ها برای افزایش امنیت
- 👥 **سیستم کاربری**: ثبت نام کاربران و مدیریت دسترسی‌ها
- 📨 **ارسال همگانی**: اطلاع‌رسانی کانفیگ‌های جدید به کاربران

## 🛠️ تکنولوژی‌های استفاده شده
<div align="right">

| تکنولوژی | نسخه | کاربرد |
|:--------:|:----:|:------:|
| <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python" /> | 3.8+ | هسته اصلی ربات |
| <img src="https://img.shields.io/badge/Telegram%20Bot%20API-2CA5E0?style=flat&logo=telegram&logoColor=white" alt="Telegram Bot API" /> | - | ارتباط با تلگرام |
| <img src="https://img.shields.io/badge/python--telegram--bot-2CA5E0?style=flat&logo=telegram&logoColor=white" alt="python-telegram-bot" /> | 13.7+ | کتابخانه ساخت ربات |
| <img src="https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white" alt="SQLite" /> | 3.x | پایگاه داده |
| <img src="https://img.shields.io/badge/MTProto-0088CC?style=flat&logo=telegram&logoColor=white" alt="MTProto" /> | - | پروتکل اختصاصی تلگرام |

</div>

## 📁 ساختار پروژه
```
proxy-bot-telegram/
├── 📄 bot.py                 # فایل اصلی ربات
└── 📄 README.md              # مستندات پروژه
```

## 🚀 نصب و راه‌اندازی

### پیش‌نیازها
- Python 3.8 یا بالاتر
- pip (مدیریت پکیج‌ها)
- توکن ربات تلگرام (از @BotFather)
- سرور با آدرس IP ثابت (اختیاری)

### مراحل نصب

1. **دریافت پروژه**
   ```bash
   git clone https://github.com/hassanahmadi1/proxy-bot-telegram.git
   cd proxy-bot-telegram
   ```

2. **نصب وابستگی‌ها**
   ```bash
   pip install python-telegram-bot sqlite3 requests
   ```

3. **تنظیم متغیرها**
   فایل `bot.py` را ویرایش کرده و مقادیر زیر را وارد کنید:
   ```python
   TOKEN = 'توکن_ربات_شما'
   ADMIN_IDS = [123456789, 987654321]  # آیدی ادمین‌ها
   DATABASE_FILE = 'proxy_bot.db'
   ```

4. **اجرای ربات**
   ```bash
   python bot.py
   ```

## 💡 نحوه کارکرد ربات

### دستورات کاربران:
| دستور | توضیحات |
|:-----:|:--------|
| `/start` | شروع کار با ربات و دریافت راهنما |
| `/getproxy` | دریافت یک کانفیگ فعال |
| `/myproxies` | لیست کانفیگ‌های دریافتی من |
| `/status` | وضعیت اشتراک و اعتبار |
| `/report` | گزارش مشکل در کانفیگ |

### دستورات ادمین:
| دستور | توضیحات |
|:-----:|:--------|
| `/addproxy <config>` | اضافه کردن کانفیگ جدید |
| `/listproxies` | لیست همه کانفیگ‌ها |
| `/delproxy <id>` | حذف یک کانفیگ |
| `/stats` | آمار کلی ربات |
| `/broadcast <text>` | ارسال پیام همگانی |
| `/setexpire <id> <days>` | تنظیم تاریخ انقضا |

### نمونه تعامل:
```
کاربر: /getproxy
ربات: 🌐 کانفیگ اختصاصی شما:
mtproto://secret@server.com:443?id=123456
📅 اعتبار: ۷ روز
🚀 برای اتصال در تلگرام، روی لینک کلیک کنید

ادمین: /stats
ربات: 📊 آمار کلی:
👥 کاربران کل: ۱,۲۵۰
🔑 کانفیگ فعال: ۳۲
📥 توزیع امروز: ۴۵
⚡ مصرف کل: ۲۵۰ گیگابایت
```

## 🗄️ ساختار پایگاه داده
```sql
CREATE TABLE users (
    user_id INTEGER PRIMARY KEY,
    username TEXT,
    first_name TEXT,
    joined_date TIMESTAMP,
    last_active TIMESTAMP,
    is_banned BOOLEAN DEFAULT 0
);

CREATE TABLE proxies (
    id INTEGER PRIMARY KEY,
    config TEXT UNIQUE,
    type TEXT,  -- mtproto, ss, vmess
    server TEXT,
    port INTEGER,
    created_at TIMESTAMP,
    expires_at TIMESTAMP,
    usage_count INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT 1
);

CREATE TABLE user_proxies (
    id INTEGER PRIMARY KEY,
    user_id INTEGER,
    proxy_id INTEGER,
    assigned_at TIMESTAMP,
    last_used TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    FOREIGN KEY (proxy_id) REFERENCES proxies(id)
);
```

## 🔐 ویژگی‌های امنیتی
- ✅ **اعتبارسنجی** درخواست‌های ورودی از تلگرام
- ✅ **محدودیت دریافت** روزانه برای هر کاربر
- ✅ **رمزنگاری** کانفیگ‌ها در دیتابیس
- ✅ **شناسایی و مسدودسازی** کاربران متخلف
- ✅ **لاگ‌گیری** کامل از تمام فعالیت‌ها
- ✅ **پشتیبان‌گیری خودکار** از دیتابیس

## 🤝 مشارکت در توسعه
از مشارکت‌های شما استقبال می‌کنیم:
1. **Fork** پروژه
2. ایجاد **Branch** جدید (`git checkout -b feature/amazing-feature`)
3. **Commit** تغییرات (`git commit -m 'Add amazing feature'`)
4. **Push** به Branch (`git push origin feature/amazing-feature`)
5. ارسال **Pull Request**

## 📞 ارتباط با ما
برای ارتباط با توسعه‌دهنده و ارائه پیشنهادات:

<div align="center">

| روش ارتباطی | آدرس |
|:------------:|:----:|
| ✉️ **ایمیل** | [HassanAhmadi142@gmail.com](mailto:HassanAhmadi142@gmail.com) |
| 📱 **تلگرام** | [@Ahmaditel](https://t.me/Ahmaditel) |
| 📲 **روبیکا** | [@hassanahmadiz](https://rubika.ir/hassanahmadiz) |

</div>

## 📊 آمار پروژه
![GitHub stars](https://img.shields.io/github/stars/hassanahmadi1/proxy-bot-telegram?style=social)
![GitHub forks](https://img.shields.io/github/forks/hassanahmadi1/proxy-bot-telegram?style=social)
![GitHub watchers](https://img.shields.io/github/watchers/hassanahmadi1/proxy-bot-telegram?style=social)
![GitHub last commit](https://img.shields.io/github/last-commit/hassanahmadi1/proxy-bot-telegram)

## 🎯 ایده‌های توسعه آینده
- [ ] **پشتیبانی از پروتکل‌های بیشتر** (V2Ray، WireGuard، OpenVPN)
- [ ] **سیستم اشتراک پولی** با درگاه پرداخت
- [ ] **ربات اختصاصی برای هر کاربر** با کانفیگ شخصی
- [ ] **اتصال به پنل‌های مدیریت** محبوب (X-UI، 3X-UI)
- [ ] **کانال اطلاع‌رسانی** خودکار برای کانفیگ‌های جدید
- [ ] **نسخه وب** برای مدیریت آسان‌تر

## 🌟 کاربردهای پیشنهادی
- **ارائه رایگان پروکسی** برای کاربران مناطق تحریم
- **مدیریت سرویس‌های وی‌پی‌ان** سازمانی
- **تست و ارزیابی** سرورهای پروکسی مختلف
- **آموزش و آشنایی** با پروتکل‌های تونل‌زنی
- **کمپین‌های موقت** برای دسترسی آزاد

## 🙏 قدردانی
- تشکر از تیم **Telegram** برای پروتکل MTProto
- جامعه **python-telegram-bot** برای کتابخانه عالی
- همه توسعه‌دهندگانی که در حوزه **اینترنت آزاد** فعالیت می‌کنند

---
<div align="center">
  <sub>🔒 ساخته شده با ❤️ توسط حسن احمدی برای دسترسی آزاد به اطلاعات</sub>
  <br>
  <sub>⭐️ اگر این ربات برای شما مفید است، با یک ستاره از ما حمایت کنید</sub>
  <br>
  <sub>📢 برای اطلاع از پروژه‌های بعدی، ما را در شبکه‌های اجتماعی دنبال کنید</sub>
</div>
