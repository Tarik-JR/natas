INSTRUCTION:

http://natas23.natas.labs.overthewire.org
username: natas23   password: D0vlad33nQF0Hz2EP255TP5wSW9ZsRSE
A password box: "Enter the correct password to proceed". "View sourcecode" available. Goal: natas24 password.

SOLUTION:

source, the whole check:
  if(strstr($_REQUEST["passwd"],"iloveyou") && ($_REQUEST["passwd"] > 10)) {
      print "...The password for natas24 is <...>";
  }

so my input has to satisfy TWO things at once:
1. strstr(...,"iloveyou")  -> it must CONTAIN the substring "iloveyou".
2. ($passwd > 10)          -> compared as a NUMBER, must be greater than 10.

condition 2 looks impossible for a string that contains "iloveyou"... except php is weird: when you compare a string to a number with >, php converts the string to a number by reading the leading digits. so "11iloveyou" becomes the integer 11 for the comparison. and it still literally contains "iloveyou" for strstr.

so the magic value is: 11iloveyou
- contains "iloveyou" -> condition 1 true
- (int)"11iloveyou" = 11 > 10 -> condition 2 true

  http://natas23.natas.labs.overthewire.org/?passwd=11iloveyou
(or just type 11iloveyou in the box). page prints:
OsRmXFguozKpTZZ5X14zNO43379LZveg

password for natas24:
OsRmXFguozKpTZZ5X14zNO43379LZveg

KNOWLEDGE:

PHP type juggling: when you use a loose comparison (> , == , !=) between a string and a number, php coerces the string to a number by parsing leading digits ("11iloveyou" -> 11, "abc" -> 0). that lets one value pass both a string test (strstr) and a numeric test at the same time. this family of bugs (== with "0e123" magic hashes, string-to-int coercion, etc) is why you should use STRICT comparisons (=== / !==) and validate input types explicitly. loose typing turns "obvious" checks into bypasses.
