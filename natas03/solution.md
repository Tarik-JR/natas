INSTRUCTION:

http://natas3.natas.labs.overthewire.org
username: natas3   password: sJIJNW6ucpu6HPZ1ZAchaDtwd7oGrD14
Again "There is nothing on this page". Goal: find natas4 password.

SOLUTION:

view source first (reflex by now). this time the comment is a hint, not the answer:
<!-- No more information leaks!! Not even Google will find it this time... -->

"not even Google will find it" is the giveaway. how do you tell Google (and other crawlers) NOT to index something? you put it in robots.txt. so let me check that file:
http://natas3.natas.labs.overthewire.org/robots.txt

it says:
User-agent: *
Disallow: /s3cr3t/

so theres a hidden folder /s3cr3t/. robots.txt asked crawlers to stay out, but it does not stop ME from going there. browse to it:
http://natas3.natas.labs.overthewire.org/s3cr3t/
-> directory listing again -> users.txt
http://natas3.natas.labs.overthewire.org/s3cr3t/users.txt

natas4:Z9tkRkWmpt9Qr7XrR5jWRkgOU901swEZ

password for natas4:
Z9tkRkWmpt9Qr7XrR5jWRkgOU901swEZ

KNOWLEDGE:

robots.txt is a plain text file at the web root that tells search-engine crawlers which paths NOT to index ("Disallow"). it is a polite request to bots, nothing more. it is not access control. ironically it often does the opposite of hiding things: it hands an attacker a tidy list of the exact paths the owner wanted kept quiet. this is "security through obscurity" and it fails the moment someone reads the file.
