# Add the library
First you need to get the library and add it to your project.
Import the library .jar with-dependencies direclty to your project, you can find it [here](https://github.com/AgeOfWar/Telejam/releases).
# First bot
Now that we have the library, we can start to write the code.
First of all, we need to create our Bot:
```java
Bot bot = new Bot(BOT_TOKEN);
```
Then we create a BotThread and start it to start receiving updates:
```java
BotThread botThread = new BotThread(bot);
botThread.run();
```
In order to handle updates, we need to add an UpdateHandler to the `botThread` update handlers (maybe you want perform this action before the `botThread` start):
```java
UpdateHandler handler = new UpdateHandler() {
    @Override
    public void accept(Update update) {
        System.out.println(update.toJson());
    }
};
botThread.getUpdateHandlers().add(handler);
```
There are several implementations of UpdateHandler that helps you to handle updates, as `UpdateAdapter` and `CommandExecutor`.\
That's all, this is the result:
```java
package test;

import me.palazzomichi.telegram.telejam.Bot;
import me.palazzomichi.telegram.telejam.BotThread;
  
import java.io.IOException;

public class ExampleBot {
    private static final String BOT_TOKEN = "<bot token>";

    public static void main(String... args) throws IOException {
        Bot bot = new Bot(BOT_TOKEN);
        BotThread botThread = new BotThread(bot);
        UpdateHandler handler = new UpdateHandler() {
            @Override
            public void accept(Update update) {
                System.out.println(update.toJson());
            }
        };
        botThread.getUpdateHandlers().add(handler);
        botThread.run();
    }
}
```