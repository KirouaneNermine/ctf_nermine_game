#ctf_nermine_game
##introduction:
This is the first wargame I ever created ,this game will help you get better at Linux and discover new commands along the way ( you need to know basic command in linux so you will be able to play it)
The game is built on 20 levels each hiding a FLAG. that you need to catch to pass for the next level and theflag is the password for the next possword always;
and every single idea in it came from my own mind and from what i know and i studied at univeristy and my studies at home
->Built and managed on Ubuntu Linux

##body
this is explanation of how the game is created :
I will explain each level alone:
Level1:
<img width="593" height="50" alt="image" src="https://github.com/user-attachments/assets/7ae3d0a8-ae05-4749-a663-3bdcf8a145f2" />


```
sudo useradd -m -s /bin/bash level0
echo "level0:begin" | sudo ########
```
explication:
sudo: force the execution as an admin because you cant modify users only if you used this command.
useradd : this command let you craete a new user in the system
-m create the document
-s/bin/bash : define the shell of the user
echo "level0:begin" : printf when the user eneter the password and the level number
|: le pipe : that send the result of the command before to the command after

//remarque:
linux always read a file called '.bashrc' it get executed automatically each time we connect via ssh









