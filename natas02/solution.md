INSTRUCTION:

http://natas2.natas.labs.overthewire.org
username: natas2   password: ZluruAthQk7Q2MqmDeTiUij2ZvWy2mBi
The page says "There is nothing on this page". Goal: find natas3 password.

SOLUTION:

the page claims theres nothing here, but i view the source anyway (Ctrl+U) and notice it loads a tiny image:
<img src="files/pixel.png">

so there is a directory called /files/ on the server. interesting. the image itself is useless (a 1x1 pixel), but the FOLDER it lives in is the clue. let me browse to the folder directly instead of the file:
http://natas2.natas.labs.overthewire.org/files/

the server has directory listing turned on, so it just shows me everything in there. besides pixel.png theres a file users.txt. open it:
http://natas2.natas.labs.overthewire.org/files/users.txt

and it contains a little user list including:
# username:password
natas3:sJIJNW6ucpu6HPZ1ZAchaDtwd7oGrD14

password for natas3:
sJIJNW6ucpu6HPZ1ZAchaDtwd7oGrD14

KNOWLEDGE:

directory listing (a.k.a. directory indexing) is when a web server, asked for a folder with no index.html/index.php, just lists the files inside it. when its left ON, anyone can browse the folder and find stuff that was never meant to be linked. a single referenced file (that pixel image) leaked the existence of the whole /files/ directory. always look at WHERE things are loaded from, the path itself is information.
