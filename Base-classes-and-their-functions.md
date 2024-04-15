There are many different InterfaceComponents in here: [https://github.com/Miksuu/DiscordBotFramework/tree/master/DiscordBotFramework/DiscordBotFrameworkScripts/InterfaceComponents](https://github.com/Miksuu/DiscordBotFramework/tree/master/DiscordBotFramework/DiscordBotFrameworkScripts/InterfaceComponents)

These are: Buttons, Categories, Channels, Commands, Emojis and Messages. Each of them has an interface, which the class implements. Each of the Base classes are abstract, meaning that they can't be instantiated as is. However, we can create classes such as the [LinkButton class.](https://github.com/Miksuu/DiscordBotFramework/blob/master/DiscordBotFramework/DiscordBotFrameworkScripts/InterfaceComponents/Buttons/FrameworkButtons/LINKBUTTON.cs) each of the classes can be initiated any time on the runtime. More on that later.

# BaseButton

BaseButton class is made for the BaseMessage class, as a button for a predefined message.