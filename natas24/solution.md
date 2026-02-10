INSTRUCTION:

http://natas24.natas.labs.overthewire.org
username: natas24   password: OsRmXFguozKpTZZ5X14zNO43379LZveg
Another "enter the password" box. "View sourcecode" available. Goal: natas25 password.

SOLUTION:

source, the check:
  if(array_key_exists("passwd",$_REQUEST)) {
      if(strcmp($_REQUEST["passwd"], "<secret>") == 0) { print "...password for natas25..."; }
      else { print "Wrong!"; }
  }
they use strcmp to compare my input to the real password, and i obviously dont know it. but strcmp has a famous quirk: if you hand it something that ISN'T a string, like an ARRAY, it doesn't error out cleanly (in the php version here) it returns NULL (with a warning). and NULL == 0 is true under loose comparison. so the check passes without me ever matching the password.

i just make passwd an array by adding [] in the parameter name:
  http://natas24.natas.labs.overthewire.org/?passwd[]=
now $_REQUEST["passwd"] is array(""), strcmp(array, "secret") returns NULL, NULL == 0 -> true. page prints:
GHF6X7YwACaYYssHVY05cFq83hRktl4c

password for natas25:
GHF6X7YwACaYYssHVY05cFq83hRktl4c

KNOWLEDGE:

passing an array where a function expects a string is a classic php bypass. strcmp() (and similar) on an array returned NULL instead of a normal -1/0/1, and because the code used the loose == 0, NULL == 0 evaluates true -> "they matched". in a url, name[]=value makes that parameter an array. two fixes: (1) use STRICT comparison === 0 so NULL === 0 is false, and (2) validate that input is actually a string (is_string) before comparing. it's the same "loose typing" footgun as natas23, just via the array->NULL path.
