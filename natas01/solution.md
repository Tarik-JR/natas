INSTRUCTION:

http://natas1.natas.labs.overthewire.org
username: natas1   password: gtVrDuiDfck831PqWsLEZy5gyDz1clto
Same idea as natas0 (password hidden in the page) BUT this time the page says "You can find the password for the next level on this page, but rightclicking has been blocked!"

SOLUTION:

so they disabled the right-click menu to stop me from hitting "View Page Source". this is a client-side trick, it is pure cosmetics. the page is already downloaded into my browser, blocking a mouse menu changes nothing about what i can read.

i have a few easy ways around it:
- keyboard shortcut: Ctrl+U (Cmd+Option+U on mac) opens view-source without any right click.
- or type view-source: in front of the url: view-source:http://natas1.natas.labs.overthewire.org
- or open dev tools (F12) and read the Elements tab.

any of those, and i find the same kind of comment as before:
<!--The password for natas2 is ZluruAthQk7Q2MqmDeTiUij2ZvWy2mBi -->

password for natas2:
ZluruAthQk7Q2MqmDeTiUij2ZvWy2mBi

KNOWLEDGE:

anything that happens in javascript in YOUR browser is under YOUR control. disabling right-click, hiding buttons, "you must enable js" gates... all of that is client-side and trivially bypassed because the client (me) decides what runs. the lesson: client-side restrictions are never a security boundary, only server-side checks count.
