import discord
from discord.ext import commands
from discord.ui import Modal, TextInput, View, Button
import aiosqlite

intents = discord.Intents.default()
intents.message_content = True
bot = commands.Bot(command_prefix=".", intents=intents)

LOG_CHANNEL_ID = 1421250152961937529  # Log kanalının ID'sini buraya yaz

@bot.event
async def on_ready():
    print(f"{bot.user} aktif!")
    async with aiosqlite.connect("isemri.db") as db:
        await db.execute("""
            CREATE TABLE IF NOT EXISTS isemirleri 
            (id INTEGER PRIMARY KEY, user_id INTEGER, isemrino TEXT, plaka TEXT, islem TEXT, ucret TEXT, tarih TEXT)
        """)
        await db.commit()

class IsEmriModal(Modal):
    def __init__(self):
        super().__init__(title="Yeni İş Emri")
        self.isemrino = TextInput(label="İş Emri Numarası", placeholder="Örn: 001")
        self.plaka = TextInput(label="Araç Plakası", placeholder="34ABC123")
        self.islem = TextInput(label="Yapılan İşlem", style=discord.TextStyle.long, placeholder="Örn: Motor tamiri")
        self.ucret = TextInput(label="Alınan Ücret", placeholder="5000$")
        self.add_item(self.isemrino)
        self.add_item(self.plaka)
        self.add_item(self.islem)
        self.add_item(self.ucret)

    async def on_submit(self, interaction: discord.Interaction):
        isemrino = self.isemrino.value
        plaka = self.plaka.value
        islem = self.islem.value
        ucret = self.ucret.value

        # Veritabanına kaydet
        async with aiosqlite.connect("isemri.db") as db:
            await db.execute(
                "INSERT INTO isemirleri (user_id, isemrino, plaka, islem, ucret, tarih) VALUES (?,?,?,?,?,datetime('now','localtime'))",
                (interaction.user.id, isemrino, plaka, islem, ucret)
            )
            await db.commit()

        # Log kanalına gönder
        log_channel = bot.get_channel(LOG_CHANNEL_ID)
        if log_channel:
            embed = discord.Embed(
                title="Yeni İş Emri Kaydı",
                description=(
                    f"📄 **İş Emri No:** {isemrino}\n"
                    f"👤 **Mekanik:** {interaction.user.mention}\n"
                    f"🚗 **Plaka:** {plaka}\n"
                    f"🔧 **İşlem:** {islem}\n"
                    f"💵 **Ücret:** {ucret}"
                ),
                color=0x00ff00
            )
            await log_channel.send(embed=embed)

        await interaction.response.send_message("✅ İş emri kaydedildi ve loga gönderildi.", ephemeral=True)

@bot.command()
async def işemripanel(ctx):
    """İş emri panelini açar"""
    view = View()
    button = Button(label="İş Emri Oluştur", style=discord.ButtonStyle.green)

    async def buton_callback(interaction: discord.Interaction):
        await interaction.response.send_modal(IsEmriModal())

    button.callback = buton_callback
    view.add_item(button)

    await ctx.send("🔧 İş emri oluşturmak için aşağıdaki butona tıkla:", view=view)

bot.run("MTQwNTMyODg0NjUwNDMyOTMxNg.G5Fscv.TGcQfHLJgjANEz-j5b2PJnxdZw0kDVIO-57ANg")
