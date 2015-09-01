SE-Chatbot is designed to be user-extensible, through the use of "modules" containing extra commands for the bot to run. There's a full command ecosystem integrated into the bot, backed by an API used for all modules - including the built in modules.

Anyone with a little programming experience can make their own module. You'll need the bot installed, and you'll need to know enough Python to do what you want.

## Making your own module
In your copy of the repository, navigate to `templates/ModuleTemplate.py`. This file contains details of a template module, which should give you instructions on how to set your own module up.

There are several things your module will need to have, and a few that are optional depending on what you want to do.

#### Imports
- `from Module import Command` - this is necessary to add commands to your module (commands are objects of the Command class, thus it must be imported).
- `import SaveIO` - this is optional. `SaveIO` provides bot-integrated saving and loading capabilities, removing the need for you to roll your own here.

#### Module properties
- `save_subdir` - you'll need to set this to a chatbot-unique directory name to which data from your module is saved, and from which data is loaded. If you're using `SaveIO`, this is required - or saves and loads will fail.
- `module_name` - set this to a name which can be used in commands addressing this module, for example the module controls commands.
- `commands` - this is the important one. This should be an array containing all the commands in your module.

## Making commands
Each command in your module is a `Command` object. The module template details all the arguments to the constructor. To create a command, create a new `Command` object in your `commands` array:

    commands = [
        Command(name, method, help_text, privileged, owner_only, char_check, special_arg_parsing_method, aliases)
    ]

Here's a breakdown of the arguments.

- **`name`**  
 This is the name of the command, which is the same text as will be used in chat to run it. If you want someone to be able to run `>>unicorns` as a command, this should be `'unicorns'`.
- **`method`**  
 This is a reference to the method that defines what your command will do when called. This will be passed 5 parameters: `cmd, bot, args, msg, event`. These are detailed in the next section.
- **`help_text`**  
 *Optional.* A string containing the help message that will be displayed to the user when they run `>>help unicorns`.
- **`privileged`**  
 *Optional, default: `False`.* This indicates whether the command requires additional privileges on the bot to run. Privileged users can be set in your Config file (more on this on the [Basic Setup](https://github.com/ProgramFOX/SE-Chatbot/wiki/Basic-Setup#configuring-the-bot) page).
- **`owner_only`**  
 *Optional, default: `False`.* As it says on the tin. Indicates whether it's a command that can only be run by a bot owner.
- **`char_check`**  
 *Optional, default: `True`.* By default, the bot only allows a specific set of characters in command arguments. Set this to `False` to disable this and allow any characters into your arguments.
- **`special_arg_parsing_method`**  
 *Optional, default: `None`.* By default, arguments are defined by spaces. You can override this by passing a method here that receives the command string and returns an array of command arguments.
- **`aliases`**  
 *Optional, default: `None`.* This should be an array of alternative names the command can be called by. For example, the `>>stop` command could have `['terminate', 'end']` as its aliases.

#### Command methods
Every command needs a method to define what it does, that gets passed into the `Command` constructor. This method has a clear and consistent signature: it gets passed a set of arguments, and is expected to return a certain value.

The method you define will be passed 5 arguments:

- **`cmd`**  
 This refers to the `Command` object for the command that's been called. This is provided so that you can access details about your command without having to store references or do magic-number wizardry to get the commands out of your array.
- **`bot`**  
 This is a `Chatbot` object, referring to the running chatbot. It contains all the information about the chatbot; look into the `/Chatbot.py` file for a complete synopsis of this class.
- **`args`**  
 The important one. This is an array containing the arguments for the command, which have either been split by space or by your custom method if you defined one.
- **`msg`**  
 This is a string, containing the message the command was detected in.
- **`event`**  
 This object contains details about the event that was generated when the message was sent. It contains details such as timestamp, and user (found in `event.user`).

Your method should return a string, which will be the message that gets pinged back to the user as the result of the command.