const { Telegraf } = require('telegraf');
const fs = require('fs');
const { exec } = require('child_process');

const bot = new Telegraf(8738352024:AAFhSGdOEvJD9v0Qn-2VGQ5ae0hBc6vGAV8);

// старт
bot.start((ctx) => {
    ctx.reply("🔐 VPN сервис", {
        reply_markup: {
            keyboard: [
                ["📡 Получить VPN"],
            ],
            resize_keyboard: true
        }
    });
});

// выдача VPN
bot.hears("📡 Получить VPN", async (ctx) => {

    const userId = ctx.from.id;

    // создаём имя конфигурации
    const clientName = "user_" + userId;

    // запускаем WireGuard скрипт (если установлен)
    exec(`bash add-client.sh ${clientName}`, (err) => {
        if (err) {
            ctx.reply("Ошибка создания VPN ❌");
            return;
        }

        const filePath = `/root/wireguard/${clientName}.conf`;

        if (fs.existsSync(filePath)) {
            ctx.replyWithDocument({ source: filePath });
        } else {
            ctx.reply("Конфиг не найден");
        }
    });
});

bot.launch();
