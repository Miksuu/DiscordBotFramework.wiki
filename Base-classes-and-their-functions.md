There are many different InterfaceComponents in here: [https://github.com/Miksuu/DiscordBotFramework/tree/master/DiscordBotFramework/DiscordBotFrameworkScripts/InterfaceComponents](https://github.com/Miksuu/DiscordBotFramework/tree/master/DiscordBotFramework/DiscordBotFrameworkScripts/InterfaceComponents)

These are: Buttons, Categories, Channels, Commands, Emojis and Messages. Each of them has an interface, which the class implements. Each of the Base classes are abstract, meaning that they can't be instantiated as is. However, we can create classes such as the [LinkButton class.](https://github.com/Miksuu/DiscordBotFramework/blob/master/DiscordBotFramework/DiscordBotFrameworkScripts/InterfaceComponents/Buttons/FrameworkButtons/LINKBUTTON.cs) each of the classes can be initiated any time on the runtime. More on that later. Each of the classes have enun like a ButtonName, that defines their name, and it can have an attribute too that can be refenced later, such as what the buttons title is. This helps us to define the classes in the code.

# BaseButton

BaseButton class is made for the BaseMessage class, as a button for a predefined message.
It has variables such as buttonStyle, and ephemeralResponse, which are parameters for Discords buttons and these can be defined in the classes. It had methods such as CreateTheButton(), which is ran every time a message is initiated with this button attached in to it. CallButtonActivation() method activates the method ActivateButtonFunction, which is abstact that means that the developer should implement the functionality of the button to this method.


# BaseMessage

BaseMessage