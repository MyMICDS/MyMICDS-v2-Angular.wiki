The former is where we do most of the back-end stuff, and the latter is for front-end development. 

Now let me explain what just happened there so you can navigate the rest of the way to the directory on your own. The first part of the line is the actual command, `cd`, and the rest is the argument. `cd` stands for "change directory", and it's how you get to any folders in the command prompt. The argument is the directory you want to go to. The `..` stands for the folder above the current folder (AKA the parent folder). There's also `.`, which means the current directory, but that isn't used here. If you want to see the contents of the folder you're in, run the `dir` command. This will display all files and subfolders in the current folder.


<h2>Back-End Config File</h2>
&nbsp;&nbsp;The next thing you should do is contact one of the senior developers for and ask them for some keys to the database. They should give you a few different pieces of info, which you'll understand in a minute. Once you have the info, navigate to `src/libs/` and look for a file called `config.example.js`. If it's there, type <pre>cp config.example.js config.js</pre>This will copy a config example file to config.js, which is now your personal copy. <b>DO NOT MAKE ANY EDITS TO config.example.js</b>. Edit config.js with the text editor of your choice, and paste in all the information you got from the senior devs into the correct slots. Save that, and let's move on the next step!
<h2>Front-End Config File</h2>
This is a similar step to the last one. The file this time is located at `/src/styles/_config.example.scss`. Just copy the file to the filename `_config.scss` and you're good to go

<h2>Setting Up the Front End</h2>
To set up the front end, run <pre>$ npm install -D</pre>

<h2>Troubleshooting</h2>
If you have any questions don't hesitate to ask one of the senior devs.