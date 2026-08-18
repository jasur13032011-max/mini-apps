Aiogram (yoki boshqa Telegram bot freymvorki) va Prometheus hamda Sentry integratsiyasi bo'yicha namunaviy kod:

1. Sentry va Prometheus sozlamalari hamda Middleware

Python
import logging
import time
from aiogram import Bot, Dispatcher, types
from aiogram.filters import Command
from aiogram.fsm.storage.memory import MemoryStorage
from aiogram.dispatcher.middlewares.base import BaseMiddleware
from prometheus_client import Counter, Histogram, start_http_server
import sentry_sdk

# Sentry'ni ishga tushirish (DSN o'rniga o'zingiznikini qo'yasiz)
sentry_sdk.init(
    dsn="YOUR_SENTRY_DSN",
    traces_sample_rate=1.0,
)

logging.basicConfig(level=logging.INFO)

# Prometheus Metrikalari
REQUEST_COUNTER = Counter(
    'bot_requests_total',
    'Jami kelgan so'rovlar soni',
    ['handler', 'status']
)

REQUEST_DURATION_HISTOGRAM = Histogram(
    'bot_request_duration_seconds',
    'So'rovlarni qayta ishlash davomiyligi (soniyada)',
    ['handler']
)

# Context va Metrics Middleware
class MetricsAndContextMiddleware(BaseMiddleware):
    async def __call__(self, handler, event, data):
        start_time = time.time()
        handler_name = data.get("handler").callback.__name__ if data.get("handler") else "unknown"
        
        user_id = event.from_user.id if event.from_user else None
        chat_id = event.chat.id if hasattr(event, "chat") and event.chat else None
        
        # Sentry context'ga bog'lash
        with sentry_sdk.configure_scope() as scope:
            if user_id:
                scope.set_user({"id": user_id})
            if chat_id:
                scope.set_tag("chat_id", chat_id)
            
            status = "success"
            try:
                result = await handler(event, data)
                return result
            except Exception as e:
                status = "error"
                sentry_sdk.capture_exception(e)
                logging.error(f"Sentry'ga yuborilgan xatolik: {e}")
                raise e
            finally:
                duration = time.time() - start_time
                REQUEST_COUNTER.labels(handler=handler_name, status=status).inc()
                REQUEST_DURATION_HISTOGRAM.labels(handler=handler_name).observe(duration)
2. Bot Handler'lari va Serverni yurgizish

Python
bot = Bot(token="YOUR_BOT_TOKEN")
dp = Dispatcher(storage=MemoryStorage())

# Middleware'ni ulash
dp.message.middleware(MetricsAndContextMiddleware())

@dp.message(Command("start"))
async def start_handler(message: types.Message):
    await message.answer("Bot ishlamoqda!")

# Qasddan xatolik chiqaruvchi handler
@dp.message(Command("error"))
async def error_handler(message: types.Message):
    # Bu xatolik Middleware orqali tutib olinadi va Sentry'ga yuboriladi
    raise ValueError("Qasddan chiqarilgan test xatoligi!")

async def main():
    # Prometheus uchun /metrics HTTP serverini 8000-portda berish
    start_http_server(8000)
    logging.info("Prometheus metrics server 8000-portda ishga tushdi (/metrics)")
    
    await dp.start_polling(bot)

if __name__ == "__main__":
    import asyncio
    asyncio.run(main())
Tekshirish usuli:

/metrics endpointini tekshirish uchun brauzerda yoki curl http://localhost:8000/metrics orqali metrikalar chiqayotganini ko'rishingiz mumkin.

Botga /error buyrug'ini yuborganingizda, konsolda xatolik logi ko'rinadi va Sentry panelida ushbu xatolik hamda unga biriktirilgan user_id va chat_id ma'lumotlari paydo bo'ladi.
