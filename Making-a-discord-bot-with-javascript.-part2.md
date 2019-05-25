Part 2 time. lets make commands.

finishing product
```javascript
const Discord = require('discord.js');
const bot = new Discord.Client();
bot.on('ready', () => {
    bot.user.setActivity("Being a bot is hard.")
    console.log("Bot is online.")
});
bot.on('message', function(message){
    if(message.content == 'hello')
    {
message.reply("Hi there!")

    }
});

bot.login("your-veryepic&token");
```