INSTRUCTION:

http://natas6.natas.labs.overthewire.org
username: natas6   password: aGoY4q2Dc6MgDq4oL4YtoKtyAg9PeHa1
This time theres an actual form: an input box for a "secret" and a Submit button. Theres also a "View sourcecode" link. Goal: natas7 password.

SOLUTION:

i click "View sourcecode" to see the PHP behind the form. the important bit is:
  include "includes/secret.inc";
  ...
  if($secret == $_POST['secret']) { print "Access granted. The password for natas7 is ..."; }

so the page compares my input against a variable $secret that gets pulled in from the file includes/secret.inc. i need to know whats in that file. lets just ask the webserver for it directly:
http://natas6.natas.labs.overthewire.org/includes/secret.inc

the .inc file isnt run as a php page when i request it like that, so its contents come back to me and i can read:
$secret = "FOEIUWGHFEEUHOFUOIU";

now i go back to the form, type FOEIUWGHFEEUHOFUOIU into the secret box and submit. server replies:
Access granted. The password for natas7 is 7z3hEENjQtflzgnT29q7wAvMNfZdh0i9

password for natas7:
7z3hEENjQtflzgnT29q7wAvMNfZdh0i9

KNOWLEDGE:

include in php pulls another file into the script at runtime, devs use it to keep config/secrets in separate files. the gotcha: those included files (often named .inc) usually sit inside the webroot, and if the server isnt told to run .inc through the php engine, requesting the file directly just serves its raw text, leaking whatever secret was inside. this is "source code / sensitive file disclosure". secrets should live OUTSIDE the webroot, or in files the webserver refuses to serve.
