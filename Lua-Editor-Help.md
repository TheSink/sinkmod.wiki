### ***This page needs to be rewritten.***

Although the in-game lua script editor is considerably rudimentary, it has a few features that can make working on scripts easier.

## Zoom In/Zoom Out
The + and - buttons above the code box allow you to increase or decrease the text size of the editor window.
![](https://i.imgur.com/irnkNRc.gif)

## Save/Load File
The saving and loading system allows you to save lua files to the content/lua folder in the game's files. You can enter the file in the "file name" text box, and then use the buttons correspondingly. This also means you can work on files using an external editor (such as VSCode) and load the file back into the game easily.
![](https://i.imgur.com/yofYEsa.gif)

You can also save and load files to directories by placing it before the file name.
![](https://i.imgur.com/huETWsf.png)
![](https://i.imgur.com/FB158kB.png)

**Make sure that when saving a file, you append .lua to the end of the file name.** If you do not do this, you will still be able to save/load it but it won't be able to execute in-game without the use of the Lua prompt (such as autorun scripts).

## Line/Column Counter
The line/column counter will display the position of the cursor in the code box.
![](https://i.imgur.com/qk7ORsI.png)

## Output Box
The output box displays whatever is returned by the script that is being executed. In the below example, a random number is selected, either 1 or 2. The output informs you of if the selection made was 1 or not.
![](https://i.imgur.com/vroYNgS.png)