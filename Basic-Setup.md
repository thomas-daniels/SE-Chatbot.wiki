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

When you start it, the bot will ask you for 4 bits of information:

- Site
- Room number
- Username
- Password

The **site** is the domain for the chatroom, i.e. if your room URL is `http://chat.stackexchange.com/rooms/25323/chatbot-dev`, then **site** is `stackexchange.com`.

The **room number** is the ID of the chatroom, which is also found in the URL. For the above chatroom URL, the **room number** is `25323`.

The **username** and **password** are the login details for the Stack Exchange account you'll be using with the bot.

Enter these details when prompted, pressing Enter after each, and the bot should start running in the room you chose.