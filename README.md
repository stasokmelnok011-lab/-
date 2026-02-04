import logging
from aiogram import Bot, Dispatcher, types
from aiogram.utils import executor

logging.basicConfig(level=logging.INFO)

TOKEN = "7361776469:AAEykdQFVJMpf-ZuYCmM0BuSZwWGg2Qr7wQ"

bot = Bot(token=TOKEN)
dp = Dispatcher(bot)

games = {}

@dp.message_handler(commands=["start"])
async def start(message: types.Message):
    await message.answer("Привет! Я бот для игры в Мафию 🕵️‍♂️\nНапиши /help")

@dp.message_handler(commands=["help"])
async def help_cmd(message: types.Message):
    await message.answer(
        "Команды:\n"
        "/create — создать игру\n"
        "/join — войти в игру\n"
        "/players — список игроков\n"
    )

@dp.message_handler(commands=["create"])
async def create_game(message: types.Message):
    chat_id = message.chat.id
    games[chat_id] = {
        "owner": message.from_user.id,
        "players": [message.from_user.id],
    }
    await message.answer("Игра создана! Игроки могут писать /join")

@dp.message_handler(commands=["join"])
async def join_game(message: types.Message):
    chat_id = message.chat.id
    if chat_id not in games:
        await message.answer("Сначала создайте игру командой /create")
        return
    user_id = message.from_user.id
    if user_id in games[chat_id]["players"]:
        await message.answer("Ты уже в игре.")
        return
    games[chat_id]["players"].append(user_id)
    await message.answer(f"{message.from_user.full_name} присоединился к игре!")

@dp.message_handler(commands=["players"])
async def list_players(message: types.Message):
    chat_id = message.chat.id
    if chat_id not in games:
        await message.answer("Нет активной игры.")
        return
    players = games[chat_id]["players"]
    text = "Игроки:\n"
    for p in players:
        text += f"- {p}\n"
    await message.answer(text)

if __name__ == "__main__":
    executor.start_polling(dp, skip_updates=True)
