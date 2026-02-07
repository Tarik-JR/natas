INSTRUCTION:

http://natas22.natas.labs.overthewire.org
username: natas22   password: chG9fbe1Tq2eWVMgjYYD1MsfIvN461kJ
The page looks empty. "View sourcecode" available. Goal: natas23 password.

SOLUTION:

source:
  if(array_key_exists("revelio", $_GET)) {
      if(!$_SESSION['admin']) { header("Location: /"); }     // redirect away
  }
  ... later ...
  if($_SESSION['admin'] == 1) print "You are an admin. The password for natas23 is <...>";

so if i hit ?revelio it sends a "Location: /" redirect to bounce me back. BUT php does NOT call exit/die after header("Location: ..."), so the script keeps running and STILL prints the rest of the page (including the password block) into the response body. a browser obeys the redirect and i never see it, but a tool that just reads the raw response will see the full HTML.

so i use curl and read the body (and tell it NOT to follow the redirect):
  curl "http://natas22.natas.labs.overthewire.org/?revelio=true" -u natas22:chG9fbe1Tq2eWVMgjYYD1MsfIvN461kJ -v

down in the returned HTML (even though there's a 302 Location header) i find:
The password for natas23 is D0vlad33nQF0Hz2EP255TP5wSW9ZsRSE

password for natas23:
D0vlad33nQF0Hz2EP255TP5wSW9ZsRSE

KNOWLEDGE:

a redirect (HTTP 302 + Location header) is just a SUGGESTION to the browser; the response body is still sent. in php, header("Location: ...") does not stop execution, you must exit()/die() right after or the script continues and leaks whatever it prints next. browsers hide this because they auto-follow the redirect, but curl/Burp/intercepting proxies show the real body. takeaway: do your auth check and STOP (exit) before any sensitive output; never rely on a redirect to "protect" content that the server already rendered.
