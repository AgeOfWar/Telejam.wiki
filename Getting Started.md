# Obtain a Bot Token
In order to create your bot, you need to talk to [@BotFather](https://telegram.me/botfather) on Telegram and follow the instructions it gives to you. Once you've created a bot you'll receive your authorization token, it looks like `123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11`.
# Add the library
Now that you have the token you need to get the library and add it to your project.
Import the library .jar with-dependencies direclty to your project, you can find it [here](https://github.com/AgeOfWar/Telejam/releases).
# First Bot
Now that we have the library, we can start to write the code.
First of all, we need to create a class that extends LongPollingBot:
```java
public class MyFirstBot extends LongPollingBot {
  public MyFirstBot(Bot bot) {
    super(bot);
  }
}
```
To handle messages received from the bot you need to override the onMessage method (you can override other methods of LongPollingBot to handle different types of updates received from the bot):
```java
@Override
public void onMessage(Message message) throws Throwable {
  System.out.println("New message: " + toJson(message));
  SendMessage sendMessage = new SendMessage()
      .replyToMessage(message)
      .text(Text.bold("Message received!"));
  bot.execute(sendMessage);
}
```
> The bot will only receive messages from private chats,
> commands and messages mentioning your bot directly.
> Disable the privacy mode via [@BotFather](https://telegram.me/botfather) to receive all messages.

Now let's write the main!
```java
public static void main(String[] args) throws IOException {
  Bot bot = Bot.fromToken("<bot token>");
  MyFirstBot firstBot = new MyFirstBot(bot);
  firstBot.run();
}
```
That's all, this is the result:
```java
package test;

import me.palazzomichi.telegram.telejam.LongPollingBot;
import me.palazzomichi.telegram.telejam.Bot;
import me.palazzomichi.telegram.telejam.methods.SendMessage;
import me.palazzomichi.telegram.telejam.objects.Message;
import me.palazzomichi.telegram.telejam.text.Text;

import java.io.IOException;

import static me.palazzomichi.telegram.telejam.json.Json.toJson;

public class MyFirstBot extends LongPollingBot {
  public static void main(String[] args) throws IOException {
    Bot bot = Bot.fromToken("<bot token>");
    MyFirstBot firstBot = new MyFirstBot(bot);
    firstBot.run();
  }

  public MyFirstBot(Bot bot) {
    super(bot);
  }

  @Override
  public void onMessage(Message message) throws Throwable {
    System.out.println("New message: " + toJson(message));
    SendMessage sendMessage = new SendMessage()
        .replyToMessage(message)
        .text(Text.bold("Message received!"));
    bot.execute(sendMessage);
  }
}
```