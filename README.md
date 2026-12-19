# SartaWeb

Sartaroshxonalar va mijozlar uchun Django asosida yaratilgan veb-ilova (PWA).

## Asosiy imkoniyatlar

- **Ikki kabinet:** Sartarosh (buyurtmalar, mijozlar, qarzlar, statistika) va Mijoz (sartaroshxona tanlash, vaqt band qilish).
- **Kirish tizimi:** Email/parol va Google OAuth (`django-allauth`).
- **Oylik obuna:** Chek yuklash, Telegram bot orqali xabarnoma yuborish va admin paneldan tasdiqlash.
- **Baholar va izohlar:** Sartaroshlarga 1–5 yulduzli baho berish va umumiy izohlar sahifasi (`/izohlar/`).
- **AI maslahatchi (`/mijoz/ai/`):** Google Gemini API yordamida soch turmagi bo‘yicha maslahat va rasm generatsiyasi.
- **PWA:** Telefon ekraniga ilova sifatida o‘rnatish (`/ilova/`).

## Mahalliy ishga tushirish

1. Repozitoriyni klonlang va papkaga kiring:
   ```bash
   git clone <REPO_URL>
   cd sartaweb
   ```

2. Virtual muhit yarating va kutubxonalarni o‘rnating:
   ```bash
   python -m venv .venv
   # Windows:
   .venv\Scripts\activate
   # Linux / macOS:
   source .venv/bin/activate

   pip install -r requirements.txt
   ```

3. `.env` faylini yarating:
   ```bash
   cp .env.example .env
   ```
   `.env` faylini ochib, `GEMINI_API_KEY` va kerakli boshqa kalitlarni kiriting.

4. Ma’lumotlar bazasini sozlang va serverni ishga tushiring:
   ```bash
   python manage.py migrate
   python manage.py createsuperuser
   python manage.py runserver
   ```

5. Testlarni tekshirish:
   ```bash
   python manage.py test apps
   ```

## Muhim muhit o‘zgaruvchilari (`.env`)

| O‘zgaruvchi | Vazifasi |
|---|---|
| `DJANGO_SECRET_KEY` | Django xavfsizlik kaliti (serverda majburiy) |
| `DJANGO_DEBUG` | Mahalliy sinovda `1`, serverda `0` |
| `DJANGO_ALLOWED_HOSTS` | Ruxsat etilgan domenlar (vergul bilan) |
| `GEMINI_API_KEY` | Google AI Studio Gemini API kaliti |
| `AI_MODEL` | Matnli AI model nomi |
| `AI_IMAGE_MODEL` | Rasm yaratuvchi AI model nomi |
| `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` | Google orqali kirish uchun (ixtiyoriy) |
| `TELEGRAM_BOT_TOKEN` / `TELEGRAM_CHAT_IDS` | Obuna cheklarini Telegramga yuborish uchun (ixtiyoriy) |

## Xavfsizlik eslatmasi

`.env`, `db.sqlite3`, `media/` va `private_media/` fayllari `.gitignore` orqali chiqarib tashlangan — ularni hech qachon GitHub'ga yuklamang. Serverga (masalan, PythonAnywhere) joylash bo‘yicha batafsil qadamlar `QOLLANMA.txt` faylida keltirilgan.
