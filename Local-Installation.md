## Installation
There is **two ways** of installing locally the Discord-Bot : 
* Using Python's virtual environment  
You can find informations about virtual environment [here](https://docs.python.org/3/library/venv.html)

1. To start, you have to clone the project and go into the folder
```
git clone https://github.com/ArthurBoddaert/Discord-Bot
cd Discord-Bot
```

2. In the previously cloned project, you can create a virtual environment
```
python3 -m venv ./my_virtual_environment
```

3. Then you can activate it
```
source ./my_virtual_environment/bin/activate
```

4. Now that the virtual environment is activated, you can install the dependencies
```
pip install discord.py==1.3.3
pip install pandas==1.0.4
pip install matplotlib==3.2.1
```

5. Open the **config.json** file and fill it with your informations
```json
{
	"prefix": "YOUR BOT PREFIX",
	"token": "YOUR DISCORD TOKEN",
}
```
The prefix is the succession of characters which will be used to call the commands
The token is your discord bot token, which can be found on https://discord.com/developers after registering an app

6. Run **bot.py**
```
python bot.py
```