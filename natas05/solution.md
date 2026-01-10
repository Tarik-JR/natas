INSTRUCTION:

http://natas5.natas.labs.overthewire.org
username: natas5   password: iX6IOfmpN7AYOQGPwtn3fXpbaJVJcHfq
The page says "Access disallowed. You are not logged in". Goal: natas5 -> natas6 password.

SOLUTION:

theres no login form anywhere, so how does it think im "not logged in"? must be a cookie. i open dev tools (F12) -> Application/Storage -> Cookies (or the Network tab and look at the request headers), and i see a cookie:
loggedin=0

so the server is just trusting a cookie value to decide if im logged in. i flip it to 1.
- easiest: in dev tools edit the cookie value 0 -> 1 and refresh.
- or with curl: curl http://natas5.natas.labs.overthewire.org/ -u natas5:iX6IOfmpN7AYOQGPwtn3fXpbaJVJcHfq -b "loggedin=1"

refresh and the page now shows:
The password for natas6 is aGoY4q2Dc6MgDq4oL4YtoKtyAg9PeHa1

password for natas6:
aGoY4q2Dc6MgDq4oL4YtoKtyAg9PeHa1

KNOWLEDGE:

a cookie is a little piece of data the server hands the browser (Set-Cookie:) and the browser sends back on every request (Cookie:). they are stored on MY machine, so i can read and edit them freely. trusting a raw cookie like loggedin=1 for authorization is a classic mistake, the value is attacker-controlled. real systems put a signed/encrypted random session id in the cookie and keep the actual "is this user an admin" state on the SERVER. -b in curl sends a cookie.
