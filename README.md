Graceful shutdown tizimini aiogram 3.x, aiohttp (health-check serveri uchun) va Python signal moduli yordamida tashkillashtirish kodi:

Python
import asyncio
import logging
import signal
from aiohttp import web
from aiogram import Bot, Dispatcher, types
from aiogram.filters import Command

logging.basicConfig(level=logging.INFO)

# Tizim holati (Shutdown boshlanganini kuzatish uchun)
IS_SHUTTING_DOWN = False

# Bot va Dispatcher
bot = Bot(token="YOUR_BOT_TOKEN")
dp = Dispatcher()

# ---------------------------------------------------------
# 4. Health Check Server (aiohttp)
# ---------------------------------------------------------
async def health_ready_handler(request):
    if IS_SHUTTING_DOWN:
        # Shutdown boshlanganda 503 Service Unavailable qaytaradi
        return web.Response(status=503, text="Service Unavailable: Server is shutting down")
    return web.Response(status=200, text="OK")

async def start_health_server():
    app = web.Application()
    app.router.add_get('/health/ready', health_ready_handler)
    runner = web.AppRunner(app)
    await runner.setup()
    site = web.TCPSite(runner, '0.0.0.0', 8080)
    await site.start()
    logging.info("Health-check server 8080-portda ishga tushdi (/health/ready)")
    return runner

# ---------------------------------------------------------
# 2. Joriy vazifani sun'iy kechikish bilan simulyatsiya qilish
# ---------------------------------------------------------
@dp.message(Command("task"))
async def long_running_task(message: types.Message):
    task_name = f"User-{message.from_user.id}"
    logging.info(f"⏳ [{task_name}] Uzoq davom etadigan vazifa boshlandi...")
    await message.answer("Vazifa bajarilmoqda, iltimos kuting...")
    
    # 7 soniyalik sun'iy kechikish
    await asyncio.sleep(7)
    
    logging.info(f"✅ [{task_name}] Vazifa muvaffaqiyatli yakunlandi.")
    await message.answer("Vazifa yakunlandi!")

# ---------------------------------------------------------
# Graceful Shutdown Mantig'i (1, 2, 3-shartlar)
# ---------------------------------------------------------
async def shutdown(loop, signal_name, health_runner, active_tasks):
    global IS_SHUTTING_DOWN
    logging.info(f"\n⚠️  {signal_name} signali qabul qilindi. Graceful shutdown boshlanmoqda...")
    
    # 4-shart: Health statusni 503 ga o'tkazish
    IS_SHUTTING_DOWN = True
    logging.info("🔴 /health/ready holati 503 ga o'tkazildi.")

    # Yangi buyruqlarni qabul qilishni to'xtatish
    await dp.stop_polling()
    
    # Ishlayotgan topshiriqlarni kutish
    current_tasks = [t for t in asyncio.all_tasks(loop) if t is not asyncio.current_task(loop)]
    if current_tasks:
        logging.info(f"⌛ {len(current_tasks)} ta faol vazifa yakunlanishi kutilmoqda...")
        
        # 3-shart: Timeout tugagach majburiy bekor qilish (5 soniya timeout)
        try:
            await asyncio.wait_for(asyncio.gather(*current_tasks, return_exceptions=True), timeout=5.0)
            logging.info("✅ Barcha vazifalar to'liq yakunlandi.")
        except asyncio.TimeoutError:
            logging.warning("⏰ Timeout (5s) tugadi! Qolgan vazifalar majburiy bekor qilinmoqda...")
            for task in current_tasks:
                task.cancel()

    # Health server va Bot sessiyasini yopish
    await health_runner.cleanup()
    await bot.session.close()
    
    logging.info("🛑 Tizim muvaffaqiyatli to'xtatildi.")
    loop.stop()

async def main():
    loop = asyncio.get_running_loop()
    
    # Health check serverni yurgizish
    health_runner = await start_health_server()

    # 1-shart: SIGTERM va SIGINT signal handler'larini ro'yxatga olish
    for sig in (signal.SIGTERM, signal.SIGINT):
        loop.add_signal_handler(
            sig,
            lambda s=sig: asyncio.create_task(shutdown(loop, s.name, health_runner, None))
        )

    logging.info("🚀 Bot polling rejimida ishga tushdi...")
    await dp.start_polling(bot)

if __name__ == "__main__":
    try:
        asyncio.run(main())
    except (KeyboardInterrupt, SystemExit):
        pass
Kod qanday tekshiriladi:
Joriy vazifani kutishni tekshirish:

Botni ishga tushiring va unga /task buyrug'ini yuboring (7 soniyalik kechikish boshlanadi).

Konsolda kill -SIGTERM <PID> yoki Ctrl+C bosing.

Bot darhol yopilib ketmaydi, topshiriq yakunlanishini kutadi.

Timeout va majburiy bekor qilish (Timeout enforcement):

Vazifa 7 soniya davom etadi, ammo shutdown timeouti 5.0 soniya qilib belgilangan.

5 soniya o'tgach, TimeoutError yuzaga keladi va task.cancel() orqali vazifa majburiy to'xtatilib, bot yopiladi.

503 Health Check status:

Oddiy holatda curl http://localhost:8080/health/ready -> 200 OK qaytaradi.

Shutdown signali berilgan paytda curl http://localhost:8080/health/ready -> 503 Service Unavailable qaytaradi.
