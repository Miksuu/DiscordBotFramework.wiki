There are many different InterfaceComponents in here: [https://github.com/Miksuu/DiscordBotFramework/tree/master/DiscordBotFramework/DiscordBotFrameworkScripts/InterfaceComponents](https://github.com/Miksuu/DiscordBotFramework/tree/master/DiscordBotFramework/DiscordBotFrameworkScripts/InterfaceComponents)

These are: Buttons, Categories, Channels, Commands, Emojis and Messages. Each of them has an interface, which the class implements. Each of the Base classes are abstract, meaning that they can't be instantiated as is. However, we can create classes such as the [LinkButton class.](https://github.com/Miksuu/DiscordBotFramework/blob/master/DiscordBotFramework/DiscordBotFrameworkScripts/InterfaceComponents/Buttons/FrameworkButtons/LINKBUTTON.cs) each of the classes can be initiated any time on the runtime. More on that later. Each of the classes have enun like a ButtonName, that defines their name, and it can have an attribute too that can be refenced later, such as what the buttons title is. This helps us to define the classes in the code.

# BaseButton

BaseButton class is made for the BaseMessage class, as a button for a predefined message.
It has variables such as buttonStyle, and ephemeralResponse, which are parameters for Discords buttons and these can be defined in the classes. It had methods such as CreateTheButton(), which is ran every time a message is initiated with this button attached in to it. CallButtonActivation() method activates the method ActivateButtonFunction, which is abstact that means that the developer should implement the functionality of the button to this method.


# BaseMessage

BaseMessage has variables such messageEmbedTitle, messageDescription, messageEmbedColor and buttonsInTheMessages which define the content of each of the messages. Methods such as CreateTheMessageAndItsButtonsOnTheBaseClass() and CreateTheMessageAndItsButtonsOnTheBaseClassWithAttachmentData() help constructing the messages content. ModifyMessage() message can be used to modify the message which is pretty self explatonory. AddContentToTheEndOfTheMessage() just adds content to the end of the message. GenerateMessage() is the most important abstract method, here the messages content is defined, which can be modified at runtime too.

# BaseChannel

BaseChannel class has variables such as channelName, channelMessages to define the content of the channel, although the channel can be modified later to have a specific message, for example after a button is pressed. Methods such as the abstract HandleChannelSpecificGenerationBehaviour() help generating the right content for the channel, especially if it needs to be modified before executing the channel creation on runtime depending on the conditions.

# BaseCategory
The BaseCategory class defines different categories, that have specific channels inside them. These are looped through on the init of the bot, creating all of the things mentioned above with the other classes. Categories -> Channels -> Messages -> Buttons. channelTypes concurrentBag defines this, which channels are generated per class.