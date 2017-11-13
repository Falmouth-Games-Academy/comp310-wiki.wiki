# Setting up the 6502 environment.

## Follow these instructions to set up an emulator to develop for the 6502 and NES. In four easy Steps. :)

***
## Step 1
First off, create a folder in your prefered drive and name it something. (For the purposes of this tutorial I will assume its called "NES-Project" and its in your ```"C:\Users\(YOUR-NAME-HERE)\Documents"```. (YOUR-NAME-HERE) being the user name for that computer.

For organizational purposes create three sub folders in the NES-Project folder:

* **Emulator**

* **Sprite Editor**

* **Controller**

***

## Step 2

Now you need to download the following tools and starter project. Put them into their respective folders:

* Starter Project [controller](http://nintendoage.com/forum/messageview.cfm?catid=22&threadid=7974)

**Note:** To find the download link scroll to the section called **Putting it all together**. Under this heading in the fist sentence click on the ```"controller.zip"```.

* An Emulator [FCEUX](http://www.fceux.com/)

* A Sprite Editor [TT-CHR](https://www.romhacking.net/utilities/119/)

* An Assembler [NESASM](http://www.nespowerpak.com/nesasm/NESASM3.zip) 

**Note:** With this one you only need the NESASM3.exe, put it into the controller folder.

You will also need a text editor, this can be anything from notepad to Visual Studio. 
Notepad++ is a recommended text editor as it provides syntax highlighting, which can be found [Here](https://notepad-plus-plus.org/).

***

## Step 3

Once downloaded and put into the right places, open the ```cmd``` or ```Command Prompt``` and type the following:
**Note:** remember I am assuming you are installed to ```"C:\Users\(YOUR-NAME-HERE)\Documents"```, so change the letters accordingly.

If you are on a different drive just type for example ```"E:"```, **E** being the drive you want. and hit enter.
Then type ```"cd C:\Users\(YOUR-NAME-HERE)\Documents"``` and hit enter or if you are on a different drive navigate there and copy the drive path.

Once you are in the correct directory press tab until you see ```controller.bat``` and hit enter. If not errors pop up you are on the correct path.

***

## Finally

Once you are done there go into the emulator folder and open ```fceux.exe``` then click on the file then open ROM find controller.nes in the **Controller** folder and you are done. Yay.

To edit the program navigate to the **Controller** folder and open ```controller.asm``` in a text editor and edit away.

To save and run the program just save the text, run ```controller.bat``` through the ```cmd``` and reopen the project in```fceux.ex```.

***