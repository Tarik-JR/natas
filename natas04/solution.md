INSTRUCTION:

http://natas4.natas.labs.overthewire.org
username: natas4   password: Z9tkRkWmpt9Qr7XrR5jWRkgOU901swEZ
The page complains: "Access disallowed. You are visiting from ... while authorized users should come only from http://natas5.natas.labs.overthewire.org/". Goal: natas5 password.

SOLUTION:

so the server decides if im "authorized" by looking at WHERE i came from. that "where i came from" is the Referer header, a header my browser sends saying which page linked me here. the trick is that header is set by the client, so i can just lie about it.

cant easily set a header in a normal browser, so i use curl. i tell it to send the Referer it wants to see, and pass my basic-auth login too:
curl --referer "http://natas5.natas.labs.overthewire.org/" http://natas4.natas.labs.overthewire.org/ -u natas4:Z9tkRkWmpt9Qr7XrR5jWRkgOU901swEZ

(in Burp you'd just edit/add the Referer header on the request and forward it.)

now the server sees the referer it wanted and prints:
The password for natas5 is iX6IOfmpN7AYOQGPwtn3fXpbaJVJcHfq

password for natas5:
iX6IOfmpN7AYOQGPwtn3fXpbaJVJcHfq

KNOWLEDGE:

the Referer header (yes its misspelled in the HTTP spec, on purpose now) tells the server the URL of the page that linked to the current request. it is 100% controlled by the client and can be set to anything. so using Referer for access control / auth is broken, an attacker just forges it. curl --referer (or -e) sets it; -u user:pass sends HTTP Basic Auth. same idea applies to trusting User-Agent, Origin, X-Forwarded-For etc. headers are hints, not proof.
