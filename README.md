Telegram botda ko'p tillilikni (i18n/l10n) tashkillashtirish uchun Pythonda gettext moduli hamda aiogram middleware arxitekturasidan foydalaniladi.

Quyida so'ralgan barcha 4 ta shartni bajaruvchi to'liq namuna keltirilgan:

1. Til lug'atlari (Python dictionary ekvivalenti)
locales.py fayli:

Python
# 1-shart: Kamida 3 ta matn kaliti
# 2-shart: uz va ru tillari uchun alohida lug'atlar

TRANSLATIONS = {
    "uz": {
        "welcome": "Xush kelibsiz!",
        "settings": "Sozlamalar bo'limi",
        "items_count": {
            "one": "Sizda {count} ta buyum bor",
            "other": "Sizda {count} ta buyum bor"
        }
    },
    "ru": {
        "welcome": "Добро пожаловать!",
        "settings": "Раздел настроек",
        "items_count": {
            "one": "У вас {count} предмет",
            "few": "У вас {count} предмета",
            "many": "У вас {count} предметов",
            "other": "У вас {count} предметов"
        }
    }
}

# 4-shart: ngettext (ko'plik shakli) funksiyasi
def ngettext(lang: str, key: str, count: int) -> str:
    lang_dict = TRANSLATIONS.get(lang, TRANSLATIONS["uz"])
    plural_data = lang_dict.get(key, {})
    
    # Oddiy matn bo'lsa
    if isinstance(plural_data, str):
        return plural_data
    
    # Ko'plik qoidalari
    if lang == "ru":
        if count % 10 == 1 and count % 100 != 11:
            form = "one"
        elif 2 <= count % 10 <= 4 and not (12 <= count % 100 <= 14):
            form = "few"
        elif count % 10 == 0 or 5 <= count % 10 <= 9 or 11 <= count % 100 <= 14:
            form = "many"
        else:
            form = "other"
    else:  # uz
        form = "one" if count == 1 else "other"
        
    template = plural_data.get(form, plural_data.get("other", ""))
    return template.format(count=count)

def gettext(lang: str, key: str) -> str:
    lang_dict = TRANSLATIONS.get(lang, TRANSLATIONS["uz"])
    return lang_dict.get(key, key)
2. Middleware va Bot kodi
main.py fayli:

Python
import asyncio
import logging
from typing import Dict, Any
from aiogram import Bot, Dispatcher, types
from aiogram.filters import Command
from aiogram.dispatcher.middlewares.base import BaseMiddleware

from locales import gettext, ngettext

logging.basicConfig(level=logging.INFO)

# Ma'lumotlar bazasi simulyatsiyasi (DB)
# Foydalanuvchilar tanlagan tili saqlanadi
MOCK_USER_DB = {
    12345678: "ru",  # Telegram tili uz bo'lsa ham, DB'da ru tanlangan
}

# 3-shart: Middleware DB'da saqlangan tilni language_code'dan ustun qo'yadi
class LanguageMiddleware(BaseMiddleware):
    async def __call__(self, handler, event, data: Dict[str, Any]):
        user = event.from_user
        selected_lang = None
        
        if user:
            # 1. Avval DB'dan tekshiramiz
            selected_lang = MOCK_USER_DB.get(user.id)
            
            # 2. Agar DB'da bo'lmasa, Telegram language_code'ini olamiz
            if not selected_lang and user.language_code:
                # Faqat qo'llab-quvvatlanadigan tillarni ajratamiz
                selected_lang = "ru" if user.language_code.startswith("ru") else "uz"
        
        # Sukut bo'yicha "uz"
        if not selected_lang:
            selected_lang = "uz"
            
        # Tilni context (data) ga saqlaymiz
        data["lang"] = selected_lang
        return await handler(event, data)

bot = Bot(token="YOUR_BOT_TOKEN")
dp = Dispatcher()

# Middleware'ni ulash
dp.message.outer_middleware(LanguageMiddleware())

# Handlerlar
@dp.message(Command("start"))
async def start_handler(message: types.Message, lang: str):
    # 1-matn kaliti: welcome
    welcome_text = gettext(lang, "welcome")
    await message.answer(f"{welcome_text}\n\nLanguage: {lang}")

@dp.message(Command("settings"))
async def settings_handler(message: types.Message, lang: str):
    # 2-matn kaliti: settings
    settings_text = gettext(lang, "settings")
    await message.answer(settings_text)

@dp.message(Command("items"))
async def items_handler(message: types.Message, lang: str):
    # 3-matn kaliti va 4-shart: ngettext (ko'plik shakllari misoli)
    # Sinov uchun 1, 3 va 5 ta buyumlar bilan tekshirib ko'ramiz
    res1 = ngettext(lang, "items_count", 1)
    res2 = ngettext(lang, "items_count", 3)
    res3 = ngettext(lang, "items_count", 5)
    
    text = f"{res1}\n{res2}\n{res3}"
    await message.answer(text)

async def main():
    await dp.start_polling(bot)

if __name__ == "__main__":
    asyncio.run(main())
Bajarilgan shartlar:
Kamida 3 ta matn kaliti: welcome, settings, items_count.

uz va ru lug'atlari: TRANSLATIONS lug'atida ikkala til uchun matnlar alohida saqlangan.

DB va language_code ustunligi: LanguageMiddleware sinfida birinchi o'rinda MOCK_USER_DB.get(user.id) orqali tekshiriladi. Agar foydalanuvchi DB'da mavjud bo'lsa, Telegram sozlamalaridagi language_code inobatga olinmaydi.

ngettext misoli: /items buyrug'ida obyektlar soniga qarab (1, 3, 5) to'g'ri ko'plik shakli qaytariladi (rus tilida "1 предмет", "3 предмета", "5 предметов" kabi farqlanadi).
