Aiogram 3.x freymvorkida Outer Middleware va Inner Middleware xabarlarni qayta ishlash zanjirining (pipeline) turli bosqichlarida joylashgan.

Fikrni asoslash uchun:

Outer Middleware – router yoki filtr xabarni qabul qilishidan oldin ishlaydi. Shuning uchun filtrga mos kelmagan (hech qanday handler ushlamagan) xabarlarda ham ishga tushadi.

Inner Middleware – xabar barcha filtrlardan o'tib, mos handler topilgandan keyin va handler bajarilishidan oldin ishlaydi.

Ushbu farqni isbotlovchi namuna:

Python
import logging
import asyncio
from aiogram import Bot, Dispatcher, types
from aiogram.filters import Command
from aiogram.dispatcher.middlewares.base import BaseMiddleware

logging.basicConfig(level=logging.INFO)

# 1. Outer Middleware
class TestOuterMiddleware(BaseMiddleware):
    async def __call__(self, handler, event, data):
        print("\n🟢 [OUTER MIDDLEWARE] Xabar keldi (filtrdan oldin)")
        return await handler(event, data)

# 2. Inner Middleware
class TestInnerMiddleware(BaseMiddleware):
    async def __call__(self, handler, event, data):
        print("🔵 [INNER MIDDLEWARE] Handler topildi, ishga tushmoqda")
        return await handler(event, data)

bot = Bot(token="YOUR_BOT_TOKEN")
dp = Dispatcher()

# Middlewaredan ro'yxatdan o'tkazish
# Outer middleware `.outer_middleware` orqali ulanadi:
dp.message.outer_middleware(TestOuterMiddleware())

# Inner middleware oddiy `.middleware` orqali ulanadi:
dp.message.middleware(TestInnerMiddleware())


# Faqat /start buyrug'i uchun ishlaydigan handler
@dp.message(Command("start"))
async def start_handler(message: types.Message):
    print("🔴 [HANDLER] /start handleri bajarildi")
    await message.answer("Salom!")

async def main():
    await dp.start_polling(bot)

if __name__ == "__main__":
    asyncio.run(main())
Konsoldagi natijalar va isbot
1-holat: Botga noma'lum matn yuborilganda (masalan: "Salom" yoki "test")
Xabar hesh qanday filtrga (masalan, /start buyrug'iga) mos kelmaydi:

Konsoldagi chiqqan log:

Plaintext
🟢 [OUTER MIDDLEWARE] Xabar keldi (filtrdan oldin)
Isbot: Outer middleware ishga tushdi, ammo Inner middleware va Handler ishlamadi. Chunki xabar filtrdan o'ta olmadi va handler topilmadi.

2-holat: Botga /start buyrug'i yuborilganda
Xabar /start filtriga to'liq mos keladi:

Konsoldagi chiqqan log:

Plaintext
🟢 [OUTER MIDDLEWARE] Xabar keldi (filtrdan oldin)
🔵 [INNER MIDDLEWARE] Handler topildi, ishga tushmoqda
🔴 [HANDLER] /start handleri bajarildi
Isbot: Inner middleware faqat xatoyisiz mos kelgan handler topilgandan so'ng va bevosita handler chaqirilishidan oldin ishga tushdi.
