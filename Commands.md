# CommandRegistry
There is an Utility object in the `LongPollingBot` class to handle commands: `commands`.

Here there is an example about its use:
```java
package test;

import me.palazzomichi.telegram.telejam.methods.SendMessage;
import me.palazzomichi.telegram.telejam.objects.Message;
import me.palazzomichi.telegram.telejam.objects.TextMessage;
import me.palazzomichi.telegram.telejam.text.Text;
import me.palazzomichi.telegram.telejam.util.Command;
import me.palazzomichi.telegram.telejam.util.CommandHandler;

public class HelloBot extends LongPollingBot {
  public HelloBot(Bot bot) {
    super(bot);
    commands.registerCommand(new HelloCommand(bot), "hello", "helloworld");
  }
}

public class HelloCommand implements CommandHandler {
  private final Bot bot;
  
  public HelloCommand(Bot bot) {
    this.bot = bot;
  }
  
  @Override
  public void onCommand(Command command, TextMessage message) throws Throwable {
    SendMessage sendMessage = new SendMessage()
        .replyToMessage(message)
        .text("Hello world!");
    bot.execute(sendMessage);
  }
}
```
`HelloCommand` is registered in `commands`, with the name "hello" and "helloworld".
Now when an user sends `/hello` or `/helloworld`, the bot will reply `Hello World!`!

# Custom Commands
If you want a different syntax for commands, you can override the `getCommand` method of `LongPollingBot`.

Below a LongPollingBot for commands with syntax `!command [args]`:

```java
public class HelloBot extends LongPollingBot {
  public MyCommandRegistry(Bot bot) {
    super(bot);
  }
  
  @Override
  protected Command getCommand(TextMessage message) throws Throwable {
    Text text = message.getText();
    if (text.charAt(0) != '!') {
      return null;
    }
    String[] command = text.toString().split("\\s+", 2);
    String name = command[0].substring(1);
    if (command.length == 1) {
      return new Command(name);
    } else {
      Text args = text.subSequence(text.length() - command[1].length());
      return new Command(name, args);
    }
  }
}
```
