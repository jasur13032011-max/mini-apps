Multi-tenant Telegram bot arxitekturasini yaratish uchun bir nechta bot tokenlarini dinamik ravishda ro'yxatdan o'tkazish, ularni parallel yurgizish hamda ma'lumotlarni bot_id bo'yicha ajratish (isolation) talab etiladi.

Quyida aiogram 3.x va asyncio kutubxonalari yordamida ushbu 4 ta shartni bajaradigan to'liq kod keltirilgan:

Python
import asyncio
import logging
from typing import Dict, Any
from aiogram import Bot, Dispatcher, types
from aiogram.filters import Command
from aiogram.fsm.storage.memory import MemoryStorage
from aiogram.dispatcher.middlewares.base import BaseMiddleware

logging.basicConfig(level=logging.INFO)

# ---------------------------------------------------------
# 1. Tenantlar reestri (Kamida 2 ta bot tokeni)
# ---------------------------------------------------------
TENANTS_REGISTRY = [
    {"bot_id": "tenant_bot_1", "token": "123456789:AAA_INVALID_TOKEN_EXAMPLE1"},
    {"bot_id": "tenant_bot_2", "token": "987654321:BBB_INVALID_TOKEN_EXAMPLE2"}
]

# ---------------------------------------------------------
# Context va Logging Middleware (FSM/DB izolyatsiyasi uchun)
# ---------------------------------------------------------
class TenantContextMiddleware(BaseMiddleware):
    def __init__(self, tenant_bot_id: str):
        super().__init__()
        self.tenant_bot_id = tenant_bot_id

    async def __call__(self, handler, event, data: Dict[str, Any]):
        # Data obyektiga bot_id ni kiritamiz (Handler va FSM uchun)
        data["tenant_bot_id"] = self.tenant_bot_id
        
        user_id = event.from_user.id if event.from_user else "unknown"
        
        # 4-shart: Har bir DB/FSM yoki kiruvchi amalni bot_id bilan logga chiqarish
        logging.info(
            f"[TENANT_ISOLATION] BotID: {self.tenant_bot_id} | "
            f"User: {user_id} | Action: {event.message.text if event.message else 'event'}"
        )
        
        return await handler(event, data)

# ---------------------------------------------------------
# Handlerlar
# ---------------------------------------------------------
dp = Dispatcher(storage=MemoryStorage())

# 2-shart: /start javobida aynan qaysi bot_id orqali yozilganini ko'rsatish
@dp.message(Command("start"))
async def start_handler(message: types.Message, tenant_bot_id: str):
    await message.answer(
        f"Salom! Siz ushbu bot orqali bog'landingiz: <b>{tenant_bot_id}</b>",
        parse_mode="HTML"
    )

# ---------------------------------------------------------
# Botlarni ishga tushirish funksiyasi
# ---------------------------------------------------------
async def start_tenant_bot(tenant: dict):
    bot_id = tenant["bot_id"]
    token = tenant["token"]
    
    # 3-shart: Bitta token xatosi ikkinchisini to'xtatmasligi uchun try/except
    try:
        bot = Bot(token=token)
        
        # Har bir bot uchun alohida dispatcher yaratamiz yoki middleware darajasida bot_id ni beramiz
        tenant_dp = Dispatcher(storage=MemoryStorage())
        tenant_dp.message.outer_middleware(TenantContextMiddleware(tenant_bot_id=bot_id))
        tenant_dp.include_router(dp)
        
        # Bot tokenini tekshirib ko'ramiz
        bot_info = await bot.get_me()
        logging.info(f"✅ Bot muvaffaqiyatli ishga tushdi: @{bot_info.username} (ID: {bot_id})")
        
        await tenant_dp.start_polling(bot)

    except Exception as e:
        # Bitta bot to'xtasa yoki token xato bo'lsa, xatolik ushlanadi va boshqalar ishlashda davom etadi
        logging.error(f"❌ '{bot_id}' botida xatolik yuz berdi va u to'xtatildi: {e}")

async def main():
    tasks = []
    
    # 1-shart: Reestrdan tenantlarni o'qib, ularni parallel ishga tushirish
    for tenant in TENANTS_REGISTRY:
        logging.info(f"Reestrdan tenant o'qildi: {tenant['bot_id']}")
        task = asyncio.create_task(start_tenant_bot(tenant))
        tasks.append(task)
    
    # Barcha botlarni parallel ravishda kutamiz
    await asyncio.gather(*tasks, return_exceptions=True)

if __name__ == "__main__":
    try:
        asyncio.run(main())
    except KeyboardInterrupt:
        logging.info("Barcha botlar to'xtatildi.")
Talablar bajarilishi bo'yicha tushuntirish:
Tenantlar reestri: TENANTS_REGISTRY ro'yxati orqali kamida 2 ta bot ma'lumotlari o'qiladi va asyncio.create_task orqali alohida ishga tushiriladi.

bot_id ko'rsatish: TenantContextMiddleware orqali kelayotgan tenant_bot_id parametri /start handleriga uzatiladi va javob xabarida foydalanuvchiga ko'rsatiladi.

Xatolikka chidamlilik (Try/Except): start_tenant_bot ichidagi try/except bloki yaroqsiz token uchraganda logga xato chiqaradi, ammo asyncio.gather(*tasks, return_exceptions=True) tufayli boshqa to'g'ri tokenli botlar ishlashda davom etadi.

bot_id izolyatsiyasi va Logging: Kiruvchi har bir xabarga TenantContextMiddleware ishga tushadi va har bir FSM/DB/so'rov amali logida prefiks sifatida [TENANT_ISOLATION] BotID: <bot_id> ma'lumotlarini biriktirib boradi.
