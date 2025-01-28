# Welcome to the introduction of this project's code,
here I explain how to use the code,

# Architexture

this project consist of around 30 scripts each doing specific thing, that way searching where to do stuff is quite easy.
to make this project i have used some progarmming patterns, I used the following patterns: the command pattern, Singleton.

![Edumagix drawio](https://github.com/user-attachments/assets/6e5d0f25-650c-459e-ae3c-d6442c081869)

# Scripts
## server and client
The scripts called TcpServer and Client are essentially the same, but the difference is how they are set up
### TcpServer.cs
The script isnt that special, but there are basic functions to easily send data to the client at the buttom off the script, such as SendClass().
#### serverHandler
this script handles basicly everything that comes in and out, you can send data to client via here and when an message comes in it handles that and calls other functions/scripts
###Client
the same as TcpServer but checks whether input is an class or not, if it is it will register the newly acquired data and send it over to the sllidersetter.
####ClientHandler
this script basiccally puts everything that comes in as an command for the executecommandsystem to execute

# ScriptableObjects
I made it very easy to adjust the looks off an class via an scriptableObject, the Scriptable object script is Called House.
Currently the object I made and used is called houseInfos, in the Object you can add and edit the color and pngs of several things:
House Bubbles Color: the color of the particle bubbles in the slider
House Bar Color: the color of the liquid
House Bar Top Color: the color of the top of the liquid (the slider handle)
House Textures: The logos of the class
House Shields: The pictures of the shields

![Screenshot (509)](https://github.com/user-attachments/assets/2e8eb53d-1087-4848-a116-04a690ec7581)

Since the image select works with an index, every number is a different class. So everything at number 1 is one class, so is number 2, 3,4 etc.