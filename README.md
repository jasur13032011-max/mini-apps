Redis va Lua skripti yordamida ratelimit hamda vaqtinchalik ban (lockout) tizimini joriy etish usuli:

1. Lua skripti (rate_limiter.lua)

Ushbu skript atomik tarzda ishlaydi (Redis barcha buyruqlarni bitta ipda ketma-ket bajaradi):

Lua
-- KEYS[1]: urinishlar kaliti (masalan, rate:user:123)
-- KEYS[2]: ban kaliti (masalan, ban:user:123)
-- ARGV[1]: ruxsat etilgan maks urinishlar soni (masalan, 3)
-- ARGV[2]: urinishlar oynasi TTL soniyalarda (masalan, 60)
-- ARGV[3]: ban davomiyligi TTL soniyalarda (masalan, 300)

-- 1. Ban bor-yo'qligini tekshirish
if redis.call("EXISTS", KEYS[2]) == 1 then
    local ban_ttl = redis.call("TTL", KEYS[2])
    return {0, "BANNED", ban_ttl}
end

-- 2. Urinishlar sonini oshirish
local current = redis.call("INCR", KEYS[1])

-- Birinchi urinish bo'lsa, TTL o'rnatamiz
if current == 1 then
    redis.call("EXPIRE", KEYS[1], tonumber(ARGV[2]))
end

-- 3. Limitdan oshganini tekshirish
if current > tonumber(ARGV[1]) then
    -- Ban kalitini yaratish va TTL berish
    redis.call("SET", KEYS[2], "1", "EX", tonumber(ARGV[3]))
    -- Urinishlar kalitini o'chirish
    redis.call("DEL", KEYS[1])
    return {0, "BANNED_NOW", tonumber(ARGV[3])}
end

return {1, "ALLOWED", tonumber(ARGV[1]) - current}
2. Ikkita alohida jarayonda foydalanish (Python / redis-py)

Ikkala alohida process bir xil Redis serveriga va bir xil rate:user:123 hamda ban:user:123 kalitlariga murojaat qilsa, hisoblagich umumiy bo'ladi.

Jarayon 1 (Process A):

Python
import redis
import time

r = redis.Redis(host='localhost', port=6379, db=0)

# Lua skriptini yuklash
with open("rate_limiter.lua", "r") as f:
    lua_script = f.read()

limiter = r.register_script(lua_script)

def make_request(user_id):
    keys = [f"rate:user:{user_id}", f"ban:user:{user_id}"]
    # Max: 3 ta urinish, Oyna: 60 soniya, Ban: 300 soniya
    args = [3, 60, 300]
    
    allowed, status, detail = limiter(keys=keys, args=args)
    print(f"[Process A] Status: {status.decode()}, Detail: {detail}")

# 1-urinish
make_request(user_id="101")
# 2-urinish
make_request(user_id="101")
Jarayon 2 (Process B):

Python
import redis

r = redis.Redis(host='localhost', port=6379, db=0)

with open("rate_limiter.lua", "r") as f:
    lua_script = f.read()

limiter = r.register_script(lua_script)

def make_request(user_id):
    keys = [f"rate:user:{user_id}", f"ban:user:{user_id}"]
    args = [3, 60, 300]
    
    allowed, status, detail = limiter(keys=keys, args=args)
    print(f"[Process B] Status: {status.decode()}, Detail: {detail}")

# Process A 2 ta urinish qilganidan so'ng, Process B 3- va 4-urinishlarni qiladi:

# 3-urinish (Limitga yetdi)
make_request(user_id="101")

# 4-urinish (3 ta urinishdan oshgani uchun BAN ishga tushadi)
make_request(user_id="101")
Natija:

Process A (1-urinish): ALLOWED, qolgan urinish: 2

Process A (2-urinish): ALLOWED, qolgan urinish: 1

Process B (3-urinish): ALLOWED, qolgan urinish: 0

Process B (4-urinish): BANNED_NOW, TTL: 300 (ban berildi)

Keyingi har qanday murojaat: BANNED, TTL bo'yicha qolgan vaqt ko'rsatiladi.
