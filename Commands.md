# CommandRegistry
There is an Utility class to handle commands: CommandRegistry.

Here there is an example about its use:
```java
public class HelloBot extends LongPollingBot {
  private final CommandRegistry commands;

  public HelloBot(Bot bot) {
    super(bot);
    commands = new CommandRegistry(bot);
    commands.registerCommand(new HelloCommand(bot), "hello", "helloworld");
  }

  @Override
  public void onMessage(Message message) throws Throwable {
    commands.onMessage(message);
  }
}

public class HelloCommand implements CommandHandler {
  private final Bot bot;
  
  public HelloCommand(Bot bot) {
    this.bot = bot;
  }

  @Override
  public void onCommand(String command, String[] args, TextMessage message) throws Throwable {
    bot.sendMessage(message, new Text("Hello world!"));
  }
}
```
The commands field is initialized and an HelloCommand is registered, with the name "hello" and "helloworld".

Now when an user sends `/hello` or `/helloworld`, the bot will reply `Hello World!`!