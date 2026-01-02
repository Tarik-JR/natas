INSTRUCTION:

This is the very first web level. Log into the site with your browser:
http://natas0.natas.labs.overthewire.org
username: natas0   password: natas0
The page literally says "You can find the password for the next level on this page, but you might need to look a little harder." Goal: find the natas1 password.

SOLUTION:

It is all about the difference between what a page SHOWS you and what is actually in the page. The browser renders the HTML, but comments and hidden stuff don't get drawn on screen, they only live in the source.

so the first reflex on any web challenge: read the source.
right click anywhere -> "View Page Source", or just hit Ctrl+U (Cmd+Option+U on mac).

scrolling through the HTML I find a comment sitting there:
<!--The password for natas1 is gtVrDuiDfck831PqWsLEZy5gyDz1clto -->

thats the whole level. the password for natas1 is:
gtVrDuiDfck831PqWsLEZy5gyDz1clto

KNOWLEDGE:

HTML comments are written like <!-- ... -->. the browser ignores them when rendering, so they never appear on the page, but they are 100% there in the source that gets sent to you. developers leave secrets/notes in comments all the time thinking nobody looks.

"view source" shows you the raw HTML exactly as the server sent it. the dev tools "Elements" tab is similar but shows the LIVE DOM after javascript ran. for hidden comments, plain view-source (Ctrl+U) is the cleanest.
