TO RUN THE TABLESTUCK BOT, YOU FIRST NEED TO FOLLOW THESE STEPS --<br/>

1- Download and install [Node.js](https://nodejs.org)<br/>
  When the Node.js installation asks if you want to install tools necessary to compile native modules, please make sure that the box is checked!<br/>
  If you don't do this, you will need to install python and Visual Studio c++ manually.<br/>

2- Create a folder for the bot.<br/>
  Download this repository and put it in a folder inside that folder.<br/>

3- Create a text file called auth.json and paste the following into it --<br/>
```
{
  "token": "YOUR DISCORD BOT TOKEN HERE",
  "prefix": ">",
  "admin": "YOUR DISCORD ID HERE"
}
```

4- Replace the information in the token and admin spaces with your own information to connect this program to your own discord bot<br/>

5- Create an empty folder called "data" in the same folder as auth.json<br/>

6- Once Node.js is installed, open the command terminal on your computer in the bot's folder and type the following --<br/>
  `npm install discord.js`<br/>
  `npm install enmap`<br/>
  `npm install canvas`<br/>
  This should create a folder called node_modules/ and files called package.json and package-lock.json<br/>
  After that, the folder should be something like this --<br/>
  ->Bot folder/<br/>
    ->data/<br/>
    ->node_modules/<br/>
    ->This repository as a folder/<br/>
      ->bot.js, other folders and files...<br/>
    ->auth.json<br/>
    ->package.json<br/>
    ->package-lock.json<br/>

7- Run the file "run.bat" (or "run.sh" on linux or mac) to start the bot