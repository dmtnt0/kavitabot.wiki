## **Welcome!**

This is the KavitaBot support thread!

KavitaBot is a Docker app I wrote that lets Discord users generate their own Kavita invite links. The bot will DM the user the link in Discord along with Kavita emailing it to them. All messages are ephemeral, can be dismissed, and can only be seen by the user that used the command.

### **Installation:**
This container only requires 5 environment variables and internet access.

### **Environment Variables:**
KAVITA_OPDS_URL – The full OPDS URL from an account in your Kavita with appropriate privileges.

DISCORD_BOT_TKN – The token of your discord bot.

DISCORD_SVR_ID – The ID of your Discord server to enable forced sync update.

DISCORD_CHAN_ID – The channel ID where you want the bot to accept commands.

DISCORD_ROLE_ID – The user role ID you want to be required to use the bot.