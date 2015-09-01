This page details how to set up the basic SE-Chatbot, and get it running.

## Download
You'll need to download the contents of this repository to your computer. You can either do this by downloading from GitHub's web UI, or by cloning the Git repository with a Git command-line tool.

- **Downloading from the web UI**  
 In the root of the GitHub repository for SE-Chatbot, find the download buttons on the right hand side. On Windows, the button says "Download ZIP" - click this, and save the downloaded file. Navigate to it in your filesystem, and extract the contents.

- **Cloning with Git**  
 Cloning with Git is arguably the easier method. Open your Git command line, and type:

      git clone https://github.com/ProgramFOX/SE-Chatbot

 This will download all the necessary files, already extracted.

You'll also need a number of `pip` packages installed, as well as BeautifulSoup4 and ChatExchange3. To get these, run `setup.bat` (for Windows) or `setup.sh` with `git` and `pip` on your path.

## Run
You'll need the login details for your Stack Exchange account at this stage, as well as the URL of the chatroom you intend to run the bot in. If you don't want to use your regular SE account, that's fine - create another, and get it 20 rep so it can get into chat.

From the command line, change your working directory to the bot's root directory. From there, you can run this:

    python main.py [-c config_name] [-s site_name] [-r room_number] [-e email_address] [-p password] [-f command_prefix] [-q]

to start the bot. That's quite a lot of optional arguments; feel free to just run `python main.py` and the bot will ask you for the relevant values.

- `-c` is the name of a configuration. There's more on this in Configuring the bot, below.
- `-s`, `-r`, `-e`, and `-p` are substitutes for the 4 values explained just below.
- `-f` is an alternative prefix to use for commands. By default, the prefix is `>>` (as in `>>help`) - if you want to change this, set this switch to your new prefix (e.g. `-f //` if you want people to use `//help`).
- `-q` sets the bot to 'quiet mode'. By default, there are a number of informational messages output; you can suppress these with this switch.

When you start it, if you haven't specified them in command line arguments, the bot will ask you for 4 bits of information:

- Site
- Room number
- Username
- Password

The **site** is the domain for the chatroom, i.e. if your room URL is `http://chat.stackexchange.com/rooms/25323/chatbot-dev`, then **site** is `stackexchange.com`.

The **room number** is the ID of the chatroom, which is also found in the URL. For the above chatroom URL, the **room number** is `25323`.

The **username** and **password** are the login details for the Stack Exchange account you'll be using with the bot.

Enter these details when prompted, pressing Enter after each, and the bot should start running in the room you chose.

## Configuring the bot
It's also possible to set up the bot with automatic configurations. From the root of your copy of the repository, navigate to `templates/ConfigTemplate.py`. This file is a template of a possible `Config.py` file, which configures your bot.

`Config.py` should contain one class - the `Config` class. This class contains two distinct sections: `General` and `Configurations`.

#### General Config
The General config object has 3 required values and a number of optional values. The required values are detailed here; look in the config template for detail on those optional values.

- **`owner_name`**  
 This is the username of the owner, as you want the bot to tell people. This should be your username, not the bot account's username.
- **`owners`**  
 This is an array containing objects, which in turn contain details about those users considered owners of the bot. It has this format:

      owners = [ { '<site>' : <user_id> }, { '<site>' : <user_id> }, ... ]

 **`site`** is the domain of the chat site for the owner's chat account (i.e. stackexchange.com, meta.stackexchange.com, or stackoverflow.com), and **`user_id`** is the corresponding chat user ID (which can be found in your chat profile URL).
- **`chatbot_name`**  
 This is what you want the chatbot to call itself. It doesn't *have* to be the bot's username, but we recommend it is for ease of recognition.

#### Configurations
You can additionally set "Configurations", which can be used after the `-c` command line switch. Each configuration can contain:

- A chat site
- A room number
- An email
- (Optionally, and not recommended) a password.

An example of a configuration for the [Chatbot Dev](http://chat.stackexchange.com/rooms/25323/chatbot-dev) room:

    class Config:
        ...
        Configurations = {
            'chatbot_dev': {
                'site': 'stackexchange.com',
                'room': 25323
            }
        }