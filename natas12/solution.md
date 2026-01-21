INSTRUCTION:

http://natas12.natas.labs.overthewire.org
username: natas12   password: EDXp0pS26wLKHZy1rDBPUZk0RKfLGIR3
Theres a file-upload form ("choose a JPEG to upload (max 1KB)"). "View sourcecode" available. Goal: natas13 password.

SOLUTION:

source shows the upload logic. the key bits:
- theres a HIDDEN form field "filename" preset to a random name ending in .jpg.
- the server takes the extension from THAT hidden field, builds upload/<random>.<ext>, and moves my uploaded file there. it never checks the actual content.

so if i can make the saved file end in .php instead of .jpg, the server will happily execute it as php when i visit it. nothing stops me editing a hidden field, its in my browser.

1. write my payload file, say exploit.php:
   <?php echo file_get_contents("/etc/natas_webpass/natas13"); ?>
2. intercept the upload with Burp (or just edit the page's hidden input with dev tools), and change the hidden "filename" value from xxxx.jpg to xxxx.php.
3. submit. server saves it as upload/xxxx.php and gives me a link.
4. click the link -> php runs -> prints:
   jmLTY0qiPZBbaKc9341cqPQZBJv7MQbY

password for natas13:
jmLTY0qiPZBbaKc9341cqPQZBJv7MQbY

KNOWLEDGE:

insecure file upload: the server decided the file type from a value the CLIENT controls (a hidden field) instead of from the file itself, and it stored the upload inside the webroot where php gets executed. drop a .php there and you have remote code execution. proper defences: decide the extension server-side, store uploads outside the webroot or on a host that never executes them, validate real content (magic bytes), and rename to a random server-chosen name. hidden form fields are NOT trusted input, theyre just as editable as anything else.
